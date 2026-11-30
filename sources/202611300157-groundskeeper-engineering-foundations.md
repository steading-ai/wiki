---
participants: [ivy]
---
# Groundskeeper: evolving engineering foundations

An ideation conversation on 2026-11-29 about the engineering foundations Steading's services share. It was product and architectural exploration, not an implementation specification: nothing was built, and no repository was inspected.

## Where it started

horizon and skift overlap considerably in their technical foundations, and Steading is growing toward eight independently maintained services with similar stacks and operational needs. Maintaining the same engineering decisions independently in each repository creates unnecessary work, architectural drift, and repeated discovery for people and coding agents alike.

The likely overlap covers packaging, systemd integration and `sd_notify`, health checks, logging, configuration, database migrations, linting, test infrastructure, GitHub Actions workflows, release processes, and MCP and CLI generation. The development lifecycle has diverged too: some operations are mise tasks, others Makefiles, others bespoke shell scripts.

The immediate opportunity is to take stock of what horizon and skift already do before deciding what to consolidate, generate, enforce, or leave service-specific. The longer-term opportunity is a standalone product, provisionally named **Groundskeeper**, with `gk` as its executable.

## Product thesis

Groundskeeper makes a curated set of engineering and architectural decisions executable, distributable, and continuously evolvable. It establishes and maintains the foundations software projects are built on, without owning their business logic.

A project template captures a starting point at one moment. Groundskeeper should serve both new projects and the continued adoption of improved practices in existing ones. Its value isn't confined to Steading: anyone should be able to author and distribute a foundation that reflects their own stack, conventions, quality standards, and architectural taste.

The person establishes taste and makes architectural decisions. Deterministic tooling applies those decisions wherever it can. Agents handle adoption work that needs semantic judgment.

The economic aim is to let an individual or small team maintain a polyrepo architecture without maintenance growing in proportion to the number of repositories. That makes services cheaper to experiment with, prototype, replace, and discard, and a new service starts from a mature engineering foundation instead of weeks of bespoke developer-experience and architecture work. It doesn't remove the inherent costs of distributed systems, such as network failures, data ownership, consistency, operational dependencies, and compatibility; it targets the repeated, accidental costs of maintaining the engineering environment.

> The cost of adopting an improved engineering practice should approach the cost of discovering and codifying it, rather than scale linearly with the number of services that benefit from it.

## Design principles

- **Determinism first.** Don't use an agent for work that generation, reconciliation, shared implementation, or a deterministic transformation can do reliably.
- **Continuous evolution.** A foundation is a versioned, living distribution of practices, not a one-shot scaffold, and existing services must be able to adopt its improvements conveniently.
- **Explicit ownership.** Separate what the foundation is responsible for from what the consuming service is, and preserve independent business logic and intentional variation.
- **Executable taste.** Prefer verifiable engineering contracts to conventions written only in prose. Documentation still supplies rationale and judgment where rules can't.
- **Independent distribution.** Steading is the first consumer, not a requirement. Users can build their own foundation distributions.
- **Composition over reinvention.** Use existing tools for version selection, dependency updates, CI, and agent delegation. Groundskeeper is not a package manager, a general task runner, or an agent orchestrator.
- **Empirical abstraction.** Discover commonality in working services before extracting broad abstractions; sharing a stack is no reason for a monolithic framework.
- **Economical context.** Reduce repository-specific procedural knowledge and redundant agent-facing documentation, so an agent has less to discover.

## Distribution

Groundskeeper is meant to be a versioned development dependency of each repository, not an application installed once per machine. mise is a natural way to install and select a foundation binary's version. One possible bootstrap:

```sh
mkdir my-project
cd my-project
mise use --pin github:steading-ai/groundskeeper
gk init [flags]
```

The repository in that example is illustrative. If the generic engine and Steading's own foundation are released separately, a consumer installs the foundation distribution instead; the packaging and versioning arrangement stayed open.

A foundation author should be able to write a template and compile it into a self-contained binary. The preferred starting point is a Cookiecutter-like directory tree embedded in Go with `go:embed`, rendering paths and file contents with `text/template`. The template stays an inspectable directory tree, not a repository layout encoded procedurally in Go: static assets are copied verbatim, templated ones rendered deterministically. A sketch of such a tree, with `{{.Name}}` directories, `.tpl` files for workflows, a `main.go`, a systemd unit, and `go.mod`, was illustrative, not a prescribed layout.

