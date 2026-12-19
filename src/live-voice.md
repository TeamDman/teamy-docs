# Transcribe and orchestrate live voice

A transcript, a conversation turn, and audible playback are different outputs. The following are implementation references and candidates; they are not a claim that a demonstration is integrated into Teamy apps.

## Existing Teamy paths

[Teamy Transcriber README at `f9572a4`](https://github.com/TeamDman/teamy-transcriber/blob/f9572a4fa9deec8ba3ed5f2bdc2c86af8f6b35bd/README.md) documents microphone and Windows playback capture, including a combined live transcript with source labels. Recognition output can be saved and merged by capture time. This is transcription; it does not by itself establish a conversational interruption policy.

[CTMP's voice notebook and playback contract](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/1ca95d1be8685a0a98fddb600b5017c2a2746c92/docs/ctmp.md#voice-reply-notebook) connects active Transcriber, Ollama and [Teamy TTS](https://github.com/TeamDman/teamy-tts/tree/696c15c8079136891798fcc56658d4846f9656a72) providers in a supervised notebook. The documented timed example captures, inspects the transcript, drafts a reply, then approves serial playback. Its live notebook runs capture, drafting and playback as separate jobs: stopping the microphone does not necessarily stop already accepted downstream work.

The same CTMP document describes [supervised playback](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/1ca95d1be8685a0a98fddb600b5017c2a2746c92/docs/ctmp.md#teamy-transcriber-and-playback): report playback state and an interruption summary; claim an exact offset only when alignment accounts for device buffering. A voice activity event can trigger interruption before a full transcript arrives. Echo suppression and headphones matter to avoid treating the app's own speech as a new user turn.

## Research lead: Gemma 4 demo

[PIC's Gemma 4 12B demo](https://x.com/PIC_jpn/status/2134114222334456041) is a separate research lead. The exact author's description of ASR text and KV-cache behavior has not yet been verified here; do not infer the input path or claim proven full duplex from the clip. In particular, another post by the same author about a different E4B experiment is not evidence for this 12B demo.

[Google's Gemma 4 12B model card](https://huggingface.co/google/gemma-4-12B-it) separately documents native audio input and text output as model capabilities. That capability does not establish the implementation of this particular demonstration, its playback path, or integration into Transcriber or CTMP.

## Qualify the entire path

Measure capture-to-final-text, turn-end detection, first audible reply, barge-in to silence, and the final playback boundary separately. Test overlapping speech, short acknowledgements, noise, echo, cancellation and recovery. Record model, backend and device, and distinguish speculative partial text from finalized utterances. See [resident inference](resident-inference.md) for process ownership and [model adoption](model-adoption.md) for reproducible qualification.
