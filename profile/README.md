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
  Experimental, on crates.io as
  [rcad-kernel](https://crates.io/crates/rcad-kernel).
- **[voco-rs](https://github.com/oakprow-labs/voco-rs)**: a full-duplex voice
  pipeline for AI, written in Rust: connect the speech-to-text, LLM and
  text-to-speech models of your choice. Pre-alpha.
- **[harbormaster](https://github.com/oakprow-labs/harbormaster)**: a local
  coordination board for agent swarms, written in Rust: agents share notes and
  claim tasks through one small server, so they don't redo each other's work.
  Alpha.

All three are works in progress: their APIs change without notice. rcad-kernel
0.9.0 and alphas of [harbormaster](https://crates.io/crates/harbormaster) are on
crates.io; voco-rs is not published to a registry yet.

## Contributing

For now, pull requests are accepted only from repository collaborators. Every
contributor other than the project owner signs the project's Contributor
License Agreement (`CLA.md` in rcad-kernel and voco-rs), and commits to the
protected branches must be signed. The `CONTRIBUTING.md` in each repository has
its rules.

## Licence

| Project | Licence |
| --- | --- |
| rcad-kernel | [GNU AGPL 3.0 only](https://spdx.org/licenses/AGPL-3.0-only.html) from release 0.8.0 on. Release 0.7.0 is under the [PolyForm Shield License 1.0.0](https://polyformproject.org/licenses/shield/1.0.0), and earlier releases are under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). |
| voco-rs | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) |
| harbormaster | [GNU AGPL 3.0 only](https://spdx.org/licenses/AGPL-3.0-only.html). Its client library, `harbormaster-client`, is under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). |

The AGPL and the Apache License are open-source licences; PolyForm Shield is
not. The `LICENSE` file that comes with the code decides, and this summary does
not change it. Earlier commits and releases keep the licence they were
published under.

If your company needs other terms, write to <helm@tiphyslabs.com>.
