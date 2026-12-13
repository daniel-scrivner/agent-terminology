# Agent terminology primer
v1 | 2026-12-13 | 125 terms | human guide: https://danielscrivner.cv/writing/agent-terminology | raw primer: https://raw.githubusercontent.com/daniel-scrivner/agent-terminology/main/primer.md | repo: https://github.com/daniel-scrivner/agent-terminology

## Protocol
1. Read the user request. Pick domains from INDEX or SYMPTOMS.
2. Load only those sections.
3. Replace vague words in the request with the matching terms. Say which terms you used.
4. For each term, name the check that proves it (test, metric, screenshot).
5. If two terms fit, pick the closer one and state why. Ask only if the choice changes the work.
6. If a needed term is missing, say so. Give a sourced definition before you use it.
7. Do not paste this primer into the output.

## Index
- ux: UI/UX, typography, accessibility (33)
- feel: visual, interaction, game feel, rendering (33)
- backend: correctness, reliability, structure (31)
- eng: agentic engineering, deterministic checks (28)

## Symptoms
- feels slow or laggy -> perceived latency, optimistic UI, skeleton screen, frame pacing, percentile frame times
- feels stiff, floaty or unresponsive -> coyote time, input buffering, hitstop, spring animation, velocity continuity
- jumps or flickers -> hysteresis, scroll anchoring, tabular numerals, frame pacing
- confusing or hard to find things -> information scent, visual hierarchy, progressive disclosure, gulf of execution, Hick's law
- breaks when offline or a dependency fails -> graceful degradation, local-first, idempotency, progressive enhancement
- duplicate, stale or inconsistent data -> idempotency, race condition, atomicity, eventual consistency, linearizability
- stuck or never finishes -> liveness, deadlock freedom, livelock, starvation
- agent keeps repeating mistakes or code is messy -> custom lint rule, import-boundary check, dead code deletion, property-based testing, deep module
- prove it works -> property-based testing, mutation testing, model checking (TLA+), deterministic simulation testing
- 3D scene looks flat or dull -> global illumination, ambient occlusion, tone mapping, bloom
- type looks off -> optical alignment, kerning, tabular numerals, optical sizing, glyph overshoot
- users distrust an AI feature -> trust calibration, adjustable autonomy, mixed-initiative interaction
- can't see what happens in production -> observability, audit log, record and replay

## ux: UI/UX, typography, and accessibility
Columns: term | meaning | ask | src
- Progressive disclosure | Show only what the current step needs. Reveal the rest on demand. | Hide advanced settings behind a "More options" control. | P,J,Z
- Information scent | The labels, link text and previews that tell a user whether a path leads to what they want. | Rewrite each nav label so it predicts what sits behind it. | P,J,Z
- Information foraging | Users move through an interface like animals between food patches. They follow scent and leave when the cost beats the likely reward. | Cut the clicks between the search result and the answer. | J
- Perceived latency | How long a wait feels, as opposed to how long it takes. | Acknowledge the tap instantly while the data loads. | P,J,Z
- Optimistic UI | Show the result of an action before the server confirms it. Roll back if the request fails. | Make "like" optimistic, with a rollback and an error state. | P,J
- Skeleton screen | Placeholder shapes that mimic the final layout while content loads. | Replace the spinner with a skeleton of the real layout. | Z
- Graceful degradation | When a part fails, the product keeps working with fewer features. | If the recommendations call fails, render the page without them. | P,J
- Progressive enhancement | Build a working baseline first. Add features for the devices that support them. | Make the form submit without JavaScript, then enhance it. | J,Z
- Affordance | What an object lets you do, as the user perceives it. A handle affords pulling. | Make the card look draggable, and make it actually drag. | J,Z
- Signifier | A visible cue that shows where an action is. | Add a signifier to the swipe action so people find it. | Z
- Direct manipulation | The user acts on the object itself and sees the result at once. Dragging a corner to resize is one example. | Replace the size dialog with drag handles on the object. | J
- Gulf of execution | The gap between what the user wants to do and what the interface lets them do. | List every place a user must guess which control does the job. | J
- Gulf of evaluation | The gap between the system's state and the user's ability to tell what that state is. | Show clearly whether the file is saved, saving, or failed. | J
- Mode error | The user takes an action that is valid in another mode, not the current one. | Remove modes, or make the current mode unmistakable. | J
- Recognition over recall | Let people pick from visible options. Don't make them remember. | Show recent items in the picker instead of an empty field. | Z
- Fitts's law | The time to reach a target grows with distance and shrinks with target size. | Enlarge the primary button and move it near the thumb. | J,Z
- Hick's law | Decision time grows with the number of choices. | Cut the menu to five choices and group the rest. | Z
- Visual hierarchy | Size, weight, contrast and position that set the order in which the eye reads. | Make the price the second thing the eye hits, after the product name. | Z
- Figure–ground | How the eye separates an object from its background. | Raise the contrast so the modal reads as figure, not background. | J
- Change blindness | People miss a change that comes with an interruption or has no transition. | Animate the list reorder so users see what moved. | J
- Salience (pop-out) | A feature so unlike its surroundings that the eye finds it without searching. | Make only the one required field salient. | J
- Optical alignment | Align to how edges look, not to the bounding box. Round and pointed shapes need to overshoot. | Optically align the play icon inside its circle. | J
- Glyph overshoot | Round letters like O extend slightly past the baseline and cap height so they look the same size as flat letters. | Check overshoot when you pair two typefaces. | J
- Tabular numerals | Digits that all have the same width, so columns line up and live numbers don't jitter. | Use tabular numerals in the price column and the timer. | J
- Kerning | Adjusting the space between specific letter pairs. | Fix the kerning on the logotype before export. | J
- Optical sizing | Letterform detail tuned for the size: sturdier at small sizes, finer at display sizes. | Use the optical size axis for captions and for headlines. | J
- Dynamic Type | The iOS setting that lets people choose their text size. Layouts must reflow to match. | Test every screen at the largest Dynamic Type size. | J
- Situational impairment | A temporary limit caused by context: glare, one free hand, noise. | Design the checkout for one-handed use in sunlight. | J
- Focus management | Deciding where keyboard and screen-reader focus lands after a change, such as a dialog opening. | Move focus into the dialog on open and back to the trigger on close. | J
- Scroll anchoring | Keep the visible content in place when content above it loads or resizes. | Stop the feed from jumping when images load above the fold. | J
- Trust calibration | Help people trust an AI feature as much as its reliability earns, no more and no less. | Show confidence and sources so users can calibrate trust. | J
- Adjustable autonomy | Let the user set how much the AI does without asking. | Add a setting: suggest only, ask first, or act automatically. | J
- Mixed-initiative interaction | Both the user and the AI can start actions and steer. | Let the user interrupt and redirect the agent mid-task. | J

