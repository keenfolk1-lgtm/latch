# Latch

**Milestone Escrow and Micro-Bounty Protocol on Gno.land (Onyx Testnet)**

Latch funds multi-milestone contracts and open micro-bounties in native `ugnot` (**1 GNOT = 1,000,000 ugnot**). Workers submit deliverables per milestone, clients release funds incrementally or reclaim idle claims, and an optional arbiter settles disputes with a 7-day timeout fallback.

- **Realm Path (Onyx `onyx-1`):** `gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch` (deployed at block `1449547`)
- **gnoweb UI:** https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch
- **Web Dashboard:** https://keenfolk1-lgtm.github.io/latch/ (reads live state via Onyx `vm/qeval`, connects to Adena, and builds `gnokey` commands; shows a sample snapshot only if RPC is unreachable)
- **Demo Video (1080p MP4):** https://github.com/keenfolk1-lgtm/latch/releases/download/v1.0.0/latch-demo.mp4

---

## Security Rules and Custody Trade-Offs

Every `ugnot` locked in a deal has a deterministic exit rule when the client, worker, or arbiter stops responding:

- **Empty Arbiter (`Arbiter == ""`):** Disputes are disabled. Once `Deadline` passes, `RefundExpired` lets the client refund both `Pending` and `Submitted` milestones. Workers should only take arbiterless deals from trusted clients and should verify the arbiter address on arbiter-backed deals.
- **Anti-Squatting (`ReclaimInactiveDeal`):** On an `Active` open bounty with zero `Submitted` or `Released` milestones, the client can unassign the claimer and reopen the deal to `Open` after `min(86400, max(60, (Deadline - CreatedAt) / 2))` seconds.
- **Anti-Ransom Dispute Guard (`RaiseDispute`):** Neither party can lock a deal into `Disputed` or trigger the 7-day 50/50 split until at least one milestone is `Submitted`.
- **Zero-Coin Guard on Calls:** Every mutating entrypoint except `CreateDeal` rejects attached coins (`len(unsafe.OriginSend()) != 0`), preventing accidental `ugnot` transfers from getting stuck in the realm.
- **Direct Callers and Input Bounds:** Mutating entrypoints require `cur.Previous().IsUserCall()`. Titles (`<= 80` runes), milestone titles (`<= 60` runes), and deliverables (`<= 160` runes) are sanitized and bounded on write. `ProtocolStats` updates in O(1), and `Render(path)` escapes inline Markdown.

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

