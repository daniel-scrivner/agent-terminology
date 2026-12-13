# Game feel, interaction feel, motion, rendering and polish terms

Source posts: @ziwenxu_ (Dec 4, 2026 MT, game-dev list, 309 terms in 17 groups) and @poteto root (Dec 2, 2026 MT: coyote time, hitstop, impact frame). Selected, not exhaustive: the full lists are on the Page.
Borrowable by non-game builders: input forgiveness, impact feedback, easing and weight, perceived latency, frame pacing, and polish and QA terms apply to any interactive product. Rendering and audio sections matter mainly for 3D, video and game work.
Legend: † = informal or community term; the definition is inferred, confirm before relying on it. Definitions are paraphrased from standard usage, not quoted from the posts. Term lists come from Daniel's X bookmarks (see the guide: https://danielscrivner.cv/writing/agent-terminology).

## Contents
- Input forgiveness
- Movement, weight and motion
- Impact and feedback (juice)
- Camera and animation feel
- Responsiveness (shared with UI)
- Performance and frame feel
- Rendering: light, shadow, materials, camera
- Audio
- Fun, motivation and onboarding
- Production and quality
- Worked rewrite

## Input forgiveness

Source: @ziwenxu_ Game feel group; coyote time is also in the @poteto root post.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| coyote time | A short grace window after leaving a ledge during which a jump still works. | Add a grace window of roughly 0.1 s (tune by playtest) for jumps after leaving ground. |
| jump buffering | A jump pressed slightly before landing is remembered and fires on landing. | Buffer the press for a short window. |
| input buffering | Any early input is held and executed when the action becomes available. | Buffer attacks, dodges and UI taps during animations. |
| corner correction | The character is nudged around a corner it barely clips. | Slide the player past small head or foot clips. |
| ledge forgiveness | Generous grab or landing at platform edges. | Wider effective ledge grab box than the visuals. |
| aim assist / magnetism | Gentle help pulling aim toward targets, mostly on controllers. | Slow-down or snap near targets, with a tuning slider. |
| input dead zones / response curves | Ignore tiny stick drift; shape how input maps to output. | Dead zone plus a curve per axis; expose sensitivity. |

## Movement, weight and motion

Source: @ziwenxu_ Game feel group.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| acceleration curves | How quickly speed builds from input. | Separate ramp-up curve per movement type. |
| deceleration / friction curves | How quickly speed drops without input. | Distinct ground and air friction. |
| air control | How much steering is allowed mid-air. | A tunable air-control factor, lower than ground control. |
| variable jump height | Hold longer to jump higher. | Cut upward velocity when the button is released. |
| apex hang / gravity modulation | Reduced gravity near the top of a jump. | Lower gravity within a velocity window at the apex. |
| fast fall | Stronger gravity on the way down for a crisp arc. | Higher fall gravity than rise gravity. |
| momentum preservation | Speed carries through state changes (landing, turning, hits). | Do not zero velocity on landing or state change. |
| weight / heft | Perceived mass from timing, acceleration and feedback. | Slower ramp, stronger impact feedback for heavy things. |
| turn rate / sensitivity curves | Limit and shape how fast aim or heading can change. | A speed-dependent turn rate and a per-device sensitivity curve. |
| step-up / step offset, slope handling | Walking over small steps and slopes without snagging. | Step height and max slope angle in the controller. |
| easing curves | Functions shaping progress over time. | Ease-out for entering, ease-in for leaving; avoid linear for UI motion. |
| squash and stretch | Deform an object to show weight and speed while keeping volume. | Slight squash on landing and stretch on fast motion. |

## Impact and feedback (juice)

Source: @ziwenxu_ Game feel group; hitstop and impact frame also in @poteto root.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| hitstop | A brief freeze or slowdown on impact that sells the hit. | A 2–6 frame pause on hit, scaled by attack strength. |
| impact frame | A single exaggerated frame at the moment of impact. | One stylised frame at contact. |
| screen shake / trauma | Camera shake driven by an accumulating 'trauma' value that decays. | Trauma-based shake with a cap and a reduced-motion setting. |
| juice | The layered polish of feedback that makes actions feel good. | Particles, sound and scale pops on key actions. |
| feedback layering | Sound, visual and haptic cues combined for one event. | At least two channels per important event. |
| haptics / rumble, adaptive triggers | Vibration and resistive trigger feedback. | Distinct haptic patterns per event class. |
| readability / telegraphing | Make dangers and actions clear before they land. | A clear wind-up before an enemy attack. |

## Camera and animation feel

