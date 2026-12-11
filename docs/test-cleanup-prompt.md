Read every file in `.claude/rules/` in full, including the `paths:` list at the top of each. Together they are now the standard for this repo, and your job is to bring the existing test suite up to the testing rules. `architecture.md` is where the production code is heading, but restructuring it isn't part of this job.

The goal is a suite that catches real regressions, survives refactoring and reads cleanly. It is not a higher coverage number. Deleting, merging and shrinking tests are all good outcomes. Keep it simple: don't add test infrastructure that no test needs yet.

Don't change production behaviour. The only production changes allowed are testability seams, such as injecting a `Clock` or an `IdGenerator`, or introducing a repository interface we own. List each one.

Test the code as it is today. Where a service still throws for an expected outcome, assert the exception. Don't convert it to a result type in this job.

If you can't get something passing without breaking a rule, stop and tell me. That's a good outcome, not a failure. Never get there by weakening, skipping or deleting a test.

Work in phases. Where a phase says STOP, stop and wait for me.

## Phase 1: Audit (no changes to tests or production code)

1. **Stack.** Record the versions of Java, Spring Boot, JUnit, Testcontainers, PIT, ArchUnit and LSD, and whether the build is Maven or Gradle. `test-fixtures.md` names different HTTP test clients and LSD setups for different versions, so say which apply here.
2. **Instruction files.** Each rule file only loads for files that match its `paths:` list. Check every list against this repo's layout (source sets, the build file, the CI config, where PIT writes its report) and list any pattern that wouldn't match. Also list anything in `CLAUDE.md`, or any other instruction file, that repeats or contradicts these rules.
3. **Baseline.** Run the build and record:
   - unit test count and run time
   - integration test count and run time
   - tests that are disabled or skipped
   - how many Spring application contexts start during the integration run (turn on DEBUG for `org.springframework.test.context.cache` and count the cache misses)
   - how many integration tests appear in the LSD report
   - PIT mutation score and test strength (add PIT to the build if it isn't there yet)
   - line coverage, for reference only
4. **Classify** every test class as keep, rewrite, merge or delete, with a one-line reason for each.
5. **List every breach of the testing rules**, with file and count. In particular, look for:
   - mocked repositories or other types we own
   - tests that assert a value they stubbed
   - JSON files or JSON strings outside WireMock stubs
   - `@Sql` scripts or SQL fixtures
   - `@MockBean`, `@MockitoBean` or `@DirtiesContext`
   - `@Transactional` tests
   - H2
   - MockMvc in integration tests
   - Spring test config that varies between classes
   - validation re-tested above the tiny types
   - tests of getters or framework behaviour
   - `Thread.sleep`
   - `@Disabled` or conditionally skipped tests, and test retries in the build
   - presence-only assertions
   - random-object generators
   - snake_case test names, and integration tests without a `@DisplayName`
6. **LSD.** Describe how LSD is wired today: which LSD libraries, where it's registered, what it captures, and which HTTP client the tests use. Flag anything that would stop a test, or a request, from showing up in the report.
7. **Seams.** List the production changes you'd need for testability.
8. **Architecture gaps.** Note where the production code departs from `architecture.md`, as input for a later piece of work. That includes services that throw exceptions for expected outcomes instead of returning result types. Don't fix them now.

Write all of this to `TEST_AUDIT.md`. STOP.

## Phase 2: Foundations

First, fix any `paths:` pattern the audit flagged, and propose an edit for anything in `CLAUDE.md` that repeats or contradicts the rules. Then add a Claude Code Stop hook that runs the unit tests and hands any failures back to you, so a session can't finish with them failing. Have it check `stop_hook_active`, so it can't loop.

Then build the fixtures, before rewriting any tests:

- builders for every domain object and request DTO, and for any commands (tiny types just use `of()`)
- `@IntegrationTest`, the Testcontainers config, `DatabaseCleaner`, the fixed `Clock`, `TestIdGenerator`, the reset extension and any LSD wiring
- `Given`, and the API drivers on the HTTP test client `test-fixtures.md` names for this Spring Boot version
- an in-memory fake for each repository, with its repository contract test, and for each external-system gateway
- PIT configured as `enforcement.md` describes
- `junit-platform.properties` with random test order

Then rewrite one test of each kind (a tiny type test, a service test, an HTTP integration test and a contract test). Show them to me with the builders they use, the LSD report for the HTTP integration test, and the hook. STOP.

## Phase 3: Migrate

Work one resource or aggregate at a time. Rewrite, merge or delete tests as the audit says. Run the unit and integration tests, and check the LSD report still covers every integration test. Then commit, with a message listing the tests added, removed and rewritten.

If a rewritten test exposes a real bug, stop and tell me. Don't fix it silently, and don't write the test to expect the bug.

## Phase 4: Mutation pass and lock-in

Run PIT and triage every surviving mutant as `enforcement.md` describes. Add the `enforcement` test package (the ArchUnit rules and the JSON check). Set the PIT threshold to the score you reached, rounded down.

Then lock it in. Show me each of these before you commit it:

- Claude Code permission rules, so that you need my approval to edit a `*ContractIT` file, anything in the `enforcement` package, or the build file (where the PIT threshold lives).
- CI that runs the unit tests, the integration tests and PIT on every pull request and fails on any of them. If there's no CI yet, propose a workflow instead of adding one.
- The rule files, with each illustrative code sample replaced by a one-line pointer to the real class that now shows the pattern. Real code can't go stale the way a sample can.

## Phase 5: Report

Give me a before-and-after table covering:

- unit and integration test counts
- run times
- disabled or skipped tests
- Spring contexts started
- integration tests in the LSD report
- JSON files
- Mockito usages
- mutation score and test strength
- line coverage

Then list:

- the equivalent mutants left
- anything you couldn't bring up to standard, and why
- any rule that didn't fit this codebase, with the edit you'd propose

Don't deviate from the standard silently.
