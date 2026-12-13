# UI/UX, typography and accessibility terms

Source posts: @JaceSpidoodle (Dec 5, 2026 MT, Chinese-language UI/UX list, 70 terms), @poteto root post (Dec 2, 2026 MT: perceived latency, optimistic UI, graceful degradation, progressive disclosure, information scent), and the Interface group of @ziwenxu_ (Dec 4, 2026 MT). Chinese originals appear in parentheses; English glosses are not the author's.
Legend: † = informal or community term; the definition is inferred, confirm before relying on it. Definitions are paraphrased from standard usage, not quoted from the posts. Term lists come from Daniel's X bookmarks (see the guide: https://danielscrivner.cv/writing/agent-terminology).

## Contents
- Touch, pointer and gesture precision
- Responsiveness and motion
- State and experience continuity
- Reliability patterns at the UI boundary
- Human-computer interaction and cognition
- Information architecture and navigation
- Visual perception and attention
- Ergonomics
- Typography and visual craft
- Accessibility and inclusive design
- AI interaction design
- Worked rewrite

## Touch, pointer and gesture precision

Source: @JaceSpidoodle.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| touch tolerance (触摸容差) | A hit area larger or more forgiving than the visible control, so near-misses still register. | Hit targets of at least 44×44 pt (Apple HIG) or 48 dp (Material) via padding, visuals unchanged. |
| hysteresis (滞回机制) | Different thresholds for entering and leaving a state, so it does not flicker at the boundary. | Separate show and hide thresholds for sticky headers, tooltips, auto-collapse. |
| input buffering (输入缓冲) | Remember an input made slightly early and apply it when the action becomes available. | Queue a tap or key press made during a transition and replay it on completion. |
| gesture disambiguation (手势消歧) | Deciding between competing gestures (tap, long-press, drag, scroll) using time, distance, and direction thresholds. | Explicit thresholds and a priority order when gestures share a surface. |
| pointer capture (指针捕获) | An element keeps receiving pointer events during a drag even after the pointer leaves it. | setPointerCapture on drag handles and sliders so drags survive leaving the element. |
| pointer cancel (指针取消) | The browser or OS takes over a pointer (scroll, system gesture) and fires pointercancel. | Handle pointercancel by resetting drag state and releasing capture. |
| haptic feedback (触觉反馈) | Tactile response to confirm an action or boundary. | Light haptics on snap points, success and error, with a reduced-motion or user-off setting. |
| inertial scrolling (惯性滚动) | Scrolling continues with decaying velocity after release. | Momentum with a natural deceleration curve; velocity carried into snapping. |
| scroll snapping (滚动吸附) | Scroll positions settle on defined stops. | CSS scroll-snap with proximity or mandatory, one stop per item. |
| rubber-band effect (橡皮筋效应) | Resistance and bounce-back when scrolling or dragging past an edge. | Overscroll resistance that grows with distance, springing back on release. |
| hover intent (悬停意图) | Telling a deliberate hover from a pass-through by delay or pointer trajectory. | Open-delay and safe-triangle logic for nested menus and flyouts. |

## Responsiveness and motion

Source: @JaceSpidoodle plus @poteto root (perceived latency, optimistic UI).

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| perceived latency (感知延迟) | How long a wait feels, as opposed to how long it measures; feedback and progress lower it. | Immediate visual response within about 100 ms of input, even if the work finishes later. |
| frame-interval stability (帧间隔稳定性) | Consistent time between frames, which feels smoother than a high but uneven average. | Profile frame times (p95/p99), not just average FPS. |
| spring animation (弹簧动画) | Motion driven by a spring model (stiffness, damping, mass) instead of a fixed duration and easing. | Springs for gesture-driven and interruptible transitions. |
| interruptible animation (可中断动画) | An animation that can be redirected mid-flight without a jump or restart. | Retarget the animation from its current value when the user reverses. |
| velocity continuity (速度连续性) | When motion is redirected, the new motion starts with the current velocity. | Pass release velocity into the next spring or snap. |
| object constancy (对象恒常性) | The same object visibly persists across a transition, so the user can track it. | Shared-element transitions; no swap-and-fade for the same item. |
| spatial continuity (空间连续性) | Transitions preserve where things came from and go, supporting a stable mental map. | Enter and exit directions that match navigation direction. |
| optimistic updates (乐观更新) | Show the expected result immediately and reconcile when the server answers. | Apply locally, roll back with a visible error on failure. |
| progressive rendering (渐进式渲染) | Show partial content as it becomes ready instead of waiting for all of it. | Stream above-the-fold content first; skeleton screens for the rest. |

## State and experience continuity

