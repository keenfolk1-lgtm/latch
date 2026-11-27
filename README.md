# Latch

**Milestone Escrow and Micro-Bounty Protocol on Gno.land (Onyx Testnet)**

Latch lets a client fund a multi-milestone deal or open micro-bounty in native `ugnot` (**1 GNOT = 1,000,000 ugnot**), track deliverables on-chain, release milestone payouts incrementally, reclaim inactive open-bounty claims, refund missed deadlines, and settle disputes through an optional third-party arbiter with a deterministic 7-day timeout fallback.

- **Realm Path (Onyx `onyx-1`):** `gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch` (deployed live at block `1449547`)
- **gnoweb UI:** https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch
- **Static Web Dashboard:** https://keenfolk1-lgtm.github.io/latch/ (live `vm/qeval` RPC reader + Adena wallet + `gnokey` command generator; falls back to a preview snapshot only if RPC is unreachable)

---

## Security Guarantees and Trade-Offs

- **Guaranteed Exit Paths (Zero Stranded Escrow):** Every `ugnot` deposited into a deal has a deterministic exit rule so funds cannot remain locked indefinitely if a worker, client, or arbiter stops responding.
- **No-Arbiter Custody Trade-Off (`Arbiter == ""`):** Leaving `arbiter` empty disables disputes. If a deal has no arbiter and passes `Deadline`, `RefundExpired` allows the client to refund **both `Pending` and `Submitted` milestones**. Workers should only accept `Arbiter == ""` deals with trusted clients, and should inspect the arbiter address chosen by the client on arbiter-backed deals.
- **Anti-Squatting (`ReclaimInactiveDeal`):** On `Active` deals that started as open bounties (`worker == ""`), if zero milestones are `Submitted` or `Released` after the inactivity window (`min(86400, max(60, (Deadline - CreatedAt)/2))` seconds — clamped between 1 minute and 24 hours), the client can unassign the claimer and reopen the deal to `Open`.
- **Anti-Ransom Dispute Guard (`RaiseDispute`):** Neither party can freeze a deal or trigger the 7-day 50/50 dispute timeout split unless at least one milestone is already `Submitted` (blocking zero-work ransom claims).
- **Non-Funding Coin Rejection:** All mutating entrypoints except `CreateDeal` reject attached coins (`len(unsafe.OriginSend()) != 0`), preventing accidental `ugnot` transfers from being stranded in the realm.
- **EOA Callers & Write-Time Bounds:** Direct user calls (`cur.Previous().IsUserCall()`) are required on mutating functions; titles (`<= 80` runes), milestone titles (`<= 60` runes), and deliverables (`<= 160` runes) are sanitized and bounded at write time; protocol stats (`ProtocolStats`) are updated in O(1); `Render(path)` escapes inline Markdown safely.

---

## State Machine

```text
  [CreateDeal (+ugnot)]
     |-- worker == "" --> Open ----[CancelDeal (client)]---------------------> Cancelled
     |                     |   ^   \
     |         [ClaimDeal] |   |    +--[RefundExpired (now >= Deadline)]-----> Cancelled
     |                     v   |
     |-- worker != "" --> Active --[ReleaseMilestone (all paid)]-------------> Completed
                           |  |
     [RefundExpired] ------+  +--> [RaiseDispute (>=1 Submitted, has Arbiter)]
       (now >= Deadline)               |
       - Remaining == 0                v
         -> Completed (if >=1        Disputed
            Released) else             |--[ResolveDispute (arbiter)]----------> Completed / Cancelled
            Cancelled                  +--[ResolveDisputeTimeout (now >= +7d)]-> Completed / Cancelled
       - Remaining > 0 (Submitted          (Pending -> 100% Client; Submitted -> 50/50,
         protected by arbiter)             odd 1 ugnot remainder goes to Client)
         -> stays Active
```

---

## Realm Entrypoints

