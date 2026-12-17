# Cloth simulation

For a character cape, a fitted garment and a two-layer outfit, the hard cases aren't the same. Start by naming the deliverable: live preview, repeatable bake, or interactive contact. Keep garment pattern and seams, simulation mesh, avatar collision geometry, and render mesh separate. A render seam may need two UV vertices but only one simulation particle.

## Pick a starting point

| Need | Source | What is established |
| --- | --- | --- |
| Inspect a learned deformable solver | [NeDO reference implementation](https://github.com/zhojyu/nedo/tree/7fdfb8c074c44d8257089f992e37cb431ed58933) · [paper](https://zhoujingyu.com/nedo.pdf) · [upstream demo](https://zhoujingyu.com/nedo/) | Neural Deformable Optimizer is a learned iterative solver inside a physical simulation, not a video model. The reference package and paper are separate evidence; the upstream repository also points to [Newton integration work](https://github.com/newton-physics/newton-neural/pull/8), not an assumption about what a Newton release ships. |
| Compare a GPU-native Bevy approach | [nedo_bevy](https://github.com/nixonyh/nedo_bevy/tree/efd8a3cf3aa1532f800dee406e094b2898c725c3) · [WebGPU demo](https://nixonyh.github.io/nedo_bevy/) | The pinned README targets Bevy 0.20, with cloth and collider components and skinned-character support. Check project version and solver/collision coverage before adopting it. |
| Add a small flag or cape to a Bevy scene | [bevy_silk](https://github.com/ManevilleF/bevy_silk) · [collision docs](https://docs.rs/bevy_silk/latest/bevy_silk/#collisions) · [Avian Physics](https://github.com/avianphysics/avian/tree/85e38751db4028363d02c683a8905da41f4edbaf) | Silk supplies the cloth; its opt-in Avian collider bridge is described as experimental. Avian descends from the former `bevy_xpbd` crate and is useful for rigid colliders; that lineage doesn't make Avian a garment solver or a performance proxy for XPBD. |
| Author and bake character clothing | [Humanoit](https://github.com/azakhary/humanoit/blob/main/src/clothing/nedo.js) · [newton-blender](https://github.com/LUKE-hyungjin/newton-blender/tree/c31cf4d58af690e0cce38ffdc420e0f04965d42d) | Humanoit shows pattern welding and a NeDO bake interface. The Blender add-on documents live preview and a worker-based bake. Check backend/platform, model and asset terms individually. |

Status: public source and benchmark review only. No install, adoption, or local simulation benchmark.

## What the XPBD comparison actually says

[XPBD](https://matthias-research.github.io/pages/publications/XPBD.pdf) is extended position-based dynamics, a family of constraint-solving approaches. The [NeDO paper, Figure 27(b)](https://zhoujingyu.com/nedo.pdf) reports **0.5 mm vs 57 mm after five iterations** for NeDO and its XPBD baseline on a hanging beam with a 100:1 density ratio. That measures distance from a converged solution at a fixed iteration count, **not seconds per cloth frame**. Its cloth wall-clock convergence plots compare against other methods including VBD and Newton.

[xar's same-walk, same-fabric runway comparison](https://x.com/XAFODIAN/status/2129835044369846732), also [quoted by NeDO's authors](https://zhoujingyu.com/nedo/), compares the maker's GPU XPBD and a NeDO pass visually; no independently verified timings or public repo for that exact runway comparison were found. For measured workflow context, [the Blender integration's bake results](https://github.com/LUKE-hyungjin/newton-blender/blob/c31cf4d58af690e0cce38ffdc420e0f04965d42d/bench/compare_blender_cloth/RESULTS.md) include cases in both directions. On the reported M3 Pro a simple drape took 6 s in Blender Cloth vs 11 s with NeDO; a denser sheet took 46–48 s vs 21 s. That is **Blender Cloth versus NeDO**, not a direct benchmark of Avian or XPBD.

## Posts and related code

| Public post | Verified sources and relationship |
| --- | --- |
| [Anka He Chen: NeDO release](https://x.com/AnkaHeChen/status/2129458926328639587) | [Standalone implementation](https://github.com/zhojyu/nedo) (links back to the post); [Newton Neural](https://github.com/newton-physics/newton-neural) and [SolverNeDO PR](https://github.com/newton-physics/newton-neural/pull/8) (related integration). |
| [Avetis: Humanoit announcement](https://x.com/azakhary/status/2133222828396724334) | [Humanoit](https://github.com/azakhary/humanoit) (editor); [NeDO](https://github.com/zhojyu/nedo) (cloth solver prior art used in its [bake integration](https://github.com/azakhary/humanoit/blob/main/src/clothing/nedo.js)). |
| [xar: Phantom Runway's GPU XPBD vs NeDO](https://x.com/XAFODIAN/status/2129835044369846732) | [NeDO](https://github.com/zhojyu/nedo) (linked research lineage, not runway source); exact demo repository not verified. |
| [RenderRider: flag demo](https://x.com/RiderRender/status/2129670473327825131) | The repo link in the [project's repost collection](https://zhoujingyu.com/nedo/) resolves to [upstream NeDO](https://github.com/zhojyu/nedo), not a published flag scene. |
| [Scott: web integration](https://x.com/scottstts/status/2130085353239261390) | [NeDO-Web-Sim](https://github.com/scottstts/NeDO-Web-Sim/tree/574f9d99c3f1283480f7e383a054dbe2345ba957) (WebGPU port listed by the NeDO authors); [NeDO](https://github.com/zhojyu/nedo) (upstream). |
| [Luke Lee: Blender integration](https://x.com/hyungjin_luke/status/2129949712304468219) | [newton-blender](https://github.com/LUKE-hyungjin/newton-blender) (add-on); [NeDO-Metal](https://github.com/eDeveloperOZ/NeDO-Metal) and [NeDO](https://github.com/zhojyu/nedo) (documented backend options). |

## First comparison for Cursor Hero or a video

Use one pinned cape moving past a simple collider, then repeat with two overlapping layers. Fix meshes, units, motion, materials and time step. Record hardware, backend, substeps, iterations, cold startup, warm simulation time and render time separately. Compare maximum stretch, noticeable intersections, missed contacts, drift and failure to complete before claiming a speedup. A small and stable cape can be a better first runtime result than a more accurate bake.

See [Modelling biology](modelling-biology.md) for body and pose sources, [CAD](modelling-cad.md) for rigid geometry, and [Modelling for video](modelling-for-video.md) for frame timing and offline embeds.
