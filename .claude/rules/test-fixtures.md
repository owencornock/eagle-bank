---
paths:
  - "**/src/test/**/fixtures/**"
  - "**/src/testFixtures/**"
---

# Test fixtures

How to build what tests rely on: builders, in-memory fakes and the shared Spring test setup. Add a fixture when a test needs it, not before.

## Builders

- Every domain object, command and request DTO used in tests has a builder. Tiny types don't need one, because their `of()` is enough.
- Every field has a valid, realistic default, so a test sets only the fields it's about.
- `build()` goes through the real `of()` factory (or constructor). No reflection, no setters on a blank object, no ObjectMapper, and no random-object generators (Instancio, EasyRandom, Podam and the like). Adding a field must break the builder at compile time. That's the point.
- Fields that must be unique (IDs, emails, references) get a fresh value per builder, so two objects built in one test never trip a unique constraint.
- Builders hold tiny types. A `withX(String)` convenience overload is fine as long as it goes through the tiny type's `of()`.
- Default timestamps are `TestTime.NOW`, the instant the test `Clock` is fixed at, truncated to microseconds to match Postgres precision, so save/load round-trips compare equal.

```java
// Illustrative. Map onto the real domain types.
public final class CustomerBuilder {
    private CustomerId id = CustomerId.of(UUID.randomUUID());
    private CustomerName name = CustomerName.of("Acme Trading Ltd");
    private Email email = Email.of("owner-" + UUID.randomUUID() + "@acme.test");
    private CustomerStatus status = CustomerStatus.ACTIVE;

    public static CustomerBuilder aCustomer() { return new CustomerBuilder(); }

    public CustomerBuilder withId(CustomerId id) { this.id = id; return this; }
    public CustomerBuilder withName(String name) { this.name = CustomerName.of(name); return this; }
    public CustomerBuilder withEmail(String email) { this.email = Email.of(email); return this; }
    public CustomerBuilder withStatus(CustomerStatus status) { this.status = status; return this; }

    public Customer build() { return Customer.of(id, name, email, status); }
}
```

## In-memory fakes

- Every repository interface has two implementations: the Postgres one (production) and an in-memory fake (here).
- Every gateway to an external system has an in-memory fake too, which a test can set up to return each outcome the real system can.
- The fake enforces what the schema enforces (unique constraints, required fields), and both implementations throw the same domain exception when one is broken.
- A repository fake and the Postgres implementation pass the same contract test (see `testing.md`). If a gateway fake's behaviour matters to the tests, hold it to the HTTP implementation, run against WireMock, with a shared contract test the same way.

## Shared Spring test setup

Everything an integration test needs is registered once, behind `@IntegrationTest`.

- Postgres runs in Testcontainers through `@ServiceConnection`.
- `DatabaseCleaner` reads the list of tables from the database, so a new table can't be missed, and empties all of them except the migration history in one `TRUNCATE … RESTART IDENTITY CASCADE` before each test.
- The `Clock` is fixed at `TestTime.NOW`. `TestIdGenerator` hands out predictable IDs and is reset before each test. If a test ever needs time to move, add a clock that can advance then.
- `Given` and the API drivers are beans here too. The drivers use Spring's own test client, pointed at the running server: `RestTestClient` on Spring Boot 4, `TestRestTemplate` on Boot 3 (it's deprecated from Boot 4.2).
- WireMock, if there are external HTTP dependencies, is configured here once.

```java
// The shape to follow. The Postgres version, profile name and test client come from this repo.
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureRestTestClient // Spring Boot 4: gives the drivers a RestTestClient for the running server
@ActiveProfiles("test")
@Import(TestInfrastructure.class)
@ExtendWith(ResetStateBeforeEach.class)
// If the installed LSD needs a JUnit extension, it's registered here too, once
public @interface IntegrationTest {}

@TestConfiguration(proxyBeanMethods = false)
class TestInfrastructure {
    @Bean
    @ServiceConnection
    PostgreSQLContainer postgres() {
        return new PostgreSQLContainer("postgres:16-alpine"); // match production's major version
    }

    @Bean
    @Primary
    Clock testClock() {
        return Clock.fixed(TestTime.NOW, ZoneOffset.UTC);
    }
    // TestIdGenerator, DatabaseCleaner, Given and the API drivers are registered here too
}

class ResetStateBeforeEach implements BeforeEachCallback {
    @Override
    public void beforeEach(ExtensionContext context) {
        var spring = SpringExtension.getApplicationContext(context);
        spring.getBean(DatabaseCleaner.class).truncateAll();
        spring.getBean(TestIdGenerator.class).reset();
    }
}
```

## LSD wiring

LSD only draws what it can intercept, and that depends on which LSD is installed:

- `lsd-mono-spring-boot-4` needs no wiring. It draws the requests the app serves, calls made through Spring Boot's `RestTestClient`, the app's own outbound `RestClient` calls, and Spring Data repository calls.
- The older `lsd-junit5` and `lsd-interceptors` need the JUnit extension, and only record the HTTP clients they hook: RestTemplate, TestRestTemplate, Feign and OkHttp.

Whichever it is, the drivers use a client that LSD records.
