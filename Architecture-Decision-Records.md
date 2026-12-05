# Architecture Decision Records

The ADRs live in [`doc/adr/`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/doc/adr)
(index: [`doc/README.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/README.md)).
They are written in Portuguese.

**Accepted** means the decision was approved to guide implementation. It does not mean it is already implemented
everywhere; "Implemented" is used only after the code, configuration and pipelines were checked.

| ADR | Decision | Status |
|---|---|---|
| [ADR-001](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/adr/ADR-001-layer-boundaries.md) | Responsibilities and boundaries of the four layers | Accepted |
| [ADR-002](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/adr/ADR-002-dependency-direction-and-abstractions.md) | Dependency direction and the use of abstractions | Accepted |
| [ADR-003](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/adr/ADR-003-assertion-ownership.md) | Ownership of assertions | Accepted |
| [ADR-004](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/adr/ADR-004-test-data-and-parameterization.md) | Test data and parameterization | Accepted |
| [ADR-005](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/adr/ADR-005-technical-adapters-and-pom-scope.md) | POM scope and technical adapters | Accepted |
| [ADR-006](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/adr/ADR-006-architecture-enforcement.md) | Automated verification of the architectural rules | Accepted |
| [ADR-007](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/adr/ADR-007-claims-and-measurement.md) | Evidence for scalability and reliability claims | Accepted |
| [ADR-008](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/adr/ADR-008-locators-as-pom-substructure.md) | LOCATORS as a structure subordinate to POM | Accepted |
| [ADR-009](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/adr/ADR-009-cross-operation-composition-in-scenario.md) | Dependency between FLOWs of distinct operations: composition belongs to SCENARIO | Accepted |

When a document conflicts with an accepted ADR, the ADR prevails. If two accepted ADRs appear to conflict, the
conflict is raised for analysis instead of silently picking one.
