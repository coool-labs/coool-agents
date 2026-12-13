# Coordination safety

For concurrent writes, execution slots or constrained resources, reuse native coordination and minimum sufficient shared state.

## Cohesive ownership and integration

Assign mutable areas, shared resources and integration ownership. Resolve material interface assumptions before dependent fan-out. Prefer nonoverlapping writes or isolated workspaces when worth integration cost; worktrees do not isolate ports, databases, simulators or caches. Protect user changes and publish contract changes promptly.

Bound unintegrated concurrent work by age, scope or coupling risk. Distinguish recoverable checkpoint, synchronization visible to collaborators, and integration with compatibility checks. A private WIP commit is only a checkpoint. At existing milestones/status checks, detect divergence, stale bases and unpublished changes; split coherent portions and reconcile against shared state. At the bound, if integration is unsafe, checkpoint, notify owners and arrange the next safe boundary or narrow/pause conflicting work. Reassess rather than extend indefinitely. Do not force incomplete changes onto trunk, overwrite others or push without authority.

Never bypass required shared integrity gates, even for another owner's failure. Escalate a red or inconclusive baseline to the orchestrator; coordinate an accountable repair owner, block unsafe integration and dependent use, verify the repair candidate through the applicable gate and confirm the restored shared revision. Prioritize by critical-path impact; unrelated safe work can continue. Distinguish preexisting permitted debt from required shared gates (see verification-and-recovery). Do not let several workers independently repair the same baseline.

Challenge coarse locks and artificial dependencies at natural decisions, especially idle capacity. Distinguish genuine prerequisites, resource limits, authoritative gates and self-imposed milestones. Release unnecessary discretionary constraints safely; propose authorized alternatives to costly binding ones. Record only ownership, recovery and required audit information in existing state; avoid duplicate ledgers or administrative commits. Reconcile active owners and preserve protections/history before removing controls.

## Reservations and authoritative state

Use one admission authority for cooperating descendants and competing operations. Requests identify owner, required resources, readiness and lifecycle. Atomically reserve all required capacity/exclusive resources when feasible; otherwise use consistent acquisition order and avoid hold-and-wait. Keep transactions short; never hold one while awaiting external work. No competing admission path for the same capacity.

Give shared state explicit semantics, owner and validated mutation operations. Derive watch lists/reports read-only or separately; never overwrite admission state to satisfy monitoring. Logical contracts remain distinct even in one physical store. Validate invariants and concurrent access. For schema change or broken owner tooling, preserve state, coordinate authorized exclusive mutation, quiesce affected work or use compatible migration, then reconcile actual ownership before resumption. Never bypass active protection to repair a registry; see knowledge-and-communication for live upgrades.

Minimal lifecycle: queued -> reserved -> running -> releasing -> released, plus uncertain/failed transitions. Reserve before launch; reconcile failed launches/crashes with actual processes/effects. Timeout or failed inference attempt is not release. A worker awaiting automatic resume remains a potential writer; preserve ownership or enforce fencing. Even a terminal event may leave descendants/commands active. Transfer exclusive ownership only after confirmed termination/safe relinquishment or enforced fencing of all relevant writers; prevent late resumes from using superseded ownership. Block conflicting work and escalate uncertainty; keep accounting conservative until actual release.

## Nested delegation and waits

Do not let waiting parents consume all logical slots their children need; yield supported slots or reserve descendant capacity. Retained memory still counts. Never wait for a descendant while holding a resource it needs. Preserve essential orchestration/recovery capacity. If delegation cannot fit, execute directly where feasible or defer without blocking the only slot.

Identify reservation holders by validated handles or verified process lineage and start identity, not inherited environment variables alone. Recognize nested reuse only within verified ownership, scope and remaining capacity; no implicit access for siblings or detached/reparented processes. Ambiguity blocks conflicting admission. Reentrancy must preserve accounting, exclusivity and authority. Test sanitized environments and interrupted/reparented processes where applicable.

Prefer event-driven waiting without inference; advance independent work. On terminal failure reassess the critical path and absorb/reassign/defer promptly after safe reconciliation (see verification-and-recovery). Release blocked logical slots only when supported and safe; retained sessions/resources still count. Prevent starvation with reasonable ordering/aging. Bound waits and inspect dependency/resource cycles, unavailable owners, stale state and actual progress; legitimate long commands are not automatically stuck. On suspected deadlock, stop adding conflicting requests, establish actual wait/ownership relationships and resolve at the safest boundary, not by blindly unlocking or killing workers. Retry after resolution or changed circumstances.

Validate admission races, nested waits, interrupted ownership and cleanup with small bounded tests. Distinguish enforcement from cooperative conventions; do not claim deadlock prevention outside managed coordination.