The CLI might initialize, generate, check conformance, show proposed changes, adopt updated managed assets, and build a custom foundation distribution. Those are capabilities, not a settled command surface. Initial scaffolding and ongoing reconciliation are distinct operations and must not be confused.

## Mechanisms for sharing practices

Different kinds of improvement call for different mechanisms. Groundskeeper coordinates a coherent foundation without turning everything into a template, a shared Go package, or an agent task.

| Mechanism | Appropriate use |
|-----------|-----------------|
| Shared runtime libraries | Common runtime behavior, lifecycle, logging, database and operational primitives |
| Scaffolding | The initial repository structure and service-owned starting points |
| Generators | Derived interfaces, documentation, configuration, and other artifacts |
| Managed assets and reconciliation | Keeping common configuration and infrastructure files current |
| Reusable workflows | CI, release, packaging, and provenance |
| Conformance rules | Checking service-owned code and configuration against architectural standards |
| Shared test infrastructure | Operational, protocol, and integration contracts |
| Deterministic migrations | Known transformations that can be made safe and reproducible |
| Agent-assisted adoption | Deviations that need service-specific or semantic judgment |

A proposed ownership model distinguishes five kinds of file:

- **Managed:** the foundation may update or replace it under explicit rules.
- **Generated:** reproducible from authoritative inputs, and checkable for staleness.
- **Scaffolded:** an initial copy that the service owns once created.
- **Constrained:** service-owned, and subject to conformance checks.
- **Unmanaged:** Groundskeeper leaves it alone.

The model is a candidate for avoiding arbitrary template merging. The reconciliation protocol, how ownership is represented, conflict behavior, and safety guarantees need investigation. Updates must be inspectable and must never silently overwrite service-owned work.

## A common development lifecycle

mise could give every Steading repository the same public interface to its development lifecycle, with Groundskeeper supplying shared capabilities behind it: `mise run build`, `test`, `lint`, `generate`, `check`, `dev`, `package`, and `release` were the illustrative tasks. The aim is not a large TOML file of shell scripts or a second task runner. Identical procedures are implemented once, and a person or agent entering any service repository knows at once how to do the common things.

The investigation should cover the whole lifecycle, from an empty checkout to production deployment, not only duplicated Go code. Divergent scripts, Makefiles, task definitions, release configuration, and workflows are evidence of practices nobody has codified.

## Interfaces for agents

skift's MCP and CLI generator is a promising basis for cutting the maintenance and token cost of agent-facing interfaces. Its ergonomics work reduced measured MCP discovery from 106,888 to 49,941 tokens with the same tokenizer, about 53%. That motivates treating token efficiency as a repeatable quality concern instead of a one-off optimization.

Generating Claude Code plugins is another candidate: deriving them from end-user documentation and authoritative inputs as close to the code as possible, with templates where they fit. The aim is to author information once and derive what each consumer needs, not to replace authored workflows or domain judgment mechanically.

The shared foundation may include or integrate MCP and CLI generation from authoritative interface definitions; plugin generation; consistent naming, argument semantics, output structure, and error behavior; a custom golangci-lint integration or other conformance tooling for token efficiency and interface quality; and shared test infrastructure, possibly with agent-facing evaluations.

Enforcing token efficiency rests on reproducible measurements with a known tokenizer and known inputs. skift's baseline and post-refactor YAML manifests suggest a standard CI artifact. Candidate metrics are discovery footprint, token budgets, schema size, and redundant documentation; broader usability and task completion may need evaluations, not static lint rules. No linter integration or generator abstraction was chosen; existing implementations should inform the design.

## Continuous adoption

A key idea: the foundation's version is an ordinary project dependency. New releases bring better managed assets, generation, runtime patterns, and executable standards, and Renovate can propose the update in every consuming repository, subject to checking the actual mise configuration and release packaging.

The proposed adoption loop:

1. A better practice is discovered or approved in any consuming project.
2. It is codified in the foundation with the fitting mechanism and released as a new version.
3. Renovate proposes the new version in each applicable repository.
4. Deterministic reconciliation and generation handle the changes that need no judgment.
5. CI checks conformance against the new foundation. Remaining deviations produce actionable, ideally machine-readable diagnostics and fail the relevant checks.
6. almanac can use those failures to set an agent to adopt the standard, refactor the service, and produce a validated change for review.
7. Reviewed changes merge, and the practice spreads across the estate.

Groundskeeper must not depend on almanac. Ordinary CI and a person fixing failures are enough outside Steading; agent automation is a composable enhancement.

