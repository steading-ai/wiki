---
participants: [ivy]
---

# Systemd-native agentic infrastructure

A conversation on 2026-11-27 between ivy and ChatGPT, drawing on a coding agent's technical report on ivy's own infrastructure. It explored agent-first observability, almanac's detection model, croft as a placement layer, thicket as communication between agents, and agent-generated interfaces. ivy annotated the record afterwards; her notes are quoted where they say how the ideas bear on Steading.

It was ideation, not a roadmap: nothing in it was adopted as an architecture, a dependency, or a plan of work. ChatGPT's suggestions are recorded as proposals.

## Where it started

ivy was travelling with her Wi-Fi access point, a Banana Pi BPI-R4, without the adapter she needed to reach its serial console, while a coding agent prepared a kernel update for it. That started a discussion of reliability and unattended updates. The access point already had a hardware watchdog and boot counting from when ivy built it; her interest was in extending them to report failures, collect crash evidence, and eventually automate debugging and repair.

> With Steading, I see a system where Almanac is triggered when a crashdump arrives on [the home server] then adds a Skift node, then Mill investigates the issue and ships a fix.

The motivation: agents lower the cost of building mechanisms that are worth having whether or not an agent ever uses them. Autonomous maintenance depends on those mechanisms and doesn't replace them.

ivy's note: "I could see an examples / use-cases section in our project pages based on things like this."

## Agent-first observability

ivy ships her router's journal to her home server, but nothing watches it; she periodically asks an agent to look at the logs or investigate a slowdown. She wants almanac to wake on anomalous behavior and start investigations, as an SRE for crashes, degradation, and active attacks.

The discussion converged on the systemd foundation instead of an enterprise observability stack. ivy doesn't want an OTel stack for this. She shut down a self-hosted Sentry because its memory and service footprint outweighed an interface she rarely used.

> Just use the fucking foundation… learn the system like the back of your hand. Rely on the fact that every agent knows how to use these tools, how to integrate with them when writing software, and the entire fucking access control layer was solved by centuries if not millenia of engineer hours.

ivy's note:

> Relevant to how I think about Almanac's integration with systems. You don't need an entire OTel setup until you reach enterpise scale.
>
> It's also largely how I think about Steading's architecture. Building on systemd tends to be my first goal, but other users may want to run Kubernetes or run on a Mac or quickstart with docker-compose to kick the tires.
>
> Largely, I think that a sensible approach to our design/architecture leads to portability in this regard.

### Journal-native transport

Journald is already a structured event store with retention, compression, and remote transfer. `systemd-journal-remote`, `systemd-journal-upload`, `systemd-journal-gatewayd`, `journalctl`, and `sd-journal` supply collection and consumption. ivy likes journal sealing; its guarantees hold only within its threat model, and don't prove a compromised source reports truthfully.

The gateway's filtered server-sent events can deliver userspace coredumps by message ID, with no polling or broker:

```sh
curl -N -H 'Accept: text/event-stream' \
  'http://localhost:19531/entries?follow&MESSAGE_ID=fc2e22bc6ee647b6b90729ab34a250b1'
```

A consumer on the receiving server can follow the remote journal files directly, without exposing the gateway on the network:

```sh
journalctl --directory=/var/log/journal/remote \
  --follow --output=json --lines=0 \
  MESSAGE_ID=fc2e22bc6ee647b6b90729ab34a250b1
```

These are live tails, not a reliable consumer. A real one needs durable cursors, reconnect and replay, retention-gap detection, and idempotent effects. Query filters are not access control; how the gateway is exposed and authenticated stayed open.

Proposed in the conversation:

- **Samples as journal entries.** Small systemd timers write structured samples (storage counters, interface counters, pressure, temperatures, boot and deployment identity, service health) through the native journal API, and rates are computed centrally. `systemd-report` is upstream work to investigate before writing custom collectors.
- **Time and identity.** Keep `_BOOT_ID`, the monotonic and realtime timestamps, the source's identity, and the collector's timestamp. Monotonic time orders events within one boot, not across machines or reboots.
- **Shipping is never a dependency.** Log upload must not gate boot or a service. A volatile journal can lose records across a disconnect and a reboot, so buffering, crash artifacts, and detecting a silent host need their own design.
- **Use what exists.** cgroups v2, PSI, sysfs, procfs, netlink, auditd and SELinux, systemd-coredump, unit failure hooks, credentials, service sandboxing, and D-Bus already supply evidence. More infrastructure is justified by a demonstrated gap, not by reproducing a conventional observability architecture.