Mutating functions take `cur realm` as their first parameter (passed implicitly via `MsgCall`, `gnokey maketx call`, or [Adena](https://adena.app), and via `cross(cur)` in tests).

| Signature | Caller | Rules & Behavior |
|---|---|---|
| `CreateDeal(cur realm, title string, worker address, arbiter address, durationMinutes int64, milestoneTitles string, milestoneAmounts string) int` | Client (`+ugnot`) | `worker == ""` opens a public bounty; `arbiter == ""` disables disputes. `durationMinutes` in `[1, 525600]`. `milestoneTitles` (`\|`-delimited, `|` disallowed inside titles) and `milestoneAmounts` (`,`-delimited positive `ugnot` ints) take `1..10` entries whose overflow-safe sum equals attached `ugnot`. Returns deal ID. |
| `ClaimDeal(cur realm, dealID int)` | Worker | Claims an `Open` bounty before `Deadline` (`caller != Client && caller != Arbiter`). |
| `ReclaimInactiveDeal(cur realm, dealID int)` | Client | Unassigns claimer on an `Active` open bounty with zero `Submitted` or `Released` milestones once `ClaimedAt + clamp((Deadline - CreatedAt)/2, 60s, 86400s)` passes; resets deal to `Open`. |
| `CancelDeal(cur realm, dealID int) int64` | Client | Cancels an `Open` deal (including reopened bounties) and refunds 100% of `Remaining`. |
| `SubmitMilestone(cur realm, dealID int, milestoneIdx int, deliverableRef string)` | Worker | Attaches or updates proof on any `Pending` or `Submitted` milestone (0-based `milestoneIdx`, out-of-order allowed) before `Deadline`. |
| `ReleaseMilestone(cur realm, dealID int, milestoneIdx int) int64` | Client | Pays a `Pending` or `Submitted` milestone directly to `Worker`. |
| `RefundExpired(cur realm, dealID int) int64` | Client | At `now >= Deadline`, refunds `Pending` milestones (plus `Submitted` only if `Arbiter == ""`). Panics if 0 `ugnot` are refundable. |
| `RaiseDispute(cur realm, dealID int)` | Client or Worker | Freezes an `Active` arbiter-backed deal with `>= 1` `Submitted` milestone and sets a 7-day `DisputeDeadline`. |
| `ResolveDispute(cur realm, dealID int, workerWins bool) (int64, int64)` | Arbiter | `Pending` milestones always refund to `Client`. `Submitted` milestones pay `Worker` when `workerWins == true`, else refund to `Client`. Returns `(workerPayout, clientRefund)`. |
| `ResolveDisputeTimeout(cur realm, dealID int) (int64, int64)` | Client or Worker | At `now >= DisputeDeadline`: `Pending` refunds 100% to `Client`; `Submitted` splits 50/50 (`workerPayout = submittedSum / 2`, odd remainder to `Client`). Returns `(workerPayout, clientRefund)`. |

Read-only queries:
- `Render(path string) string`: `gnoweb` UI serving `/` (`?page=N`, `pageSize = 6`, newest first) and `/deal/<id>` (invalid IDs fall back to `/`).
- `ExportDealsJSON(offset int, limit int) string`: JSON (`stats`, `total`, `deals`) callable over `vm/qeval` RPC (`limit < 1` defaults to `20`, capped at `50`).

---

## Repo Layout

- `realm/gnomod.toml` — Realm manifest (`module = "gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch"`, `gno = "0.9"` for Gno `v1.8.0`).
- `realm/latch.gno` — Escrow state machine, O(1) `ProtocolStats`, `banker` transfers, and `ExportDealsJSON`.
- `realm/render.gno` — `sanitizeInline` and paginated `Render(path)` Markdown output.
- `realm/latch_test.gno` — Unit and crossing test suite.
- `index.html` — Static web dashboard (`vm/qeval` RPC reader, Adena `DoContract`, POSIX-quoted `gnokey` builder, native `<dialog>`).
- `docs/designs/` — Spec, code reviews, and drift audit.

---

## Local Testing

1. Install **Go 1.23+** and clone `gnolang/gno` at tag `v1.8.0` to build `gno`/`gnokey` and provide `-root-dir` stdlibs:
   ```sh
   git clone --depth 1 --branch v1.8.0 https://github.com/gnolang/gno.git ./gno-src
   cd gno-src
   go build -o ./gno ./gnovm/cmd/gno
   go build -o ./gnokey ./gno.land/cmd/gnokey
   ```
2. Run all tests inside `realm/`:
   ```sh
   cd realm
   gno test -v -root-dir /path/to/gno-src .
   ```

---

## Deploy and Demo Commands on Onyx (`onyx-1`)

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
3. Run the multi-actor walkthrough (`index.html` builds every command with `-gas-wanted 20000000`):
   - **Open bounty (2 milestones, 3 GNOT = `3000000ugnot`):** call `CreateDeal` with `-send 3000000ugnot`, `worker=""`, `arbiter=<ARBITER_ADDR>`, `milestoneTitles="Spec|PR"`, `milestoneAmounts="1000000,2000000"`.
   - **Claim and submit Milestone #0:** worker calls `ClaimDeal(1)`, then `SubmitMilestone(1, 0, "https://github.com/...")`.
   - **Release Milestone #0:** client calls `ReleaseMilestone(1, 0)` to pay `1000000ugnot` to worker.
   - **Dispute and resolve:** worker submits a milestone, calls `RaiseDispute(dealID)`, and arbiter calls `ResolveDispute(dealID, true)`.
4. Open `index.html` or the GitHub Pages URL. Edit the realm path input and click **Reload** or press **Enter** to inspect any deployed instance over Onyx `vm/qeval`.

---

## Live On-Chain Verification (Onyx `onyx-1`)

- **gnoweb Overview:** https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch
  - [Deal #1 (Completed Open Bounty — 3.00 GNOT released)](https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch:deal/1)
  - [Deal #2 (Arbiter-Settled Dispute — 1.50 GNOT paid, 1.50 GNOT refunded)](https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch:deal/2)
  - [Deal #3 (Open Micro-Bounty — 5.00 GNOT locked)](https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch:deal/3)
- **Web Dashboard:** https://keenfolk1-lgtm.github.io/latch/
- **On-Chain Conservation (`ExportDealsJSON(0, 10)`):** `11,000,000 ugnot` deposited (`11.00 GNOT`) = `4,500,000 ugnot` released (`4.50 GNOT`) + `1,500,000 ugnot` refunded (`1.50 GNOT`) + `5,000,000 ugnot` remaining in open Deal #3 (`5.00 GNOT`).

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
