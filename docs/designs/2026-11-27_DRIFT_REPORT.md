# Post-Implementation Drift & Code Audit Report (`2026-11-27`)

Compiled from three independent EGM Goldfish audits (`egm-codebase-details`, `egm-design`, `egm-comprehension`).

---

## `docs/designs/latch_design.md`

- Struct name mismatch: `latch_design.md` called the counter struct `Stats`, while `realm/latch.gno` defines `ProtocolStats`.
- `ExportDealsJSON` clamping: `latch_design.md` implied `limit < 1` clamps to `1`, whereas `realm/latch.gno` defaults `limit < 1` to `20`.
- Missing `README.md` demo walkthrough claimed in `latch_design.md` (`Step 3`).
- `Render(path)` details omitted in `latch_design.md`: newest-first ordering, silent fallback to list on invalid `/deal/<id>`, omitted `CancelledDeals`/`TotalRefunded` on `/` stats header, omitted `ReclaimInactiveDeal` in `/deal/<id>` hint, and `DeliverableRef` wrapped in single backticks (`render.gno` L148) where CommonMark does not parse backslash escapes inside code spans.
- Author-specific machine paths (`C:\Users\keenfolk\.local\...`) and internal verification notes (`inspected via read_file`) present in `latch_design.md`.

## `README.md`

- Missing `1 GNOT = 1,000,000 ugnot` definition at first mention and in `index.html` input notes.
- `ResolveDispute` description omitted that `Pending` milestones always refund to `Client` even when `workerWins == true`.
- `CancelDeal` omitted that reopened deals (after `ReclaimInactiveDeal`) can also be cancelled.
- `Realm Entrypoints` table omitted leading `cur realm`, Go parameter types, return types, and `CreateDeal` parameter conventions (`""` for open bounty / no arbiter, `1..10` milestones, `1..525600` minutes, `|` disallowed in titles, `80`/`60`/`160` rune bounds).
- Missing explicit warning on `Arbiter == ""` custody (client can refund `Submitted` milestones after `Deadline`), post-deadline `RefundExpired` vs `RaiseDispute` rules, `ReclaimInactiveDeal` exact formula (`min(86400, max(60, (Deadline - CreatedAt)/2))` seconds), odd-`ugnot` rounding (`workerPayout = submittedSum / 2`), and indexed (non-sequential) milestone support.
- Missing `State Machine` terminal arrows for `RefundExpired` (from `Open` and `Active`), `ResolveDispute`, and `ResolveDisputeTimeout`.
- Missing Gno `v1.8.0` / `-root-dir` / `gnokey add` prerequisites, `index.html` `Reload` / fallback-snapshot explanation, live Onyx realm path, and end-to-end demo walkthrough.

## `realm/latch.gno` & `realm/render.gno`

- `render.gno` L148: wrapping `sanitizeInline(m.DeliverableRef, ...)` inside backticks breaks CommonMark escaping when `DeliverableRef` contains backticks or backslashes (remove surrounding backticks so `sanitizeInline` escaping works cleanly).
- `latch.gno` L130–167 (`validateText`): `isControlOrInvisible` stripped `\n`, `\r`, `\t` instead of folding them to `' '`, concatenating words (`"line1\nline2"` -> `"line1line2"`); also needed explicit `unicode.IsSpace` check so non-ASCII blanks cannot pass `visible > 0`.

## `index.html`

- **Blocker:** `vm/qeval` response parser regex (`/^\(?("[\s\S]*?")/`) broke on escaped `\"` inside Gno's `strconv.Quote` string tuple, causing every live RPC query to silently fall back to `SAMPLE_DATA`.
- **Blocker:** `Execute via Adena` sent `caller: ""` if `Connect Adena` was not clicked first, and did not refresh state after broadcast.
- **Major:** Unescaped/unvalidated `d.id`, `d.status` (`statusCls`), and `m.index` created DOM XSS risk if pointed at a hostile realm.
- **Major:** `shellQuote` used double quotes (allowing bash `$()` / backtick expansion) and `-send` was unquoted and blindly appended `"ugnot"`.
- **Major:** Milestone display used 1-based `#${m.index + 1}` while modals and realm use 0-based `milestoneIdx` (`#0`, `#1`, ...).
- **Drift & UX:** `SAMPLE_DATA` lacked `createdAt` / `claimedAt`; `Search` excluded `d.arbiter`; `Reclaim Inactive`, `Raise Dispute`, and `Refund Expired` buttons did not match exact state/precondition rules; `fmtGnot` truncated at 4 decimals instead of 6; `#netDot` stayed green on subsequent RPC failure; `#realmPathInput` had no `Enter` key reload; pagination/stats omitted `totalReleased`/`totalRefunded`/`cancelledDeals`.

---

## Post-Deployment Verification (Onyx `onyx-1`)

- **Local Unit & Crossing Tests:** `gno test -v -root-dir C:\Users\keenfolk\.local\src\gno .` in `realm/` passed 7/7 tests (`ok . 0.81s`).
- **Live Realm Deployment:** `addpkg` succeeded on Onyx `onyx-1` at block `1449547` (`TX HASH: IGbFB9wY/4LzXMb4o9+ubQJ0kjFXzUQNj+xzQX/KdUg=`).
- **Multi-Actor Lifecycle Proof:** 11 live `maketx call` transactions executed across `latch-deployer`, `latch-worker`, and `latch-arbiter` (blocks `1449582`–`1449602`), creating 3 deals:
  - Deal #1 (`Completed`): open bounty claimed, submitted, and paid out in 2 milestones (`3,000,000 ugnot`).
  - Deal #2 (`Completed`): disputed after Milestone #0 submission, resolved by arbiter (`1,500,000 ugnot` released + `1,500,000 ugnot` auto-refunded from pending Milestone #1).
  - Deal #3 (`Open`): `5,000,000 ugnot` open micro-bounty live for testing.
- **Exact Conservation (`vm/qeval` `ExportDealsJSON(0, 10)`):** `totalDeposited = 11000000`, `totalReleased = 4500000`, `totalRefunded = 1500000`, `remaining = 5000000` (`4,500,000 + 1,500,000 + 5,000,000 == 11,000,000`).
- **`gnoweb` Endpoints:** `/`, `:deal/1`, `:deal/2`, and `:deal/3` all verified HTTP `200` on `https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch`.