Source: @JaceSpidoodle.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| scroll anchoring (滚动锚定) | Keep the visible content in place when content above it changes size. | overflow-anchor or manual correction when images and ads load above. |
| scroll position restoration (滚动位置恢复) | Return to the previous scroll position on back-navigation or reload. | Restore scroll on back, including for lists loaded asynchronously. |
| state persistence (状态持久化) | Saving UI or data state so it outlives the session or view. | Persist drafts, filters, and expanded panels. |
| state restoration (状态恢复) | Rebuilding the UI to where the user left off after a relaunch or kill. | Restore navigation stack and unsent input after app termination. |
| focus management (焦点管理) | Deliberately controlling where keyboard and screen-reader focus lands. | Move focus into dialogs, return it on close, no focus loss on route changes. |
| task resumption lag (任务恢复延迟) | The time and effort for a user to get back into an interrupted task. | Save position and context so the user resumes in one step. |

## Reliability patterns at the UI boundary

Source: @JaceSpidoodle architecture group plus @poteto root. Deeper treatment is in the backend reference.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| graceful degradation (优雅降级) | When a part fails, the product keeps working in a reduced form. | Defined fallback for each dependency: cached data, read-only mode, retry banner. |
| progressive enhancement (渐进增强) | Start from a working baseline and layer richer features where supported. | Core flow works without JS or a new API; enhancements are additive. |
| local-first (本地优先) | The device holds the primary copy and works offline; sync happens in the background. | Local store as source of truth, sync queue, conflict policy. |
| offline-first (离线优先) | Design for no connectivity as the default case. | Offline state, queued writes, clear sync status. |
| idempotency (幂等性) | Repeating an operation has the same effect as doing it once. | Idempotency keys on retried submissions; disable-on-submit is not enough. |
| race conditions (竞态条件) | Outcome depends on the timing of unordered events. | Cancel or ignore stale responses; request ids; AbortController. |
| eventual consistency (最终一致性) | Replicas converge over time, not instantly. | UI states for pending, synced, and conflicted data. |
| finite state machine (有限状态机) | Behaviour modelled as explicit states and allowed transitions. | A state chart for the flow; illegal transitions unrepresentable. |

## Human-computer interaction and cognition

Source: @JaceSpidoodle. The last two are from the Cognitive Dimensions of Notations framework.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| direct manipulation (直接操纵) | Acting on visible objects with immediate, reversible feedback. | Drag, resize and reorder in place with live preview. |
| natural mapping (自然映射) | Controls are laid out to match the thing they control. | Arrange controls spatially like their effects. |
| affordance (可供性) | What an object lets a user do, as perceived. | Make clickable things look clickable; remove false affordances. |
| gulf of execution (执行鸿沟) | The gap between what the user wants and the actions the system exposes. | Fewer steps from intent to action; clearer commands. |
| gulf of evaluation (评估鸿沟) | The gap between system state and the user's ability to tell what happened. | Visible results and status after each action. |
| mode errors (模式错误) | Mistakes caused by acting in a different mode than intended. | Make the current mode obvious or remove modes. |
| cognitive offloading (认知卸载) | Moving memory and calculation work from the user to the tool. | Show, remember, and compute for the user. |
| cognitive viscosity (认知黏滞性) | Resistance to making a change; small edits need many steps. | Make common edits one-step; reduce ripple effects. |
| premature commitment (过早承诺) | Forcing a decision before the user has the information. | Allow skipping and reordering; defer irreversible choices. |
| recognition over recall | Show options so users recognise them instead of remembering. | Menus, suggestions, recent items instead of typed commands. |
| mental model | The user's internal picture of how the system works. | Names and structure that match the user's model. |

## Information architecture and navigation

Source: @JaceSpidoodle plus @poteto root (progressive disclosure, information scent) plus @ziwenxu_ Interface group.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| information scent (信息气味) | Cues that tell users whether a link or path leads to what they want. | Specific link labels and previews; no bare 'Click here' or 'More'. |
| information foraging (信息觅食) | Users follow scent like animals foraging, minimising effort per unit of information. | Reduce cost per hop; put high-value information first. |
| progressive disclosure (渐进式披露) | Show only what is needed now; reveal the rest on demand. | Collapse advanced options; step-by-step flows. |
| faceted navigation (分面导航) | Filtering by several independent attributes at once. | Facets with counts and clear active-filter chips. |
| semantic distance (语义距离) | How conceptually far two items are, which should match how far apart they are in the UI. | Group related items; separate unrelated ones. |
| wayfinding | Cues that tell users where they are, where they can go, and how to return. | Breadcrumbs, current-state highlighting, clear back paths. |
| visual hierarchy | Size, weight, colour and spacing signal importance and reading order. | One primary action per view; a clear top-level heading. |
| Gestalt principles | Proximity, similarity, continuity, closure, and common region group elements perceptually. | Group by proximity and common region before adding dividers. |
| Hick's law | Decision time grows with the number and complexity of choices. | Fewer options per decision; split long lists. |

