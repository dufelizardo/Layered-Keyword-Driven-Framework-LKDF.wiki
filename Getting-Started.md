# Getting Started

## Run a Robot Framework example

Each example has a self-locating run script that writes the reports to the example's own `results/` folder and
forwards extra arguments to `robot`:

```bash
cd exemples/exemple_robot_framework/petstore_api_v_2
./run_tests.sh --dryrun     # syntax and import check only, no HTTP
./run_tests.sh              # full run against the example's target
```

On Windows use `run_tests.ps1`. Some examples need variables: for example `openfinance_b3_pipeline_v1` has no default
host and needs `--variable HOST_URL:<url>`. Each example's README lists its exact commands.

## Add a test the LKDF way

1. Read the foundational principles (README §1–4) and the accepted ADRs.
2. Find the closest existing example and read one full operation: POM, FLOW, SCENARIO and TEST.
3. Write a short implementation plan before touching any file: operation, scenarios, keywords, datasets and their
   contracts.
4. Implement bottom-up: POM → FLOW → SCENARIO → TEST.
5. Self-check against the Responsibility Assignment Matrix and the four prohibitions (see [[Architecture]]).

The step-by-step procedure is
[`agent/IMPLEMENTATION.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/agent/IMPLEMENTATION.md),
and starting files for each layer, in API and UI form, are in
[`agent/templates/`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/agent/templates).

## Working with AI coding agents

[`AGENTS.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/AGENTS.md) is the entry
point for any AI agent working in the repository: the read order, the mandatory planning checkpoint and the operating
rules (for example, git operations need their own explicit authorization).
[`agent/ARCHITECTURE.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/agent/ARCHITECTURE.md)
and `agent/IMPLEMENTATION.md` are portable: they were written to be copied into another project
(see [`agent/README.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/agent/README.md)).
