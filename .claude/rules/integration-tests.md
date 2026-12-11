---
paths:
  - "**/src/test/**/*IT.java"
  - "**/src/integrationTest/**"
---

# Integration and contract tests

For `*IT` tests, the ones that start Spring and Postgres. Everything in `testing.md` applies too.

## One Spring context

Every variation in test configuration makes Spring build another application context, and that's what makes Spring suites slow. So the whole suite shares one.

- Every Spring test uses `@IntegrationTest` and no other Spring test annotation. No direct `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest` or `@DataJdbcTest`. No per-class `@ActiveProfiles`, `@TestPropertySource` or `@Import`.
- Never use `@MockBean`, `@MockitoBean`, `@SpyBean`, `@MockitoSpyBean` or `@DirtiesContext`. If a test seems to need one, stop and raise it.
- No `@Transactional` on tests. The request is served on the server's own thread, in its own transaction, so a rollback in the test wouldn't undo it. It also hides flush, lazy-loading and transaction-boundary bugs.

## Real HTTP, real Postgres

- The app runs on a random port, and tests call it over real HTTP, so real serialisation, validation and error handling are in play. No MockMvc.
- Requests are made only through the API drivers, one per resource. That keeps HTTP boilerplate out of test bodies and means LSD sees every request. A driver returns an `ApiResponse<T>`: the status, the typed body on success, and the error body otherwise. It never throws on a 4xx or 5xx, so tests assert on the status directly.
- Postgres is real: Testcontainers, the same major version as production, the real migrations applied. Never H2 or another substitute.
- Every test starts from empty tables. Set up data with `Given`, which persists builder-made data through the real repositories and returns it, e.g. `given.customer(aCustomer().withStatus(DORMANT))`.
- Time is fixed at `TestTime.NOW`, and new IDs are predictable and reset before each test.
- Integration tests run one at a time, because they share a database. Unit tests can run in parallel.
- External HTTP dependencies, if there are any, are stubbed with WireMock.
- If endpoints are secured, each access rule gets one test that a caller without the right credentials is refused.

```java
// Illustrative. Map onto the real domain types.
@IntegrationTest
@DisplayName("Customer endpoints")
class CustomerEndpointsIT {
    @Autowired Given given;
    @Autowired CustomerApi customerApi;

    @Test
    @DisplayName("Returns a customer that exists")
    void returnsAnExistingCustomer() {
        var customer = given.customer(aCustomer().withName("Acme Trading Ltd"));

        var response = customerApi.get(customer.id());

        assertThat(response.status()).isEqualTo(HttpStatus.OK);
        assertThat(response.body().name()).isEqualTo("Acme Trading Ltd");
    }

    @Test
    @DisplayName("Returns 404 when the customer doesn't exist")
    void returns404ForAnUnknownCustomer() {
        var response = customerApi.get(CustomerId.of(UUID.randomUUID()));

        assertThat(response.status()).isEqualTo(HttpStatus.NOT_FOUND);
    }
}
```

## Display names and LSD

LSD (Living Sequence Diagrams) turns the integration tests into sequence diagrams, so the suite doubles as living documentation of what the service does.

- Every `*IT` class and every test in it has a `@DisplayName`, written as a plain-English acceptance criterion, e.g. "Rejects a second customer with the same email". LSD uses it as the scenario title, so write it for someone who isn't an engineer. The report can then double as evidence that the acceptance criteria are met.
- Every request a test makes shows up in that test's diagram. If one doesn't, fix the wiring (see `test-fixtures.md`). Don't leave the test undrawn.
- No per-class LSD setup. LSD, and the names on the diagram (the caller and this service), are set once for the suite.
- Unit tests stay out of LSD, since there's nothing to draw.

## API contract tests

Builders can't catch a wire-format change. Rename a DTO field and the builder and the code under test change together, so every test still passes while every client breaks. Contract tests are where the JSON is pinned.

- One `…ContractIT` per resource. For each endpoint, one test sends a literal JSON request (every field, optional ones included) through the same HTTP client the drivers use. It then compares the literal JSON response body strictly (JSONAssert in strict mode): exact field names, nesting and types, nothing extra, nothing missing.
- One more test per resource pins the error body in the same way.
- The JSON lives inline as text blocks beside the test, never in resource files. Use fixed data (explicit IDs via builders, the fixed clock and the test ID generator) so it's deterministic.
- A failing contract test means the API changed. Unless that was the task, stop (see `standards.md`).
