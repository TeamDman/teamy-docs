# Modelling for video

Choose what the audience needs to see before choosing how much to simulate. Keep scene state, animation time, camera and render/export as separate inputs. A useful first render is a two-second shot that resolves one idea: a fingertip reaching a key, or a gait shown beside its skeletal pose.

[Make videos with code](making-videos.md) compares authoring and render pipelines. [teamy-storytelling](https://github.com/TeamDman/teamy-storytelling/blob/main/docs/environment.md) records the saved environment, provider smoke tests, and Motion Canvas reference checkout. Use that environment guide for actual rendering; this page is a design and reference index.

A [CAD](modelling-cad.md) export can supply rigid geometry, and a [biological model](modelling-biology.md) can supply poses or simulation state. Preserve those sources separately from the camera, narration and final video. For a reproducible shot, save source revision, scene inputs, timebase and camera before exporting frames.

## Reference demos

<article class="post-reference" aria-label="Making Mira reference">
<p class="post-reference-byline"><a class="post-reference-avatar" href="https://x.com/daradoescode" aria-label="Dara A. on X">DA</a> <a href="https://x.com/daradoescode"><strong>Dara A.</strong> @daradoescode</a></p>
<p><strong>Making Mira</strong> · <time datetime="2026-12-15">2026-12-15</time></p>
<p>A browser character demo presented through sculpt, rig and motion views. The author describes three days of iterative feedback. A reference for showing revisions, not a performance benchmark.</p>
<p class="post-reference-stages">SCULPT <span aria-hidden="true">→</span> RIG <span aria-hidden="true">→</span> MOTION</p>
<p><a href="https://x.com/daradoescode/status/2132957017853829165">View original post and media on X</a></p>
</article>

[OpenPiano](modelling-cad.md#openpiano) is a good example of a timed event becoming visible contact. [The cheetah gait clip](modelling-biology.md#anatomy-and-motion-references) is good prior art for showing the structure behind the motion; the visual result and the motion's correctness are separate.

## Preserve post references offline

Teamy Docs uses pinned mdBook 0.5.4 with the standard HTML renderer. The book can use raw HTML and local assets; this chapter's cards use ordinary HTML and one local stylesheet. No custom renderer, build-time fetch, JavaScript, or Node setup is needed. See [mdBook renderer settings](https://rust-lang.github.io/mdBook/format/configuration/renderers.html#html-renderer-options).

1. **Original link.** Always keep a working author/profile link and canonical post permalink.
2. **Teamy Docs card.** Keep an attributed, dated summary that still renders offline. The diagrams in these cards are editorial labels, not screen captures or original media. If a screenshot or a poster frame is OK to republish, crop to the public post or media only, strip unrelated UI and metadata, give it useful alt text, and store one small WebP beside the book's assets. Reuse the same file wherever the reference recurs. Don't commit bulk likes, archive exports, original videos, or authenticated captures to the public book.
3. **Official X widget (optional).** X's [embedded post](https://developer.x.com/en/docs/x-for-websites/embedded-tweets/overview) is useful when the live thread matters, but contacts X and can change or disappear. If added, load it only after explicit opt-in or use a separate online-only page. Keep the static card and link as the default. This book does not load the widget automatically.

For moving media, prefer a small permitted poster frame and a link. If preserving a clip is necessary, check reuse rights before compressing or publishing it; put larger licensed assets outside the Git history. A compressed copy does not grant reuse rights.