ivy noted that `gk` might maintain migration plans. Where a change is deterministic, a test could check that it has a suitable migration if it needs one; whether that means migrations or something closer to DataMapper, deterministic changes with no written steps, was undecided. Where manual effort is needed, `gk` could produce migration instructions for agents, with a flag like `--fail-fast` to take them one step at a time.

Exceptions must be possible where variation is intentional, such as a readiness-notification rule that doesn't apply to a short-lived batch job. They should be explicit, scoped, justified, and reviewable, never a silent escape hatch or a way for an agent to satisfy CI by disabling a rule. Machine-readable violations, migration rationale, and expected outcomes could feed adoption agents. The diagnostic schema, update sequencing, breaking changes, and the contract with almanac stayed open.

## Deterministic work before agent work

The preferred order of consideration for each shared practice:

1. Eliminate duplicated work by sharing an implementation or common commands.
2. Generate mechanically derived artifacts.
3. Reconcile managed assets.
4. Check service-owned implementations against shared contracts.
5. Apply safe deterministic migrations where they fit.
6. Delegate the remaining semantic work to agents or people.

It is a way to decide, not a mandatory pipeline. A common workflow change shouldn't take eight agents each editing YAML; a new transaction-boundary convention may need agents to reason about each service's business logic. The long-term aim is that a better practice found in one service improves every service without repeating the cost of discovering and implementing it.

## The first investigation

The next step is gathering evidence across horizon and skift, ideally with subagents working in parallel. It informs further architectural discussion; it doesn't authorize extraction, large refactors, or a final framework design. Its areas:

- **Runtime and operations:** packaging, configuration, systemd readiness, health checks, logging, migrations, the database lifecycle, shutdown.
- **Development lifecycle:** mise tasks, Makefiles, shell scripts, local development, build, lint, test, generation, packaging.
- **Interface generation:** the MCP and CLI generator's design, documentation sources, plugin generation, token measurements.
- **Engineering quality:** shared test harnesses, linting, conformance rules, existing baselines, deterministic verification.
- **Delivery:** GitHub Actions, reusable workflows, releases, provenance, version management, deployment.
- **Adoption and evolution:** ownership boundaries, compatibility, reconciliation, dependency propagation, exceptions, migration costs.

Useful results are concrete evidence, similarities and differences, which differences are intentional, where ownership should lie, and candidate mechanisms for each practice, including what should stay service-specific. Especially useful is a proposal for a small proof of concept that validates both initialization and ongoing adoption: a disposable service showing a production-shaped lifecycle before it has much business logic, then a second foundation release showing deterministic asset updates, a meaningful conformance failure, and adoption with little service-specific work.

## Measures of success

Reductions in maintenance and agent context should be observable where practical. Candidate measures, not targets or release gates: the time and service-specific code needed to establish a new service; the volume of repository-specific build and infrastructure code; the share of routine infrastructure changes handled deterministically; discovery tokens and generated interface footprint, measured reproducibly; the agent context and effort to deliver a representative feature or adopt a foundation update; the number and nature of conformance exceptions; and whether an improved practice can spread across existing repositories without duplicating its implementation.

## What stayed open

- How the generic engine relates to independently authored foundation distributions: what is compiled in, and which extension interfaces are needed.
- The smallest foundation manifest and ownership model that supports initialization, reproducible generation, and safe ongoing reconciliation.
- Which behaviors belong in runtime libraries, generators, managed assets, workflows, and conformance rules.
- How versions, compatibility, migrations, exceptions, and staged adoption are represented.
- How CI bootstraps and checks the same foundation version developers use locally, including changes to CI configuration itself.
- The boundary between Groundskeeper, mise, Renovate, golangci-lint, and almanac.
- How deterministic updates stay idempotent, inspectable, and safe in repositories with local changes.
- Which interface qualities can be enforced statically and which need an evaluation harness.
- The smallest implementation that shows the central value without prematurely building a general framework.

## Name

**Groundskeeper** is the leading working name, with `gk` as the executable. A groundskeeper establishes and maintains the grounds on which independent activities happen, without deciding what goes on inside the buildings, and the name stresses care over seasons instead of construction once. It should work without Steading and make sense to people who don't know its other projects. Farmhand, Tiller, Rototiller, Trellis, Steward, and Loam were also discussed. Availability and collisions weren't checked.

The end state is not a framework that controls every service. It is an environment where services are cheap to create, maintain, replace, and evolve; improvements spread predictably; and agents spend their effort on work that actually needs intelligence.
