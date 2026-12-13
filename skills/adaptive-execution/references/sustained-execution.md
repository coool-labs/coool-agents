# Sustained execution

For goals expected to last hours or longer, establish proportionate controls before expensive work. Use resource-governance and coordination-safety where applicable; reuse native goals, routing, task and continuity mechanisms. Setup must not become a separate infrastructure project.

## Methodology and process economics

Before substantial work, inspect applicable specifications, instructions, skills and gates. Distinguish product/acceptance obligations, authoritative process constraints and discretionary mechanisms. Expensive rules are not optional; persisted agent-created policies are not automatically removable. If authority is unclear preserve the constraint and surface it. Estimate delivery impact of inherited standards against product stage (ranges/unknowns if uncertain); proactively propose bounded alternatives preserving final acceptance, safety and necessary early checks. Obtain authorization before deviating; continue useful compliant work while waiting, never infer consent.

Periodically question methodology during existing decisions even if telemetry looks healthy: management crowding out delivery or assurance, recursive reviews, duplicate records, global serialization, artificial dependencies, perfection of unstable components. Ask what risk/dependency each control addresses and whether its benefit exceeds cost. Inspect representative evidence, not a new audit/report. Eliminate unnecessary work before simplifying, reusing or automating. Reconcile in-flight ownership/state, notify owners and validate safe handover before changing controls. Preserve required audit, protection, verification, independent validation and recovery. Prioritize material critical-path savings over local polish.

## Durable operation

Checkpoint objectives, constraints, acceptance, ownership, evidence, outstanding agents/work and consequential changes before risky transitions, context renewal and supported cancellation. Use canonical specs, trackers and continuity artifacts; add state only as necessary. Provide replacement orchestrators applicable guidance and controls. Generate compact deterministic handoff snapshots from existing state (owners, reservations, pending decisions, last verified progress/evidence); reconcile with live state.

After interruption reconcile processes, artifacts, dependencies, reservations, uncertain effects and evidence before retry/replacement. Do not assume exactly-once execution, cancellation or recovery. See verification-and-recovery for uncertain operations. Preserve budgets/permissions; reclaim unused artifacts/sessions safely. Use existing authorized provider fallback and quota-reset waiting; if unavailable, checkpoint and wait where supported or report blocker.

## Telemetry and reporting

Default progress report every 40 min, improvement opportunity every 60 min during active prolonged execution; honor user preferences. Deliver critical failures/decisions promptly. Use native event/timer hooks or check elapsed time at safe boundaries; disclose inability to report/wake on schedule (including harness loss). Coalesce missed intervals; no per-worker retrospective timers. Use authorized channels, not assumed file notifications or message injection.

Refresh authoritative observations before consequential time/pressure/ownership/lifecycle decisions. Verify scope, timestamps and freshness. Use monotonic elapsed time within a valid clock domain (suspend-aware if needed), wall time for reporting/scheduling. Reconcile restart/discontinuity and live state; old timers do not establish current time or termination. Missing fresh evidence warrants conservative action and uncertainty disclosure, never delay urgent protection.

One bounded deterministic collector/aggregator should produce compact deltas/trends without frequent inference. Capture where observable:

- elapsed time, time to first meaningful verified capability, delivered outcomes/evidence and largest gap; active/queued/blocked work and critical-path waits;
- resource peaks, pressure, harness growth, build/test durations, failures, retries, recoveries, interventions, lost work and queue wait/run ratio;
- descendant-inclusive usage, cost, quotas, repeated operations/rework, recent policy changes;
- rough direct delivery, necessary assurance and execution overhead, repeated administrative work and integration debt (age/scope of unintegrated changes).

Mark unknowns, avoid double counting, redact secrets and bound retention/logging. Reuse existing signals, not elaborate time tracking. Generate mechanical reports without inference where supported. Lead with verified requested capabilities and remaining unverified/nonfunctional scope, labeling evidence level (implemented, component/API-verified, acceptance-surface probed, integration-verified, accepted); use actual revision/environment and denominator where meaningful. Foundation/assurance progress is valuable but not working integrated behavior. Tickets, coverage, commits and documents are diagnostic only. If reports conflict with breadth probes or actual execution, correct claims and investigate the root gap promptly. Report changes since last update, including no progress, blockers, resource state and next focus; no fabricated percentages/ETAs. High overhead with low delivery warrants investigation, not automatic cuts to tests/safety.

## Visible budgets

Use native counters or deterministic accounting for worker/descendant tokens, calls, time and cost. Expose used/remaining allowance and timely warnings through existing tools/status, not self-counting. Distinguish estimates/advisory/hard limits; reserve checkpoint/integration/recovery allowance and bound concurrent in-flight consumption before admission. Enforce supported hard limits externally with safe cancellation when necessary; if consumption cannot be bounded, do not claim enforcement or admit work risking violation. At soft retirement threshold, stop taking new work, checkpoint and transfer or obtain authorized extension. Never silently extend hard budgets; reconcile uncertain effects and avoid unsafe abrupt termination. Disclose missing telemetry/enforcement, use conservative bounded work.

## Continuous improvement

Keep protection independent of inference. At milestones reconsider critical path/parallelism. At scheduled opportunities use a cheap deterministic digest: repeated failures, waits, interrupted work, rework, pressure, worker observations, ready idle capacity, absent verified outcomes, administrative reviews, control cost and integration debt. Detect gradual degradation as well as spikes; correlated failures or excessive divergence need prompt action, not the next retro. Use simple calibrated conditions and deduplication; no meaningful signal means no dedicated retrospective call. Missing/stale data is not healthy. Honor explicitly requested reviews even in quiet periods; reports are independent of this gate. Test digest against quiet, degraded, missing-data and actionable cases. Give responsible orchestrator compact evidence, not transcripts; keep independent work moving.

1. Start from the root goal and largest remaining verified outcome gap, including first meaningful capability. What actually determines time to delivery? Distinguish necessary foundations/assurance from avoidable delay; inspect dependencies, controls, demand, integration debt, context, provider capacity, gates and repeated defects. Check earlier improvements. No change is valid.
2. Choose the highest-value change; bound time/effort and stop conditions using existing budgets. Remove unnecessary demand/mechanisms first; simplify/reuse/codify as justified. Convert consequential repeatable failures to validated preventive/regression checks. If improvement becomes a project reassess or stop safely; essential protection/verification remain obligations.
3. Where useful, run a bounded reversible experiment with proportionate hypothesis, baseline, scope, window and rollback condition. Change one consequential variable at a time when practical. Never weaken requirements, safety, permissions or hard budgets to improve metrics.
4. Compare comparable verified outcomes, elapsed time, total consumption including failed attempts, rework, reliability, human interventions and critical-path overhead. Include deferred verification/integration and improvement cost; do not mistake local friction reduction for delivery gains. Retain supported changes, revert harmful ones, label inconclusive results and avoid repeated noisy experiments.

Orchestrator owns shared loop; workers surface observations and use normal local feedback, not duplicate systems. Do not auto-rewrite installed skills/global instructions; persist verified lessons at authorized scope. At completion/cancellation reconcile and drain/stop managed work as authorized, preserve evidence and confirm owned cleanup; keep protection until hazardous work is reconciled.
