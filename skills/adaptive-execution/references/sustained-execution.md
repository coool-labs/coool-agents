# Sustained execution

For goals expected to run hours or longer, establish proportionate operational controls before expensive work. Use resource-governance guidance for host safety and coordination-safety guidance for shared resources. Reuse existing goal, routing, task, continuity and lifecycle mechanisms; do not make operational setup a separate infrastructure project.

## Recipe: durable operation

Keep objectives, constraints, acceptance conditions, ownership, verified evidence, outstanding agents, queued work and consequential changes recoverable at appropriate checkpoints. Use existing specifications, trackers and continuity artifacts as authoritative sources; add durable operational state only where needed. Preserve state before risky transitions, context renewal and supported cancellation. Ensure a replacement orchestrator can locate applicable execution guidance and active controls.

After interruption reconcile actual processes, artifacts, dependencies, reservations, previous side effects and evidence before retrying or replacing work. Do not assume exactly-once execution, successful cancellation or recovery. Use verification-and-recovery guidance for uncertain operations. Reclaim obsolete sessions and artifacts only when safe. Preserve authorized budgets and permissions. Use existing provider fallback and quota-reset waiting; if no suitable authorized capacity remains, checkpoint and wait where supported or report the blocker.

## Recipe: deterministic telemetry and progress

Default to a progress report every 40 minutes and an improvement review every 60 minutes during active prolonged execution; honor user preferences and task characteristics. Surface critical failures and needed decisions promptly. Use native event/timer hooks when available; otherwise check elapsed time at safe execution boundaries. Explain any inability to deliver reports or wake an agent on schedule, including loss of the harness. Coalesce missed intervals rather than replaying obsolete reports. Do not run independent retrospective timers for every worker.

Use one lightweight collector/aggregator (native or validated reusable script) rather than frequent model calls. Sample operational signals at appropriate intervals, collect events as available and produce compact deltas and trends. Useful fields:

- elapsed time, verified milestones and evidence references; active, queued and blocked workloads, critical-path waits;
- resource peaks, pressure and harness growth, build/test durations, failures, retries and recoveries;
- model usage, cost and quotas including descendants where observable, repeated operations and rework, recent policy changes.

Record missing measurements as unknown. Bound sampling and retention, redact secrets and avoid excessive raw logs. Attribute consumption without double counting. Keep a last-report marker and meaningful progress signals; do not equate activity or token use with progress. Generate mechanical reports without inference where supported. Report outcomes since the last update (including lack of progress), current blockers, resource state, relevant changes and next focus; avoid fabricated completion percentages or ETAs. Use an authorized reporting channel; do not assume a script can inject messages into a harness or notify the user.

## Recipe: continuous improvement

Keep operational protection independent of the model. At natural decision points, reconsider the critical path and useful parallelism. At scheduled improvement opportunities, give the responsible orchestrator the compact telemetry window and relevant evidence, not the full transcripts. Keep useful implementation work moving; pause only what safety, ownership or dependencies require.

1. Identify what limits remaining verified throughput, quality or reliability: serial dependencies, resource contention, duplicate discovery, coordination cost, retained context, provider availability, slow verification, rework or repeated defects. Check whether earlier changes helped. No meaningful opportunity is a valid outcome.
2. Choose a small actionable change whose expected benefit exceeds its cost. Reuse existing capabilities; codify recurring mechanical operations once. Convert consequential repeatable failures into regression checks or validated preventive controls when justified.
3. Run a bounded, reversible experiment when useful. Record the hypothesis, baseline, affected scope, comparison window and rollback condition proportionately. Change one consequential variable at a time when practical; compare similar work, not unrelated task counts. Never weaken acceptance, safety, permissions or hard budgets to improve a metric.
4. Compare verified outcomes, wall time, total consumption (including failed attempts), rework, reliability and human intervention where observable. Retain supported improvements, revert harmful ones, and record inconclusive results as such. Avoid repeated unsuccessful experiments or changes based on noisy snapshots.

The orchestrator owns the shared loop and its decisions. Workers surface observations, follow shared policies and use their normal local feedback; do not duplicate telemetry systems. Do not automatically rewrite global instructions or installed skills. Persist verified reusable lessons only at authorized scope. When the goal ends or is cancelled, reconcile and drain or stop managed workloads as authorized, then stop unnecessary loops and clean up owned temporary infrastructure. Confirm cleanup and preserve useful evidence; do not remove protection while hazardous owned work remains.
