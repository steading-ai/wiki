---
type: project
status: active
summary: Holds what you're exploring, what you want to achieve or maintain, and where you've chosen to invest.
---
# horizon

horizon is Steading's component for exploration, strategic direction, and ambitious goal pursuit. It represents what you're investigating, what you want to achieve or maintain, how you intend to proceed, and what you've chosen to invest, so you can recover the big picture quickly and change direction.[^horizon]

## Status

horizon is built, and its concept is on trial. Its first version implements the whole design: the service, a web UI built into it, a CLI, and MCP tools, all over one Connect-RPC contract, with every requirement and acceptance scenario backed by evidence in its repository.[^built] Its releases are attested and signed, for Linux and macOS, with rpms through [pkgs.stead.ing](packages.md).[^built]

Whether Steading keeps horizon depends on lived use: whether you can recover direction, make and revise commitments, return to dormant work, and keep worthwhile exploration with less total effort, counting correction and upkeep as costs. More records, links, or completed tasks don't count as success. The trial judges maintenance outcomes, outcome scale labels, planning scope, and allocation semantics.[^built] Until it decides, the repository carries the [`experimental` topic](repositories.md#topics).[^topics]

## Direction and exploration

You and your agents choose the process. horizon supplies primitives for representing its results, with no required planning method, review cadence, or prioritization formula. It supports focused achievement as well as inquiry and experimentation that never become execution work.[^horizon]

Areas organize enduring domains such as an engineering ecosystem, a career, a home, or personal learning. They nest, and a record can belong to several areas or none. Global and area-scoped views show the same records without duplicating them. Areas are organization within one instance, not tenancy; see [one organization per instance](hosting.md#one-organization-per-instance).[^horizon]

The initial record kinds are interests, inquiries, possibilities, outcomes, strategies, and commitments, supported by references, relationships, contributions, decisions, assessments, and revisions. They aren't stages in a pipeline: adopting a possibility keeps its identity and links it to the direction it produced.[^horizon]

- **Interests** don't imply completion.
- **Inquiries** accumulate understanding.
- **Possibilities** can stay unadopted.
- **Outcomes** describe a result to achieve or a condition to maintain. Ambition, goal, and objective are optional labels of scale. A maintenance outcome receives dated assessments and is never completed once.
- **Strategies** are revisable approaches; a strategy can change without deleting its goal.
- **Commitments** record attributable investments, with optional scope, resource limits, and review conditions.

The roadmap is an editable view of stored outcomes, strategies, relations, and planning placement, which can differ between global and area scopes; it isn't a separate document to keep in sync. Assessing an outcome is distinct from completing tasks, allocating resources is distinct from observed spending, and a recorded interpretation is distinct from an explicit commitment. A resource limit can pause an investment without changing the outcome or the interest behind it.[^horizon]

## Agents and clients

horizon follows the [component principles](principles.md) and [tech stack](tech-stack.md). Connect-RPC is its central contract, and the web UI, CLI, and MCP tools are its consumers. The web UI lives in horizon's own repository, with no shared UI kit.[^horizon]

Intelligence comes from an agent you bring, or later through [thicket](thicket.md). horizon has no built-in model, and nothing in it needs inference merely to show your objectives or commitments.[^horizon]

Every principal mapped to an instance can read and write all of it; nothing limits what an agent may do.[^built]

Handing a conversation transcript to an agent that updates horizon through its tools is an acceptance scenario, not a built-in ingestion feature. horizon supplies search, traversal, reading, creation, revision, provenance, and history, with exact-retry safety and concurrent-mutation semantics; interpreting the conversation and spotting duplicates is the agent's job. A conversation can correctly produce no changes.[^horizon]

## Work and other systems

[skift](skift.md) owns actionable work, for agents and people. horizon owns higher-level direction and its supporting reasoning. Generic URI references and agents using both sets of tools connect the two, and each stays useful when the other is unavailable.[^horizon]

Automatic synchronization with skift is outside the first version. A commitment recorded in horizon provides context about an investment; it doesn't grant permission to act in skift or any other service.[^horizon]

[^horizon]: [horizon for exploration and direction](../sources/202611290530-horizon-direction-and-exploration.md)
[^built]: [horizon built, released, and on trial](../sources/202612040230-horizon-built-and-on-trial.md)
[^topics]: [GitHub topics for steading-ai's repositories](../sources/202612040230-github-topics.md)
