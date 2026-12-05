# Examples

Every example is self-contained (no cross-example imports) and has its own `README.md`. The full catalog is
[`doc/06_exemples.md`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/blob/main/doc/06_exemples.md).
Examples demonstrate an implementation; they do not establish new rules.

## Robot Framework

| Example | Target | Suites | Notes |
|---|---|---|---|
| [`adopet_ui`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/exemples/exemple_robot_framework/adopet_ui) | AdoPet demo front-end (UI, Browser library) | US-001 | SCENARIO journeys, FLOW-owned assertions, LOCATORS inside POM (ADR-008), browser provisioned by a documented suite fixture |
| [`petstore_api_v_2`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/exemples/exemple_robot_framework/petstore_api_v_2) | Swagger Petstore v2 public demo | US-003–US-022 | All 20 operations; seed-data pattern (ADR-004, ADR-009); ownership markers; a `KNOWN_ISSUES.md` of discrepancies observed on the live server |
| [`petstore_api_v_3_1`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/exemples/exemple_robot_framework/petstore_api_v_3_1) | Swagger Petstore OpenAPI 3.1 reference server | US-002, US-023–US-024 | Same pattern on OpenAPI 3.1 |
| [`viacep`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/exemples/exemple_robot_framework/viacep) | ViaCEP postal-code API | US-025–US-026 | No published spec; the FLOW dispatcher routes on a scenario name, not a status code |
| [`openfinance_b3_pipeline_v1`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/exemples/exemple_robot_framework/openfinance_b3_pipeline_v1) | B3 pipeline v1 LCI Swagger specification (documentation only) | US-027–US-034 | LKDF applied to real corporate API documentation; every assertion is spec-derived and not verified against an implementation; request payloads validated against the contract before sending |

## Playwright (TypeScript)

| Example | Target | Suites | Notes |
|---|---|---|---|
| [`viacep`](https://github.com/dufelizardo/Layered-Keyword-Driven-Framework-LKDF/tree/main/exemples/exemple_playwright/viacep) | ViaCEP postal-code API | US-025–US-026 | The same business requirement as the Robot version in a second tool, so it keeps the same suite IDs |

## Suite IDs

`US-0NN` is a convention of this repository, numbered globally across examples, not an LKDF requirement. A second
implementation of the same requirement in another tool keeps the same ID.
