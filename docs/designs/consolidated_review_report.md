# Consolidated EGM Goldfish Review Report: `latch_design.md`

**Target Document:** `docs/designs/latch_design.md`  
**Reviewers:** `egm-zoom-out`, `egm-design`, `egm-implementation-readiness`

---

## 🔴 Blockers (Must Resolve Before Implementation)

### B1. `ClaimDeal` -> `RaiseDispute` Zero-Cost 50% Ransom & Bounty-Squatting DoS (`egm-design` #1)
- **Risk:** `ClaimDeal` is permissionless with zero bond/approval, and `RaiseDispute` allows `Worker` to dispute immediately while all milestones are `Pending` (`0` work done). If the arbiter misses the 7-day window, Mode B pays the attacker 50% of `Remaining` for free. Even without an arbiter, an attacker can squat on every `Open` bounty until `Deadline` (+7 days if submitting junk `"x"`).
- **Resolution:**
  - Restrict `Worker` `RaiseDispute` so at least one milestone must be `Submitted`, **and** in Mode B timeout fallback (or whenever a dispute resolves), non-submitted (`Pending`) milestones are never split 50/50 — `Pending` milestones stay 100% refundable to `Client`, while only `Submitted` milestone amounts are subject to the 50/50 timeout split (or `Client` can reclaim unstarted deals if `Worker` submits nothing within an inactivity window / `ClaimTimeout`).

### B2. Unchecked `OriginSend()` on Non-Funding Entrypoints Locks `ugnot` Forever (`egm-design` #4)
- **Risk:** In Gno, any `MsgCall` with `-send` deposits coins into `cur.Address()` before the realm function runs. Only `CreateDeal` checks `unsafe.OriginSend()`. Any coins attached to the other 7 entrypoints would sit in the realm with zero `Remaining` accounting and no withdrawal path.
- **Resolution:** Reject attached coins (`if len(unsafe.OriginSend()) != 0 { panic("no coins accepted") }`) at the top of every mutating entrypoint except `CreateDeal`.

### B3. Missing `Remaining` Decrement, `Deal.Status` Finalization, and Zero-Coin `SendCoins` Panics (`egm-zoom-out` #2, `egm-design` #2 & #3, `egm-implementation-readiness` #6)
- **Risk:**
  - `RefundExpired` did not decrement `Remaining`, update `Deal.Status` (`Completed` vs `Cancelled`), or panic when `refundAmount == 0`.
  - `ResolveDispute` Mode B omitted milestone updates, `Remaining = 0`, and `Deal.Status` finalization (allowing infinite drain), while Mode A marked refunded milestones `Released` if `workerPayout > 0`.
  - Calling `banker.SendCoins` when `workerPayout == 0` or `clientRefund == 0` (e.g., `bps = 0`, `bps = 10000`, or `1 ugnot / 2`) panics and bricks dispute resolution.
- **Resolution:**
  - Decrement `Remaining` before `SendCoins`; panic if `refundAmount == 0` in `RefundExpired`.
  - Set `Deal.Status = Completed` when `Remaining == 0` and at least one milestone is `Released`; otherwise `Cancelled`.
  - Guard every `SendCoins` call with `if amount > 0`.
  - Unify dispute settlement cleanly (see Major M2 on simplifying `workerShareBps` vs `releaseToWorker` / exact milestone accounting).

### B4. Missing Exported Entrypoint Signatures & Delimited CLI/Adena Arguments (`egm-implementation-readiness` #1)
- **Risk:** `gnokey maketx call` and Adena `DoContract` cannot pass `[]string` / `[]int64` slices directly. `CreateDeal` milestone encoding, `cur realm` parameters, and Mode B dispute resolution entrypoint (`ResolveDispute` vs `ResolveDisputeTimeout`) are unspecified.
- **Resolution:** Define exact Go/Gno signatures for all exported crossing functions (`cur realm` first parameter) and a clean delimited string encoding (e.g., `|`-separated titles and `,`-separated integer `ugnot` amounts, rejecting empty/mismatched parts).

### B5. Broken `gnomod.toml` `[addpkg]` Assumption & Unnecessary `p/` Package Split (`egm-zoom-out` #3, `egm-implementation-readiness` #2 & #3)
- **Risk:** `[addpkg]` in `gnomod.toml` is not a local dependency directive, and splitting into `packages/escrow` + `realm/latch` doubles deployment sequencing (`addpkg` order), `<DEPLOYER_ADDR>` substitution, and offline `gno test` workspace wiring (`gnowork.toml` + `-root-dir`).
- **Resolution:** Collapse into a single self-contained `realm/` (`gnomod.toml` with `module` + `gno = "0.9"` only, zero external `p/` dependencies so `gno test` and single-step `gnokey maketx addpkg` work cleanly).

### B6. `index.html` Scraping Paginated, Escaped `vm/qrender` Markdown (`egm-zoom-out` #1, `egm-design` #9, `egm-implementation-readiness` #7)
- **Risk:** `Render()` outputs human Markdown with escaped punctuation and 6-item pagination. Parsing deals/milestones from Markdown breaks whenever titles contain escaped characters or when >6 deals exist.
- **Resolution:** Keep `Render(path)` strictly for human `gnoweb` display, and expose a tiny read-only pure function `ExportDealsJSON(offset int, limit int) string` (callable via `vm/qeval` without gas-expensive Markdown escaping/scraping) so `index.html` receives clean structured JSON!

---

## 🟡 Majors (Address in Revised Plan)

### M1. Missing `.IsValid()` Address Validation, Write-Time String Bounds, & Whitespace Bypass (`egm-design` #5, `egm-implementation-readiness` #4)
- Validate `worker.IsValid()` and `arbiter.IsValid()` when non-empty; forbid `worker == cur.Address()` and `arbiter == cur.Address()`.
- Require `len(titles) == len(amounts)` and enforce rune bounds (`Title <= 80`, `Milestone.Title <= 60`, `DeliverableRef <= 160`) + non-empty trimmed content **at write time**, not just in `Render`.

