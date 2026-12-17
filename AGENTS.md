# Documentation boundary

This repository and its generated GitHub Pages site contain only unclassified material approved for a public audience.

- Keep private user reviews, raw conversation exports, repository inventories, credentials and machine-specific records outside this repository.
- Use project-relative paths or clearly synthetic placeholders in examples. Public repository coordinates and the author's public pseudonym are appropriate.
- Review every file under `src/`: mdBook also copies assets that are not linked from `SUMMARY.md`.
- Run `scripts/build.ps1` and `scripts/check-links.ps1` after changing the book. The pinned tool bootstrap is `scripts/bootstrap-mdbook.ps1`.
- Pushes to `main` deploy the public site. Review outgoing source and commit metadata before publishing.

The site currently uses GitHub's default project address. Custom-domain DNS and private-document hosting are separate tasks.

# Software guidance

New Teamy CLI projects are expected to use Rust and `teamy-rust-cli`. Ground guidance in the template and reference implementations, with revision-specific source links. Explain why we keep each capability and distinguish observed behavior, local additions and requirements still to implement. Do not present a generic checklist for an unrelated language as our project starting point.

Organize chapters by the problems they solve. Link projects as implementation references within those topics. Add common intent wording to the problem index so a person or agent can find prior art without knowing its repository name. Curated external references and stars must have a named purpose and an explicit evidence/adoption status.

# Capture X references with their sources

When a documentation request mentions an X post, retain its canonical public post permalink in the appropriate chapter, even if its contents or sources cannot be verified. Deduplicate by post ID, not URL spelling. Never publish private posts or raw account exports.

- Record the author/profile, date when verified, a short original description, and what the reference is useful for. Clearly label unverified content or claims.
- Check the post, the author's linked replies and upstream project material for related public GitHub repositories. Keep the one-to-many relationship explicit: one post can have an implementation, an upstream dependency, and several integrations or reproducibility repositories. Label each relationship; use immutable source links for specific implementation claims when available. Do not assign a repo to a post solely because it looks similar.
- If no public source was verified, say so and keep the original link. Where the same post is relevant to multiple chapters, prefer one maintained card and link to it from the others.
- Use an offline text card and original link by default. Do not add screenshots of X posts or their media. Do not automatically load a social embed, hotlink avatars or media, or include copied videos. Treat a live widget and any separate, rights-cleared media as deliberate additions, not part of automatic source capture. See [mdBook embeds and offline cards](src/modelling-for-video.md#preserve-post-references-offline).