## feel: Visual, interaction, and game feel
Columns: term | meaning | ask | src
- Coyote time | A short grace window after leaving a ledge during which a jump still works. | Add coyote time of about 100 ms and tune from there. | P,Z
- Input buffering | Remember a press made slightly too early. Run it when the action becomes legal. | Buffer the jump press for 100 ms before landing. | Z,J
- Hitstop | A freeze of a few frames on impact that gives a hit weight. | Add 3 frames of hitstop on a heavy hit, fewer on a light one. | P,Z
- Impact frame | One exaggerated frame, such as a flash or stark contrast, at the peak of an impact. | Insert an impact frame at the moment the sword connects. | P,Z
- Screen shake | Camera movement scaled to how big the hit was. | Drive screen shake from a trauma value that decays. | Z
- Easing curve | How speed changes over an animation's duration. | Use ease-out for things that arrive and ease-in for things that leave. | Z
- Squash and stretch | Deform an object to show weight and speed while it keeps its volume. | Squash the character on landing and stretch it on the jump. | Z
- Anticipation and follow-through | A small wind-up before an action and a settle after it. | Add anticipation before the attack and follow-through after. | Z
- Juice | Many small bits of feedback that make an action feel good. | Add juice to the collect action without hiding the score. | Z
- Feedback layering | Reinforce one event with sound, visuals, and haptics together. | Layer sound, particles and a haptic tick on purchase. | Z
- Telegraphing | Make an upcoming action readable before it lands. | Telegraph the boss attack so a player can react. | Z
- Spring animation | Motion driven by a physical spring model, with stiffness and damping, that carries velocity. | Replace the timed animation with a spring. | J
- Interruptible animation | An animation that can be redirected mid-flight without a snap. | Make the sheet interruptible so a second drag takes over. | J
- Velocity continuity | When one motion hands off to another, the speed carries over. | Keep the release velocity when the drag becomes a spring. | J
- Object constancy | The user can follow the same object across a change. | Animate the card into the detail view so it reads as one object. | J
- Hysteresis | Different thresholds for entering and leaving a state, to stop flicker. | Add hysteresis so the toolbar doesn't flicker at the boundary. | J
- Gesture disambiguation | Decide between tap, long press, drag and swipe when they start the same way. | Resolve tap versus drag with a movement threshold. | J
- Touch tolerance | Forgiveness around a target: a hit area bigger than the visible shape. | Pad the small icon's hit area to a comfortable size. | J
- Hover intent | Wait for the pointer to settle before opening hover UI. | Delay the menu until hover intent, so passing over doesn't open it. | J
- Rubber-band effect | Resistance at a scroll boundary that shows the edge. | Add a rubber-band at the end of the list. | J
- Haptic feedback | A touch response, such as a tap or rumble, tied to an event. | Add a light haptic on toggle and a heavier one on error. | J,Z
- Frame pacing | Even spacing between frames. Uneven pacing looks like stutter at a high frame rate. | Profile frame pacing, not only average FPS. | Z
- Frame budget | The time you have per frame, about 16.7 ms at 60 fps. | Keep the new effect inside a 2 ms frame budget. | Z
- Percentile frame times | Worst-case frame measures, such as p99 or 1% lows, that expose hitches an average hides. | Report p99 frame time before and after. | Z
- Level of detail (LOD) | Swap in cheaper models or materials as an object gets farther away. | Add three LOD levels to the building meshes. | Z
- Tone mapping | Compress high-dynamic-range light into what a display can show. ACES and AgX are two common curves. | Try AgX tone mapping to stop the highlights clipping. | Z
- Color grading (LUT) | Shift the overall color of an image, often with a lookup table. | Apply a warm LUT to the day scenes only. | Z
- Bloom | Glow bleeding from bright areas. | Raise the bloom threshold so only the lamps glow. | Z
- Depth of field | Focus falls off in front of and behind the subject. | Add shallow depth of field on the dialogue close-ups. | Z
- Halation | A soft glow around bright areas, from light scattering in film. | Add a subtle halation to the neon signs. | Z
- Ambient occlusion | Darken creases and contact points where ambient light is blocked. | Add ambient occlusion to ground the props. | Z
- Global illumination | Light that bounces between surfaces and tints them. | Enable global illumination so the red wall tints the floor. | Z
- Visual regression testing | Compare screenshots against approved baselines to catch unintended visual change. | Add visual regression tests for the five core screens. | Z

