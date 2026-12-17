# Modelling with CAD

Pick the representation by what must survive an edit. A rigged mesh is a good visual asset; it does not replace a dimensioned part model when hole spacing, fit, or clearance must update predictably.

| Goal | Reference | First check |
| --- | --- | --- |
| Edit constraints and inspect dimensions in a GUI | [FreeCAD](https://www.freecad.org/features/) | Change a mounting-hole distance and rebuild without manually fixing later features. |
| Keep a parametric part in code and exchange solid geometry | [CadQuery](https://cadquery.readthedocs.io/en/stable/intro.html) | Write a small parameterized part, export STEP, and open it independently to check units and dimensions. |
| Build a simple programmable print part out of solids | [OpenSCAD](https://openscad.org/documentation.html) | Change one named clearance parameter and verify the resulting mesh before slicing. |

Keep editable source alongside exchange exports. Use STEP when handing off solid geometry, a mesh export for the slicer or renderer, and a separately checked rig/GLB for animation. None of the listed CAD tools was installed or tested for this chapter.

## OpenPiano

<article class="post-reference" aria-label="OpenPiano reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/xueqiaoxu" aria-label="Joe Xu on X">XU</a> <a href="https://x.com/xueqiaoxu"><strong>Joe Xu</strong> @xueqiaoxu</a></p>
<p><strong>OpenPiano</strong> · <time datetime="2026-12-15">2026-12-15</time></p>
<p>A WebGL piano demo with visible finger-to-key contact. The project plans fingering from MIDI and exposes MCP control. Study the mechanism and timing separately from the render.</p>
<p class="post-reference-stages">NOTE <span aria-hidden="true">→</span> FINGER <span aria-hidden="true">→</span> KEY</p>
<p><a href="https://x.com/xueqiaoxu/status/2132955113333629352">View original post and media on X</a></p>
<p>Code: <a href="https://github.com/qiao/openpiano">OpenPiano</a> (demo implementation).</p>
</article>

[Architecture](https://github.com/qiao/openpiano#architecture) · [demo](https://openpiano.net/). This is a **mechanical visualization**, not a parametric manufacturing model. Use it to study hand/key geometry and the presentation of linked parts. For an actual fit check, start with one key, its pivot, travel, and clearance; validate the scene against a measured part before calling it a CAD reference.

Related: [biological articulation](modelling-biology.md) and [timed rendering](modelling-for-video.md).
