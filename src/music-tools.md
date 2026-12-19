# Separate and explore music

This survey distinguishes separating a recording into tracks from generating or editing sound in a learned representation. These are research references, not adopted dependencies or qualified production tools.

## Separate a mixture into stems

[DeFormer project and examples](https://facebookresearch.github.io/DeFormer/) · [paper](https://arxiv.org/abs/2612.27220) · [code and checkpoints](https://github.com/facebookresearch/DeFormer) · [discovery post](https://x.com/wildmindai/status/2133558172103348382)

Meta FAIR and Hebrew University researchers describe a model that takes a stereo mixture and estimates twelve instrument-family stems: drums, bass, vocals, piano, acoustic and electric guitar, wind, pitched percussion, keys, sitar, effects and strings. It uses latent representations internally, but its published task is source separation; that does not establish a general-purpose latent editor or recover the original studio tracks perfectly. The repository reports separate checkpoint and dataset results, with substantial differences between stems. Listen for leakage and artifacts on representative material before relying on any output. The release supplies code and four checkpoints; its repository identifies CC-BY-NC 4.0 terms. Check the exact code, weights, input and output rights before use.

## Separate and mix music stems

[Makepad VJ](https://github.com/makepad/makepad/commit/3840052c6ccc5aa5b06c3d61faad50211454f886) is the Makepad reference: its historical public [deck separation code](https://github.com/makepad/makepad/blob/3840052c6ccc5aa5b06c3d61faad50211454f886/apps/vj/src/stems.rs) uses Makepad's [BS-RoFormer four-stem model](https://github.com/makepad/makepad/blob/3840052c6ccc5aa5b06c3d61faad50211454f886/libs/ai/models/stems/src/lib.rs) for vocals, drums, bass and other, with deck knobs as separated audio becomes available. Its separate [karaoke code](https://github.com/makepad/makepad/blob/3840052c6ccc5aa5b06c3d61faad50211454f886/apps/vj/src/lyrics.rs) transcribes the separated vocals with Whisper and adjusts timing for lyric display. The current public monorepo says the VJ app has moved to the Stage repository, so these links describe that public snapshot; check model and checkpoint terms separately.

Other tools have different roles in a music workflow:

- [Audacity's Intel OpenVINO Music Separation plugin](https://github.com/intel/openvino-plugins-ai-audacity/blob/main/doc/feature_doc/music_separation/README.md) is an additional local effect, not stock Audacity. Its two-stem mode separates vocals and instrumental; four-stem mode estimates vocals, drums, bass and other instruments. Check Audacity's [download and compatibility guidance](https://www.audacityteam.org/download/openvino/) before installing.
- [Ultimate Vocal Remover](https://github.com/Anjok07/ultimatevocalremovergui) is a dedicated local GUI for separation, with selectable models available through its model download interface.
- [NCH MixPad](https://www.nch.com.au/mixpad/index.html) is a multitrack recording and mixing application. Its [Separate Drums help](https://help.nchsoftware.com/help/en/mixpad/win/drumseparation.html) and [demonstration](https://www.youtube.com/watch?v=XSNapZdrJQk) describe splitting a selection into drum/percussion and non-drum clips while preserving the original. NCH cautions that the separation is imperfect and may include other instruments.
- [Mixxx 2.6 beta](https://mixxx.org/news/2025-05-11-mixxx-2_6_beta-released/) is DJ software with deck controls for the volume, mute and effects of prepared stems. Its release notes say stem files must be created with other tools for that release; loading and mixing stems is a separate step from separating a stereo recording.

These are references to evaluate, not a claim of adoption. Compare audible leakage, synchronization and export format on the intended tracks before choosing a workflow.

## Explore a representation

[Magenta's historical NSynth instrument](https://magenta.withgoogle.com/nsynth-instrument/) interpolates learned representations of instrument sounds and decodes new timbres. Its interactive examples and grid are useful interface prior art; it is not the remembered demo. [Magenta RealTime](https://magenta.withgoogle.com/magenta-realtime) describes a separate model for exploring multi-instrumental audio and prompt mixtures.

Two examples illustrate different approaches:

- [Synplant 2 and Genopatch](https://soniccharge.com/synplant) is likely the remembered project, though the exact saved post is unconfirmed. Genopatch searches for a synth patch that resembles an input sample; the [illustrated DNA Editor](https://cdn.soniccharge.com/public/Synplant%20User%20Guide.pdf?dl=20240830T095912#page=13) has a spiral overview and structured controls for the synthesizer. Its genes are patch controls, not arbitrary dimensions of a whole-song latent, and it is not stem separation. See the [maker's overview video](https://www.youtube.com/watch?v=BObkWlOKrH4), [June 2023 announcement](https://x.com/soniccharge/status/1671628931479265285), and a [third-party October 2023 demo](https://x.com/Hylen_JP/status/1712477436099883299) generating patches from a creature-call sample.
- [Lyra's Latent Space Explorer](https://github.com/lyramakesmusic/latent-musicvis) · [demo post](https://x.com/_lyraaaa_/status/1993858890421727738) encodes audio with a Stable Audio VAE and projects its latents into a colored 3D view. It can resynthesize one song using another's latents as a codebook; its projection is not an editable DNA spiral.

A latent editor changes a representation and decodes or generates sound. A stem separator estimates components of a mixture. Audio fingerprinting instead identifies or matches audio; a fingerprint is not necessarily invertible or an editing interface. Test these as different jobs with source audio, reproducible controls, latency, reconstruction quality and rights recorded separately.

See [offline sound effects](sound-effects.md) for an existing rendering workflow and [model adoption](model-adoption.md) for qualification and parity checks.
