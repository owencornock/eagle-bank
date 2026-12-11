# Standards

How this repo is built and tested, for people and for Claude. This file is always loaded. Each file below loads when you open a file it covers; the `paths:` list at its top says which.

| File | Loads for | Covers |
|---|---|---|
| `architecture.md` | production code | feature packages, thin services, result types, external systems |
| `testing.md` | every test | what to test at which level, test data, unit tests, mocks, style |
| `integration-tests.md` | `*IT` tests | one Spring context, real HTTP and Postgres, LSD, API contracts |
| `test-fixtures.md` | test fixtures | builders, in-memory fakes, the shared Spring test setup |
| `enforcement.md` | build file, CI, enforcement tests, PIT reports | PIT, ArchUnit, CI |

## Reading the examples

The examples use an invented customer domain (`Customer`, `Email`, `RegisterCustomer`). They show the shape of a pattern, not code to write: use this repo's real types and names. The rules are literal, and so are the names of the shared pieces, such as `@IntegrationTest`, `Given`, `TestTime`, the `testFixtures` and `integrationTest` source sets, and the `*IT` suffix.

## Always

- Tests pin behaviour. Coverage is not a goal, and mutation score is a diagnostic, not a target.
- New behaviour starts from a failing test. Production code is never written ahead of the test that needs it, and tests are never backfilled afterwards.
- Never weaken, skip or delete a test, or loosen a build gate, to get a build through. That includes rewriting an assertion to match whatever the code now returns. When a test fails after a change, decide whether the behaviour change was intended, and say which.
- Use the simplest structure that keeps the code easy to change and easy to test. Add structure and test infrastructure when the code needs them, not before.

## Stop and say so

Don't work around any of these. Stop, say what you found, and wait for an answer.

- A task seems to need one of these rules broken, or a rule seems wrong for this codebase. Propose an edit to the rule file. Don't add a quiet exception.
- An API contract test fails and the task wasn't that API change. That's a breaking change, so don't edit the JSON to make it pass.
- Docker isn't available for the integration tests. Don't swap in another database, and don't skip them.
- The work needs a bigger restructure than the task asked for, such as re-layering a package or moving a service from exceptions to result types. Propose it first.

## Adding a feature

Work outside-in and test-first. At each step, write the smallest code that makes the current failing test pass. Skip any step that doesn't apply.

1. Write each acceptance criterion as the `@DisplayName` of a new integration test that goes through the API driver. Run it and watch it fail for the right reason (a 404, say, not a compile error somewhere else).
2. Add any new tiny types, with parameterised boundary cases.
3. If there's a business rule, write it as a pure function in `type` or `validation`, tested with plain values.
4. Add the service method and its result type, tested against the in-memory fakes. If a repository needs a new method, add cases to its contract test first, then implement it in both the fake and the Postgres repository.
5. Add the controller mapping, with a case for every result, and the endpoint's contract test (the one place JSON gets written).
6. Make the acceptance test pass. Check that the LSD diagram tells the story, then run PIT on the code you changed and triage any survivors as `enforcement.md` describes.
