---
participants: [ivy]
---
# horizon for exploration and direction

ivy chose horizon as the name of a Steading component for cognition and direction. The conversation began with a gap in skift: agents could coordinate and execute work effectively, while a person could lose the larger picture when priorities changed, capacity ran out, or exploration produced many possibilities. Holding work and changing priorities did not provide a durable account of ambitions, strategy, and why something mattered.

The conversation, between ivy and an agent, included an interdisciplinary research review, candidate domain models, and a design discussion. It ended with authorization to prepare a complete implementation handoff, including a new wiki source. It did not implement, deploy, or publish horizon.

## Purpose

horizon represents what people are exploring, what they want to achieve, how they intend to proceed, and where they have chosen to invest. It should help a person recover the big picture quickly, change direction, and pursue ambitious outcomes.

Exploration and achievement both belong. ivy described periods of ideation and experimentation alongside periods of focused work in which the goal is to achieve a clear outcome quickly. The product must not organize everything as exploration or force every interesting conversation into an execution plan.

A person can use horizon for an inquiry that produces understanding without implementation. They can also establish concrete objectives, strategies, success criteria, and commitments that inform agents doing work.

## Process belongs to the user and their agents

ivy said: "We're supplying the foundation and primitives to represent the output of those processes with an interest towards automating as much of it as possible."

horizon does not prescribe a planning method, review cadence, prioritization formula, or way to organize a life. Users and their agents decide how to think, plan, assess, and change direction. The service represents the results with durable identities and meaningful operations.

Intelligence is external. Users can bring an agent or later use thicket. The first version requires no model, embedded assistant, automatic synthesis, or inference-dependent interface.

## Boundary with skift

horizon is a separate bounded context. skift remains the place for actionable work, including tasks performed by humans. horizon represents higher-level direction and its supporting reasoning.

The initial interoperation uses generic resource URIs. A user-operated agent can read and update both systems through their tools, while each retains authority over its own data. Neither needs to be available for the other to remain useful.

Automatic synchronization, direct service dependency, and a fixed mapping between strategic changes and execution changes were left out. Actual use should establish which repeated interactions deserve dedicated integration.

A resource limit can interrupt an investment without changing the desired outcome or the underlying interest. The model must preserve those separate facts. A commitment recorded in horizon does not itself grant executable permission in skift or another service.

## Areas

Areas provide flexible scopes for enduring domains such as an engineering ecosystem, career, home, or personal learning. ivy accepted nesting and left organization to the user and their agents.

The handoff allows records in more than one area or in none. Area-scoped and global views can show direction, inquiries, possibilities, and commitments without duplicating records. Area nesting is organizational structure, separate from the suite's deployment-based tenancy.

ivy delegated detailed area semantics for the initial implementation and accepted that the model could be refactored after use.

## Obligations and outcomes

The earlier example of renewing a passport did not justify a new high-level Obligation entity: it was actionable work that skift can represent.

The discussion instead distinguished a result to achieve, a condition to maintain, and a constraint on decisions. Recoverability of critical infrastructure was an example of a standing condition; a particular recovery rehearsal was an achievable outcome or work item.

ivy delegated the final modeling choice. The handoff uses one Outcome type with achievement and maintenance modes. Ambition, goal, and objective are optional scale labels. Maintenance outcomes receive dated assessments and do not become completed once. The first model contains no separate Obligation entity or recurring-task engine.

This is an initial design choice to evaluate in use, not a claim that every responsibility naturally fits one abstraction.

## Domain and roadmap

The handoff's initial core record kinds are Interest, Inquiry, Possibility, Outcome, Strategy, and Commitment. References, relationships, contributions, decisions, assessments, and revisions support them.

Interests do not imply completion. Inquiries accumulate understanding. Possibilities can remain unadopted. Outcomes express desired conditions. Strategies express revisable approaches. Commitments record attributable investments with optional scope, resource limits, and review conditions.

These are not mandatory stages in a pipeline. Adopting a possibility preserves its identity and links it to the resulting direction. A chosen strategy can change without deleting the goal; learning can also change the goal itself.

ivy delegated the roadmap details. The handoff treats a roadmap as an editable projection of outcomes, strategies, relations, and planning placement. Global and area-specific placements can differ. It is not another prose document that must be kept synchronized.

Assessments of outcomes remain distinct from task completion. Resource allocations remain distinct from observed spending, and recorded interpretations remain distinguishable from explicit commitments.

## API and clients

ivy required Connect-RPC as the central integration: "We absolutely need a Connect-RPC API as the central integration with the web UI, CLI, and MCP as consumers."

The service owns persistence and domain behavior. The web UI, CLI, and MCP tools use the same contract. The implementation follows the supplied Steading stack and component principles.

The web UI belongs in the same repository for the first version. ivy explicitly ruled out building a UI kit or extracting reusable UI modules at this stage; refinement and extraction can happen later.

The UI should make the current direction directly accessible without needing inference merely to show objectives or commitments. The handoff uses compact navigation and readable dense views as the initial design direction.

## The transcript scenario

ivy described talking with an agent for an hour about any subject, then giving the transcript to another agent with tools to update horizon.

This is an acceptance scenario, not a built-in transcript ingestion feature. The user performs the handoff manually. horizon must offer enough search, traversal, reading, creation, revision, provenance, and history operations for the external agent to do useful work.

The agent can enrich existing inquiries, preserve possibilities, record supported decisions, and revise direction. It must not turn every expression of interest into a commitment. A conversation may correctly produce no changes.

The handoff therefore includes exact-retry safety and concurrent mutation semantics as domain/API requirements, while semantic interpretation and duplicate detection remain the agent's responsibility.

## First usable version

ivy requested the complete discussed scope: domain, UI, tools, and realistic data, sufficient to use fully for several weeks and judge whether it fits. The first version is not limited to a small isolated capability.

The handoff covers nested areas; exploration and inquiry; outcomes and strategies; decisions, commitments, and allocations; relationships and provenance; roadmap, overview, portfolio, assessment, history, and reorientation views; search and traversal; Connect-RPC, CLI, and MCP.

Built-in inference and automatic skift synchronization remain outside that scope. No implementation time or effort estimates are requested. Acceptance is based on behavior and a usable result.

Seed examples should resemble the kinds of projects and explorations discussed while clearly marking invented targets, dates, allocations, and progress as demonstration data.

## Name and handoff

The naming discussion followed the suite's cottagecore and landscape associations. horizon was selected from candidates that included Compass, Cairn, and Prospect.

The implementation package contains a vision and decision record, PRD, domain and API briefs, architecture and UX briefs, acceptance scenarios, realistic fixtures, and research rationale. It includes this source and a component page for the wiki.

The remaining questions are matters for using and refining the product: whether maintenance outcomes cover standing responsibilities naturally, how much structure helps, which scoped views prove useful, and which cross-system operations merit dedicated integration. Those questions do not block implementing the full first version.
