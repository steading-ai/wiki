---
participants: [ivy]
---
# horizon built, released, and on trial

ivy said horizon is built, and that the concept is what is being vetted. The web UI is running in ivy's home lab, and ivy was about to set up the client-side MCP to start evaluating it. An agent then audited where horizon stood, from the `steading-ai/horizon` repository, its GitHub releases and workflow runs, pkgs.stead.ing, and skift's `horizon` project. This records that audit as of 4 December 2026.

## Built

- **From design to first version in a day.** The design came into the repository at 07:14 UTC on 29 November 2026. Feature work ran until 03:36 UTC on 30 November and built the service, the PostgreSQL store, the Connect-RPC contract, the CLI, the MCP tools over stdio, the web UI in the binary, the demo seed, and the guides. The repository has 50 commits.
- **Against its design.** The repository's coverage report marks all of requirements R01 to R16 and acceptance scenarios AC01 to AC18 as met, with the evidence for each. Its last run, on 29 November, passed 531 Ginkgo specs, 66 Vitest tests, 92 Playwright tests, and 6 acceptance scenarios against the built binary.
- **Changed by building it.** Twelve ADRs record decisions. Two came from building it: the CLI and the MCP tools are generated from the contract (ADR-010), and each client presents the contract in its own idiom (ADR-011). A measured comparison with v0.1.0 found that ADR-011 cut the MCP tool list from about 107k tokens to about 50k.
- **Trialled by an agent.** A fresh agent session with only the agent guide and the CLI reconciled the example conversation into a demo instance, and every expected effect held. That agent was of the same model family as the one that built horizon, and it had no skift.

## Released

- **v0.1.0** was tagged at 23:38 UTC on 29 November 2026, on a commit with no release workflow. It was never published, and upgrade specs build it from its tag.
- **The repository** became public in steading-ai at 01:11 UTC on 4 December 2026.
- **v0.2.0** was published at 02:10 UTC on 4 December 2026. Its version is a minor bump because the tailnet node requires HTTPS certificates, which breaks operator configuration.
  - The release has 12 assets: archives for Linux and macOS on amd64 and arm64, a CycloneDX SBOM for each archive, x86_64 and aarch64 rpms, `SHA256SUMS`, and a signed packslip manifest. It is immutable.
  - Every job in the release workflow succeeded. That covers the attestation checks, mise installs on all four platforms, and a dnf install on Fedora.
  - communiqué wrote the release notes.
  - Rebuilt from the tag, every archive and rpm is byte-identical to the release.
- **pkgs.stead.ing** lists horizon. 0.2.0 reached `edge` at 02:11 UTC on 4 December, and reaches `stable` after its 48 hours there.
- **In skift**, 46 of the `horizon` project's 48 nodes were done. The two still open were the first version's epic, horizon#1, and the gate it waits on, horizon#33: "Try horizon and decide whether the trial starts". The gate is a person's: try horizon, then either start the multi-week trial with real data in an instance of its own or send work back first.

## Not yet proven

- **A person's lived use,** which the requirements name as the real test. They ask whether you can recover direction, make and revise commitments, return to dormant work, and keep worthwhile exploration with less total effort. Correction and upkeep count as costs, and more records, links, or completed tasks are not success. The trial should judge:
  - maintenance outcomes
  - outcome scale labels
  - planning scope
  - allocation semantics
- **Agents working across horizon and a live skift,** and a trial by an agent of the person's own choosing. Neither has been run.
- **Access control.** Every mapped principal may read and write the whole instance. There is no read-only principal, and nothing limits what an agent may do.
- **Out of the first version,** by ADR-008:
  - a policy engine
  - background jobs
  - MCP over HTTP
  - streaming change notifications
  - a logical import
  - sign-in for hosted instances
  - a container image, left out of releases by ADR-012

## Stale in the repository

- **The coverage report** dates from 29 November. It says there is no signed package, release workflow, CI, or remote, which v0.2.0 made untrue. It also counts macOS as unchecked, though the release's verification installs horizon on macOS; running it there remains unverified.
- **ADR-008** lists publishing and release automation among what the first version leaves out. ADR-012 is the decision that added them.
- **A security update to `golang.org/x/crypto`** from Renovate was open, with its checks passing.

## The wiki

The [horizon](../pages/horizon.md) page states "horizon is designed and not built", with the status `concept`. None of the wiki's statuses fits a component that is built and on trial. On GitHub, horizon carries the `experimental` topic for that state, as [GitHub topics for steading-ai's repositories](202612040230-github-topics.md) records.
