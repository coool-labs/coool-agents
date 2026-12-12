# Coordination safety

Use when concurrent work shares writes, execution slots or constrained resources. Prefer native task and coordination mechanisms. Add only the minimum shared state needed; do not build a distributed scheduler for a small team.

## Recipe: cohesive ownership and integration

Define the owner of each mutable work area and shared resource; resolve consequential interface assumptions before dependent work fans out. Prefer nonoverlapping writes, or isolated workspaces when they reduce conflict enough to justify integration overhead. A worktree alone does not isolate a simulator, database, port, build cache or other external resource. Protect existing user changes. Identify integration ownership, dependencies and applicable verification. Publish changes to shared contracts promptly; do not allow independent branches to silently diverge.

Treat serialization as a constraint to justify, not a default for an entire repository or language. Separate genuinely coupled changes from independent workstreams; use narrow ownership boundaries and stable contracts to enable safe parallel work. Reassess coarse locks, handoff requirements and artificial dependencies as work evolves. Do not override authoritative restrictions; explain their critical-path cost and propose a safe alternative for authorization.

Use the existing tracker or coordination state for ownership and handoffs. Record only what is needed to prevent conflicts, recover work and meet applicable audit requirements. Avoid separate task, lease, release and review documents that duplicate authoritative state. Prefer mechanical transitions where useful; do not require administrative commits for each transition unless required. Simplify obsolete controls only after reconciling active owners and preserving safety, required history and recoverability.

## Recipe: reservations instead of improvised locks

Use one authoritative admission mechanism for cooperating descendants and competing operations. Represent a request with owner, required resources, dependency readiness and lifecycle; reuse existing state where possible. Admit only ready work, atomically reserving required capacity and exclusive resources together when feasible. Otherwise use consistent acquisition order and avoid hold-and-wait. Keep transactions short; never hold a database transaction while awaiting an agent, command or external operation. Do not permit a second independent admission path for the same capacity.

A minimal lifecycle is queued -> reserved -> running -> releasing -> released, with an explicit uncertain/failed state for interrupted transitions. Reserve before launch; reconcile launch failures and crashes against actual processes and effects. A timeout is a reason to investigate, not proof of release. Do not transfer exclusive ownership while a prior worker can still act. Use fencing where supported; otherwise confirm termination or safe relinquishment. If ownership is uncertain, block conflicting work and escalate. Keep shared accounting conservative until release is confirmed.

## Recipe: nested delegation and bounded waits

Do not let waiting parents occupy all logical execution slots their children need. Distinguish a resident agent's actual resource consumption from a runnable slot. Make room for child work by yielding supported logical capacity or reserving descendant capacity. If delegation cannot safely fit, execute directly where feasible or defer it without blocking the only available slot. Never assume yielding a slot frees memory. Avoid waiting on a descendant while holding a resource it needs. Keep essential orchestration/recovery capacity available.

Identify reservation holders using an explicit validated handle or verified process lineage and start identity; never rely solely on inherited environment variables (tools may sanitize them). Recognize nested use of an existing reservation only when ownership, scope and remaining capacity are verified. Do not grant unrelated siblings or detached/reparented processes implicit access; reconcile ambiguous identity or block conflicting admission. Test nested commands with sanitized environments and interrupted/reparented processes where applicable. A reentrant reservation must not bypass resource accounting, exclusivity or authority.

Use asynchronous waiting or event notifications where supported, rather than repeated inference. Advance independent ready work if useful. Prevent starvation with reasonable ordering or aging. Bound waits and inspect dependency or resource cycles, unavailable owners, stale state and lack of progress. A valid long-running command is not automatically stuck. On suspected deadlock, stop adding conflicting requests, determine the actual wait/ownership relationships and resolve at the safest boundary; do not blindly unlock or kill all workers. Retry only after the cause is resolved or circumstances materially change.

Test shared admission for races, nested wait scenarios, interrupted ownership and cleanup with small bounded workloads. Distinguish enforceable mechanisms from cooperating conventions. Do not claim prevention of deadlocks outside managed coordination.
