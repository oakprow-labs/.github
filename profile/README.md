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

rcad-kernel and voco-rs are source available under the
[PolyForm Shield License 1.0.0](https://polyformproject.org/licenses/shield/1.0.0).
This is not an open-source licence, and OSI has not approved it.

In short, anyone may use, change and share the software for any purpose,
including commercial, except to provide a product that competes with the
software, or with a product the licensor or its affiliates provide using it.
The licence defines what competes, and it includes free products. It also sets
conditions, such as what must go with a copy you share. The `LICENSE` file in
each of the two repositories holds the text.

harbormaster is source available too, under your choice of the
[PolyForm Small Business License 1.0.0](https://polyformproject.org/licenses/small-business/1.0.0)
or the
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).
Neither is an open-source licence. In short, small companies within the first
licence's size limits may use it for their business, and anyone may use it for
noncommercial purposes. Its two `LICENSE` files hold the texts.

The licence texts decide; these summaries do not change them.

Companies interested in a use these licences do not cover can get in touch at
<team@oakprow.com>.

Earlier commits and releases of all three repositories keep the licence they
were published under.
