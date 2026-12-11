---
paths:
  - "pom.xml"
  - "build.gradle*"
  - ".github/workflows/**"
  - "**/src/test/**/enforcement/**"
  - "docs/mutation-notes.md"
  - "**/target/pit-reports/**"
  - "**/build/reports/pitest/**"
---

# Enforcement

A rule that only lives in a document will drift, so each one is backed by something that fails the build: PIT, ArchUnit and CI.

## Mutation testing (PIT)

- PIT runs over the unit tests only. Set `targetTests` to the `*Test` classes, so it never starts Spring or Docker. It mutates the `domain` and `application` packages, where the rules and results live. Controllers and adapters are proven by the integration and contract tests. That scoping is deliberate, so record it in a comment in the build file.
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

- `domain` depends on Spring, JPA, Jackson, Bean Validation, `application` or `adapter`
- `application` depends on `adapter`, or on anything from Spring besides `@Service` and `@Transactional`
- a controller depends on a repository rather than a service
- `adapter.web` and `adapter.postgres` depend on each other
- `domain` or `application` calls the no-argument `Instant.now()`, `LocalDate.now()` or `LocalDateTime.now()`, or `UUID.randomUUID()`, because time and IDs come in through `Clock` and `IdGenerator`
- ArchUnit's built-in `GeneralCodingRules` are broken: no field injection, no generic exceptions, no `System.out`, no `java.util.logging`

ArchUnit's `layeredArchitecture()` covers the dependencies between our own packages in one rule; the framework bans are separate rules.

Test code fails the build on:

- Spring test annotations used outside `@IntegrationTest`
- `@MockBean`, `@MockitoBean`, `@SpyBean`, `@MockitoSpyBean`, `@DirtiesContext`, `@Sql` or `@Transactional` in tests
- MockMvc in integration tests
- Mockito outside an explicit allow-list
- `@Disabled`, JUnit's conditional-execution annotations and `Assumptions`, so no test is quietly skipped
- calls to `Thread.sleep`
- test method names that aren't camelCase
- integration or contract tests without a `@DisplayName`
- any `.json` file under `src/test/resources` outside the WireMock stubs folder (a plain test, not an ArchUnit rule)

If existing code breaks a rule when the rule is added, fix it in the same change if that's small. If it isn't, wrap the rule in ArchUnit's `FreezingArchRule` so only new violations fail the build, and shrink the frozen list over time.

## CI

CI runs the unit tests (which include the `enforcement` package), the integration tests and PIT on every pull request, and all three must pass before merge. Builds don't retry failed tests.
