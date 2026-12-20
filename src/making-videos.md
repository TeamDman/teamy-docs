# Make videos with code

For scene, camera and rig references before choosing a renderer, start with [Modelling for video](modelling-for-video.md).

Revisit these references when reusable video layouts, explanatory motion graphics or precise mathematical animation become useful. They are external options, not adopted Teamy dependencies. Initial references were reviewed on 7 October 2026; later additions are dated below. No local rendering or integration was tested.

| Pressure or purpose | Reference | Suitability and limits |
| --- | --- | --- |
| Generate videos from reusable layouts, React components or data | [Remotion](https://github.com/remotion-dev/remotion) · [documentation](https://www.remotion.dev/docs) | React-based programmatic video composition and rendering. Its README warns of a special license and a company license requirement in some cases; inspect the [license](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md) before reuse. |
| Explain a process with timed vector motion and voice-over | [Motion Canvas](https://github.com/motion-canvas/motion-canvas) · [documentation](https://motion-canvas.io/docs/) | TypeScript generator-based animations with an editor for live preview; aimed at informative vector animation. The repository identifies an MIT license. |
| Author explanatory motion graphics, code diffs or native presentations in Rust | [Psychopomp](https://github.com/kitlangton/psychopomp) · [survey notes](#psychopomp) | Rust scene programs emit JSON scene plans for a wgpu renderer, with video export or interactive presentation. Early prototype; upstream tested on macOS/Metal, source-reviewed only here. |
| Animate mathematical objects and transformations in Python | [Manim Community](https://github.com/ManimCommunity/manim) · [documentation](https://docs.manim.community/en/stable/) | Community-maintained math-animation framework, with its own documentation and ecosystem; MIT licensed. |
| Evaluate GPU rendering for Manim-style Python math and 3D scenes | [ManimGX](https://github.com/academa-labs/manimgx) · [documentation](https://manimgx.academa.ai/) | Typed Python authoring API targeting Manim CE, backed by a Rust/wgpu GPU engine; native video export and browser WebGPU playback. Early 0.1.1 release; a source-reviewed evaluation reference, with no local rendering or integration tested. |
| Study the animation engine used for 3Blue1Brown videos | [Original Manim / ManimGL](https://github.com/3b1b/manim) · [documentation](https://3b1b.github.io/manim/) | Grant Sanderson's Python math-animation engine; MIT licensed. A separate reference for his workflow. |

Manim Community and `3b1b/manim` have diverged APIs, packages and ecosystems. Community examples use `manim`; ManimGL uses `manimgl` and `manimlib`. Follow the selected project's documentation and examples rather than mixing installation or API instructions. Review licenses for both the tool and any fonts, footage, audio or other assets used in a video.

ManimGX was inspected on 11 October 2026 at [commit `7ea9ad5fdd73ac2aa90a10549da15be94b6d0800`](https://github.com/academa-labs/manimgx/blob/7ea9ad5fdd73ac2aa90a10549da15be94b6d0800/README.md). Its [Python package](https://github.com/academa-labs/manimgx/blob/7ea9ad5fdd73ac2aa90a10549da15be94b6d0800/pyproject.toml) requires Python 3.13+, and its [Rust engine](https://github.com/academa-labs/manimgx/blob/7ea9ad5fdd73ac2aa90a10549da15be94b6d0800/rust/engine/Cargo.toml) uses PyO3 bindings and wgpu. The [migration guide](https://github.com/academa-labs/manimgx/blob/7ea9ad5fdd73ac2aa90a10549da15be94b6d0800/docs/content/user-guide/coming-from-manim-ce.md) targets CE's authoring API, not identical behavior or ManimGL compatibility: CE module imports and quality flags differ, timing and updater semantics differ, and LaTeX packages and `\def` do not convert through its Typst typesetting path. Check existing scenes individually before adopting it. The [changelog](https://github.com/academa-labs/manimgx/blob/7ea9ad5fdd73ac2aa90a10549da15be94b6d0800/docs/content/changelog.md) records 0.1.0 and 0.1.1; this is an early release, and the README's speed comparisons are upstream measurements on specific scenes and hardware, not locally verified results. ManimGX's own [source license](https://github.com/academa-labs/manimgx/blob/7ea9ad5fdd73ac2aa90a10549da15be94b6d0800/LICENSE) is MIT, but its [README license section](https://github.com/academa-labs/manimgx/blob/7ea9ad5fdd73ac2aa90a10549da15be94b6d0800/README.md#license) says native wheels include x264 and are GPL-3.0-or-later as a whole; review the bundled-component notices before redistribution.

## Edit for continuity, rhythm and sound

[beegnyc](https://x.com/beegnyc/status/2134363157141582132) describes a 53-second Gethookd edit made with Astra 6.3: individual shots worked better than the flow between them. The author describes learning across cuts and saving a reusable skill; the linked replies do not identify an installable copy or a verified source repository for that skill. The author's [follow-up on iteration](https://x.com/beegnyc/status/2134406567218856265) is a separate reference. These are craft ideas to evaluate, not a tested Teamy pipeline.

The author's [study procedure](https://x.com/beegnyc/status/2134363169317675172) asks a video-capable agent to watch with audio, record unavailable sources, and examine what comes before and after a cut: what the cut accomplishes, what fails without it, when to omit it, and how to recognize the pattern elsewhere. The following condensed notes retain the ideas offline; the linked examples are starting points from the replies, not independently watched or qualified here.

### Pacing and structure

- Compress repeated action while keeping the important object spatially anchored ([example at 0:43](https://www.youtube.com/watch?v=pdLEHfkwgV8&t=43s)); cut before an action finishes so its payoff lands on the beat ([8:49](https://www.youtube.com/watch?v=dhpazqW_OaU&t=529s)).
- Establish a pattern, then break it for a joke ([2:17](https://www.youtube.com/watch?v=D6N_0QChktI&t=137s)). Compare a pause with and without the hold; keep it when it changes meaning ([8:40](https://www.youtube.com/watch?v=o1kDjW1xXSQ&t=520s)).
- Let a feature in one shot motivate the next rather than switching for decoration ([33:21](https://www.youtube.com/watch?v=v12aSIZIXUs&t=2001s)).

### Motion and visual continuity

The [motion reply](https://x.com/beegnyc/status/2134363181422367053) collects these examples:

- Cue where to look before the camera pans ([1:05](https://www.youtube.com/watch?v=FZS0olGLPIw&t=65s)); use a shared shape to link shots ([3:04](https://www.youtube.com/watch?v=CWb6ldBOhNE&t=184s)).
- Match movement speed across the cut, then slow for a title when it needs reading time ([2:52](https://www.youtube.com/watch?v=rLU8DswsFwc&t=172s)). Preserve a trace of the scene through a flash so orientation survives ([4:08](https://www.youtube.com/watch?v=XWalJh17XPQ&t=248s)).
- Align silhouettes in a before/after comparison ([5:16](https://www.youtube.com/watch?v=tsGB-DIwZbo&t=316s)); isolate a focal color by muting its surroundings rather than saturating everything ([3:06](https://www.youtube.com/watch?v=RNwucCAbc-Q&t=186s)).

### Sound across cuts

The [sound reply](https://x.com/beegnyc/status/2134363193455857904) points to practical listening exercises:

- Solo effects and remove ones that fight the action ([9:44](https://www.youtube.com/watch?v=JOm_EqBoW0M&t=584s)); let natural sound carry a beat by dropping the score where appropriate ([4:46](https://www.youtube.com/watch?v=MrDjaN-Fos0&t=286s)).
- Use an audio pulse to connect uneven picture cuts ([12:57](https://www.youtube.com/watch?v=c0YINYT4Ozw&t=777s)); preserve an effect's attack while letting its reverb tail carry over ([6:56](https://www.youtube.com/watch?v=x7DITSVQChM&t=416s)).
- Carry continuous sound across changing camera angles to make the scene feel connected ([10:46](https://www.youtube.com/watch?v=1SzotB2c7m8&t=646s)).

### Launch-video exercises and skills

The [launch examples](https://x.com/beegnyc/status/2134363205405433970) suggest opening with the chore and showing the exact product action ([example](https://x.com/dchernyshuk/status/2132843830336700657)), comparing added texture against legibility ([example](https://x.com/actuallyvetted/status/2068044580822368455)), and repeating a scene wider to reveal new context ([example](https://x.com/actuallyvetted/status/2052724566179610766)). Three further Beech references are linked through the author's original short links: cut between locations on the same gesture ([6:04](https://t.co/PXm1wKsP7g)), keep graphics editable separately from footage ([5:27](https://t.co/sfEqNWuTI2)), and anticipate a milestone then hold the final number ([10:17](https://t.co/5yTQ6P21IH)). The short-link destinations could not be independently resolved in this review.

For a reusable starting point, the public [visual-storytelling skill](https://github.com/TeamDman/skills/blob/ecaa0c6a41ca0d366a932f808da7ca86c6f2489f/.agents/skills/visual-storytelling/SKILL.md) covers narrative beats, pacing, sound and picture-only/audio-only reviews. It is a related Teamy skill, not the author's claimed skill. Our proposed cut-review practice is to keep a short record per transition: source and time, outgoing and incoming action, purpose, an A/B comparison, an exception, and a test on a different scene. Preserve unavailable links as gaps instead of inventing observations. Run a normal, muted and audio-only pass on the final render. These suggestions have not been tested as an automated skill.

For tool capabilities and qualification, see [agentic video editors](agentic-video-editors.md); for scene and camera design, see [modelling for video](modelling-for-video.md). The [Teamy Storytelling environment](https://github.com/TeamDman/teamy-storytelling/blob/main/docs/environment.md) records actual provider availability.

## Psychopomp

[Psychopomp](https://github.com/kitlangton/psychopomp) was reviewed on 18 October 2026 at [commit `3a50a2b`](https://github.com/kitlangton/psychopomp/blob/3a50a2bf1897ddeaa4e5a71df85224107aaf734b/README.md). It is a code-first motion-graphics reference: Rust scene programs write JSON scene plans, then a wgpu renderer exports video through FFmpeg or plays a native interactive presentation. Its examples include animated code diffs, diagrams and charts; the [renderer manifest](https://github.com/kitlangton/psychopomp/blob/3a50a2bf1897ddeaa4e5a71df85224107aaf734b/crates/psychopomp-render/Cargo.toml) supplies implementation evidence.

The README calls it an early prototype tested on macOS with Metal. Rendering requires a recent Rust toolchain, a GPU and FFmpeg with `libx264`; Windows and Linux readiness was not established by this review. Project code is MIT licensed, with separate bundled font and icon notices. Status: surveyed source reference, with no installation, rendering or presentation tests here and no dependency adoption or TeamyStyle requirement.

## Additional storytelling candidates

Reviewed on 22 October 2026. These three candidates are not installed or render-tested by this documentation update. The separate [teamy-storytelling environment guide](https://github.com/TeamDman/teamy-storytelling/blob/main/docs/environment.md) records environment-specific availability; this survey does not imply adoption across projects.

| Candidate | Installation source and runtime | License and qualification boundary |
| --- | --- | --- |
| Remotion | Use the [official setup and rendering documentation](https://www.remotion.dev/docs). React/TypeScript compositions render with Node.js and a supported browser; qualify browser dependencies, fonts, memory and rendering concurrency in the target Linux environment. | Special [Remotion licensing](https://www.remotion.dev/docs/license/pricing), not a blanket permissive license. Eligibility depends on organization size and use; confirm terms before installation/adoption. No paid rendering or license purchase authorized by listing it. |
| Psychopomp | Use the pinned upstream source and prerequisites described above. Keep its Rust/wgpu runtime separate from Python Manim installations; verify a supported GPU backend and FFmpeg/libx264 on the cloud host. | MIT project code with separate font/icon notices. Early macOS/Metal-tested prototype; Linux suitability remains unverified. Optional external narration services require separate credentials, terms and cost approval. |
| p5.js/p5.brush browser-frame pipeline, inspired by PDoomVideo | Independently implement timestamp-addressable scenes, headless-browser frame capture and FFmpeg encoding using reviewed dependencies. [PDoomVideo](https://github.com/JohnHeibel/PDoomVideo) is concrete workflow evidence, not a general-purpose installed renderer. | Its package declares ISC; do not assume that declaration licenses the bundled music, fonts or other third-party assets. Review dependency and asset licenses before reuse. No upstream code or assets copied or executed in this review. |

### PDoomVideo strategy

Source inspected at [commit `fa546a3`](https://github.com/JohnHeibel/PDoomVideo/tree/fa546a38092e75f2b079e6a86d6abc54dd525d17). The [package manifest](https://github.com/JohnHeibel/PDoomVideo/blob/fa546a38092e75f2b079e6a86d6abc54dd525d17/package.json) declares p5 `^2.3.3`, p5.brush `^2.2.3` and puppeteer-core `^25.11.0`; these are dependency ranges, not a claim that arbitrary future versions work. The [studio](https://github.com/JohnHeibel/PDoomVideo/blob/fa546a38092e75f2b079e6a86d6abc54dd525d17/studio.html) assembles shared drawing helpers and chapter scripts into a 1920×1080 canvas and fetches fonts externally.

The [renderer](https://github.com/JohnHeibel/PDoomVideo/blob/fa546a38092e75f2b079e6a86d6abc54dd525d17/render.mjs) calls `renderAt(t)` for selected timestamps. It can produce contact sheets, stills, short clips and parallel, resumable JPEG frame batches, then encode those frames with the bundled song through FFmpeg (H.264/yuv420p plus AAC). Timestamp addressing is useful for reproducible authoring, but cross-platform pixel determinism was not established. The resume check uses file presence and size, so production adaptation needs content/version invalidation rather than assuming old frames match a changed scene.

This is a project-specific pipeline: duration and audio path are fixed, Chrome defaults to a Windows installation and launch flags select D3D11. Linux browser/GPU flags, local licensed fonts, independently supplied audio, frame storage, render memory, cancellation and failure checks need qualification. No resource benchmark or Linux test was performed. Start with a short synthetic scene and a small worker count before scaling. Preserve editable sources only when requested in extras; every successful storytelling delivery still needs the required playable video.