## backend: Backend and distributed systems
Columns: term | meaning | ask | src
- Audit log | An append-only record of who did what and when. | Write every permission change to an append-only audit log. | S
- Idempotency | Repeating a request has the same effect as running it once. | Make the charge endpoint idempotent with a client-supplied key. | Z,J
- Eventual consistency | Replicas can disagree for a while but converge if updates stop. | Say which screens may show stale data and for how long. | Z,J
- Linearizability | Every operation appears to happen instantly at one point between its call and its response, in real-time order. | State whether the lock service must be linearizable. | P
- Serializability | Concurrent transactions give the same result as some one-at-a-time order. | Run the transfer at serializable isolation. | Z
- Liveness | Something good eventually happens. The system keeps making progress. | State the liveness property: every queued job eventually runs. | P,Z
- Deadlock freedom | No state exists in which every participant waits on another forever. | Show that lock acquisition order rules out deadlock. | P,Z
- Livelock | Participants keep reacting to each other and make no progress. | Add jittered backoff so retries don't livelock. | Z
- Starvation | One participant never gets the resource it needs. | Check that low-priority jobs can't starve. | Z
- Race condition | The result depends on the timing of concurrent events. | Find the race between the cancel and the refund. | Z,J
- Atomicity | A group of changes happens entirely or not at all. | Make the order and inventory writes atomic. | Z
- Determinism | The same inputs always produce the same outputs. | Make the pricing function deterministic, with no clock reads. | Z
- Invariant | A condition that must hold at all times. | List the invariants of the ledger before you change it. | Z
- Vacuously true | A statement that holds only because the condition it covers never occurs. | Check that the property test isn't vacuously true. | P,Z
- Local-first | The app works on local data. Sync happens in the background. | Make notes local-first, with sync as an add-on. | S,J
- Event-sourced | Store the sequence of events as the source of truth. Derive state from it. | Model the order as event-sourced, with replay for rebuilds. | S
- Explicit state machine | List the states and allowed transitions in code, so invalid transitions can't happen. | Model the subscription lifecycle as an explicit state machine. | S,J
- Control plane vs data plane | The control plane decides and configures. The data plane moves the traffic or work. | Keep config changes off the request path: separate the planes. | S
- I/O bound vs compute bound | Is the work waiting on disk and network, or on the CPU? | Profile first: is this endpoint I/O bound or compute bound? | S
- Authn vs authz | Authentication proves who you are. Authorization decides what you may do. | Check authz on the server for every route, not only authn. | S
- Feature flag | A switch that turns a feature on or off without a deploy. | Ship the change behind a feature flag with a kill switch. | S
- Observability | The ability to infer internal state from logs, metrics, and traces. | Add traces so we can see where the 2 s goes. | S
- Chaos engineering | Inject failures on purpose to test resilience. | Stop one replica in staging and record what breaks. | S
- PII and secret redaction | Strip personal data and secrets from logs and prompts before storage. | Redact emails and tokens before logs leave the service. | S
- Schema versioning | Give each data shape a version so old and new readers coexist. | Version the event schema and keep old readers working. | S
- Batching database queries | Combine many small queries into one round trip. | Batch the per-row lookups to remove the N+1. | S
- Workflow orchestration | Coordinate multi-step jobs with ordering, retries, and durable state. | Run onboarding as an orchestrated workflow with retries. | S
- Client-side prediction | The client simulates the result of input at once, before the server answers. | Predict movement locally and reconcile with the server. | Z
- Rollback netcode | Predict remote input. When the real input differs, rewind and replay. | Use rollback netcode for the fighting game. | Z
- Authoritative server | The server holds the true state. Clients only send input and render. | Make the server authoritative for scoring. | Z
- CNSA Suite 2.0 | The NSA's list of quantum-resistant algorithms for national security systems. | Check which of our key exchanges meet CNSA Suite 2.0. | S

