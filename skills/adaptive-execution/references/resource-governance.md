# Resource governance

Before substantial parallel/resource-intensive or unattended work, establish proportionate protection. Optimize sustainable verified throughput. One cooperating project per host is the default coordination scope, not exclusive ownership. Preserve headroom for the OS, user and unrelated workloads. No unauthorized service installation, global changes, elevation or termination of unrelated processes. Reuse native controls and validated utilities; create only missing authorized project-scoped helpers.

## Observe and attribute

Discover OS, harness, execution boundaries, agent lifecycle, process relationships and available controls. Measure:

- System memory pressure, compression, swap activity and trends; attributed harness/helper footprints, retained sessions, descendants, peaks and growth. On macOS, use pressure and swap trends alongside harness footprint, not free RAM alone. A healthy snapshot does not rule out an impending peak.
- CPU contention, disk capacity/growth (including caches/temp files), I/O and thermal pressure where material. Include persistent browsers, simulators, containers and local models.

Use OS-appropriate accounting without double-counting shared memory/process trees. Report aggregate harness usage when individual attribution is unavailable; unknown is not zero. Reuse suitable deterministic telemetry independent of model turns; add a lightweight collector only for justified/required material gaps. Sample sufficiently before admission/during execution; bound logs/overhead. Confirm readings against process behavior using current applicable validation.

## Adaptive concurrency and admission

Use one admission authority for cooperating descendants (see coordination-safety). Count in-flight reservations as well as visible processes. Distinguish resident sessions, inference, expensive commands and exclusive resources; waiting still consumes memory. Treat observable inference availability, quota, provider concurrency and authorized spend as admission resources, not just model preferences.

1. Start conservatively using observed demand, uncertainty, representative peaks and safety reserve, including orchestration/recovery capacity. Unknown/bursty workloads need headroom.
2. Before admission, assess fresh pressure/trends, harness growth, reservations and expected peaks; queue work that does not fit.
3. Under sustained healthy conditions, increment useful concurrency modestly; observe representative peaks and comparable verified throughput before further increases. Learn workload profiles, not assumed upper bounds.
4. Hold when pressure rises or data is uncertain; under high/rising pressure stop admission and reduce managed load safely. Use hysteresis, cooldown and safe recovery conditions. Never approach exhaustion deliberately.
5. Confirm actual release before reusing capacity. Retire or renew growing retained sessions only with recoverable state and supported controls.

Tune to actual workloads, not fixed RAM percentages/agent counts. Do not increase concurrency when contention, rework or quota costs outweigh gains. Investigate policy-blocked ready work instead of raising hardware limits.

## Inference availability and routing

Use this section independently when only inference is constrained; quota problems alone do not justify host supervision. Optimize total inference even without counters: reduce repeated discovery, unnecessary context, dispatches, reviews, retries and inference for deterministic work, considering downstream rework and required assurance. When actual consumption is unavailable, use readily available proxies (turns, substantial dispatches, elapsed inference) where useful; report them as proxies, not spend/tokens. Proxies cannot establish/enforce hard monetary/token caps or justify risking them. Discover effective routing, fallback, retry and budget behavior (harness-native, plugin or otherwise). Respect the existing routing authority; avoid competing retry controllers, unauthorized credential/configuration changes and assumed quota/cancellation APIs. Coordinate admission with observed capacity; unknown quota is neither zero nor unlimited. Reserve orchestration, integration, independent verification and recovery capacity; reduce fan-out or execute directly within role authority when delegation cannot fit.

Classify availability at the narrowest evidence-supported scope (model, endpoint, account, subscription, provider, shared billing pool); do not assume wider outage. Separate temporary throttling/backoff from exhausted quota, insufficient balance, invalid credentials and unavailable models. Distinguish persistent unavailability from capability gaps. Record sanitized diagnosis, scope, attempts and recovery condition once. Stronger models cannot replenish exhausted shared billing/quota; suspend futile retries/escalation there, not eligible authorized fallback elsewhere. Respect existing routing policy, required capability, provider restrictions and budgets; never incur unauthorized paid fallback. Unknown availability permits bounded discovery, not endless probing. Retry on plausible recovery evidence or supported backoff/reset signals; never invent reset times. If delegation alone is blocked, absorb/redistribute safely within role authority. Before capacity runs out, checkpoint and report; if none remains, rely on existing deterministic notification/recovery where available. Wait where supported.

