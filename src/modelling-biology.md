# Modelling biology

Use this page to choose what needs to be anatomically accurate, what needs to move plausibly, and what just needs to read clearly on screen. These are references, not adopted dependencies.

- **Anatomy** describes structure and shape. [MS-Human-700](https://github.com/LNSGroup/MS-Human-700/blob/2d686957aefd5739cf4d2859a6acfd94c8f84400/README.md) is a MuJoCo musculoskeletal source reference, with distinct whole-body and arm/hand models. See the [earlier review](ui-frameworks.md#cursor-hero-v2-modeling-references) for the related, still-unverified X reference.
- **Articulation** describes how that structure poses. [Humanoit](https://github.com/azakhary/humanoit#save-and-export) documents posed and neutral rigged GLB exports. Review the [asset-specific licenses](https://github.com/azakhary/humanoit/blob/main/LICENSES.md) before reusing a mesh or rig.
- **Simulation** describes how motion evolves under forces and constraints. A convincing silhouette is not proof of a correct gait, contact force, or muscle model.

## Cursor Hero v2

[Cursor Hero source at `9ba3be8`](https://github.com/TeamDman/Cursor-Hero/tree/9ba3be8c66d468f0d3e54da5e6b1b4cd0e7718e5) is the verified committed base of the v2 work on 16 December 2026, not a published snapshot of the uncommitted revamp.

Start with one hand pressing one key. Feed the same synthetic press and release through replay and live-style event delivery. Two streams with the same prefix must have identical early poses; key repeat must not add a strike; reset must release the pose. A keyboard event identifies the key, not which finger the person used. [OpenPiano](modelling-cad.md#openpiano) is a contact and presentation reference, but its score-wide planner can look ahead. Live typing cannot.

Read [Who gets to move the hand?](typed-skeletons-and-partial-borrows.md) for the typed-rig, Bevy, partial-borrow, and disclosure design note.

## Anatomy and motion references

<article class="post-reference" aria-label="GNM Body parametric human model reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/soyposmoderno" aria-label="Iker J. de los Mozos on X">IM</a> <a href="https://x.com/soyposmoderno"><strong>Iker J. de los Mozos</strong> @soyposmoderno</a></p>
<p><strong>GNM Body: a generative anthropometric model of the human body</strong> · <time datetime="2026-12-21">2026-12-21</time></p>
<p>Google's GNM Body preview combines a unified mesh of the body, head and hands with separate skeletal proportions, soft-tissue identity, facial expression and articulated pose. The announcement highlights 61 skeletal parameters and 100 body-shape modes; the <a href="https://github.com/google/GNM/blob/69a73d4e70c0daacdb2af9e71cc8e52260868781/gnm/shape/README_BODY.md">model specification</a> describes 352 total identity dimensions (including face, teeth, hands and eyes), 383 facial-expression dimensions, 64 control joints and an 88-joint deformation rig with procedural twist helpers and skin weights. GNM Head expression coefficients transfer directly; standalone Head identity coefficients do not.</p>
<p class="post-reference-stages">SHAPE <span aria-hidden="true">→</span> ARTICULATE <span aria-hidden="true">→</span> DEFORM</p>
<p>Use it as a reference for separating a typed skeleton from shape parameters and deformation. The preview is a differentiable parametric geometry model, not a muscle or physics simulation. It omits trained pose correctives, so extreme bends may still lose volume or self-intersect. The project documents NumPy, JAX, PyTorch and TensorFlow backends under Apache 2.0; no local run or Bevy integration has been verified here.</p>
<p><a href="https://x.com/soyposmoderno/status/2135144685878624365">View the original announcement on X</a> · <a href="https://google.github.io/GNM/body/">project page and demos</a>.</p>
<p>Code: <a href="https://github.com/google/GNM">Google GNM ecosystem</a> · <a href="https://github.com/google/GNM/blob/69a73d4e70c0daacdb2af9e71cc8e52260868781/gnm/shape/README_BODY.md">pinned Body guide</a>.</p>
</article>

<article class="post-reference" aria-label="Humanoit reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/azakhary" aria-label="Avetis Zakharyan on X">AZ</a> <a href="https://x.com/azakhary"><strong>Avetis Zakharyan</strong> @azakhary</a></p>
<p><strong>Humanoit</strong> · <time datetime="2026-12-16">2026-12-16</time></p>
<p>A browser character editor with articulated hands, body and face controls, and cloth simulation. Use it as a rigging and authoring reference, not a validated biomechanical model.</p>
<p class="post-reference-stages">RIG <span aria-hidden="true">→</span> POSE <span aria-hidden="true">→</span> DEFORM</p>
<p><a href="https://x.com/azakhary/status/2133222828396724334">View original post and media on X</a></p>
<p>Code: <a href="https://github.com/azakhary/humanoit">Humanoit editor</a> · <a href="https://github.com/zhojyu/nedo">NeDO solver</a> · <a href="cloth-simulation.html#posts-and-related-code">cloth source map</a>.</p>
</article>

<article class="post-reference" aria-label="SAM 3D Body dance reconstruction reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/hiwise_aigc" aria-label="启明破晓 on X">HI</a> <a href="https://x.com/hiwise_aigc"><strong>启明破晓</strong> @hiwise_aigc</a></p>
<p><strong>From dance footage to an animated human mesh</strong> · <time datetime="2026-12-19">2026-12-19</time></p>
<p>The demo compares the source video, a capsule puppet driven by 133 pose keypoints, and a full-body mesh brought into Blender as a PC2 vertex cache. Use it to compare what a keypoint rig and a reconstructed surface preserve, especially in fingers and torso twists. The author reports running the workflow locally on an 8 GB RTX 5060; that result was not reproduced here. A vertex cache stores animated geometry, not an editable Blender armature. Meta’s separate <a href="https://github.com/facebookresearch/MHR/blob/eaa6b64da221e15cded4d0141bd85870beb5969d/tools/mhr_export/README.md">MHR glTF exporter</a> takes MHR parameters, not a PC2 cache, and writes an animated skinned GLB without MHR’s pose correctives.</p>
<p class="post-reference-stages">TRACK <span aria-hidden="true">→</span> RECONSTRUCT <span aria-hidden="true">→</span> RENDER</p>
<p><a href="https://x.com/hiwise_aigc/status/2134214393319539167">View original post and comparison on X</a></p>
<p>Upstream code: <a href="https://github.com/facebookresearch/sam-3d-body">SAM 3D Body</a> (mesh recovery), <a href="https://github.com/facebookresearch/MHR">Momentum Human Rig</a> (body model), and <a href="https://github.com/Tau-J/rtmlib">rtmlib</a> (keypoint extraction for the capsule version). No separate public repo for the author's Blender and PC2 pipeline was verified.</p>
</article>

<article class="post-reference" aria-label="Kimodo text-to-motion reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/Stefan_3D_AI" aria-label="Stefan on X">ST</a> <a href="https://x.com/Stefan_3D_AI"><strong>Stefan</strong> @Stefan_3D_AI</a></p>
<p><strong>Kimodo with a smaller text encoder</strong> · <time datetime="2026-12-20">2026-12-20</time></p>
<p>The community adapter replaces the Llama 3 8B text encoder with Qwen3-Embedding-0.6B and a 67 MB adapter while keeping NVIDIA’s Kimodo motion model frozen. Its tools generate a reusable motion clip and retarget it onto an already-rigged GLB. This is prior art for generating character animation, not for recovering anatomy, rigging a mesh, or simulating biomechanics.</p>
<p class="post-reference-stages">PROMPT <span aria-hidden="true">→</span> GENERATE MOTION <span aria-hidden="true">→</span> RETARGET</p>
<p>The adapter repository reports about 2.43 GB of VRAM for the encoder and motion model at its default precision, and 0.85 GB with both quantized to 4-bit. Those are author-reported figures, not a reproduced benchmark or a memory budget for the full animation pipeline.</p>
<p><a href="https://x.com/Stefan_3D_AI/status/2134698401338098055">View the original post and demo on X</a></p>
<p>Code: <a href="https://github.com/ubaada/kimodo-qwen-adapter">Qwen adapter, benchmarks, and GLB retargeting</a> · <a href="https://github.com/nv-tlabs/kimodo">upstream NVIDIA Kimodo</a>.</p>
</article>

<article class="post-reference" aria-label="Articulated figure in motion reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/JunjunAi123" aria-label="AIGC左君 on X">JU</a> <a href="https://x.com/JunjunAi123"><strong>AIGC左君</strong> @JunjunAi123</a></p>
<p><strong>Articulated figure in motion</strong> · <time datetime="2026-12-14">2026-12-14</time></p>
<p>A clip of an articulated, neutral grey figure. Useful for studying how the shoulder, elbow and wrist read in motion; the production method and asset provenance are not established by the post.</p>
<p class="post-reference-stages">SHOULDER <span aria-hidden="true">→</span> ELBOW <span aria-hidden="true">→</span> WRIST</p>
<p><a href="https://x.com/JunjunAi123/status/2132674003605336312">View original post and media on X</a></p>
<p>No public implementation repo verified for this clip.</p>
</article>

<article class="post-reference" aria-label="Simulated cheetah gait reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/shinboson" aria-label="Shin Megami Boson on X">SH</a> <a href="https://x.com/shinboson"><strong>Shin Megami Boson</strong> @shinboson</a></p>
<p><strong>Simulated cheetah gait</strong> · <time datetime="2026-10-12">2026-10-12</time></p>
<p>A physics-driven cheetah animation. The author calls out that the demonstrated gait is transverse rather than rotary: a visually convincing result can still model the wrong motion.</p>
<p class="post-reference-stages">SIMULATE <span aria-hidden="true">→</span> RENDER <span aria-hidden="true">→</span> COMPARE</p>
<p><a href="https://x.com/shinboson/status/2109695482050351218">View original post and media on X</a></p>
<p>See the <a href="https://x.com/shinboson/status/2097054377026424980">earlier cheetah progress post</a> quoted in the announcement. No public implementation repo verified for the gait demo.</p>
</article>

<article class="post-reference" aria-label="Rabbit motion reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/DailyRabbitFeed" aria-label="DailyRabbitFeed on X">DR</a> <a href="https://x.com/DailyRabbitFeed">@DailyRabbitFeed</a></p>
<p><strong>Rabbit motion study</strong> · Candidate reference</p>
<p>When reviewing the <a href="https://x.com/DailyRabbitFeed/status/2138971877619925477">original post on X</a>, check whether the paws and spine are visible together. If so, compare the timing of hind paw contact with the bend of the back.</p>
<p>The post and replies remain unverified. No public source repository was confirmed.</p>
</article>

See [Cloth simulation](cloth-simulation.md) for garments and solver comparisons. See [Making Mira](modelling-for-video.md#reference-demos) for documenting iterative character work, [CAD](modelling-cad.md) for rigid parts and fit, and [the video chapter](modelling-for-video.md) for separating simulation from presentation.

## Creature motion study

[Shin Megami Boson's September announcement](https://x.com/shinboson/status/2096390580594995519) links directly to [Lystrosaurus in Motion](https://lystrosaurus-motion-study.pages.dev/), with an [interactive 3D viewer](https://lystrosaurus-motion-study.pages.dev/#viewer). The project shows how to present a generated reconstruction, motion reference, tracked surface, inferred rig and rendered result as separate artifacts. The public site also includes a [cheetah study](https://lystrosaurus-motion-study.pages.dev/cheetah). Treat it as related visual and workflow prior art, not proof that it is the code behind the separate cheetah-gait post. The site's reconstruction and fit checks are not validation of extinct-animal motion. No public source repo for the study was verified.

## Evaluate expensive simulation candidates

[Shin Megami Boson's December post](https://x.com/shinboson/status/2127855341979230352) points directly to [EpistemicEvolution](https://github.com/ShinMegamiBoson/epistemicevolution/tree/2fef090c00df9807c09b58d2e438674c69dd0fb0). It is separate optimization prior art, not the anatomy, rig, or gait simulator. Its documented approach uses inexpensive proxy evaluations to decide which candidates justify a full run. For a future gait or cloth search, keep reference motion separate from fitting data, occasionally fully evaluate rejected candidates, and measure wall-clock cost and false rejections. Upstream benchmark claims were not reproduced here.
