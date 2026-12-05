# Architecture

Summary of [`README.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/README.md)
§1–4. The README and the accepted ADRs are authoritative.

## Three orders, three different things (ADR-001)

- **Functional execution order:** `TEST → SCENARIO → FLOW → POM`, the runtime control flow of a test.
- **Implementation order:** `POM → FLOW → SCENARIO → TEST`, each layer built on top of the one below.
- **Source-code dependencies:** a layer may depend on the immediately lower layer and, where defined, on common modules
  of its own layer. It must not skip layers or depend on a higher layer.

Composition and infrastructure mechanisms (runner fixtures, dependency injection) may provision technical resources
such as a browser or an HTTP session, provided they are documented and do not bypass the functional responsibilities.

## Responsibility Assignment Matrix

| Layer | Single responsibility | Must not contain |
|---|---|---|
| **TEST** | Declare and parameterize test cases and their data variants | Functional decision logic, acceptance/business assertions, technical selectors |
| **SCENARIO** | Compose the macro-level functional journey | Hardcoded business data, business decisions, its own assertions, direct calls to POM |
| **FLOW** | Process domain logic and own the functional assertions | UI selectors, raw URLs, direct use of driver engines or network/database clients |
| **POM** | Abstract and isolate the technical infrastructure | Business rules, functional/acceptance assertions, domain validations |

Composition of distinct operations belongs to **SCENARIO**: one operation's FLOW does not import or call the FLOW of
another operation. Common FLOWs that belong to no specific operation, such as schema validation, may be reused by any
FLOW (ADR-009).

## The four absolute structural prohibitions (README §4.1)

1. No layer may depend on a higher layer or bypass an intermediate one.
2. SCENARIO must not invoke POM.
3. FLOW must not operate driver engines or low-level clients directly; it delegates technical interaction to POM.
4. TEST must not contain functional decision logic or acceptance assertions.

## Data (ADR-004)

TEST selects and provides every dataset, including the payloads that seed preconditions. FLOW uses only what it
receives: no default argument values or inline literals standing in for test data. Each dataset has a documented
contract, and example data is synthetic.

## Verification of the rules (ADR-006)

Rules can be verified manually, automatically, or both; automation is recommended when it gives a proportional
benefit, but LKDF does not require it. In this repository the rules are verified by code review: no static
dependency check or CI workflow is configured. A project that adopts automated verification should document the
tool, version, configuration, rules covered, command and its actual CI integration.
