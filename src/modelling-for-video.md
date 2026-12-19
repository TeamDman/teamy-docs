# Modelling for video

Choose what the audience needs to see before choosing how much to simulate. Keep scene state, animation time, camera and render/export as separate inputs. A useful first render is a two-second shot that resolves one idea: a fingertip reaching a key, or a gait shown beside its skeletal pose.

[Make videos with code](making-videos.md) compares authoring and render pipelines and collects [editing craft](making-videos.md#edit-for-continuity-rhythm-and-sound). [Agentic video editors](agentic-video-editors.md) compares footage-editing and code-composition workflows. [teamy-storytelling](https://github.com/TeamDman/teamy-storytelling/blob/main/docs/environment.md) records the saved environment, provider smoke tests, and Motion Canvas reference checkout. Use that environment guide for actual rendering; this page is a design and reference index.

A [CAD](modelling-cad.md) export can supply rigid geometry, and a [biological model](modelling-biology.md) can supply poses or simulation state. For garments, see [cloth simulation](cloth-simulation.md) and decide whether the shot needs a live solver or a baked sequence. Preserve those sources separately from the camera, narration and final video. For a reproducible shot, save source revision, scene inputs, timebase and camera before exporting frames.

## Reference demos

<article class="post-reference" aria-label="Making Mira reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/daradoescode" aria-label="Dara A. on X">DA</a> <a href="https://x.com/daradoescode"><strong>Dara A.</strong> @daradoescode</a></p>
<p><strong>Making Mira</strong> · <time datetime="2026-12-15">2026-12-15</time></p>
<p>A browser character demo presented through sculpt, rig and motion views. The author describes three days of iterative feedback. A reference for showing revisions, not a performance benchmark.</p>
<p class="post-reference-stages">SCULPT <span aria-hidden="true">→</span> RIG <span aria-hidden="true">→</span> MOTION</p>
<p><a href="https://x.com/daradoescode/status/2132957017853829165">View original post and media on X</a></p>
<p>No public implementation repo verified for this demo.</p>
</article>

[OpenPiano](modelling-cad.md#openpiano) is a good example of a timed event becoming visible contact. [The cheetah gait clip](modelling-biology.md#anatomy-and-motion-references) is good prior art for showing the structure behind the motion; the visual result and the motion's correctness are separate.

[Lystrosaurus in Motion](modelling-biology.md#creature-motion-study) is a useful production breakdown: it keeps the reference frames, tracking, mesh and final render inspectable instead of presenting one opaque clip.

## From reference image to a mesh

[Hunyuan 3D Pro v3.1 on fal](https://fal.ai/models/fal-ai/hunyuan-3d/v3.1/pro/image-to-3d/api) is a hosted image-to-mesh option for blocking out an asset. The API accepts a front-view image and optional additional views, and returns a GLB. It does not establish a usable rig or accurate motion. For an animated shot, inspect silhouette and topology first, then check deformation on one joint or pose before committing to the asset. API documentation reviewed; no generation test or adoption.

## Preserve post references offline

Teamy Docs uses [mdBook 0.5.4's standard HTML renderer](https://github.com/rust-lang/mdBook/blob/v0.5.4/guide/src/format/configuration/renderers.md). The book already registers a local stylesheet in `[output.html].additional-css`. It has no custom theme, preprocessor, or widget script configured.

| Layer | What works | Limit |
| --- | --- | --- |
| Original link + offline card | Normal Markdown links and raw HTML for attributed cards; local CSS for styling. Local SVG diagrams, images, or HTML media you have permission to publish can live alongside the book. | Cards use summary text and initials instead of copying avatars, screenshots, or X media. Relative local files work offline; remote embeds do not. |
| A richer page | HTML controls such as `details`, local media players, or `additional-js` for optional interactivity. A custom `theme/` can override the HTML shell and theme assets. | Extra JavaScript set in `additional-js` loads book-wide. A collapsed `details` does not stop a nested script or iframe from loading. An iframe needs permission from the embedded host; mdBook can't override it. |
| Reusable authoring | A [preprocessor](https://github.com/rust-lang/mdBook/blob/v0.5.4/guide/src/format/configuration/preprocessors.md) can turn one local, reviewed post record into the same HTML card on multiple chapters at build time. | A preprocessor is code that runs on the build machine. Pin it and keep the build offline; prefer reviewed inputs over fetching X during a build. No preprocessor is installed for the current book. |
| Official X embed | [X Publish](https://publish.x.com/) provides markup and a remotely loaded widget script; [X's guide](https://help.x.com/en/using-x/how-to-embed-a-post) describes fallback text. | Needs network and browser permission to reach the provider. Content may change or disappear. If added, use a clearly labelled click-to-load action or a separate online-only page, never an automatic widget on these chapters. |

Our default is **link + static card + verified related repo links**. Follow the [repository capture rules](https://github.com/TeamDman/teamy-docs/blob/main/AGENTS.md#capture-x-references-with-their-sources) for author, post ID, evidence and one-to-many associations. Don't add screenshots of posts or their media. Don't commit copies of third-party video, private archives, or signed-in UI. Prefer a link over a large binary; for separate rights-cleared assets, consider a compressed copy or a release asset instead of putting raw video in Git history.
