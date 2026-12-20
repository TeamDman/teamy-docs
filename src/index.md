# Teamy Docs

[Source on GitHub](https://github.com/TeamDman/teamy-docs)

A field guide to building tools, testing ideas, and finding the code behind them. Start with [Find a solution](problem-index.md) if you know what you want to do but don't know which project already does it.

## Start with what you're trying to do

- **Build a Rust tool.** [Start a Rust project](rust-cli-template.md), then work through [command-line design](good-cli.md), [logging](logging.md), [typed output](output-shape.md), and [cancellation](cancellation.md).
- **Build something people can see or use.** Compare [desktop UI frameworks](ui-frameworks.md), work on [screen capture](screen-capture.md), or [make videos with code](making-videos.md).
- **Put a model or agent to work.** Explore [local models and audio](machine-learning.md), [LLM training and pretraining](llm-training.md), [agent harnesses](agent-harnesses.md), and [how to delegate only the authority an action needs](delegated-authority.md).
- **Work with infrastructure or files.** Browse [cloud infrastructure and IaC](cloud-infrastructure.md), [source and file organization](source-and-files.md), or [how to read takeout archives](takeout-archives.md).
- **Work on a game or mod.** Start with [Playing games](playing-games.md) or go straight to [automating a Minecraft development client](minecraft-client-automation.md).

## From the modelling notebook

- [Who gets to move the hand?](typed-skeletons-and-partial-borrows.md) starts with a human skeleton in Bevy and follows the question of who can access one field through Rust, Facet, shell permissions, and a Minecraft mod.
- [Cloth simulation](cloth-simulation.md) compares what the NeDO and XPBD examples actually show and where Avian fits.
- Browse the reference collections for [biology and motion](modelling-biology.md), [CAD and parametric design](modelling-cad.md), and [modelling for video](modelling-for-video.md).

## Standards and reference material

[TeamyStyle](teamystyle.md) is where the engineering rules live. Its [template decision inventory](teamystyle-template-audit.md) explains where those rules come from and what's enforced. The guides and reference collections are different: a link can be worth studying without being a recommendation to adopt it. See [how we curate prior art](curating-prior-art.md).

## Prompts and skills

[Prompts and skills](prompts-and-skills.md) collects reusable techniques, from finding hidden state machines to describing behavior through CLI commands.

## Further guidance

Use the [glossary](glossary.md) for unfamiliar terms and [TeamDman/Guides](https://github.com/TeamDman/Guides) for additional tutorials. [Publication and audiences](publication.md) explains what belongs in this public book.
