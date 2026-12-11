---
paths:
  - "**/src/test/**"
  - "**/src/integrationTest/**"
  - "**/src/testFixtures/**"
---

# Testing

Applies to every test. `integration-tests.md` adds the rules for `*IT` tests, and `test-fixtures.md` the rules for building fixtures.

## What a test is for

A test earns its place if it fails when behaviour breaks and keeps passing through refactors that don't change behaviour. A test that can't fail, or that breaks on harmless refactors, is worse than no test.

- Don't add a test to cover a line. Add one to pin a behaviour.
- Fewer, sharper tests beat many shallow ones. Deleting a redundant or tautological test is a good change.

## Which level

Test each behaviour once, at the lowest level where it can be observed, plus one test higher up proving it's wired in.

| Level | Covers | How |
|---|---|---|
| Tiny types | Every invariant: validation, normalisation, limits | Plain JUnit, `@ParameterizedTest` |
| Domain rules | Business rules, where there are any | Plain JUnit, plain values |
| Services | Every result each operation can return | Plain JUnit + in-memory fakes |
| Repository contract | Behaviour of each repository | One abstract suite, run against in-memory **and** Postgres |
| HTTP integration | Wiring: each result's status code, error mapping, validation, real Postgres | `@IntegrationTest` + API drivers over real HTTP |
| API contract | Exact wire format of each endpoint | Inline JSON, strict comparison |

Only the last two, and the Postgres run of the repository contract, start Spring and Docker.

For example:

- A service test proves that registering with a taken email returns `EmailTaken`, and one HTTP integration test proves that `EmailTaken` becomes a 409. Neither repeats the other.
- Email format rules are tested exhaustively in `EmailTest`, and one HTTP test proves that an invalid email gets a 400.

An error mapping that no ordinary request can reach, such as the one for the database's own duplicate-key error, gets a plain unit test on the handler class.

## Test data

- Test data comes from the builders, with only the fields the test is about set. Builders go through the real `of()` factories, so a model change fails at compile time, in the builder, where it's obvious. JSON goes stale silently: Jackson, as Spring Boot sets it up, ignores unknown properties, so a renamed field in a JSON request body is just dropped and the test can still pass.
- No JSON strings as request bodies and no JSON in setup. JSON is allowed only where it is the wire format: API contract tests (inline), and WireMock stubs of external services we don't own.
- No `@Sql` scripts or SQL insert fixtures. Persist test data through the application's own repositories using builders (the `Given` helper).
- If the builder you need doesn't exist, read `test-fixtures.md` before adding it.

## Tiny type tests

Validation lives in the tiny types, so that's where it's tested: thoroughly, and once.

- Each tiny type has its own test class. It covers accepted values; each kind of rejection (null, blank, too short, too long, bad format); values exactly at, just below and just above every limit; normalisation (trimming, case) if the type does any; and equality if it's custom.
- Use `@ParameterizedTest` for lists of values, with a `name` pattern so each case reads on its own in reports, e.g. `@ParameterizedTest(name = "rejects \"{0}\"")`.
- Assert the specific exception type, and the message if callers or the API rely on it. "It throws" isn't enough.
- No other test re-tests these rules. Other tests get valid tiny types from builders.
- How tiny types map to columns and to JSON is proven by round-trips: the repository contract tests (database) and the API contract tests (wire).

## Service and repository tests

- Service tests are plain JUnit against the in-memory fakes (repositories and gateways) and the test ID generator (plus the fixed clock, if the service uses one). They assert on the result returned and on what's now stored, never on which calls were made. They need no Spring and no Docker, so they're fast, and they're what PIT runs against.
- Each repository has one abstract contract test holding all of its behaviour tests: save/load round-trip, update, delete, not found, uniqueness, ordering, filtering and paging, whatever the interface offers. Two subclasses run it, `InMemory…Test` and `Postgres…IT`, and both must pass. That's what stops the fake drifting from the real thing.
- The contract's tests have a `@DisplayName`, because they run as an `*IT` too.
- Where a Java collection and Postgres can disagree, the contract's test data makes them show it: mixed-case and accented text for ordering and matching, and more rows than one page for paging.
- The fake has no transactions. Anything that depends on a rollback is tested through the HTTP integration tests.

