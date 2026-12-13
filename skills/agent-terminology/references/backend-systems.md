# Backend, distributed systems, correctness and infrastructure terms

Source posts: @swyx (Dec 3, 2026 MT, 'magic words for better backend', 23 terms), @poteto root (Dec 2, 2026 MT: liveness, deadlock freedom, linearizability, vacuously true), and the systems-correctness and multiplayer groups of @ziwenxu_ (Dec 4, 2026 MT).
The @swyx post is a bare list of terms with no definitions; the meanings below are standard usage. Product and model names in that list (Cloudflare, Effect, Gemini Neon) are not techniques.
Legend: † = informal or community term; the definition is inferred, confirm before relying on it. Definitions are paraphrased from standard usage, not quoted from the posts. Term lists come from Daniel's X bookmarks (see the guide: https://danielscrivner.cv/writing/agent-terminology).

## Contents
- Architecture and data flow (@swyx list)
- Operations, safety and security (@swyx list)
- Systems correctness (@poteto root and @ziwenxu_)
- Networked state (@ziwenxu_ multiplayer group)
- Worked rewrite

## Architecture and data flow (@swyx list)

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| explicit state machine | Model a workflow as named states and allowed transitions in code. | A state enum plus a transition table; reject illegal transitions. |
| event-sourced | Store the sequence of events as the source of truth; derive current state by replaying them. | An append-only event log with projections. |
| audit log | An append-only record of who did what and when. | Immutable audit entries for sensitive actions. |
| control plane vs data plane | Management and configuration traffic versus the traffic that does the work. | Separate the config API from the hot path. |
| workflow orchestration | A coordinator runs multi-step, long-lived processes with retries and state. | A durable workflow engine rather than chained cron jobs. |
| composable primitives | Small building blocks that combine, instead of one large special-purpose feature. | Few orthogonal primitives and compose features from them. |
| local-first | Primary copy on the device, background sync. | See the UI reference; add a sync and conflict design. |
| context layer † | A layer that assembles the data, documents and state an AI agent needs. | Confirm intended meaning in the source post before using. |
| preemptive pluralization † | Model a one-today relation as a collection from the start (emails[] not email). | Collections for fields likely to become many. Definition inferred. |
| durable objects | Cloudflare's single-threaded, addressable, stateful compute units with attached storage. | Name the platform feature; use it for per-entity coordination. |
| effect-ts | A TypeScript library that models errors, dependencies and concurrency as typed effects. | Name the library when that is the intended approach. |
| I/O bound vs compute bound | Limited by waiting on I/O versus by CPU. | Profile first; batch or parallelise I/O, optimise hot loops. |
| batching db queries | Combine many small queries into fewer, avoiding N+1. | Batch loaders; one query for the list. |

## Operations, safety and security (@swyx list)

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| observability | Ability to understand internal state from logs, metrics and traces. | Structured logs, request ids, traces and key metrics. |
| feature flag | Runtime switch for behaviour. | Flag new paths; define the removal date. |
| chaos engineering | Inject failures on purpose to test resilience. | A fault-injection test for each dependency. |
| anomaly detection | Automatically flag unusual behaviour in metrics or logs. | Baselines and alerts on key rates. |
| PII / secret redaction | Remove personal data and credentials from logs and outputs. | Redaction at the logging boundary, tested. |
| versioning schemas | Evolve data and API schemas without breaking readers or writers. | Versioned schemas with backward-compatible reads. |
| authn vs authz | Authentication is who you are; authorization is what you may do. | Separate checks; authorize on every request. |
| NSA CNSA Suite 2.0 | The NSA's post-quantum algorithm requirements for national security systems. | Name the standard when quantum-safe crypto is in scope; check current NSA documentation. |

## Systems correctness (@poteto root and @ziwenxu_)

Safety means nothing bad happens; liveness means something good eventually happens.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| liveness | The system eventually makes progress. | State the liveness property and test or model-check it. |
| deadlock freedom | No cycle of tasks waits on each other forever. | A lock ordering rule or a model check. |
| livelock / starvation | Tasks keep running without progress, or some never get a turn. | Fairness or backoff with jitter. |
| linearizability | Operations appear to take effect atomically at some point between start and end, in real-time order. | Test against a linearizability checker (such as Jepsen's Knossos). |
| serializability | Transactions behave as if run one at a time. | Specify the isolation level explicitly. |
| eventual consistency | Replicas converge when updates stop. | Define conflict resolution. |
| vacuously true | A statement that holds only because its condition never occurs. | Add a check that the condition is actually reachable. |
| invariants | Properties that must always hold. | List them; assert or test each. |
| idempotency / atomicity | Repeat-safe operations; all-or-nothing operations. | Idempotency keys; transactions for multi-step writes. |
| race conditions | Outcome depends on unordered timing. | Reproduce with a deterministic scheduler or stress test. |
| determinism, fixed timestep, floating-point determinism | Same inputs always give the same outputs, even across machines. | Seeded randomness and fixed-step simulation. |
| property-based testing / fuzzing | Generate many inputs and check properties; throw random inputs to find crashes. | Properties for each invariant; a fuzz target for parsers. |
| golden / snapshot tests, regression gates | Compare to saved outputs; block merges on regressions. | Golden files and a CI gate. |

## Networked state (@ziwenxu_ multiplayer group)

Borrowable for collaborative apps and real-time sync.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| authoritative server | The server decides the true state; clients only propose. | Validate every client action server-side. |
| client-side prediction / server reconciliation | The client acts immediately, then corrects when the server disagrees. | Predict locally, replay unacknowledged inputs after correction. |
| entity interpolation / extrapolation (dead reckoning) | Smooth other players' motion between snapshots, or guess ahead. | Interpolate with a small delay buffer. |
| lag compensation / rewind, rollback netcode | Resolve actions against past state; re-simulate when late inputs arrive. | Rollback for fast peer-to-peer play. |
| tick rate, snapshot / delta encoding | Server update frequency and compact state diffs. | A tick rate and delta encoding budget. |
| interest management / relevancy | Send each client only what is relevant to it. | Spatial relevancy filters. |
| jitter buffer, clock synchronization | Smooth uneven arrival; agree on time. | A jitter buffer and a clock-offset estimate. |
| bandwidth budget, cheat resistance | Cap data use; assume clients are untrusted. | A per-client budget; never trust client state. |

## Worked rewrite

Vague: 'make sync not lose edits.'
Rewrite: 'Make the sync local-first with an append-only, event-sourced edit log. Make writes idempotent with client-generated ids. State the invariant that no acknowledged edit is lost, and check it with a property-based test over randomly reordered, duplicated and dropped events. Document the eventual-consistency conflict rule. Add an audit log entry for each merge.'
Acceptance: the property test passes on 1,000 random schedules; replaying the log reproduces the current state.