Source: @ziwenxu_ Game feel group.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| camera lead / look-ahead | The camera moves ahead of the subject's direction. | Look-ahead proportional to velocity. |
| camera damping / smoothing | Smooth camera follow to avoid jitter. | Critically damped follow with a dead zone. |
| animation principles (anticipation, follow-through, overshoot) | Classic animation principles that sell motion. | A brief wind-up and a settle on key actions. |
| animation cancelling | Interrupting an animation for a new action. | Cancel windows defined per animation. |
| root motion | Movement driven by the animation itself. | Root motion for attacks; code-driven for locomotion. |
| motion matching | Choose animation clips by matching the character's current motion to a database. | Motion matching for locomotion variety. |
| inverse kinematics (IK) / foot planting | Solve limb positions so feet stay planted on terrain. | Foot IK on uneven ground. |
| procedural animation, ragdoll / active ragdoll | Code-driven animation and physics-driven bodies. | Active ragdoll for hit reactions. |

## Responsiveness (shared with UI)

Source: @ziwenxu_ Responsiveness group plus @poteto root.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| perceived latency | Felt delay, not just measured delay. | Respond within one frame to input visually. |
| optimistic UI | Show the likely result before confirmation. | Apply locally and reconcile. |
| graceful degradation, progressive enhancement | Reduced but working behaviour on failure or on weaker devices. | Quality tiers and defined fallbacks. |
| skeleton screens / placeholders | Layout-shaped placeholders while loading. | Skeletons that match final layout. |
| debounce / throttle | Limit how often rapid events trigger work. | Debounce search input; throttle scroll handlers. |
| prefetching | Load likely-next data early. | Prefetch on hover intent or likely navigation. |
| loading masking | Hide loads inside corridors, elevators, fades. | Mask level or route loads with a transition. |

## Performance and frame feel

Source: @ziwenxu_ Performance group.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| frame budget | Milliseconds available per frame (16.7 ms at 60 fps). | A budget per system and a profile against it. |
| frame pacing | Even delivery of frames; uneven pacing feels like stutter at high FPS. | Measure frame-time variance, not only FPS. |
| percentile frame times (p99 / 1% lows) | The slowest frames, which players feel. | Report p99 and 1% lows with the average. |
| hitches / stutter | Occasional long frames. | Find causes: shader compile, GC, streaming, loading. |
| CPU-bound vs GPU-bound | Which processor limits frame time. | Identify the bottleneck before optimising. |
| draw calls, state changes, instancing / batching | Commands submitted per frame and ways to reduce them. | Instance repeated meshes; batch by material. |
| LOD / HLOD / impostors | Cheaper stand-ins for distant objects. | LOD chains and distance thresholds. |
| culling (frustum, occlusion, distance) | Skip drawing what cannot be seen. | Enable occlusion and distance culling. |
| streaming | Load assets progressively. | Budgeted streaming with priorities. |
| shader precompilation / pipeline cache | Compile shaders ahead to avoid first-use hitches. | Warm-up pass and a pipeline cache. |
| dynamic resolution / upscaling | Vary render resolution to hold frame rate. | Dynamic resolution with temporal upscaling. |
| time slicing / amortization | Spread work over frames. | Slice heavy updates across frames. |
| thermal throttling | Hardware lowers speed when hot. | Test sustained performance, not only peak. |

## Rendering: light, shadow, materials, camera

