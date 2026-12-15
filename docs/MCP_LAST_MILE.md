# Why we built our own MCP infrastructure

An AI agent can understand a financial workflow without having a reliable way to participate in it.

That was a practical problem for ASUMASNAM. Agents needed to access operating state, obtain evidence, coordinate work and interact with external services without relying on a human to transfer information between systems.

## Why MCP?

Model Context Protocol (MCP) gives AI clients a standardized way to discover and call tools exposed by a server.

We built custom MCP infrastructure because our business had its own state, workflows and operating boundaries. Existing external services supplied capabilities such as market observations; our own interfaces connected agents to the business context and its governed workflows.

The protocol was the connection. Reliability still had to be engineered.

## The last mile: Project Luna

Consider a financial monitoring agent asked for an observation of a specific instrument. It returns a valid-looking quote, but the request has expired or the quote refers to a different instrument.

A successful tool call alone cannot establish that the evidence is usable.

Project Luna addresses this problem in our operating system by separating the request, its temporary ownership, the external observation and the gateway's acceptance of that evidence.

```text
Business needs evidence
        |
Agent claims a bounded request
        |
External MCP tool supplies observation
        |
Gateway checks identity, timing and ownership
        |
Accept usable evidence or record why it cannot be used
```

If a receiver is interrupted, responsibility can be recovered. If evidence is late, conflicting or missing, the system can record that outcome rather than silently treating it as valid. Observation authority remains separate from financial execution authority.

## Why this matters beyond trading

Consider portfolio monitoring, reconciliation or financial risk reporting. Each can encounter stale data, interrupted agents or inconsistent state. Connecting another tool may be easy; deciding what the business can safely do with its return is the harder problem.

A useful design question: **what must be true before a tool result becomes business evidence?**

We welcome discussion from MCP and financial AI builders working on this boundary, especially evidence freshness, interruption recovery and shared state.

The [existing runnable reliability example](../reference/README.md) demonstrates a related durable-work pattern using synthetic data. It illustrates event custody rather than the live Luna workflow. Production MCP code and proprietary financial logic remain private.

[Back to our engineering journey](FINANCIAL_AI_JOURNEY.md)
