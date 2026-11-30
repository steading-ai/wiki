---
type: topic
summary: What Steading is, its components, and how they fit together.
---
# Steading

Steading is a suite of software, and the project that builds it. Its website is [stead.ing](https://stead.ing/).[^steading] The name comes from homesteading: Steading is yours to build and customize to suit your "land." Each product offers a unique piece of the puzzle, so you start with what you need and swap pieces out.[^thicket] The [principles](principles.md) hold across all of it.

## Why

This kind of automation should be a commodity anyone can get, without a sales call, and the world is better with an open-source option. Nobody should have to build a software factory from scratch to benefit from one.[^governance] The architecture comes from using the tools, not from guessing what people might need.[^governance]

## Components

- [horizon](horizon.md) holds what you're exploring and the direction you've chosen.[^horizon]
- [skift](skift.md) tracks the work.
- [mill](mill.md) works the stream of tasks in skift.
- [almanac](almanac.md) watches the world and gets eventful things into skift.
- [croft](croft.md) runs work in sandboxes and enforces their boundaries.
- [The gateway](gateway.md) brokers inference and limits what agents can do.
- [thicket](thicket.md) lets agents communicate and delegate to one another.
- [kb](kb.md) is a knowledge base that agents query and that corrects itself.
- [The web UI](web-ui.md) shows the system to people.

[Repositories](repositories.md) says which repository holds each one.

```mermaid
flowchart LR
  you([You]) --> steer
  subgraph steer [Steer]
    assistant[Assistant]
    webui[Web UI]
    horizon
  end
  steer --> skift
  almanac --> skift
  skift --> mill
  mill --> run
  subgraph run [Run]
    croft
    gateway
  end

  classDef concept stroke-dasharray: 5 5
  class croft,gateway,horizon concept
```

croft, the gateway, and horizon are dashed because they don't exist yet; mill does the work of croft and the gateway for now.[^croft][^mill][^horizon]

## Engineering foundations

Steading's products share most of their engineering: packaging, systemd integration, health checks, logging, configuration, migrations, linting, tests, CI, releases, and MCP and CLI generation.[^gk] [Groundskeeper](groundskeeper.md) is the proposed way to make those decisions once and keep every repository current with them, and [Workshop](workshop.md) the proposed home for the implementations they share. Together they aim to make a polyrepo of products cheap for one person or a small team to maintain.[^gk][^workshop]

## More than a software factory

Steading's architecture is one you can diagram and point to when discussing software factories, but Steading doesn't have to be a software factory the way most people think of one.[^almanac][^thicket] The stack is meant to be malleable. For algorithmic trading, an almanac workflow could watch Alpaca's websocket and webhooks, EDGAR filings, and the news. Trading hypotheses go to an assistant, which files skift nodes to investigate, run backtests, and kick off research, then reports back with findings. The whole system works autonomously and you steer it whenever you choose, which leaves you free for the unique pieces: integrations, data sourcing, and the trading system itself.[^thicket]

The same loop can maintain your own systems. Crashes, failed upgrades, regressions, and failed health checks become evidence; almanac evaluates it, skift tracks the work, mill investigates and fixes, and the validated fix is deployed and produces new evidence. The outcome is a feedback loop that autonomously maintains and improves reliability.[^systemd] Routine remediation needn't pass through every component or become engineering work.[^systemd]

## Names

The components follow a cottagecore naming convention.[^thicket]

- **Steading:** homesteading.[^thicket]
- **skift:** a mix of Middle English and Scandinavian: shift, change, and switch, with plot, allot, and divide. Loosely, to share or portion a lot.[^thicket][^almanac]
- **mill:** works a stream of portioned tasks from skift.[^thicket][^almanac]
- **almanac:** a farmer's almanac, with its forecasts and moon cycles.[^almanac]
- **croft:** provisions the sandboxes and enforces the boundaries.[^thicket]
- **horizon:** for the suite's cottagecore and landscape associations, chosen over Compass, Cairn, and Prospect.[^horizon]

## In the open

Steading is built in the open, in the [steading-ai](https://github.com/steading-ai) GitHub organization, because building in the open and collaborating with others is more fulfilling.[^mill][^almanac] Steading is trying to grow a community of people who want exactly this system and architecture.[^steading] See [community](community.md), [governance](governance.md), and [contributing](contributing.md).

[^steading]: [Projects interview: steading](../sources/202611150814-projects-in-ivys-words.md#steading-aisteading)
[^thicket]: [Projects interview: thicket](../sources/202611150814-projects-in-ivys-words.md#steading-aithicket)
[^almanac]: [Projects interview: almanac](../sources/202611150814-projects-in-ivys-words.md#steading-aialmanac)
[^systemd]: [Systemd-native agentic infrastructure](../sources/202611290609-systemd-native-agentic-infrastructure.md)
[^governance]: [Projects interview: governance](../sources/202611150814-projects-in-ivys-words.md#governance)
[^mill]: [Projects interview: mill](../sources/202611150814-projects-in-ivys-words.md#steading-aimill)
[^croft]: [Projects interview: croft](../sources/202611150814-projects-in-ivys-words.md#steading-aicroft)
[^gk]: [Groundskeeper: evolving engineering foundations](../sources/202611300157-groundskeeper-engineering-foundations.md)
[^workshop]: [Workshop and repository boundaries](../sources/202611300216-workshop-repository-boundaries.md)
[^horizon]: [horizon for exploration and direction](../sources/202611290530-horizon-direction-and-exploration.md)