Source: @ziwenxu_ Light, Shadows, Materials, Reflections, Sky, Camera and Geometry groups (selected). Use when briefing graphics or video work.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| PBR (physically based rendering) | Materials defined by physical properties (albedo, roughness, metalness) so they look right under any light. | Roughness/metalness workflow with linear colour. |
| linear colour space | Do lighting math in linear values and convert to sRGB for display. | Linear workflow end to end. |
| HDR rendering, tone mapping (ACES / AgX) | Render beyond display range, then compress to it with a chosen curve. | Pick and document a tone-mapping curve. |
| global illumination (GI) | Indirect bounced light. | A GI method suited to the budget: baked, probes, or ray traced. |
| path tracing / ray tracing | Light simulation by tracing rays through the scene. | Ray-traced shadows, reflections or GI where the budget allows. |
| DDGI, light probes, reflection probes | Probe grids that capture diffuse light or reflections. | Probe placement and update rate. |
| ReSTIR | Resampling that makes many-light and GI sampling efficient in real time. | ReSTIR for scenes with many lights. |
| shadow maps (cascaded, virtual) | Depth maps for shadows; cascades cover near to far. | Cascade splits tuned to the camera range. |
| shadow bias / acne / peter-panning | Artifacts from shadow depth error: self-shadowing speckle and detached shadows. | Tune bias and normal offset. |
| ambient occlusion (SSAO / GTAO / RTAO) | Darkening in creases where ambient light is blocked. | GTAO or RTAO with a radius matched to the scene. |
| SSR / ray-traced / hybrid reflections | Screen-space reflections fail off-screen; hybrids fall back to probes or rays. | Hybrid reflections with a probe fallback. |
| BRDF, GGX, Fresnel | The reflectance model, its microfacet distribution, and the angle-dependent reflection. | Standard GGX BRDF with energy compensation. |
| normal / parallax / displacement mapping | Fake or real surface detail on geometry. | Normal map first; displacement only where silhouettes matter. |
| subsurface scattering, translucency | Light passing through skin, leaves, wax. | SSS profile for skin and foliage. |
| volumetric fog / god rays | Light scattering through air. | Froxel volumetric fog. |
| depth of field, motion blur, bloom, vignetting, film grain, chromatic aberration | Camera and lens effects. | Subtle, physically motivated settings; toggles for comfort. |
| TAA / temporal upscaling | Anti-aliasing and resolution gain from accumulating frames via motion vectors. | TAA with good motion vectors. |
| ghosting, disocclusion, motion vectors | Temporal artifacts: trails; newly revealed pixels with no history; per-pixel movement data. | Fix motion vectors, then history rejection. |
| denoising (SVGF / a-trous) | Filtering noisy ray-traced results. | Denoiser tuned per signal. |
| virtualized geometry / meshlets | Cluster-based geometry streaming and culling. | Meshlet pipeline for dense assets. |

## Audio

Source: @ziwenxu_ Audio group.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| spatial audio / HRTF | Positional sound using a head-related transfer function. | Binaural spatialisation for headphones. |
| occlusion / obstruction | Muffling sound blocked by geometry, fully or partly. | Raycast-based low-pass filtering. |
| reverb zones / convolution reverb | Room acoustics by zone or recorded impulse. | Per-space reverb. |
| Doppler effect | Pitch shift from relative motion. | Doppler on fast movers. |
| ambience beds | Continuous background layers. | Layered looping beds per location. |
| randomized variation (pitch, volume) | Slight randomness to avoid repetition. | Round-robin and pitch variance for frequent sounds. |
| audio LOD, sound priority / voice limiting | Fewer or cheaper voices when far or crowded. | A voice cap with priority. |
| adaptive / dynamic music | Music that responds to game state. | Stem-based music layers keyed to state. |

## Fun, motivation and onboarding

Source: @ziwenxu_ Fun and motivation group (selected). Useful for product engagement design.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| core loop / meta loop | The repeated moment-to-moment cycle, and the longer progression around it. | Diagram both loops before adding features. |
| flow | A state of balanced challenge and skill. | Difficulty that ramps with player skill. |
| difficulty curve / pacing, mastery curve | How challenge and skill growth change over time. | A written difficulty curve with checkpoints. |
| onboarding / FTUE, teach by doing | First-time experience; teaching through play rather than text. | Teach each mechanic in a safe first encounter. |
| meaningful choice, player agency | Choices with real, visible consequences. | Remove choices with no effect. |
| affordance, signifiers | What an object allows and the cues that show it. | Visible cues for every interactive object. |
| variable reward | Unpredictable rewards that strongly drive repeat behaviour. | Use with care; check it serves the user, not only engagement. |

## Production and quality

Source: @ziwenxu_ Production and quality group.

| Term | Meaning | Ask the agent for |
| --- | --- | --- |
| kill switches / feature flags | Turn features off at runtime. | A flag per risky feature. |
| A/B captures, blind review | Compare variants side by side and judge without knowing which is which. | Capture before/after and review blind. |
| reference matching, look development | Match a visual target (photo or reference); iterate the look. | Reference images and a comparison view. |
| telemetry / heatmaps, playtesting | Measure real behaviour and observe real users. | Instrument key events; run a playtest. |
| bisecting regressions, visual regression testing | Find the breaking change; detect unintended visual diffs. | Screenshot diffs in CI; git bisect. |

## Worked rewrite

Vague: 'make the jump feel better.'
Rewrite: 'Add coyote time (about 0.1 s) and jump buffering (about 0.1 s). Make jump height variable by cutting upward velocity on release. Add apex hang with reduced gravity near the top and a higher fall gravity. Add small corner correction at head level. Add a 3-frame hitstop on landing from a high fall, and a light squash.'
Acceptance: a jump pressed 80 ms early still fires on landing; a jump pressed 80 ms after leaving a ledge still works; values live in one tuning struct for playtest adjustment.
