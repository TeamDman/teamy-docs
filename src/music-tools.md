# Separate and explore music

This survey distinguishes separating a recording into tracks from generating or editing sound in a learned representation. These are research references, not adopted dependencies or qualified production tools.

## Separate a mixture into stems

[DeFormer project and examples](https://facebookresearch.github.io/DeFormer/) · [paper](https://arxiv.org/abs/2612.27220) · [code and checkpoints](https://github.com/facebookresearch/DeFormer) · [discovery post](https://x.com/wildmindai/status/2133558172103348382)

Meta FAIR and Hebrew University researchers describe a model that takes a stereo mixture and estimates twelve instrument-family stems: drums, bass, vocals, piano, acoustic and electric guitar, wind, pitched percussion, keys, sitar, effects and strings. It uses latent representations internally, but its published task is source separation; that does not establish a general-purpose latent editor or recover the original studio tracks perfectly. The repository reports separate checkpoint and dataset results, with substantial differences between stems. Listen for leakage and artifacts on representative material before relying on any output. The release supplies code and four checkpoints; its repository identifies CC-BY-NC 4.0 terms. Check the exact code, weights, input and output rights before use.

## Explore a representation

[Magenta's NSynth instrument](https://magenta.withgoogle.com/nsynth-instrument/) interpolates learned representations of instrument sounds and decodes new timbres. Its interactive examples and grid are useful interface prior art. [Magenta RealTime](https://magenta.withgoogle.com/magenta-realtime) describes a separate model for exploring multi-instrumental audio and prompt mixtures. Neither has been established as the older demo described by a DNA-helix visualization and many controls; that identification remains open.

A latent editor changes a representation and decodes or generates sound. A stem separator estimates components of a mixture. Audio fingerprinting instead identifies or matches audio; a fingerprint is not necessarily invertible or an editing interface. Test these as different jobs with source audio, reproducible controls, latency, reconstruction quality and rights recorded separately.

See [offline sound effects](sound-effects.md) for an existing rendering workflow and [model adoption](model-adoption.md) for qualification and parity checks.