### M2. Over-Engineered Dispute Splitting & Dual 7-Day Timeouts (`egm-zoom-out` #5, `egm-design` #8)
- Cut the separate `Deadline + 7 days` grace rule for no-arbiter `Submitted` milestones: either disallow `Arbiter == ""` or keep a single clean rule where deals without an arbiter (`Arbiter == ""`) allow `RefundExpired` on all non-released milestones once `now >= Deadline` (clearly marked in UI as "No-arbiter deal"), and deals *with* an arbiter never auto-refund `Submitted` milestones via `RefundExpired` (must use `RaiseDispute` / `ResolveDispute`).
- Replace arbitrary `workerShareBps` (`0–10000`) + 128-bit/big math with clean milestone-level resolution or `releaseToWorker bool` (or keep `0/5000/10000` / clean integer math if needed, avoiding ambiguous "partially released" milestone statuses). Even better: on `ResolveDispute(cur, dealID, workerWins bool)` — if `workerWins == true`, pay all `Submitted` milestones to `Worker` and refund `Pending` milestones to `Client`; if `workerWins == false` (or timeout fallback), refund `Pending` to `Client` and split `Submitted` 50/50 on timeout (or refund to `Client` when `Arbiter` rules `workerWins == false`)! That eliminates ALL `bps` rounding dust, `int64` overflow, and ambiguous milestone status bugs!

### M3. Gno `v1.8.0` / Onyx API & Windows Build Verification (`egm-design` #6, `egm-implementation-readiness` #5)
- Verify exact Onyx tag/protocol version and `chain/banker` / `chain/runtime` signatures inside the cloned `gnolang/gno` source (`gnovm/stdlibs/chain/...`) before writing realm code.
- Use `cur.Previous().IsUserCall()` + `cur.Previous().Address()` (reserving `unsafe.OriginSend()` only for attached coins), and pass `-root-dir <gno-repo-path>` to `gno test`.
- Build `gno.exe` and `gnokey.exe` directly via `go build` on Windows (no `make`).

### M4. `Render(path)` O(N) Stats Scan, Zero-Deal Pagination, & Safe Escaping (`egm-design` #7)
- Maintain protocol stats (`TotalDeals`, `OpenDeals`, `ActiveDeals`, `DisputedDeals`, `CompletedDeals`, `TotalDeposited`, `TotalReleased`) in O(1) counters updated on state transitions.
- Handle `totalDeals == 0` before clamping page numbers; truncate **before** backslash-escaping in `sanitizeInline`; escape `|` and all Markdown metacharacters; render `DeliverableRef` as plain escaped inline code/text instead of clickable `[link](url)` to prevent link phishing.

### M5. Expanded Test Matrix (`egm-implementation-readiness` #8)
- Cover invalid bech32 addresses, role collisions, `OriginSend()` on non-funding calls, `Submitted` vs `Pending` mixed `RefundExpired`, `1 ugnot` odd-split rounding, `int64` overflow on milestone sums, non-EOA caller rejection, double-release/resolve guards, pagination with 0 deals, and Markdown/table injection payloads.

---

## 🟢 Nits

- **N1 (`egm-zoom-out` #4):** Keep `index.html` lean (live RPC via `vm/qeval` `ExportDealsJSON`, clean deal/milestone dashboard, Adena `DoContract` + copyable `gnokey` commands for core actions, minimal demo snapshot only if RPC fails).
- **N2 (`egm-zoom-out` #6 & #7):** Use one pagination format (`?page=N`) and fold `sanitizeInline` directly into `render.gno`.
- **N3 (`egm-design` #10, `egm-implementation-readiness` #9 & #10):** Standardize `Completed` vs `Cancelled` wording, unify `<DEPLOYER_ADDR>`, and validate generated `gnokey` commands against final realm signatures.

---

## Traceability Matrix

| Consolidated Item | Raw Reviewer Findings |
|---|---|
| **B1** (`ClaimDeal` -> `RaiseDispute` ransom & squatting) | `egm-design` #1 |
| **B2** (Unchecked `OriginSend()` locks `ugnot`) | `egm-design` #4 |
| **B3** (`Remaining`, `Status`, zero-coin `SendCoins` panics) | `egm-zoom-out` #2, `egm-design` #2 & #3, `egm-implementation-readiness` #6 |
| **B4** (Missing signatures & slice encoding) | `egm-implementation-readiness` #1 |
| **B5** (`[addpkg]` bug & `p/` split YAGNI) | `egm-zoom-out` #3, `egm-implementation-readiness` #2 & #3 |
| **B6** (`vm/qrender` Markdown scraping fragility) | `egm-zoom-out` #1, `egm-design` #9, `egm-implementation-readiness` #7 |
| **M1** (`.IsValid()`, write-time bounds, whitespace) | `egm-design` #5, `egm-implementation-readiness` #4 |
| **M2** (Cut `bps` & dual 7-day timeout complexity) | `egm-zoom-out` #5, `egm-design` #8 |
| **M3** (Gno `v1.8.0` API & Windows build verification) | `egm-design` #6, `egm-implementation-readiness` #5 |
| **M4** (`Render` O(1) stats, empty page, escaping order) | `egm-design` #7 |
| **M5** (Expanded Gno test matrix) | `egm-implementation-readiness` #8 |
| **N1–N3** (Lean `index.html`, single `?page=N`, naming consistency) | `egm-zoom-out` #4, #6, #7, #8; `egm-design` #10; `egm-implementation-readiness` #9, #10 |