## Semantic detection by default

ChatGPT first suggested deterministic filtering and anomaly detection before calling any model. ivy proposed the inverse, pointing to [TypeSafe](https://docs.typesafe.ai/llms.txt), a fast, inexpensive semantic classification service. Traditional detection is limited to what its authors knew to look for, and frontier agents already find things in logs that no rule anticipated.

The direction: suppress known noise instead of admitting only known failure signatures. Classify what's unfamiliar, and escalate what's interesting to an investigation agent. Deterministic rules cut cost for well-understood, recurring conditions; they don't set the limit of what the system can notice.

ivy's note: "This is 100% relevant to how I think about Almanac's design."

A possible flow:

1. Receive structured events, and keep the original evidence under a retention policy.
2. Suppress or aggregate known routine noise.
3. Classify what remains semantically, looking at novelty, bursts, and patterns across hosts.
4. Escalate interesting or uncertain events to a more capable agent, with context and query access.
5. Record findings and apply almanac's policy: dismiss, notify, file work, or seek authorization.
6. Turn discovered patterns into deterministic rules where warranted, and keep the ability to replay and reassess them.

Proposed safeguards: the classifier gets no credentials and no more sensitive payload than it needs; learned suppressions expire, are sampled, and are reassessed, since they can recreate blind spots; logs can carry attacker-controlled content and are data, never instructions; investigating a security event and being authorized to change infrastructure are separate; and a cheap classifier's accuracy has to be measured on real events.

## Evidence and incidents

The pipeline isn't specific to kernel crashes. Userspace coredumps, kernel warnings, failed upgrades, firmware failures, performance regressions, storage degradation, suspicious activity, and failed health checks are all evidence for the same system.

ivy's note:

> I haven't given this a ton of thought with regards to the implementation as much as the outcome. For my own uses with maintaining my own custom kernel and driver patch sets as well as the various software and services I run across my devices, I want to achieve a model where there's an effective feedback loop for autonomously maintaining and improving reliability and stability.

ChatGPT proposed an incident envelope: an occurrence identity, a grouping fingerprint, host and boot identity, event type and timing, how it was detected, the exact build identity, references to artifacts, and the deployment context. Large artifacts are kept apart by digest; memory dumps can hold secrets and need restricted handling. A fingerprint groups occurrences without erasing their individual histories.

The illustrative loop: a failure, recovery, evidence arriving at the home server, almanac evaluating it, a skift node, mill investigating and fixing, hardware validation, a controlled deployment, and new evidence. Routine remediation needn't pass through every component or become engineering work. Whether host findings reconcile with skift through almanac or through something like mill's existing `Finding` / `Reconcile` pattern stayed open. At the time of the report, almanac had no host-event ingestion and nothing bridged alerts to skift nodes.

## croft as a placement layer

croft is a concept: one interface for executing tasks anywhere. mill holds many of its responsibilities. ivy had contemplated several distributed mills, and wondered whether croft is the natural placement layer instead: work that needs a serial console or other physical tooling goes to the machine that has it, Unreal Engine work to a host with a free GPU, and Mac and iOS builds and bursts of compute to wherever they fit.

The candidate split: mill coordinates engineering workflows, and croft places and runs executions. ChatGPT proposed a placement contract that separates:

- **Static capabilities:** operating system, architecture, toolchain, GPU support, physical test hardware, serial console and power control.
- **Dynamic capacity:** the memory, CPU, and GPU memory free right now.
- **Exclusive leases:** ownership of a particular GPU or test device. Expiry alone isn't enough for physical resources: a stale execution must be fenced off from issuing commands once the resource is reassigned.
- **Isolation and authority:** how isolated a task is and what it is approved to do, independent of what it asks for.

One incident might span a light diagnostic sandbox, a kernel builder, a hardware test bench, an analysis environment, and trusted release infrastructure, with artifacts passed by reference, so no single sandbox holds the whole workflow or all its credentials, and a GPU isn't held while an agent reads source. It was an illustration, not an API.

ivy was inspired by [Buildkite Cleanroom](https://github.com/buildkite/cleanroom) but is wary of putting security policy in repositories that agents control. She thought CODEOWNERS and required status checks might answer some of it, and wants to reconsider. The proposed invariant: a repository can request capabilities but can't grant itself authority. Operator policy and runtime enforcement decide admission, and a new capability request could become a skift gate. A protected main branch doesn't make an unmerged working tree a trusted source of policy.

Left open: where scheduling lives, whether placement is central or federated, how backends register and executions are identified, how artifacts cross environments, and where harness adapters belong. The execution lifecycle should serve compilers, test runners, benchmarks, inference, and interactive sessions as well as agents.

## thicket as communication between agents

ivy said [thicket](https://thicket.stead.ing/llms.txt) is often mischaracterized by its outdated documentation and its reference assistant. Her intention for it is connective tissue between agents, so they can communicate and delegate. OpenClaw and Hermes are more mature assistants, and thicket doesn't need to compete with them as an assistant product.

Her example: she asks an agent on her laptop why it can't reach her home server. It investigates routing, DNS, and Wi-Fi on the client, then asks an agent on the server to investigate from that side. Both can work with skift, and neither needs blanket authority on the other's machine. The path they talk over has to be independent of the one that failed, or tolerate delayed delivery.

ivy also wants to embed an agent of her choice in Steading's UI: select a skift node, explain what's wrong with its plan, and have the agent change the graph to match. The graph is the durable state, not any one conversation. ChatGPT suggested revision preconditions and attribution for concurrent edits to the graph.

ChatGPT proposed distinguishing a durable agent address, a conversation, and an execution. thicket could resolve and reach an agent's identity even after its process has exited, and croft could launch an execution when needed. This was a candidate model for discovery, addressing, delegation, and delivery, not a settled boundary.

## Agent-generated interfaces

ivy wants AG-UI in Steading, and tools that let agents render visualizations while discussing an issue or notifying her about one. It's the human side of agent-first observability: keep information queryable, but don't make a person watch dashboards or define every useful view in advance.

For example, a storage-regression notification could carry a chart of daily write volume before and after a deployment, an explanation, and a way to investigate or approve a fix. The chart is built from the evidence when the incident happens; no dashboard has to be maintained beforehand.

Reusable primitives proposed: time-series charts, histograms, structured log views, incident timelines, topology diagrams, before-and-after comparisons, configuration diffs, and authorization controls. The agent supplies data and presentation intent, and the UI owns rendering and executing authorized actions, so a privileged UI needn't run agent-generated JavaScript.

A dedicated observability project was joked about and not created. ChatGPT named Journal Scope, Grafito, Cockpit, and lnav as journal viewers worth a look. A dashboard stays useful for exploration but isn't the main consumer of the telemetry, and an existing notification transport can stay: the gap is choosing, investigating, and escalating events, not delivering them.

## How the components might compose

A conceptual split, not an approved decomposition:

- **almanac** reacts to events and applies policy: when and why to start work.
- **skift** holds intent, the work graph, findings, evidence references, decisions, and gates.
- **mill** coordinates engineering workflows: investigation, changes, and validation.
- **croft** decides where, and with what resources, an isolated workload runs.
- **thicket** decides who to talk to: discovery, addressing, delegation, and human interaction.
- **The web UI** is assistant-agnostic interaction: inbox, steering, visualization, and approvals.

The boundaries have to earn their existence, and no component is mandatory: a routine operational issue might use thicket and scoped tools without mill, and a compiler run might use croft without any agent. The model is replaceable; tests, evidence, operational knowledge, policy, work state, and recovery guarantees are not. Autonomy should grow as recovery, validation, and authorization are demonstrated, not just because models get more capable.

## What stayed open

- The smallest useful evidence pipeline, with exact build provenance and safe artifact retention.
- How almanac consumes journals durably, and how host findings reconcile with skift; when an operational issue warrants mill rather than routine remediation.
- The classifier's inputs and aggregation, and how its accuracy, suppressions, privacy, and replay are evaluated.
- croft's minimum interface for capabilities, placement, admission, and leases, and how much of it systemd's execution and isolation primitives already supply.
- Whether thicket is an addressing and delegation layer, a set of protocol adapters, or something else, and how it relates to croft and external assistants.
- The smallest AG-UI integration that makes incident visualizations and graph steering useful.
- The trust and approval boundaries for routine remediation, security incidents, test hardware, and production updates.
