---
type: project
status: dormant
repository: steading-ai/console
summary: Shows the system to people, through the same APIs every client uses.
---
# The web UI

Steading's web UI shows the system to people. It uses exactly the same APIs as the CLI and the MCP server, and it is disposable: its purpose is to push on those APIs' ergonomics for future apps.[^steading] Asking for live streaming updates on everything happening in the system, filtered so they aren't a firehose, produced something that carries over to every other client.[^steading]

The web UI is a client, not a server or a proxy. It obeys CORS, and the browser makes requests to each service directly.[^steading] For example, each service can be a Tailscale service with tagged ACLs.[^steading]

## Status

The web UI is a monolith in the public [steading-ai/console](https://github.com/steading-ai/console) repository,[^topics] built as one app on purpose to prove the concept of a single UI tying the suite together. It didn't reach its full vision.[^steading] Parts of its functionality were beautiful, but it has no life and no taste, and it doesn't feel like something you'd want to use. It needs a rebrand that keeps its most successful parts.[^steading] Its last feature work merged on 29 September 2026.[^topics]

## What it shows

- **An inbox**, the main place a person acts. It collects what needs them: an agent flags that it needs attention, a decision, or taste, and the person talks it through with a [thicket](thicket.md) agent.[^steading] The inbox is primarily for [skift](skift.md).[^steading]
- **Metrics for past [mill](mill.md) runs:** what they cost in money and tokens, which models and skills they used, and their success rate.[^steading]
- **Active and past runs,** with live output streamed from the running agent harnesses, and a side panel for steering a run through a thicket agent.[^steading]

It has no view of the backlog. The assistant to talk things through with matters more for trust.[^steading]

## Direction

Agents render visualizations through AG-UI while they discuss an issue with you or notify you of one. A storage-regression alert, for example, carries a chart of write volume around the deployment that caused it, built from the evidence at the time, so no dashboard has to be maintained in advance.[^systemd] The proposed shape is reusable primitives, such as time-series charts, log views, incident timelines, and configuration diffs: the agent supplies data and intent, and the UI owns rendering and executing authorized actions, so it never runs agent-generated JavaScript.[^systemd]

You can embed an agent of your choice: select a [skift](skift.md) node, explain what's wrong with its plan, and the agent changes the graph to match. The graph is the durable state, not the conversation.[^systemd]

One possible next phase is for every component to bundle its own web UI, in keeping with a [single static binary](principles.md#composable). That means decomposing the monolith into a reusable package of UI components and assets, so each component serves its own piece.[^steading] A shared UI kit belongs in [Workshop](workshop.md) once common patterns emerge from the products.[^workshop]

[^steading]: [Projects interview: steading](../sources/202611150814-projects-in-ivys-words.md#steading-aisteading)
[^workshop]: [Workshop and repository boundaries](../sources/202611300216-workshop-repository-boundaries.md)
[^systemd]: [Systemd-native agentic infrastructure](../sources/202611290609-systemd-native-agentic-infrastructure.md)
[^topics]: [GitHub topics for steading-ai's repositories](../sources/202612040230-github-topics.md)
