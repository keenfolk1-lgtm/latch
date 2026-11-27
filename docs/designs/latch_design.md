# Latch: Milestone Escrow and Micro-Bounty Protocol on Gno.land

## Overview and Goal

Latch is an on-chain milestone escrow and micro-bounty realm built in Gno for the Gnome Tavern Hackathon on Gno.land (Onyx testnet, chain ID `onyx-1`). The name avoids the prohibited `"Gno"` prefix.

A client deposits native `ugnot` (**1 GNOT = 1,000,000 ugnot**) into a deal broken into indexed milestones (`0..N-1`). Either a pre-assigned worker executes the deal, or the deal opens as a public micro-bounty that a worker claims. Funds leave the realm only when a milestone is released by the client, refunded to the client after a missed deadline (or open-deal cancellation), or settled by an optional arbiter (with a deterministic timeout fallback on submitted milestones if the arbiter does not act).

---

## Core Entities and State Machine

### Data Model

1. **`Deal`**:
   - `ID int`: monotonic 1-based identifier.
   - `Title string`: non-empty, bounded to 80 runes at write time.
   - `Client address`: creator and funder of the deal (`cur.Previous().Address()`).
   - `Worker address`: valid bech32 address provided at creation, or `address("")` for an open micro-bounty until claimed.
   - `Arbiter address`: optional valid bech32 third-party dispute resolver; `address("")` disables disputes. Cannot equal `Client`, `Worker`, or the realm address.
   - `WasOpenBounty bool`: `true` if created with `Worker == address("")` (enables `ReclaimInactiveDeal` if a claimer squats).
   - `TotalDeposited int64`: total `ugnot` attached at creation.
   - `Remaining int64`: `ugnot` still held in escrow (`>= 0`).
   - `CreatedAt int64`: unix seconds at creation.
   - `ClaimedAt int64`: unix seconds when claimed (zero if unassigned or pre-assigned).
   - `Deadline int64`: unix seconds after which unreleased funds may be reclaimed via `RefundExpired`.
   - `DisputeDeadline int64`: unix seconds (`now + 604800`) set when a dispute opens; zero otherwise.
   - `Milestones []Milestone`: 1 to 10 indexed milestones whose amounts sum strictly to `TotalDeposited`.
   - `Status DealStatus`: `Open`, `Active`, `Disputed`, `Completed` (`Remaining == 0` with at least one milestone `Released`), `Cancelled` (`Remaining == 0` with zero milestones `Released`).

2. **`Milestone`**:
   - `Index int`: 0-based index within the deal (milestones may be submitted or released in any order).
   - `Title string`: non-empty, bounded to 60 runes at write time.
   - `Amount int64`: strictly `> 0` (`ugnot`).
   - `Status MilestoneStatus`: `Pending`, `Submitted`, `Released`, `Refunded`.
   - `DeliverableRef string`: URL, commit hash, or IPFS CID submitted by the worker (non-empty on submission, bounded to 160 runes at write time).

3. **`ProtocolStats`** (O(1) incremental protocol counters stored in package var `stats`):
   - `TotalDeals`, `OpenDeals`, `ActiveDeals`, `DisputedDeals`, `CompletedDeals`, `CancelledDeals`, `TotalDeposited`, `TotalReleased`, `TotalRefunded`.
   - On dispute splits (`ResolveDisputeTimeout`), `TotalReleased` and `TotalRefunded` record the actual `ugnot` transferred (`workerPayout` and `clientRefund`), maintaining `TotalDeposited == TotalReleased + TotalRefunded + sum(Remaining)`.

### Contract API Signatures (Crossing Entrypoints)

All mutating entrypoints enforce `cur.Previous().IsUserCall()` and use `caller := cur.Previous().Address()`. Every entrypoint except `CreateDeal` rejects attached coins (`len(unsafe.OriginSend()) != 0`).

1. `CreateDeal(cur realm, title string, worker address, arbiter address, durationMinutes int64, milestoneTitles string, milestoneAmounts string) int`
   - `milestoneTitles`: `|`-delimited non-empty titles (1 to 10 entries, each `<= 60` runes; `|` disallowed inside individual titles).
   - `milestoneAmounts`: `,`-delimited positive integer `ugnot` amounts matching `len(titles)`, overflow-safe sum equal to `sent[0].Amount` where `len(sent) == 1 && sent[0].Denom == "ugnot"`.
   - `durationMinutes` in `[1, 525600]`.
   - `worker == ""` or (`worker.IsValid() && worker != caller && worker != cur.Address()`); `arbiter == ""` or (`arbiter.IsValid() && arbiter != caller && arbiter != worker && arbiter != cur.Address()`).
2. `ClaimDeal(cur realm, dealID int)`
   - Allowed when `Status == Open && now < Deadline`, `caller != Client && caller != Arbiter`. Sets `Worker = caller`, `ClaimedAt = now`, `Status = Active`.
3. `ReclaimInactiveDeal(cur realm, dealID int)`
   - Allowed only by `Client` when `Status == Active && WasOpenBounty` and zero milestones are `Submitted` or `Released`, once `now >= ClaimedAt + claimTimeout` (`claimTimeout = min(86400, max(60, (Deadline - CreatedAt)/2))` seconds). Resets `Worker = ""`, `ClaimedAt = 0`, `Status = Open`.