## Queue expensive operations

Classify builds, tests, browsers, simulators and inference by expected demand and exclusivity, including spawned work. Share atomic reservations across queues; no check-then-start races or unreserved competing queues. Prefer ready critical-path operations without starvation; advance lightweight independent work while heavy commands wait. Serialize incompatible builds or tune native parallelism where justified.

Measure queue wait/run times, throughput, retries, interventions, lost work and critical-path impact. Aggregate waits are not elapsed critical-path delay; necessary safety waits are not automatically waste. If controls dominate cost, first reduce avoidable demand: deduplicate builds, reuse compatible artifacts/evidence, use incremental feedback, consolidate permitted checks or narrow fan-out. Preserve required checks and host headroom.

For aborted/killed/timed-out verification, correlate diagnostics, termination and resource/watchdog evidence before attributing code defects (verification-and-recovery, “Evidence-driven repair”). Heap exhaustion may be workload-specific, not host exhaustion; a signal alone proves neither. Reassess reservations and per-command ceilings as code grows; prefer fewer competing workloads or cheaper equivalent checks. Increase allowances only within observed safe headroom and authority, never weaken hard limits. Rerun required inconclusive checks before claiming a pass.

## Independent watchdog

Prefer lightweight deterministic supervision outside the harness failure boundary for risky/prolonged work. Reuse native timers, process supervision and admission; otherwise validate a bounded authorized helper. Observe freshness, pressure, runaway growth, unexpected exits and stalls without LLM polling. Track managed ownership and process/start identity, not names or stale PIDs.

Under stale telemetry or unsafe pressure, stop admission, alert, drain or cancel only authorized workloads using supported controls; checkpoint if feasible without delaying emergency protection. Confirm termination/release before ownership transfer. Detect supervisor loss and fail conservatively where enforceable. Keep protection alive until risky owned workloads are reconciled; then stop owned monitors with explicit cleanup/recovery ownership.

Calibrate against multiple leading indicators and actual failure signatures. Distinguish stocks from rates/current stress: allocated swap can stay high after pressure resolves; do not make historical allocation alone an indefinitely active emergency. Persistent absolute limits remain binding. Define entry, hold, exit, cooldown and recovery authority. Transient trips must clear after fresh sustained safe evidence; severe/uncertain failures may require authorized manual reset. No reset from stale data, elapsed time or one favorable sample. Restore only safe capacity, not cancelled jobs, still-owned resources or unrelated trips.

Log trigger, readings, action, workload, result and lost/retry cost as observable. Prefer backpressure/draining over destructive action when time permits. Frequent interventions warrant investigation, not automatic relaxation; absence of crashes may reflect effective protection. Inspect near misses/false alarms, compare comparable throughput and test conservative adjustments with rollback, preserving hard limits. Reduce avoidable demand before adding controls. Emergency protection never waits for cost analysis.

Correlated failures: compare timestamps, shared configuration, environment/provider events and intervention records; coordinate shared diagnosis and affected retries (common exit code is a hypothesis, not proof). Notify workers promptly; preserve safe independent work.

Reuse current applicable validation; honor mandated checks. For new/materially changed controls or insufficient current evidence, use bounded tests/simulated pressure to validate measurement, admission and watchdog behavior: activation, sustained stress, stale/missing data, safe recovery despite persistent historical metric, renewed pressure and manual reset where applicable. Confirm current descendant/nested launch paths actually use admission; serialize or avoid unsafe unmanaged work. Cooperative controls cannot constrain bypassing agents; macOS observation/admission is not a hard aggregate OS memory limit. If reliable independent supervision/admission is unavailable, lower concurrency, avoid risky unattended operation and disclose gaps; no crash-prevention guarantee.
