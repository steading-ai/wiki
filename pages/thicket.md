---
type: project
status: dormant
repository: steading-ai/thicket
summary: Connective tissue that lets agents communicate and delegate to one another.
---
# thicket

thicket is connective tissue between agents: it lets them communicate and delegate to one another.[^systemd] Say an agent on your laptop can't reach your home server. It investigates routing, DNS, and Wi-Fi on the client side, then asks an agent on the server to investigate from there. Both work with [skift](skift.md), and neither needs blanket authority on the other's machine. The path they talk over has to be independent of the one that failed, or tolerate delayed delivery.[^systemd]

thicket's reference implementation is an assistant: an easy way to talk to an agent that is plugged into the rest of Steading. A thicket agent can file skift nodes, check on system status, investigate, and gather details, and it can ping you when your attention is needed.[^thicket][^steading] It exists because it is a place to explore other ways of interacting with agents, like a live assistant you talk to over the phone.[^thicket]

In the [web UI](web-ui.md), a thicket agent is who you talk to about an inbox item, and the side panel for steering a running agent.[^steading]

## Status

thicket isn't under active development. The need it serves remains.[^thicket]

## Direction

OpenClaw and Hermes are far more mature assistants, and thicket doesn't need to compete with them as an assistant product. The likely direction is to use them, and to embed any assistant in the suite in an assistant-agnostic way, through A2A, AG-UI, or ACP.[^thicket][^systemd] See [assistant-agnostic](principles.md#composable).

Whether thicket is an addressing and delegation layer, a set of protocol adapters, or something else is undecided.[^systemd] One candidate model distinguishes a durable agent address, a conversation, and an execution: thicket reaches an agent's identity even after its process has exited, and [croft](croft.md) launches an execution when one is needed.[^systemd]

[^thicket]: [Projects interview: thicket](../sources/202611150814-projects-in-ivys-words.md#steading-aithicket)
[^steading]: [Projects interview: steading](../sources/202611150814-projects-in-ivys-words.md#steading-aisteading)
[^systemd]: [Systemd-native agentic infrastructure](../sources/202611290609-systemd-native-agentic-infrastructure.md)
