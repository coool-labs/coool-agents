# Resource governance

Use before substantial parallel or resource-intensive work and for prolonged unattended goals. Optimize sustainable verified throughput, not utilization. One cooperating project per host is the default coordination scope, not exclusive ownership of the machine. Preserve headroom for the OS, user and unrelated workloads. Do not install services, change global settings, elevate privileges or terminate unrelated processes without authorization. Reuse native controls and validated utilities; create only missing project-scoped helpers when authorized.

## Recipe: observe and attribute

Discover the actual execution boundary, OS, harness, agent lifecycle, process relationships and available controls. Measure both host pressure and attributed workload demand:

- System memory pressure, compression, swap activity and trends; harness and helper footprints, retained sessions, child processes, peaks and growth. On macOS, prioritize pressure, compression and swap trends alongside attributed harness consumption. Free RAM alone is misleading. A healthy host snapshot does not rule out a growing harness footprint or impending build peak.
- CPU contention, disk capacity and growth (including caches and temporary artifacts), I/O and thermal pressure where material. Include local models, browsers, simulators and persistent containers, even when they outlive a worker.
- Use OS-appropriate accounting. Avoid double-counting shared memory or overlapping process trees. If agents share one harness process, report aggregate consumption rather than inventing per-agent figures. Record unavailable metrics as unknown.

Reuse a small deterministic collector; sample often enough to detect material pressure before admission and during execution, independently of model turns. Bound its overhead and logs. Verify measurements against actual process behavior before trusting them.

## Recipe: adaptive concurrency and workload admission

Use one shared admission mechanism for cooperating descendants. Count admitted/in-flight work, not only currently visible processes. Distinguish agent/session residency, inference activity, expensive commands and exclusive resources; a waiting agent may still retain memory.

1. Start conservatively using observed demand, uncertainty, representative peaks and safety reserve. Treat unknown or bursty workloads conservatively; preserve capacity for essential orchestration and recovery.
2. Before starting additional work, assess pressure trends, harness growth, existing reservations and expected peak demand. Queue workloads that do not fit. Admit useful independent work when safe.
3. During sustained healthy conditions, increment useful concurrency modestly. Observe representative peaks and comparable verified throughput before increasing again. Learn workload profiles from actual peaks and durations; do not assume past peaks are upper bounds.
4. Hold capacity when pressure rises or data is uncertain. Under high or rapidly rising pressure, stop new admission promptly and reduce managed load safely. Use hysteresis and cooldowns to avoid oscillation; do not deliberately approach exhaustion to calibrate.
5. Confirm actual release before reusing capacity. A completed worker can leave retained harness state or child processes. If growth persists, retire or renew sessions only with recoverable state and supported controls.

Tune to the host and workloads rather than fixed universal RAM percentages or agent counts. Do not increase concurrency when contention, rework or quota consumption offsets its benefit. Evaluate gains using verified delivered capabilities or comparable necessary verification work, not agent activity, administrative throughput or raw utilization. If useful ready work is being blocked by policy rather than capacity, investigate the policy instead of tuning hardware limits.

## Recipe: queue expensive operations

Classify workloads by likely resource demand and shared/exclusive resources. Build, test, browser and simulator operations may need separate limits from agent inference. Use a shared queue with atomic admission/reservations (see coordination-safety guidance when needed); avoid check-then-start races. Account for commands that spawn further heavy work. Prefer ready critical-path operations while preventing starvation. Permit lightweight independent work while heavy commands wait. Serialize incompatible builds or tune native build parallelism when evidence supports it. Avoid separate ad hoc queues that compete for the same unreserved capacity.

## Recipe: independent watchdog

For risky or prolonged execution, prefer a lightweight supervisor outside the monitored harness's failure boundary. Reuse native timers, process supervision and supported admission controls; if missing, create a bounded, validated deterministic helper where authorized. It must not depend on periodic LLM calls to observe or act. Check telemetry freshness, pressure trends, runaway growth, unexpected exits and stalled work. Track managed ownership and process identity (including start identity where supported), not names or stale PIDs alone.

On stale telemetry or unsafe pressure, stop admitting managed work, alert and drain or cancel only authorized workloads using supported controls; checkpoint when feasible without delaying urgent protection. Confirm termination and resource release before transferring ownership. Never kill unrelated processes or release an exclusive reservation solely because a timer expired. Detect supervisor failure or loss of contact and fail conservatively where admission is enforceable. Keep supervision alive while owned workloads remain at risk, with bounded lifetime and explicit cleanup or recovery ownership; do not leave unmanaged monitors running after completion.

Calibrate interventions to observed failure signatures and leading indicators, not a single proxy (e.g. compressed memory alone when sustained swap growth and pressure are more predictive). Log trigger, relevant measurements, action, workload, outcome, interrupted progress and retry cost where observable. Prefer admission backpressure and safe draining before destructive actions when time permits. Frequent interventions with little apparent benefit warrant investigation, not automatic relaxation: absence of crashes may reflect effective protection. Compare comparable workloads, inspect near misses and false alarms, and test conservative adjustments with rollback conditions without weakening hard safety limits or deliberately approaching failure. Account for lost build work, reruns and time in throughput comparisons; emergency protection never waits for a cost analysis.

Validate collectors, queue admission, backoff and watchdog actions using safe bounded tests or simulated pressure before relying on them; do not stress the host to failure. Verify which launch paths actually pass through the gate, including descendant tools and nested agents. Route cooperating launches through it; serialize or avoid unsafe work that cannot be governed. A cooperative gate cannot constrain bypassing agents or unmanaged subprocesses; macOS observation and admission are not equivalent to hard aggregate OS memory limits. If independent supervision or reliable admission is unavailable, lower concurrency, avoid risky unattended operation and report the gap. Do not claim crash prevention guarantees.
