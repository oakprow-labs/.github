# Oakprow™

**Oakprow™** is the software arm of **[Tiphys Labs™](https://github.com/tiphyslabs)**.

Oakprow builds software, starting with infrastructure for AI agents. rcad-kernel is a CAD
kernel made for agents to drive, and voco-rs is a full-duplex pipeline for
real-time voice, built to work with agent teams and orchestrators. Everything
is developed in the open on GitHub.

## Projects

- **[rcad-kernel](https://github.com/oakprow-labs/rcad-kernel)**: an exact
  B-rep CAD kernel for agent-driven modeling, written from scratch in Rust.
  Experimental.
- **[voco-rs](https://github.com/oakprow-labs/voco-rs)**: a full-duplex voice
  pipeline for AI, written in Rust: connect the speech-to-text, LLM and
  text-to-speech models of your choice. Pre-alpha.

Both are works in progress: their APIs change without notice, and nothing is
published to a registry yet.

## Contributing

For now, pull requests are accepted only from repository collaborators. Every
contributor other than the project owner signs the project's Contributor
License Agreement (`CLA.md` in each repository), and commits to the protected
branches must be signed. Each repository's `CONTRIBUTING.md` lists the checks
to run before opening a pull request.

## Licence

rcad-kernel and voco-rs are licensed under the Apache License 2.0 with
Anti-Hypocrite Exclusion (see the `LICENSE` file in each repository). For
everyone except the providers its exclusion names, it is the unmodified
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). The
exclusion bars Anthropic, PBC and anyone acting for it from any use of the
code, and bars providers that train on others' work without permission and
forbid customers from training on their outputs from using it to train or
evaluate models. Anyone may still use any AI tool, including theirs, to work
on the code. This is not an OSI-approved open-source licence, and the
wording has not had legal review.
