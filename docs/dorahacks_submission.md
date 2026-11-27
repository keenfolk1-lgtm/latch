# DoraHacks Gnome Tavern Submission Draft

## Core Fields
- **Project Name:** `Latch`
- **Tagline:** Milestone escrow and micro-bounty protocol on Gno.land Onyx with guaranteed exit paths.
- **GitHub Repository:** https://github.com/keenfolk1-lgtm/latch
- **Live Realm Deployment (gnoweb):** https://onyx.testnets.gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch
- **Interactive Web Dashboard:** https://keenfolk1-lgtm.github.io/latch/
- **Demo Video (1080p MP4):** https://github.com/keenfolk1-lgtm/latch/releases/download/v1.0.0/latch-demo.mp4

## Description

Latch is a non-custodial milestone escrow and open micro-bounty realm written in pure Gno (`gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch`) with zero external `p/` dependencies.

Clients fund up to 10 milestones upfront in native `ugnot` (`1 GNOT = 1,000,000 ugnot`), either assigned directly to a worker address or left open (`worker == ""`) as a public micro-bounty. Every deposited coin has a deterministic exit path when any participant stops responding:

1. **Anti-Squatting (`ReclaimInactiveDeal`):** If someone claims an open bounty and submits zero milestones within `clamp((Deadline - CreatedAt) / 2, 60s, 86400s)`, the client can unassign the claimer and reopen the bounty without losing funds or redeploying.
2. **Incremental Payouts & Post-Deadline Refunds (`ReleaseMilestone`, `RefundExpired`):** Clients pay completed milestones incrementally (`0`-based indexing, out-of-order supported). After `Deadline`, `Pending` milestones always refund to the client; `Submitted` milestones remain protected when an arbiter is set.
3. **Anti-Ransom Disputes & 7-Day Fallback (`RaiseDispute`, `ResolveDispute`, `ResolveDisputeTimeout`):** Disputes require `arbiter != ""` and at least one `Submitted` milestone. The arbiter decides whether `Submitted` work pays out while `Pending` work refunds to the client. If the arbiter disappears for 7 days, either party settles `Submitted` work 50/50 (odd `1 ugnot` goes to client) and refunds `Pending` work 100%.

### Live On-Chain Verification (Onyx `onyx-1`)

- **Realm deploy (`addpkg`):** block `1449547`, TX `IGbFB9wY/4LzXMb4o9+ubQJ0kjFXzUQNj+xzQX/KdUg=`
- **Local test suite:** `7/7` test functions passing via `gno test -v` (`realm/latch_test.gno`)
- **Live multi-actor transactions (blocks `1449582`–`1449602`):**
  - Deal #1 (`Completed`): Open bounty (`3.00 GNOT`) claimed, submitted, and paid across 2 milestones.
  - Deal #2 (`Completed`): Disputed after Milestone #0 submission and resolved by arbiter (`1.50 GNOT` released to worker + `1.50 GNOT` refunded from pending Milestone #1 to client).
  - Deal #3 (`Open`): Live `5.00 GNOT` micro-bounty open on Onyx for judges to inspect or claim via `gnoweb` or the dashboard.
- **Exact `vm/qeval` conservation (`ExportDealsJSON(0, 10)`):** `11,000,000 ugnot` deposited = `4,500,000 ugnot` released + `1,500,000 ugnot` refunded + `5,000,000 ugnot` remaining.
