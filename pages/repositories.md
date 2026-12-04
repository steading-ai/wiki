---
type: topic
summary: Which repository holds each project, and which are copies.
---
# Repositories

Steading lives in the [steading-ai](https://github.com/steading-ai) GitHub organization. Concepts often start under a personal account and move to steading-ai to be shared; new work starts in the open in steading-ai.[^almanac][^mill] Where a project exists in both, the steading-ai repository is canonical.[^mill][^thicket][^almanac]

## Boundaries

A repository holds a product or a major category of work, not an individual technical capability. Products benefit from being developed, deployed, replaced, or discarded independently; the capabilities that support their development benefit from living together and evolving together.[^boundaries]

> Polyrepo at product boundaries. Monorepo for cohesive families of shared capabilities. Modularity within both.[^boundaries]

Repositories, modules, releases, deployments, and products are related but independent boundaries: not every product is its own service, and not every deployable process needs a repository. A boundary is chosen to keep meaningful autonomy with the least incidental coordination, and judged on what it costs to develop and maintain.[^boundaries] Shared capabilities belong in [Workshop](workshop.md), and the machinery that keeps every repository's foundations current is [Groundskeeper](groundskeeper.md); neither repository exists yet.[^boundaries]

## steading-ai

| Repository | What it holds | Status |
|------------|---------------|--------|
| `skift` | [skift](skift.md)[^skift] | |
| `mill` | [mill](mill.md)[^mill] | |
| `almanac` | [almanac](almanac.md)[^almanac] | |
| `thicket` | [thicket](thicket.md)[^thicket] | A reference implementation[^thicket] |
| `horizon` | [horizon](horizon.md)[^built] | Its concept is on trial[^built] |
| `croft` | [croft](croft.md)[^croft] | A concept; its pieces live in mill[^croft] |
| `console` | The monolithic [web UI](web-ui.md)[^steading] | `steading-ai/steading` redirects to it.[^topics] Archiving it is undecided.[^steading] |
| `cli` | A one-off for running services built on Linux in a macOS VM[^steading] | Poorly named; to be archived[^steading] |
| `llmrouter` | A sketch of [the gateway](gateway.md)'s routing[^mill] | |
| `mill-evals` | Scratch research on models[^mill] | |
| `scratch-forge` | A test repository for mill's end-to-end tests[^forge] | |
| `agent-plugins` | Nothing; the idea behind it is lost[^plugins] | Empty |
| `pkgs.stead.ing` | [Steading's package repository](packages.md)[^key] | |
| `infra` | Terraform for the `stead.ing` DNS zone and the package repository's bucket[^key] | Private[^key] |
| `stead.ing` | The source of the [stead.ing](https://stead.ing/) website[^steading] | |
| `wiki` | [This wiki](wiki.md) | |

## Topics

A repository's GitHub topics help you find it, and two of them say how far to rely on it:[^topics]

- **`experimental`:** Steading hasn't decided to keep it, however finished its code is.
- **`dormant`:** it is built, and nobody is working on it.

A repository with neither is in active use. Topics don't name programming languages, since GitHub shows a repository's languages and searches them with `language:`.[^topics]

## Personal accounts

These repositories under the `ivy` account bear on Steading.

| Repository | What it holds | Status |
|------------|---------------|--------|
| `mill` | A stale copy of `steading-ai/mill`[^mill] | To be deleted[^mill] |
| `thicket` | A copy of `steading-ai/thicket`[^thicket] | |
| `almanac` | A copy of `steading-ai/almanac`[^almanac] | |
| `kb` | [kb](kb.md)[^kb] | |

[^boundaries]: [Workshop and repository boundaries](../sources/202611300216-workshop-repository-boundaries.md)
[^almanac]: [Projects interview: almanac](../sources/202611150814-projects-in-ivys-words.md#steading-aialmanac)
[^mill]: [Projects interview: mill](../sources/202611150814-projects-in-ivys-words.md#steading-aimill)
[^thicket]: [Projects interview: thicket](../sources/202611150814-projects-in-ivys-words.md#steading-aithicket)
[^skift]: [Projects interview: skift](../sources/202611150814-projects-in-ivys-words.md#steading-aiskift)
[^croft]: [Projects interview: croft](../sources/202611150814-projects-in-ivys-words.md#steading-aicroft)
[^steading]: [Projects interview: steading](../sources/202611150814-projects-in-ivys-words.md#steading-aisteading)
[^forge]: [Projects interview: scratch-forge](../sources/202611150814-projects-in-ivys-words.md#steading-aiscratch-forge)
[^plugins]: [Projects interview: agent-plugins](../sources/202611150814-projects-in-ivys-words.md#steading-aiagent-plugins)
[^kb]: [Projects interview: kb](../sources/202611150814-projects-in-ivys-words.md#ivykb)
[^topics]: [GitHub topics for steading-ai's repositories](../sources/202612040230-github-topics.md)
[^built]: [horizon built, released, and on trial](../sources/202612040230-horizon-built-and-on-trial.md)
[^key]: [The package signing key and pkgs.stead.ing's hosting](../sources/202611260350-package-signing-key.md)