## eng: Agentic software engineering and deterministic checks
Columns: term | meaning | ask | src
- Make illegal states unrepresentable | Design types so invalid data can't be built. | Change the types so an unpaid order can't have a ship date. | F
- Refinement type | A type narrowed by a condition, such as a positive integer or a non-empty list. | Use a refinement type for percentages from 0 to 100. | F
- Deep module | A small interface hiding a lot of capability. John Ousterhout's term. | Merge the three thin wrappers into one deep module. | F
- Codemod | A script that edits the syntax tree for a repo-wide change, not find-and-replace. | Write a codemod to migrate every call to the new API. | F
- Dead code deletion | Remove unused code and legacy APIs so agents can't copy the wrong pattern. | Delete unused exports and the legacy client. | F
- Custom lint rule | A project rule a tool enforces on every change. | Turn this review comment into a custom lint rule. | F
- Import-boundary check | A rule that stops one layer importing another. | Fail CI if the UI imports from the database layer. | F
- Golden test | Compare output to a stored, approved result. | Add golden tests for the report output. | F
- Snapshot test | A golden test for rendered output or serialized data. | Snapshot the API response shape. | F
- Property-based testing | State a rule that holds for all inputs. The tool generates many inputs and tries to break it. | Turn every bug we've fixed into a property test. | F,D,Z
- Fuzzing | Feed a program random or malformed input to find crashes. | Fuzz the parser nightly in CI. | F,Z
- Model-based testing | Test the real system against a simpler model of how it should behave. | Test the cache against a plain map model. | F
- Differential testing | Run two implementations on the same input and compare. | Compare the rewrite with the old code on production-shaped inputs. | F
- Contract test | Check that a service honors the interface its consumers rely on. | Add contract tests between billing and the API. | F
- Mutation testing | Change the code on purpose and check that tests fail. It shows whether tests catch bugs. | Run mutation testing on the pricing module. | F
- Model checking (TLA+) | Describe a design as a model and check every reachable state against stated properties. | Write a TLA+ model of the job queue and check liveness. | F
- Proof assistant | A tool such as Lean or Coq that checks a formal proof. | Prove the sort function correct in Lean. | F
- SMT solver | A tool such as Z3 that finds inputs that violate a condition or proves none exist. | Use Z3 to look for a counterexample to this rule. | F
- Design by contract | Write preconditions, postconditions and invariants into the code and check them. | Add contracts to the public functions of the ledger. | F
- Runtime verification | Check properties while the program runs. | Assert the balance invariant on every write. | F
- Deterministic simulation testing | Run the whole system in a simulated, repeatable world with injected faults. FoundationDB and Antithesis work this way. | Run the service in a deterministic simulation with injected network faults. | F
- Record and replay | Capture a real run and re-run it exactly. | Record the failing session and replay it in a test. | F
- Canary release | Roll a change to a small share of traffic first. | Release to 1% and watch error rate before widening. | F
- Hermetic build | A build that depends only on declared inputs, so results are reproducible. | Make the build hermetic so CI matches local runs. | F
- Eval | A repeatable test that scores an AI system's outputs. | Write an eval with 20 real cases for the agent. | F
- CI gate | A check that must pass before a change merges. | Make the type check and tests a required CI gate. | F
- Implicit invariant | A rule the code relies on but never states. | Find all implicit invariants. Prove them or find counterexamples. | D
- Regression gate | A check that blocks a change that makes something worse. | Add a regression gate on p99 latency. | Z

## Sources
- P: @poteto https://x.com/poteto/status/2128224903812006072
- S: @swyx https://x.com/swyx/status/2128495811449491895
- Z: @ziwenxu_ https://x.com/ziwenxu_/status/2129076297951322265
- J: @JaceSpidoodle https://x.com/JaceSpidoodle/status/2129396769113112592
- F: @poteto (Dec 7) https://x.com/poteto/status/2130046873268334977
- D: @poteto (Nov 28) https://x.com/poteto/status/2126754224843473374
Term lists belong to the credited authors. Meanings and ask phrases were written for this primer. Terms from J are Chinese in the original and glossed in English.
