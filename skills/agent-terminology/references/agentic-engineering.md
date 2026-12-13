# Agentic engineering: deterministic checks, testing, evals and cleanup

Source posts: @poteto Dec 7, 2026 MT ('software factory' is a weasel word; a concrete list of techniques, in seven groups), @poteto Dec 3, 2026 MT (removing unstructured agent-facing text; inventory, enforce, then ablation eval), and @poteto Nov 28, 2026 MT ('your prompts should feel a little delusional'). Related: @BrenBuilds (Dec 8) reported Gemini 4 Neon cutting 7,400 dead lines using the Dec 7 list.
Core idea: prefer a check a machine can run over a sentence an agent has to remember. Rules, skills and prompts are for what no tool below can decide.
Legend: † = informal or community term; the definition is inferred, confirm before relying on it. Definitions are paraphrased from standard usage, not quoted from the posts. Term lists come from Daniel's X bookmarks (see the guide: https://danielscrivner.cv/writing/agent-terminology).

## Contents
- Codebase shape (make the right thing the easy thing)
- Static analysis (catch problems before anything runs)
- Testing (check behaviour on examples)
- Formal methods (prove behaviour on all inputs)
- Runtime (check what actually happens)
- The feedback loop (what makes all of the above usable by agents)
- Instruction cleanup (the Dec 3 method)
- Prompt framing
- Worked rewrite

## Codebase shape (make the right thing the easy thing)

Source: @poteto Dec 7, 2026.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| make illegal states unrepresentable | Design types so invalid combinations cannot be written. | Replace flag combos with a discriminated union. |
| refinement types | Types that carry a checked condition (such as 'positive integer'). | Branded or validated types at boundaries. |
| deep modules | A small interface hiding substantial functionality (Ousterhout). | Fewer, deeper modules with narrow interfaces. |
| module boundaries | Explicit limits on what may depend on what. | Enforce boundaries with import rules. |
| codemod | A scripted, syntax-tree-based repo-wide edit, not find-and-replace. | Write a codemod; review its diff; keep the script. |
| dead code deletion | Remove unused code and legacy APIs so agents cannot copy outdated patterns. | Delete unused exports and old APIs after finding callers. |

## Static analysis (catch problems before anything runs)

Source: @poteto Dec 7, 2026.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| type checking, custom lint rules, formatters | Automated rules on code form and types. | A custom lint rule for each repeated review comment. |
| architecture / import-boundary checks, dependency rules | Fail the build when layers or packages are crossed. | Add a boundary checker to CI. |
| dead code / unused-export detection | Tools that find code nothing uses. | Add to CI as a warning, then an error. |

## Testing (check behaviour on examples)

Source: @poteto Dec 7, 2026.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| integration and end-to-end tests | Tests across real components; the post favours these over many unit tests. | Behaviour-level tests at real boundaries. |
| snapshot / expect and golden tests | Compare output to a stored, reviewed result. | Golden files with a review step for updates. |
| property-based testing, fuzzing | Generated inputs checked against stated properties. | A property for each invariant; fuzz parsers. |
| model-based testing | Compare the system to a simple model of its behaviour. | A reference model and random operation sequences. |
| differential testing | Run two implementations on the same inputs and compare. | Old versus new implementation during a rewrite. |
| contract tests | Verify two services agree on an interface. | Consumer-driven contract tests. |
| mutation testing | Inject small bugs to see whether tests catch them. | Run mutation testing on core modules and fix survivors. |

## Formal methods (prove behaviour on all inputs)

Source: @poteto Dec 7 and Nov 28, 2026.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| model checking (TLA+) | Exhaustively explore a model's states for property violations. | Write a TLA+ spec of the protocol and check it. |
| proof assistants (Lean, Coq) | Machine-checked proofs. | Prove a critical function's property. |
| SMT solvers (Z3) | Automatically decide logical constraints. | Use to find counterexamples or prove simple properties. |
| design by contract | Preconditions, postconditions and invariants stated in code. | Contracts on public functions, checked in tests. |
| find implicit invariants | Surface unwritten rules the code relies on, then prove or break them. | List invariants; prove each or produce a counterexample. |

## Runtime (check what actually happens)

Source: @poteto Dec 7, 2026.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| runtime verification / assertions / invariants | Checks that run while the system runs. | Assertions on invariants, enabled in staging. |
| deterministic simulation testing | Run the whole system in a deterministic simulator with injected faults, replayable by seed (FoundationDB, Antithesis). | A seeded simulator for the distributed core. |
| record and replay | Capture a run and replay it exactly. | Record failing runs; replay in tests. |
| observability and tracing | Logs, metrics and traces to see what happened. | Trace ids across services. |
| feature flags, canary releases | Gradual, reversible rollout. | Ship behind a flag; canary a small percentage first. |

## The feedback loop (what makes all of the above usable by agents)

Source: @poteto Dec 7, 2026.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| CI gates | Required checks that block merging. | Make each check a required status. |
| hermetic / reproducible builds | Builds that depend only on declared inputs and give the same output. | Pin dependencies and toolchains. |
| sandboxed environments | Isolated places for agents to run code safely. | A sandbox with least privilege. |
| fast test loops | Tests quick enough to run after every change. | Split slow tests; one-command fast suite. |
| evals | Repeatable tests of agent or model behaviour with scoring. | A small eval set that gates changes to prompts and skills. |
| agent judgment | Rules, skills, prompts and code review, only for what no tool can decide. | Keep prose for genuine judgment calls. |

## Instruction cleanup (the Dec 3 method)

Source: @poteto Dec 3, 2026 (main post and cleanup prompt). Daniel's own installed versions: the no-prose and no-comments skills.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| inventory | List every agent-facing file (AGENTS.md, skills, rules, spec docs) with size, and classify each claim. | A table of files, bytes, and claims. |
| restates code | A claim already expressed by code or types. | Delete. |
| machine-checkable | A claim a lint, type or test could enforce. | Add the check first, then delete the prose. |
| judgment call | A claim only a person or agent can decide. | Keep it short, ideally in an on-demand skill. |
| enforce before delete | Never delete a rule until a check enforces it. | A passing check linked in the PR for each removal. |
| ablation eval (blinded) | Run the same real tasks with full, partial and minimal instructions; judge outputs blind. | 1–2 tasks, 3 replicates, a separate judge model, a preset margin. |
| instruction rot | Agent-facing prose going stale and contradicting the code. | A scheduled audit; remove stale text. |

## Prompt framing

Source: @poteto Nov 28 and Dec 7, 2026.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| ambitious (so-called delusional) prompts | Ask for the ambitious, measurable outcome and let tools define done. | Her examples: 'make this 100x faster', 'delete half the codebase without breaking anything', 'turn every bug we've ever fixed into a property test', 'find all implicit invariants, formally prove them or find counterexamples'. |
| weasel word | A word so broad it hides the actual technique (for example 'software factory'). | Replace with the specific checks and loops you mean. |
| acceptance check | A command or test whose pass/fail defines done. | Name the exact command that must pass. |

## Worked rewrite

Vague: 'make this codebase safer for agents to work in.'
Rewrite: 'Make illegal states unrepresentable in the billing module with discriminated unions. Add an import-boundary check so that UI code cannot import server code, and run it as a required CI gate. Add property-based tests for the invoice-total invariant. Run mutation testing on the pricing module and fix surviving mutants. Then inventory AGENTS.md; for each claim, delete it if code restates it, replace it with a lint if it is machine-checkable, and keep only judgment calls.'
Acceptance: CI passes with the new gate; mutation score on pricing is reported before and after; AGENTS.md shrinks and every deleted rule links to the check that enforces it.
