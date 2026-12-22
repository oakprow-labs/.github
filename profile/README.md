# Oakprow™

**Oakprow™** is the software arm of **[Tiphys Labs™](https://github.com/tiphyslabs)**.

Oakprow builds software, starting with infrastructure for AI agents. rcad-kernel is a CAD
kernel made for agents to drive, voco-rs is a full-duplex pipeline for
real-time voice, built to work with agent teams and orchestrators, and
harbormaster is a local board where agents share notes and claim tasks.
Everything is developed in the open on GitHub.

## Projects

- **[rcad-kernel](https://github.com/oakprow-labs/rcad-kernel)**: an exact
  B-rep CAD kernel for agent-driven modeling, written from scratch in Rust.
  Experimental.
- **[voco-rs](https://github.com/oakprow-labs/voco-rs)**: a full-duplex voice
  pipeline for AI, written in Rust: connect the speech-to-text, LLM and
  text-to-speech models of your choice. Pre-alpha.
- **[harbormaster](https://github.com/oakprow-labs/harbormaster)**: a local
  coordination board for agent swarms, written in Rust: agents share notes and
  claim tasks through one small server, so they don't redo each other's work.
  Alpha.

All three are works in progress: their APIs change without notice. An early
alpha of harbormaster is on
[crates.io](https://crates.io/crates/harbormaster); rcad-kernel and voco-rs
are not published to a registry yet.

## Contributing

For now, pull requests are accepted only from repository collaborators. Every
contributor other than the project owner signs the project's Contributor
License Agreement (`CLA.md` in rcad-kernel and voco-rs), and commits to the
protected branches must be signed. The `CONTRIBUTING.md` in those two
repositories lists the checks to run before opening a pull request.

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

harbormaster is source available, under your choice of the
[PolyForm Small Business License 1.0.0](https://polyformproject.org/licenses/small-business/1.0.0)
or the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
Neither is an open-source licence. In short, small companies within the first
licence's size limits may use it for their business, and anyone may use it for
noncommercial purposes. Its two `LICENSE` files hold the texts. They decide;
this summary does not change them. `0.1.0-alpha.1`, the release on crates.io,
stays under the licence it was published with.