## Visual perception and attention

Source: @JaceSpidoodle.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| change blindness (变化盲视) | People miss changes that occur without a clear signal or during interruption. | Highlight or animate changes so they are noticed. |
| inattentional blindness (无意视盲) | People miss unexpected things when attention is elsewhere. | Put critical messages where attention already is. |
| attention capture (注意力捕获) | Motion, colour and sound pull attention automatically. | Reserve motion and colour for what matters; avoid decorative loops. |
| salience / pop-out effect (凸显效应) | An element that differs strongly from its surroundings is seen first. | Use contrast for the one thing that should stand out. |
| figure–ground (图底关系) | The perceptual separation of an object from its background. | Clear contrast between foreground layers and the background. |
| visual weight (视觉重量) | How strongly an element draws the eye by size, colour, contrast and density. | Balance visual weight across the layout. |
| visual rhythm (视觉节奏) | Repeating spacing and pattern create a predictable reading flow. | A consistent spacing scale and repeating structure. |
| perceptual uniformity (感知均匀性) | Equal numeric steps look like equal visual steps. | Build colour ramps in OKLCH or similar perceptual spaces. |

## Ergonomics

Source: @JaceSpidoodle plus @ziwenxu_.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| Fitts's law (菲茨定律) | Time to reach a target depends on distance and size. | Large targets for frequent actions; screen edges and corners are easy to hit. |
| steering law (导引定律) | Time to move through a constrained path (such as a nested menu) grows with its length and narrowness. | Wider, shorter paths for cascading menus. |

## Typography and visual craft

Source: @JaceSpidoodle.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| optical alignment (光学对齐) | Align by how edges look, not by their bounding boxes. | Nudge icons, quotes and triangles so they look aligned. |
| optical centering (光学居中) | Centre by perceived balance; geometric centre often looks wrong. | Shift play triangles and asymmetric glyphs toward visual centre. |
| optical sizing (光学尺寸) | Letterforms adjust for size: more open and sturdier for small text, finer for display. | Use a font's opsz axis or separate text and display cuts. |
| glyph overshoot (字形超调) | Round letters extend slightly beyond the baseline and cap height so they look the same size as flat ones. | Do not clip round glyphs; keep overshoot when aligning. |
| baseline alignment (基线对齐) | Text of different sizes shares the same baseline. | Align by text baseline, not by box tops, in mixed-size rows. |
| tabular (monospaced) numerals (等宽数字) | Digits of equal width, so columns and counters do not jitter. | font-variant-numeric: tabular-nums for tables, timers, prices. |
| kerning (字偶间距) | Adjusting space between specific letter pairs. | Enable font kerning; check display headings by eye. |

## Accessibility and inclusive design

Source: @JaceSpidoodle plus @ziwenxu_ Interface group.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| Dynamic Type (动态字号) | Apple's user-set text size that apps must scale with. | Layouts that survive the largest accessibility sizes, with no clipping. |
| situational impairment (情境性能力受限) | Temporary limits from context: glare, one free hand, noise. | Design for one-handed, bright-sun, and muted use. |
| motion comfort | Avoiding motion that triggers discomfort; respect prefers-reduced-motion. | Reduced-motion alternatives for parallax, zoom and large transitions. |
| legibility at distance | Text readable at the intended viewing distance and size. | Minimum sizes and contrast checked for the real device. |
| safe area / overscan | Regions guaranteed visible on a given display. | Keep critical UI inside safe areas on notched or TV screens. |
| localization | Adapting language, layout and formats to locale. | Layouts that tolerate longer strings and right-to-left text. |

## AI interaction design

Source: @JaceSpidoodle.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| mixed-initiative interaction (混合主动性交互) | Both user and system can start actions or suggestions, and they coordinate. | Define when the agent may interrupt or suggest and when it waits. |
| adjustable autonomy (可调节自主性) | The user controls how much the system does on its own. | An autonomy setting, such as suggest, confirm-first, or auto. |
| trust calibration (信任校准) | The user's trust matches the system's actual reliability. | Show uncertainty and sources; make verifying cheap. |

## Worked rewrite

Vague: 'make the bottom drawer feel nicer on mobile.'
Rewrite: 'Make the drawer an interruptible spring animation with velocity continuity when the user reverses mid-drag. Use pointer capture so the drag survives leaving the handle, and handle pointercancel by resetting state. Give the handle 44×44 pt touch tolerance. Use scroll snapping to the three detents. Show a skeleton (progressive rendering) while content loads.'
Acceptance: no visual jump when interrupted; drag still works when the finger leaves the handle; reduced-motion users get a fade.
