# Separate and explore music

This survey distinguishes separating a recording into tracks from generating or editing sound in a learned representation. These are research references, not adopted dependencies or qualified production tools.

## Separate a mixture into stems

[DeFormer project and examples](https://facebookresearch.github.io/DeFormer/) · [paper](https://arxiv.org/abs/2612.27220) · [code and checkpoints](https://github.com/facebookresearch/DeFormer) · [discovery post](https://x.com/wildmindai/status/2133558172103348382)

Meta FAIR and Hebrew University researchers describe a model that takes a stereo mixture and estimates twelve instrument-family stems: drums, bass, vocals, piano, acoustic and electric guitar, wind, pitched percussion, keys, sitar, effects and strings. It uses latent representations internally, but its published task is source separation; that does not establish a general-purpose latent editor or recover the original studio tracks perfectly. The repository reports separate checkpoint and dataset results, with substantial differences between stems. Listen for leakage and artifacts on representative material before relying on any output. The release supplies code and four checkpoints; its repository identifies CC-BY-NC 4.0 terms. Check the exact code, weights, input and output rights before use.

## Prepare and mix DJ stems

These are separate tools with different roles in a music workflow.

- [NCH MixPad](https://www.nch.com.au/mixpad/index.html) is a multitrack recording and mixing application. Its [Separate Drums help](https://help.nchsoftware.com/help/en/mixpad/win/drumseparation.html) and [demonstration](https://www.youtube.com/watch?v=XSNapZdrJQk) describe splitting a selection into drum/percussion and non-drum clips while preserving the original. NCH cautions that the separation is imperfect and may include other instruments.
- [Mixxx 2.6 beta](https://mixxx.org/news/2025-05-11-mixxx-2_6_beta-released/) is DJ software with deck controls for the volume, mute and effects of prepared stems. Its release notes say stem files must be created with other tools for that release; loading and mixing stems is a separate step from separating a stereo recording.

Both are references to evaluate, not a claim of adoption. Compare audible leakage, synchronization and export format on the intended tracks before choosing a workflow.

## Explore a representation

[Magenta's historical NSynth instrument](https://magenta.withgoogle.com/nsynth-instrument/) interpolates learned representations of instrument sounds and decodes new timbres. Its interactive examples and grid are useful interface prior art; it is not the remembered demo. [Magenta RealTime](https://magenta.withgoogle.com/magenta-realtime) describes a separate model for exploring multi-instrumental audio and prompt mixtures.

Two examples illustrate different approaches:

- [Synplant 2 and Genopatch](https://soniccharge.com/synplant) is likely the remembered project, though the exact saved post is unconfirmed. Genopatch searches for a synth patch that resembles an input sample; the [illustrated DNA Editor](https://cdn.soniccharge.com/public/Synplant%20User%20Guide.pdf?dl=20240830T095912#page=13) has a spiral overview and structured controls for the synthesizer. Its genes are patch controls, not arbitrary dimensions of a whole-song latent, and it is not stem separation. See the [maker's overview video](https://www.youtube.com/watch?v=BObkWlOKrH4), [June 2023 announcement](https://x.com/soniccharge/status/1671628931479265285), and a [third-party October 2023 demo](https://x.com/Hylen_JP/status/1712477436099883299) generating patches from a creature-call sample.
- [Lyra's Latent Space Explorer](https://github.com/lyramakesmusic/latent-musicvis) · [demo post](https://x.com/_lyraaaa_/status/1993858890421727738) encodes audio with a Stable Audio VAE and projects its latents into a colored 3D view. It can resynthesize one song using another's latents as a codebook; its projection is not an editable DNA spiral.

A latent editor changes a representation and decodes or generates sound. A stem separator estimates components of a mixture. Audio fingerprinting instead identifies or matches audio; a fingerprint is not necessarily invertible or an editing interface. Test these as different jobs with source audio, reproducible controls, latency, reconstruction quality and rights recorded separately.

See [offline sound effects](sound-effects.md) for an existing rendering workflow and [model adoption](model-adoption.md) for qualification and parity checks.
