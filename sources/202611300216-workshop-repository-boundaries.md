---
participants: [ivy]
---
# Workshop and repository boundaries

An ideation conversation on 2026-11-29 that followed [Groundskeeper: evolving engineering foundations](202611300157-groundskeeper-engineering-foundations.md). It set an architectural direction for where Steading's shared engineering capabilities live, not an implementation specification. No repository was inspected and nothing was built; the repository names and layout below are the direction, and package structures, release mechanisms, and extraction decisions were left for discovery.

## Where it started

The Groundskeeper discussion found considerable overlap between horizon and skift, and across the engineering needs of Steading's services generally. Much of the reusable implementation behind a foundation should be consumable on its own: runtime libraries, code generators, lint analyzers, test infrastructure, and eventually a shared UI kit.

There's no compelling reason for each of those to become its own repository or branded product. That would reproduce the coordination and maintenance costs Groundskeeper is meant to remove. **Workshop**, `steading-ai/workshop`, is the proposed home for them: a monorepo within a broader polyrepo ecosystem.

## Repository boundaries

The emerging principle is that a repository represents a product or a major category of work, not an individual technical capability.

Steading's product repositories have distinct purposes and business logic, and they benefit from being developed, deployed, experimented with, replaced, or discarded independently. The reusable capabilities that support their development benefit instead from proximity and coordinated evolution. A generator, a lint analyzer, a service lifecycle library, and a UI component library needn't each carry their own repository management, delivery workflows, governance, and release overhead.

> Polyrepo at product boundaries. Monorepo for cohesive families of shared capabilities. Modularity within both.

That doesn't mean every product must be a separate service, every deployable process needs a repository, or all shared code goes in one module. Repository topology, package and module boundaries, release boundaries, runtime deployment boundaries, and product boundaries are related but independent decisions. Boundaries should preserve meaningful autonomy while minimizing incidental coordination, and the architecture is judged on the economics of developing and maintaining it, not defended as an ideology.

## Workshop's remit

Workshop is a shared engineering workspace for developing, refining, testing, and consuming the capabilities that make Steading's products easier to build and maintain. The illustrative remit:

- Service runtime libraries: lifecycle management, systemd readiness, health checks, configuration, logging, and observability.
- Code generators for MCP interfaces, CLI commands, Claude Code plugins, documentation, and other mechanically derived artifacts.
- Custom lint analyzers, architecture checks, token-efficiency measurement, and other quality tooling.
- Shared test infrastructure, fixtures, protocol conformance tests, and evaluation utilities.
- Build, packaging, and release tooling where a reusable implementation is warranted.
- A shared UI kit of components and design primitives, once common patterns emerge from the products.
- Experimental capabilities useful across products that don't yet warrant their own identity or repository lifecycle.

It is not a migration checklist or a directory layout. The comparative investigation of horizon and skift should establish which capabilities need consolidating and how to share them.

Workshop must not become a mandatory monolithic application framework. A consumer can use a generator or library without taking on an unrelated runtime dependency, UI stack, or all of Steading's conventions. Interfaces stay explicit and composable even while implementations live together.

## Workshop, Groundskeeper, and the foundation

The discussion separated four responsibilities:

| Repository or component | Responsibility |
|-------------------------|----------------|
| Workshop | Reusable engineering implementations: libraries, generators, analyzers, test utilities, UI components, and related tooling. |
| Groundskeeper | Generic machinery for authoring, building, distributing, generating, reconciling, and checking versioned engineering foundations. |
| Steading foundation | Steading's curated composition of templates, tools, architectural decisions, conventions, conformance rules, and adoption guidance. |
| Product repositories | Product-specific behavior, domain models, interfaces, and intentional variation from the foundation. |

Workshop contains capabilities. The Steading foundation selects and configures them and encodes judgment about how they're used. Groundskeeper makes such judgment executable and continuously adoptable. For example, Workshop might implement an MCP generator and a token-efficiency analyzer; the foundation configures the generator, sets the discovery-token budget, and requires the check; Groundskeeper distributes and invokes them as part of a versioned foundation; and a product repository supplies its API definitions and documentation instead of reproducing the generator or analyzer.

This is a conceptual model of dependency and ownership. How the Steading foundation is packaged, its extension interfaces, and how it incorporates Workshop's capabilities stayed open; a separate `foundation` repository is a candidate, not a requirement.