4. `CancelDeal(cur realm, dealID int) int64`
   - Allowed only by `Client` when `Status == Open && Remaining > 0` (including deals reopened via `ReclaimInactiveDeal`). Marks all milestones `Refunded`, zeroes `Remaining`, sets `Status = Cancelled`, transfers `amount > 0` to `Client`.
5. `SubmitMilestone(cur realm, dealID int, milestoneIdx int, deliverableRef string)`
   - Allowed only by `Worker` when `Status == Active && now < Deadline`, milestone is `Pending` or `Submitted`, and `deliverableRef` is valid (`1..160` runes). Marks milestone `Submitted` (re-submission overwrites `DeliverableRef`).
6. `ReleaseMilestone(cur realm, dealID int, milestoneIdx int) int64`
   - Allowed only by `Client` when `Status == Active` and milestone is `Pending` or `Submitted`. Marks milestone `Released`, decrements `Remaining`, sets `Status = Completed` when `Remaining == 0`, transfers `Amount` to `Worker`.
7. `RefundExpired(cur realm, dealID int) int64`
   - Allowed only by `Client` when `(Status == Open || Status == Active) && now >= Deadline`.
   - Marks `Pending` milestones `Refunded`. If `Arbiter == ""`, also marks `Submitted` milestones `Refunded` (no-arbiter deals carry an explicit UI warning that `Arbiter == ""` leaves post-deadline custody with the client). If `Arbiter != ""`, `Submitted` milestones remain protected for `RaiseDispute`.
   - Panics if `refundAmount == 0`. Decrements `Remaining`; if `Remaining == 0`, sets `Completed` if any milestone is `Released`, else `Cancelled`. Transfers `refundAmount > 0` to `Client`.
8. `RaiseDispute(cur realm, dealID int)`
   - Allowed by `Client` or `Worker` when `Status == Active && Arbiter != ""` and at least one milestone is `Submitted` (prevents zero-work ransom). Callable both before and after `Deadline`. Sets `Status = Disputed`, `DisputeDeadline = now + 604800`.
9. `ResolveDispute(cur realm, dealID int, workerWins bool) (int64, int64)`
   - Allowed only by `Arbiter` when `Status == Disputed`. `Pending` milestones are marked `Refunded` (100% to `Client`). `Submitted` milestones are marked `Released` (to `Worker`) if `workerWins` is true, else `Refunded` (to `Client`). Sets `Remaining = 0`, `Status = Completed` if any milestone `Released` else `Cancelled`. Transfers `workerPayout > 0` and `clientRefund > 0` safely.
10. `ResolveDisputeTimeout(cur realm, dealID int) (int64, int64)`
    - Allowed by `Client` or `Worker` when `Status == Disputed && now >= DisputeDeadline`. `Pending` milestones are marked `Refunded` (100% to `Client`). The sum of `Submitted` milestones is split 50/50 (`workerPayout = submittedSum / 2`, `clientRefund = pendingSum + (submittedSum - workerPayout)`, assigning any odd `1 ugnot` remainder to `Client`). Marks `Submitted` milestones `Released` if `workerPayout > 0` else `Refunded`. Sets `Remaining = 0`, updates `Status`, guards both `SendCoins` transfers with `> 0`.

### Read-Only Query & Render

- `ExportDealsJSON(offset int, limit int) string`: pure read-only `vm/qeval` helper returning structured JSON (`stats`, `total`, `deals` ordered newest first). Clamps `offset < 0` to `0`, defaults `limit < 1` to `20`, and caps `limit` at `50`.
- `Render(path string) string`: `gnoweb` UI supporting `/` (`?page=N`, `pageSize = 6`, newest first, displaying all `ProtocolStats` fields and handling 0 deals cleanly) and `/deal/<id>` (invalid or out-of-range deal IDs fall back to the `/` list; actions hint lists all post-create entrypoints). All user text passes `sanitizeInline` (control/bidi stripping, truncation before escaping, full Markdown/table escaping; `DeliverableRef` is emitted as plain escaped inline text without backtick wrappers so escaping holds in CommonMark).

---

## Non-Goals (v1)

- GRC20/IBC tokens (native `ugnot` only).
- Off-chain servers or databases.
- Multi-realm/DAO callers (`IsUserCall()` restricts callers to EOAs in v1).

---

## Implementation Layout

- `realm/gnomod.toml` (`module = "gno.land/r/g13dx8qxkxcjnhazc0wx3d9n4jw729m5h2g2nt35/latch"`, `gno = "0.9"`)
- `realm/latch.gno` (types, `ProtocolStats`, write-time validation, internal testable logic, 10 crossing entrypoints, `ExportDealsJSON`)
- `realm/render.gno` (`sanitizeInline` + `Render(path)`)
- `realm/latch_test.gno` (deterministic unit & crossing tests covering all transitions, anti-squatting, anti-ransom, `OriginSend` guards, address validation, overflow bounds, `1 ugnot` odd split, mixed `RefundExpired`, and `Render` / `ExportDealsJSON` safety)
- `index.html` (zero-build responsive dashboard querying `ExportDealsJSON` via Onyx `vm/qeval` RPC with fallback preview snapshot, status filters, Adena `DoContract`, and POSIX-quoted `gnokey maketx call` generator)
- `README.md` (architecture, security trade-offs, prerequisites, Onyx deployment commands, and end-to-end demo walkthrough)
