# Layered Keyword-Driven Framework (LKDF)

LKDF is a reference architecture for test automation. It combines the **Page Object Model**, **Keyword-Driven** and
**Data-Driven Testing** with layered-architecture separation of concerns, and organizes every automated check into
four layers with distinct responsibilities and a downward dependency direction:

```
TEST → SCENARIO → FLOW → POM        functional execution order
POM → FLOW → SCENARIO → TEST        implementation order
```

The goal is to reduce coupling, limit the impact of changes and make maintenance more predictable. LKDF does not by
itself guarantee the absence of flaky tests or a specific maintenance-cost curve (see ADR-007).

## Start here

| Page | What it covers |
|---|---|
| [[Architecture]] | The four layers, their responsibilities and the four structural prohibitions |
| [[Architecture Decision Records]] | The nine accepted ADRs and what each one decides |
| [[Examples]] | The worked examples in Robot Framework and Playwright, and the suite IDs |
| [[Getting Started]] | How to run an example and how to use the agent kit (`AGENTS.md`, `agent/`) |

## Source of truth

This wiki is an entry point. The authoritative documents live in the repository:

- [`README.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/README.md) (§1–4: the
  foundational principles), also in [Portuguese](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/README-pt.md)
- [`doc/adr/`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/doc/adr): the accepted
  architectural decisions. When a document conflicts with an accepted ADR, the ADR prevails
- [`WHITEPAPER.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/WHITEPAPER.md): the
  rationale, also in [Portuguese](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/WHITEPAPER-pt.md)
- [`AGENTS.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/AGENTS.md) and
  [`agent/`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/agent): the portable kit for
  AI coding agents

License: MIT.