Groundskeeper stays useful outside Steading: someone building their own foundation needn't adopt Workshop or Steading's architecture. Workshop's capabilities may equally serve projects that don't use Groundskeeper.

## Illustrative organization

```text
steading-ai/
  workshop/          Shared engineering capabilities
    lifecycle/
    observability/
    testkit/
    generators/
      mcp/
      cli/
      plugin/
    lint/
    packaging/
    ui/
  groundskeeper/     Generic foundation machinery
  foundation/        Steading's curated foundation (candidate)
  horizon/           Strategy and planning
  skift/             Work management
  mill/              Software production
  thicket/           Agent infrastructure
  almanac/           Event-driven and scheduled work
  wiki/              Shared knowledge
```

Workshop's directories are examples of capability boundaries, not commitments to Go module structure, dependency direction, language, or public APIs. UI code in particular may have a different toolchain and packaging from the Go libraries.

**Toolshed** was considered for Workshop's name, but may suit a separate future capability for inventorying, discovering, provisioning, or managing agent tools. That's an exploratory naming idea, not an approved product or repository. Workshop was preferred because it names a place where capabilities are made and refined, not merely stored.

## Incubation and extraction

A capability can start in Workshop as a small, useful package and grow through real use without prematurely acquiring its own product lifecycle.

Being consumable on its own doesn't require a capability to have its own repository or independently versioned module. Package boundaries should be meaningful; module, artifact, or release boundaries arrive when their benefits justify their overhead. A Go library, an executable generator, and a UI package needn't share one versioning scheme because they share a repository.

Extracting a capability into its own repository is appropriate when it develops a genuinely independent identity or lifecycle. Signals include independent users, a separate contributor community, materially different compatibility commitments or release cadence, or an operational or ownership boundary the monorepo makes hard to respect. Size, or merely being a reusable abstraction, isn't enough. Clear interfaces and dependency boundaries keep extraction possible without paying its costs in advance.

Equally, don't extract a shared library from a product before commonality is demonstrated. Some duplication is useful while alternative implementations are explored, and the first investigation should favor evidence over speculative generalization.

## Why a mixed topology now

A polyrepo microservice architecture has been an expensive choice for one person: each product brings duplicated tooling, delivery pipelines, architectural decisions, operational practices, and recurring coordination. The argument against it is reasonable under those economics.

Steading aims to change the economics instead of dismissing them. Shared implementations in Workshop, versioned foundations in Groundskeeper, deterministic generation and conformance, mise-managed tooling, and automated adoption through Renovate and possibly almanac can cut the repeated work of maintaining many repositories. A person establishes engineering taste once and propagates it across the stack, while staying free to experiment with or discard individual products.

Agents matter to this model, but they aren't the default answer to every maintenance task. Shared implementation, generation, reconciliation, and checks eliminate work wherever they can; agents are most valuable where adoption needs semantic judgment or product-specific refactoring.

None of this removes the inherent costs of distributed systems: network failure, data consistency, deployment dependencies, operational visibility, and cross-service compatibility still matter. A new service or product boundary must be justified on its own merits. The aim is to reduce accidental maintenance cost, not to maximize the number of repositories or services.

## The first investigation

The investigation of horizon and skift should sort what it finds into capabilities that belong in Workshop, policy and composition that belong in the Steading foundation, generic mechanisms that belong in Groundskeeper, and behavior that stays product-owned. Useful outcomes are an inventory of shared and divergent implementations, evidence for the ownership boundaries, opportunities to eliminate bespoke build tooling, a practical adoption sequence, and the dependencies or toolchains that complicate consolidation or already warrant separate module or publication boundaries.

The aim isn't to move every shared-looking file into Workshop or design a universal framework before the services are studied. It's a coherent place for reusable engineering work and a principled way to decide when a capability deserves independence.

## What stayed open

- Workshop's initial contents, and the order in which existing implementations are consolidated.
- Go module structure, UI package boundaries, release cadence, and compatibility expectations for each kind of capability.
- The precise boundary between Groundskeeper's extension machinery, Workshop's implementations, and the Steading foundation.
- How to prevent unwanted transitive dependencies and coupling while keeping changes across capabilities easy to coordinate.
- Criteria for extracting capabilities as their adoption grows.
