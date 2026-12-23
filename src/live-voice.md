# Transcribe and orchestrate live voice

A transcript, a conversation turn, and audible playback are different outputs. The following are implementation references and candidates; they are not a claim that a demonstration is integrated into Teamy apps.

## Existing Teamy paths

[Teamy Transcriber README at `f9572a4`](https://github.com/TeamDman/teamy-transcriber/blob/f9572a4fa9deec8ba3ed5f2bdc2c86af8f6b35bd/README.md) documents microphone and Windows playback capture, including a combined live transcript with source labels. Recognition output can be saved and merged by capture time. This is transcription; it does not by itself establish a conversational interruption policy.

[CTMP's voice notebook and playback contract](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/1ca95d1be8685a0a98fddb600b5017c2a2746c92/docs/ctmp.md#voice-reply-notebook) connects active Transcriber, Ollama and [Teamy TTS](https://github.com/TeamDman/teamy-tts/tree/696c15c8079136891798fcc56658d4846f9656a72) providers in a supervised notebook. The documented timed example captures, inspects the transcript, drafts a reply, then approves serial playback. Its live notebook runs capture, drafting and playback as separate jobs: stopping the microphone does not necessarily stop already accepted downstream work.

The same CTMP document describes [supervised playback](https://github.com/AAFC-Cloud/Cloud-Terrastodon/blob/1ca95d1be8685a0a98fddb600b5017c2a2746c92/docs/ctmp.md#teamy-transcriber-and-playback): report playback state and an interruption summary; claim an exact offset only when alignment accounts for device buffering. A voice activity event can trigger interruption before a full transcript arrives. Echo suppression and headphones matter to avoid treating the app's own speech as a new user turn.


### Teamy Transcriber and Dot

[Teamy Codex's Dot relay design](https://github.com/TeamDman/teamy-codex/blob/d800cb61749276fb44fb0e969343a5e7056325e2/docs/dot-jobs.md) describes a private voice-push subscription and a separate synthetic/job test mode. Studio captures and journals locally; the opt-in voice relay accepts selected transcript text from the local Transcriber client and delivers signed voice events to an authorized private destination. The local relay, its outbound connection, and the receiving subscription have separate lifecycles. A healthy connection alone does not mean voice sharing is enabled.

In December 2026, live delivery of opt-in transcript messages was observed. A synthetic receipt check was used to distinguish reachability and recipient readiness before sharing real text. Sharing permission, transport acceptance and actual conversation delivery are distinct states. A restarted relay may need subscription readiness to be re-established; report whether a message was accepted locally, accepted by the relay, or observed in the receiving conversation rather than treating those as the same event. The local transcript remains useful for reconciliation when events arrive late or are absent. The observed hosted wake limits are not evidence of a locally implemented message cap or proof of the cause of every missing turn.

This event-driven path is not an arbitrary tool-serving MCP or a remote shell. The separate [synthetic private MCP tool experiment](chatgpt-desktop-and-codex.md#case-study-a-private-mcp-tool-in-dot-december-2026) verified an inbound tool call, not voice delivery. Keep their configurations and tests independent.

## Research lead: Gemma 4 demo

[PIC's Gemma 4 12B demo](https://x.com/PIC_jpn/status/2134114222334456041) describes ASR converting speech to text and feeding that text into the KV cache for a full-duplex-like conversation. PIC says it felt faster than a conventional ASR → LLM → TTS cascade; that observation is not a benchmark or proof of native audio input or true full duplex. The author's related [DuplexKit](https://github.com/pic-jpn/DuplexKit/blob/bcc8f54d0d9cb51a0e9267a41306d6e0e724d72a4/README.en.md) and [duplex.cpp](https://github.com/pic-jpn/duplex.cpp/blob/28f10718e7a5ac65b6df670083cffe86a361146d/README.en.md) documentation describe a `TEXT_ONLY` 12B configuration using external streaming ASR. As partial text changes, the shim finds the longest common token prefix, rolls back the divergent suffix in the KV cache and decodes the new tail. That is ASR text feeding the model, not evidence of native audio input in that configuration.

The same projects document a distinct E4B audio-streaming path, where audio embeddings are appended to the cache, as well as turn-taking probes and separate [speech.cpp](https://github.com/nyosegawa/speech.cpp) / [Irodori-TTS](https://github.com/Aratako/Irodori-TTS) playback. These are author-described designs and claims; neither the clip nor this source review proves full-duplex behavior in Teamy's environment. DuplexKit uses duplex.cpp; the latter is a shim over llama.cpp and mtmd.

[Google's Gemma 4 12B model card](https://huggingface.co/google/gemma-4-12B-it) separately documents native audio input and text output as model capabilities. That capability does not establish the implementation of this particular demonstration, its playback path, or integration into Transcriber or CTMP.

## Qualify the entire path

Measure capture-to-final-text, turn-end detection, first audible reply, barge-in to silence, and the final playback boundary separately. Test overlapping speech, short acknowledgements, noise, echo, cancellation and recovery. Record model, backend and device, and distinguish speculative partial text from finalized utterances. See [resident inference](resident-inference.md) for process ownership and [model adoption](model-adoption.md) for reproducible qualification.
## What actually streams into a KV cache?

A transformer KV cache holds the attention keys and values computed for earlier token positions. Reusing an unchanged prefix avoids recomputing its attention projections on every generation step. It is distinct from keeping model weights resident, streaming the output tokens, and recording a durable conversation. A revised ASR hypothesis is not an append-only history: its old suffix cannot simply be kept as though the revised words had always been there. [PIC's original Gemma 4 12B demo announcement (X)](https://x.com/PIC_jpn/status/2134114222334456041) prompted this investigation. PIC's [duplex.cpp](https://github.com/pic-jpn/duplex.cpp/blob/28f10718e7a5ac65b6df670083cffe86a361146d/README.en.md) is a concrete example of reconciling revised input with a retained prefix, while the speech layer still decides when to play or stop audio.

[Duplex-Qwen3-4B (17 December 2026)](https://arxiv.org/abs/2612.28729v1) is a different approach: a trained two-channel token model with a nominal 80 ms frame clock, a separate output timing head, and word or silence predictions. The [model card and weights](https://huggingface.co/aradhye/duplex-qwen3-4b) describe a conversational core, not an integrated microphone-to-speaker product; the released model lacks the upstream streaming recognizer and downstream audio synthesizer. Its clock is not a measured end-to-end latency. Treat it as a research candidate, not a drop-in Ollama chat model.

| Mechanism | What it changes | What it does not establish |
| --- | --- | --- |
| Resident ASR, LLM, TTS | Removes repeated model loading | Incremental input or natural interruption |
| Streaming text output | Lets a consumer receive words before the response finishes | Simultaneous input, output or speech |
| Incremental input and retained KV prefix | Begins model processing as speech hypotheses arrive | Whether the model should speak, or whether a revised hypothesis invalidates a proposed action |
| Duplex-trained token or audio model | Learns turn-taking and overlap as part of the model interface | Permission to act, cancellation of an already executed operation, or guaranteed audio playback timing |

The [Kinglet case study](computer-use.md#kinglet-learning-when-to-act-on-partial-speech) describes another approach to partial speech: a local decision system that learns when to wait or defer, separate from recognition and playback. It is not a demonstrated KV-cache streaming mechanism.

For a combined desktop and voice experience, keep model inference, visual observations and the playback timeline independently inspectable. See [computer-use agents](computer-use.md#driver-latency-is-not-model-latency) and [typed interaction composition](agent-harnesses.md#compose-interactive-workflows-with-typed-notebooks).