```java
// Illustrative. Map onto the real domain types.
abstract class CustomerRepositoryContract {
    protected abstract CustomerRepository repository();

    @Test
    @DisplayName("Rejects a second customer with the same email")
    void rejectsADuplicateEmail() {
        repository().save(aCustomer().withEmail("dup@acme.test").build());

        assertThatThrownBy(() -> repository().save(aCustomer().withEmail("dup@acme.test").build()))
            .isInstanceOf(DuplicateEmailException.class);
    }
}

class InMemoryCustomerRepositoryTest extends CustomerRepositoryContract {
    private final CustomerRepository repository = new InMemoryCustomerRepository();
    @Override protected CustomerRepository repository() { return repository; }
}

@IntegrationTest
@DisplayName("Customer repository on Postgres")
class PostgresCustomerRepositoryIT extends CustomerRepositoryContract {
    @Autowired PostgresCustomerRepository repository;
    @Override protected CustomerRepository repository() { return repository; }
}

class CustomerServiceTest {
    private final InMemoryCustomerRepository customers = new InMemoryCustomerRepository();
    private final CustomerService service = new CustomerService(customers, new TestIdGenerator());

    @Test
    @DisplayName("Won't register a second customer with the same email")
    void returnsEmailTakenForADuplicateEmail() {
        customers.save(aCustomer().withEmail("taken@acme.test").build());

        var result = service.register(aRegistration().withEmail("taken@acme.test").build());

        assertThat(result).isEqualTo(new EmailTaken(Email.of("taken@acme.test")));
    }
}
```

## Mocks

- Default: no Mockito. Anything this codebase owns is used for real or swapped for an in-memory fake. Values, tiny types, entities and DTOs are never mocked.
- A mock is allowed only at the boundary to a system we don't own, where neither a fake nor WireMock is practical. It needs a one-line comment saying why.
- Stubbing a dependency to return X and then asserting that the result is X tests nothing. Don't write these.
- Only `verify()` a call when the outbound call is itself the behaviour under test.

## Writing a test

- Test methods are camelCase and name the behaviour, not the method: `rejectsADuplicateEmail`, not `testSave`, `shouldWork` or `rejects_a_duplicate_email`.
- Unit tests add a `@DisplayName` when the method name doesn't read clearly on its own. Integration and contract tests always have one (see `integration-tests.md`).
- Group scenarios with `@Nested` classes, each with its own `@DisplayName`, so reports read as sentences: *Creating a customer › rejects a duplicate email*.
- Arrange, act and assert, separated by blank lines. One behaviour per test.
- Arrange shows only the values this test is about; everything else comes from builder defaults. If arrange runs past five or so lines, a builder or `Given` helper is missing. Add it rather than inlining the setup.
- Use AssertJ throughout. Assert exact values, and whole objects where you can (`equals` on records, or `usingRecursiveComparison()`). Result types are records, so assert the whole result, not just its type. A presence check (`isNotNull`, `isPresent`, `isNotEmpty`) is never the only assertion.
- Keep tests deterministic: no `Thread.sleep`, no system clock, and no dependence on test order or on data left by another test. Randomness is for uniqueness only, never for values that affect behaviour.
- Tests run in random order, set in `junit-platform.properties`. The seed is logged, and `junit.jupiter.execution.order.random.seed` replays a run.
- No `@Disabled`, no assumptions, no commented-out tests and no retries. A failing or flaky test gets fixed, or deleted with a reason.
- Don't test getters, setters, record accessors, Lombok output, constructors that only assign, private methods (go through the public API), the behaviour of Spring, Jackson or Spring Data themselves, or log output.

## Where things live

- Test packages mirror the production layout: a test sits in the same feature and role package as the class it tests.
- Unit tests live in `src/test`, are named `*Test`, and run in the normal test task.
- Integration and contract tests live in the `integrationTest` source set, are named `*IT`, and run in their own task, so the fast loop stays fast. (On Maven, they sit in `src/test` and Failsafe runs them.)
- Fixtures live in the `testFixtures` source set (Gradle's `java-test-fixtures`), in the same packages as the classes they stand in for. On Maven, they go in a `fixtures` test package instead. That covers builders, in-memory fakes, `Given`, API drivers, `TestTime`, `TestIdGenerator`, `DatabaseCleaner` and `@IntegrationTest`.
