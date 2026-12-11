---
paths:
  - "pom.xml"
  - "build.gradle*"
  - ".github/workflows/**"
  - ".gitlab-ci.yml"
  - "**/src/test/**/enforcement/**"
  - "docs/mutation-notes.md"
  - "**/target/pit-reports/**"
  - "**/build/reports/pitest/**"
---

# Enforcement

A rule that only lives in a document will drift, so each one is backed by something that fails the build: PIT, ArchUnit and CI.

## Mutation testing (PIT)

- PIT runs over the unit tests only. Set `targetTests` to the `*Test` classes, so it never starts Spring or Docker. It mutates each feature's `type`, `validation` and `service` packages, where the rules and results live. Controllers, repositories, mappers and external-system clients are proven by the integration and contract tests. That scoping is deliberate, so record it in a comment in the build file.
- PIT needs `pitest-junit5-plugin` (on JUnit 6 too) and a `junit-platform-launcher` that matches the project's JUnit version. If PIT finds no tests or dies on startup, fix that. Don't drop PIT.
- The build fails below PIT's `mutationThreshold`. It's a ratchet: set it to the current score rounded down, raise it when the score improves, and never lower it.
- Line coverage is reported for information. It isn't gated.

When improving tests, start from PIT's surviving mutants, not from coverage gaps. Each survivor is a specific fault the suite would miss. Read test strength (mutants killed as a share of the mutants the tests actually reach) alongside mutation score: low strength means weak assertions, and a low score with high strength means untested code.

Put every surviving mutant into one of four buckets:

1. Missing behaviour test: add a test of observable behaviour.
2. Weak assertion: tighten the existing test.
3. Dead or unreachable code: delete the code.
4. Equivalent mutant, where no observable difference is possible: note it in `docs/mutation-notes.md` and don't test it.

Never write a test that pins implementation detail just to kill a mutant.

## ArchUnit

The rules, and the JSON check below, live in one `enforcement` test package. Use the ArchUnit JUnit module that matches the project's JUnit version (`archunit-junit6` for JUnit 6).

Production code fails the build when:

- a package inside a feature uses one that the table in `architecture.md` doesn't allow
- one feature uses another feature's `controller`, `repository`, `entity`, `mapper` or `dto`
- features depend on each other in a cycle
- `type` or `validation` depends on Spring, JPA, Jackson or Bean Validation
- a service uses anything from Spring besides `@Service` and `@Transactional`
- `common` depends on a feature or an external system's package, or anything depends on `config`
- an external system's package depends on a feature, or a feature uses its HTTP implementation rather than its gateway interface
- `type`, `validation` or `service` calls the no-argument `Instant.now()`, `LocalDate.now()` or `LocalDateTime.now()`, or `UUID.randomUUID()`, because time and IDs come in through `Clock` and `IdGenerator`
- ArchUnit's built-in `GeneralCodingRules` are broken: no field injection, no generic exceptions, no `System.out`, no `java.util.logging`

Write the feature rules with wildcard packages, such as `..service..` and `..controller..`, so one set of rules covers every feature, including ones added later. `slices().matching("<base package>.(*)..")` with `beFreeOfCycles()` covers the cycle rule.

Test code fails the build on:

- Spring test annotations used outside `@IntegrationTest`
- `@MockBean`, `@MockitoBean`, `@SpyBean`, `@MockitoSpyBean`, `@DirtiesContext`, `@Sql` or `@Transactional` in tests
- MockMvc in integration tests
- Mockito outside an explicit allow-list
- `@Disabled`, JUnit's conditional-execution annotations and `Assumptions`, so no test is quietly skipped
- calls to `Thread.sleep`
- test method names that aren't camelCase
- integration or contract tests without a `@DisplayName`
- any `.json` file in the test resources outside the WireMock stubs folder (a plain test, not an ArchUnit rule)

If existing code breaks a rule when the rule is added, fix it in the same change if that's small. If it isn't, wrap the rule in ArchUnit's `FreezingArchRule` so only new violations fail the build, and shrink the frozen list over time.

## CI

CI runs the unit tests (which include the `enforcement` package), the integration tests and PIT on every pull request, and all three must pass before merge. Builds don't retry failed tests.