All mutating entrypoints take `cur realm` as their first parameter (passed implicitly on-chain via `MsgCall` / `gnokey maketx call` / [Adena](https://adena.app), and via `cross(cur)` in Gno tests).

| Signature | Caller | Rules & Behavior |
|---|---|---|
| `CreateDeal(cur realm, title string, worker address, arbiter address, durationMinutes int64, milestoneTitles string, milestoneAmounts string) int` | Client (`+ugnot`) | `worker == ""` opens a public bounty; `arbiter == ""` disables disputes. `durationMinutes` in `[1, 525600]`. `milestoneTitles` (`\|`-delimited, `|` disallowed inside titles) and `milestoneAmounts` (`,`-delimited positive `ugnot` ints) require `1..10` entries whose overflow-safe sum matches attached `ugnot`. Returns deal ID. |
| `ClaimDeal(cur realm, dealID int)` | Worker | Claims an `Open` bounty before `Deadline` (`caller != Client && caller != Arbiter`). |
| `ReclaimInactiveDeal(cur realm, dealID int)` | Client | Unassigns claimer on an `Active` open bounty with zero `Submitted`/`Released` milestones once `ClaimedAt + clamp((Deadline - CreatedAt)/2, 60s, 86400s)` has passed; resets deal to `Open`. |
| `CancelDeal(cur realm, dealID int) int64` | Client | Cancels an `Open` deal (including reopened bounties) and refunds 100% of `Remaining`. |
| `SubmitMilestone(cur realm, dealID int, milestoneIdx int, deliverableRef string)` | Worker | Attaches/updates proof on any `Pending` or `Submitted` milestone (0-based `milestoneIdx`, out-of-order allowed) before `Deadline`. |
| `ReleaseMilestone(cur realm, dealID int, milestoneIdx int) int64` | Client | Pays a `Pending` or `Submitted` milestone directly to `Worker`. |
| `RefundExpired(cur realm, dealID int) int64` | Client | Once `now >= Deadline`, refunds `Pending` milestones (plus `Submitted` only if `Arbiter == ""`). Panics if 0 `ugnot` are refundable. |
| `RaiseDispute(cur realm, dealID int)` | Client or Worker | Freezes an `Active` arbiter-backed deal (`>= 1` `Submitted` milestone required); sets 7-day `DisputeDeadline`. |
| `ResolveDispute(cur realm, dealID int, workerWins bool) (int64, int64)` | Arbiter | `Pending` milestones always refund to `Client`. `Submitted` milestones pay `Worker` if `workerWins == true`, else refund to `Client`. Returns `(workerPayout, clientRefund)`. |
| `ResolveDisputeTimeout(cur realm, dealID int) (int64, int64)` | Client or Worker | Once `now >= DisputeDeadline`: `Pending` -> 100% `Client`; `Submitted` -> 50/50 split (`workerPayout = submittedSum / 2`, odd remainder to `Client`). Returns `(workerPayout, clientRefund)`. |

Read-only queries:
- `Render(path string) string`: `gnoweb` UI rendering `/` (`?page=N`, `pageSize = 6`, newest first) and `/deal/<id>` (invalid/out-of-range deal IDs fall back to `/`).
- `ExportDealsJSON(offset int, limit int) string`: structured JSON (`stats`, `total`, `deals`) callable via `vm/qeval` RPC (`limit < 1` defaults to `20`, capped at `50`).

---

## Repo Layout

- `realm/gnomod.toml` — Realm manifest (`module = "gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch"`, `gno = "0.9"`, the Gno module schema version used by Gno `v1.8.0`).
- `realm/latch.gno` — Deal/milestone state machine, `ProtocolStats` O(1) counters, `banker` transfers, `ExportDealsJSON`.
- `realm/render.gno` — `sanitizeInline` and bounded `Render(path)` views.
- `realm/latch_test.gno` — Deterministic unit & crossing test suite.
- `index.html` — Zero-build dashboard (`vm/qeval` live RPC, Adena `DoContract`, POSIX-safe `gnokey` generator).
- `docs/designs/` — Design spec, security reviews, and drift report.

---

## Prerequisites & Local Testing

1. Install **Go 1.23+** and clone `gnolang/gno` at tag `v1.8.0` (needed both to build `gno`/`gnokey` and to supply `-root-dir` stdlibs):
   ```sh
   git clone --depth 1 --branch v1.8.0 https://github.com/gnolang/gno.git ./gno-src
   cd gno-src
   go build -o ./gno ./gnovm/cmd/gno
   go build -o ./gnokey ./gno.land/cmd/gnokey
   ```
2. Run the full test suite inside `realm/`:
   ```sh
   cd realm
   gno test -v -root-dir /path/to/gno-src .
   ```

---

## Deploy & Demo Walkthrough on Onyx (`onyx-1`)

1. Create testnet keys (`latch-deployer`, `latch-worker`, `latch-arbiter`) and fund `latch-deployer` at https://faucet.gno.land:
   ```sh
   gnokey add latch-deployer
   ```
2. Deploy the realm (`realm/gnomod.toml` matches `gno.land/r/<YOUR_G1_ADDRESS>/latch`):
   ```sh
   gnokey maketx addpkg \
     -pkgpath "gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch" \
     -pkgdir "./realm" \
     -gas-fee 1000000ugnot \
     -gas-wanted 65000000 \
     -max-deposit 50000000ugnot \
     -chainid onyx-1 \
     -remote https://rpc.onyx.testnets.gno.land:443 \
     latch-deployer
   ```
3. Run the 4-step end-to-end demo flow (all commands are generated dynamically inside `index.html`, using `-gas-wanted 20000000`):
   - **Create an open bounty (2 milestones, 3 GNOT = `3000000ugnot`):** call `CreateDeal` with `-send 3000000ugnot`, `worker=""`, `arbiter=<ARBITER_ADDR>`, `milestoneTitles="Spec|PR"`, `milestoneAmounts="1000000,2000000"`.
   - **Claim & submit Milestone #0:** worker calls `ClaimDeal(1)` then `SubmitMilestone(1, 0, "https://github.com/...")`.
   - **Release Milestone #0:** client calls `ReleaseMilestone(1, 0)` (transfers `1000000ugnot` to worker).
   - **Dispute & resolve Milestone #1:** worker submits Milestone #1, raises a dispute via `RaiseDispute(1)`, and arbiter settles via `ResolveDispute(1, true)`.
4. Open `index.html` (or the GitHub Pages URL). If you change the realm path in the input box, click **Reload** or press **Enter** to fetch live data from Onyx `vm/qeval`.

---

## Live On-Chain Verification (Onyx `onyx-1`)

- **Live `gnoweb` Overview:** https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch
  - [Deal #1 (Completed Open Bounty — 3.00 GNOT released)](https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch:deal/1)
  - [Deal #2 (Arbiter-Settled Dispute — 1.50 GNOT paid, 1.50 GNOT refunded)](https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch:deal/2)
  - [Deal #3 (Open Micro-Bounty — 5.00 GNOT locked)](https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch:deal/3)
- **Live Dashboard:** https://keenfolk1-lgtm.github.io/latch/
- **On-Chain Conservation Totals (`ExportDealsJSON(0, 10)`):** `11,000,000 ugnot` deposited (`11.00 GNOT`) = `4,500,000 ugnot` released (`4.50 GNOT`) + `1,500,000 ugnot` refunded (`1.50 GNOT`) + `5,000,000 ugnot` remaining in open Deal #3 (`5.00 GNOT`).

| Step | Actor | Height | Onyx TX Hash |
|---|---|---|---|
| Deploy `Latch` (`addpkg`) | `g13dx8...nt35` | `1449547` | `IGbFB9wY/4LzXMb4o9+ubQJ0kjFXzUQNj+xzQX/KdUg=` |
| Deal #1 `CreateDeal` (3.00 GNOT) | `g13dx8...nt35` | `1449582` | `Ubn5YDm0y4sw9vmVwNLpvoPJ+Nfp8D1jDdnaIy16yCk=` |
| Deal #1 `ClaimDeal` | `g1aktf...ffta` | `1449584` | `Qa8eY0Cs8Lj/49rBeufK1FNO+ndjIkENtpSEOOlFVYE=` |
| Deal #1 `SubmitMilestone` #0 | `g1aktf...ffta` | `1449586` | `qHBrkYA94r6dmZA8Td4ehWE7Dy3EDvyYzt50TZPRTvM=` |
| Deal #1 `ReleaseMilestone` #0 (1.00 GNOT) | `g13dx8...nt35` | `1449588` | `CRBpmjzvyivHLFB577QAONBzYe9UdRcyoMTG8+V3vMM=` |
| Deal #1 `SubmitMilestone` #1 | `g1aktf...ffta` | `1449590` | `EiGo+uwRuAmj1TuHrI+J071TF2AUlFtbgscvSETaKSY=` |
| Deal #1 `ReleaseMilestone` #1 (2.00 GNOT) | `g13dx8...nt35` | `1449592` | `Er4gshX1RO7JBsWKd10CRncjeT2XNkbW9bOWAiKND7U=` |
| Deal #2 `CreateDeal` (3.00 GNOT) | `g13dx8...nt35` | `1449594` | `TBXs07OYLjX6nDj0LbWg8R1SXH3ppIARHS0yReOi3Kk=` |
| Deal #2 `SubmitMilestone` #0 | `g1aktf...ffta` | `1449596` | `jAlddGk7Oph/x5jUY/eJ0xN/mEc859Ehe/bvZaSXfEU=` |
| Deal #2 `RaiseDispute` | `g1aktf...ffta` | `1449598` | `3FGG3vb69qIU1tCnEJg8KwsuTKqxARpjEFCeMgDVaVE=` |
| Deal #2 `ResolveDispute` (`workerWins=true`) | `g14me4...lwnx` | `1449600` | `hrZZM1X8T7GC1XbHagKmxa6MsxK57FDp7T2bMHBQwaY=` |
| Deal #3 `CreateDeal` (5.00 GNOT, Open) | `g13dx8...nt35` | `1449602` | `XRhzr/+BEwm9VP88EIsFZgKYOt0qp+RUyu3Ug0WFSp8=` |
