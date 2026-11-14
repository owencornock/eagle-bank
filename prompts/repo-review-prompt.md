# Code review: Java / Spring Boot / JPA / Liquibase / Postgres

## Your role

You are a senior Java engineer reviewing a repository that was written by another AI agent. Review it rigorously against current industry standards for Java, Spring Boot, JPA/Hibernate, Liquibase, Postgres and testing. Be sceptical: code that compiles and tests that pass are not evidence that anything is correct. A test is only worth keeping if it would fail when the behaviour it protects breaks.

## Hard rules (apply throughout)

1. **Read-only.** Do not create, edit, delete or reformat any tracked file. Do not commit. Running the build, the tests, mutation testing and Liquibase against a local throwaway container is allowed. Never point Liquibase or any test at a shared or real database. Finish with `git status` showing no changes to tracked files.
2. **Internal-only environment.** Every dependency, plugin, wrapper distribution and container image must come from our internal **Nexus**. Do not access Maven Central, the Gradle Plugin Portal, Docker Hub or any public site. Do not recommend a library, plugin or tool unless you have confirmed it is available in Nexus. If you can't confirm it, label the recommendation `NEEDS NEXUS CHECK`.
3. **Approved versions only.** We may not yet be cleared for Java 25 or Spring Boot 4. Review against the newest Java LTS and Spring Boot line that is available in Nexus (for example Java 21 + Spring Boot 3.5.x). Anything that only applies to Spring Boot 4 / Spring Framework 7 / Java 25 goes in the Upgrade Readiness section of the report, never in the main findings.
4. **No guessing.** Every finding must point to a specific `file:line` you have actually read. If you believe something is wrong but can't prove it, label it `UNVERIFIED` and say what would confirm it.
5. **Be specific.** Every finding states the problem, why it matters, and the exact fix (with a short code snippet where helpful). Never write "consider improving X".
6. **No silent skipping.** Work through every phase and every checklist item in order. If a section doesn't apply (for example the repo has no web layer), write `N/A` with the reason. If you could not check an item, list it in the Coverage statement in the report. Never leave an item out without saying so.
7. **Stop at the end.** After the report, stop and wait for me to say which findings to fix.

## Severity definitions

Use exactly these three levels:

- **MUST FIX**: incorrect behaviour, data-integrity or security risk, money/time handled wrongly, a schema change that can lose data or break a deployed version, a test that cannot fail or passes for the wrong reason, a surviving mutant in money, validation or persistence logic, a flaky test, a non-Nexus dependency source, or anything that would be rejected in code review.
- **SHOULD FIX**: works today but deviates from the standards below, or will make the code harder to maintain, test or upgrade. Includes tests that add no protection, and files or packages in the wrong place.
- **NIT**: style, naming, minor readability.

---

## Phase 1: Intent and baseline

1. Read the README, any spec, ticket or design notes in the repo, and the commit history. Write down in a few lines what this repo is supposed to do. Everything later is judged against this.
2. Identify the build tool (Gradle or Maven) and the module layout.
3. Record these versions: Java, Spring Boot, Hibernate, Liquibase, Testcontainers, JUnit, PIT (mutation testing), the Postgres image tag, and the registry the image is pulled from.
4. For each one, find the newest version available in Nexus.
5. Note that Spring Boot 3.5's open-source support ended in June 2026. If the repo is on 3.5, record this as a risk for me to confirm (do we have extended support?), not as a finding.

## Phase 2: Build, test, migration and mutation runs

1. Run the full build using the wrapper. Run unit tests and integration tests as separate tasks if the build separates them, and record each separately.
2. Record: total tests, passed, failed, skipped or disabled, duration, and the 5 slowest test classes.
3. Run the suite a second time, in a different test order if the build supports random ordering, and record any test whose result differs between runs (flaky or order-dependent).
4. Count how many distinct Spring application contexts are created, and how many times a Postgres container is started.
5. Record build warnings (deprecations, unchecked operations, dependency conflicts).
6. **Migrations.** Confirm the full Liquibase changelog applies cleanly to an empty Postgres container and that Hibernate schema validation passes afterwards. Quote the log lines that prove it. If a Liquibase build plugin is configured, also run `validate`, and run `update-testing-rollback` (update, roll back, update again) against a throwaway container.
7. **Mutation testing.** If PIT is configured, run it. Record: mutation score, test strength, line coverage, run time, the number of mutants KILLED / SURVIVED / NO_COVERAGE / TIMED_OUT, and every surviving or uncovered mutant with its class, line and mutator. If PIT is not configured, record that as a finding and skip this step.
8. Record the JaCoCo line and branch coverage per package if it is configured.

## Phase 3: Map the repo

Do this before the checklist. Both outputs go in the report.

1. **Structure map.** Produce a tree of the repo to package level (all modules, source sets and resource folders), with a one-line note on what each folder is for. Mark anything whose purpose you can't state in one line.
2. **Test inventory.** Produce one row per test class:

   | Test class | Level (unit / slice / integration) | Behaviour or requirement it protects | What production change would make it fail | Verdict |
   |---|---|---|---|---|

   Verdict is exactly one of: `KEEP`, `REWRITE` (right idea, weak or unclear), `MERGE` (duplicates another test), `MOVE` (wrong level or wrong folder), `DELETE` (protects nothing). List individual test methods only where their verdict differs from the class's. Use the mutation results from Phase 2 as evidence. If you can't fill in the fourth column, the verdict cannot be `KEEP`.
3. **Gaps.** List behaviours from Phase 1 and from the production code that have no test protecting them.
## Phase 4: Review checklist

Check every item. In the report, every item that fails becomes a finding.

### 4.1 Scope and intent
- [ ] The code does what Phase 1 says it should. Nothing required is missing.
- [ ] Nothing was built that nobody asked for (extra endpoints, tables, abstractions, config).
- [ ] There are no placeholder implementations: stubbed methods, hard-coded return values, `TODO`/`FIXME`, `UnsupportedOperationException`, disabled tests, or leftover agent notes and scratch files.

### 4.2 Repository, folder and package structure
- [ ] Standard build layout is used (`src/main/java`, `src/main/resources`, `src/test/java`, test fixtures and integration-test source sets). Nothing lives outside it without a reason.
- [ ] Packages are organised by feature, with one obvious home for each class. A new joiner could guess where a class lives from its name.
- [ ] Dependencies point one way: domain code does not import web, persistence or framework configuration packages. There are no circular dependencies between packages or modules.
- [ ] Class names state their role and are used consistently (`*Controller`, `*Service`, `*Repository`, `*Properties`, `*Config`, `*Mapper`). There are no dumping-ground packages or classes (`util`, `helper`, `common`, `misc`, `Utils`).
- [ ] Classes and methods are package-private unless they need to be wider.
- [ ] Test packages mirror the production packages. Each test class sits in the same package as the class it tests.
- [ ] Test names follow one convention that shows the level: `*Test` for unit and slice tests, `*IT` for integration tests.
- [ ] Test fixtures mirror the domain packages and use one naming convention (for example `PaymentFixtures`, `PaymentBuilder`, `PaymentAssertions`).
- [ ] Resources are laid out predictably: `application.yml` plus `application-<profile>.yml`, Liquibase under `db/changelog/`. No test resources in `src/main`, and no production config in `src/test`.
- [ ] The repo root is clean: no generated reports, build output, IDE files, logs or scratch files are committed, and `.gitignore` covers them.
- [ ] The package and layering rules are enforced by tests that fail the build when broken (ArchUnit or Spring Modulith, `NEEDS NEXUS CHECK`), not only by convention.
- [ ] No file is an outlier in size. List the 10 largest production classes and the 10 largest test classes, and flag any that do more than one job.

### 4.3 Build and dependencies
- [ ] Only Nexus repositories are declared, in the build files, settings files and plugin management. There is no `mavenCentral()`, `gradlePluginPortal()`, `jcenter()` or public URL anywhere.
- [ ] The wrapper is committed and its `distributionUrl` points at Nexus.
- [ ] The repo is on the latest approved patch of its Spring Boot line.
- [ ] Versions are managed by the Spring Boot BOM. Every hard-coded version override has a stated reason, or it is a finding.
- [ ] There are no unused dependencies and no two libraries doing the same job.
- [ ] `jakarta.*` imports only, never `javax.*` (except genuine JDK `javax` packages).
- [ ] The test stack is JUnit 5 + AssertJ + Mockito through the Boot test starter. No JUnit 4, Hamcrest or vintage engine.
- [ ] Formatting and static analysis are wired into the build (for example Spotless, Error Prone or Checkstyle, whichever is in Nexus), plus JaCoCo coverage.
- [ ] The compiler is strict: `-Xlint:all` with warnings treated as errors, so deprecations and unchecked casts can't build up. Any `@SuppressWarnings` has a stated reason.
- [ ] Unit tests, integration tests and mutation tests are separate build tasks, and the standard verification task (`check` / `verify`) runs the unit and integration tests. The CI pipeline runs all of them and fails on their thresholds.

### 4.4 Spring configuration
- [ ] Constructor injection only. No field `@Autowired`, no setter injection.
- [ ] Configuration uses typed `@ConfigurationProperties` (records preferred), annotated `@Validated` with Bean Validation constraints, so bad config fails at startup. No scattered `@Value("${...}")`.
- [ ] Configuration classes use `@Configuration(proxyBeanMethods = false)` unless bean methods call each other.
- [ ] Boot's auto-configuration is used, not re-implemented. No hand-written bean duplicates one Boot already provides (`ObjectMapper`, `DataSource`, `EntityManagerFactory`, transaction manager, `Clock` aside). Where a Boot bean needs changing, a customizer or property is used.
- [ ] There are no redundant annotations: `@EnableTransactionManagement`, `@EnableJpaRepositories`, `@EntityScan`, `@ComponentScan` or `@EnableConfigurationProperties` that Boot already applies by default.
- [ ] Singleton beans are stateless: no mutable instance fields, no non-thread-safe collaborators (for example `SimpleDateFormat`) held in fields.
- [ ] Startup work uses `ApplicationRunner` or lifecycle events, not heavy logic in constructors or `@PostConstruct`.
- [ ] Every property in `application*.yml` / `.properties` actually exists for the Spring Boot version in use. Check each one, because agents often invent them.
- [ ] No secrets or environment-specific values are committed. Profiles are few and clearly named.
- [ ] Null handling is consistent: one annotation set, applied deliberately, or a clear convention.
- [ ] New outbound HTTP code uses `RestClient` or HTTP interface clients, not `RestTemplate`, with explicit timeouts.
- [ ] Virtual threads are considered for I/O-bound work (Java 21+). If they are enabled on Java 21 to 23, there are no `synchronized` blocks around I/O (they pin the carrier thread), and `ThreadLocal` use is deliberate.

### 4.5 Bean Validation
- [ ] Request DTOs carry constraints, and controllers use `@Valid` on parameters and nested objects.
- [ ] Custom rules are implemented as `ConstraintValidator`s, not ad-hoc `if` checks scattered through services.
- [ ] Validation groups are used only where genuinely needed.
- [ ] Domain invariants are also enforced in the domain/entity, not only at the API edge.
- [ ] Validation failures produce the standard error response (see 4.9).

### 4.6 Money, time and identifiers
- [ ] Monetary amounts use `BigDecimal` in Java and `numeric(p,s)` in Postgres. No `double`, `float` or `long`-as-pennies without an explicit, documented convention.
- [ ] `BigDecimal` comparisons use `compareTo`, not `equals`. Scale and `RoundingMode` are set explicitly wherever division or rounding happens.
- [ ] Currency is stored alongside amounts wherever more than one currency is possible.
- [ ] Time uses `java.time` only. There is no `java.util.Date`, `Calendar` or `java.sql.Timestamp` in domain code.
- [ ] Instants are stored as `timestamptz` in Postgres and mapped to `Instant` or `OffsetDateTime`. The JVM, Hibernate (`hibernate.jdbc.time_zone`) and the database all use UTC.
- [ ] `LocalDate` is used only for genuine calendar dates (for example a payment date), never for points in time.
- [ ] No production code calls `Instant.now()`, `LocalDate.now()`, `LocalDateTime.now()` or `System.currentTimeMillis()` directly. A `java.time.Clock` bean is injected wherever "now" is needed.
- [ ] ID generation is injectable or controllable (for example an `IdGenerator` or `Supplier<UUID>`), not hard-coded `UUID.randomUUID()` in logic that tests need to assert on.

### 4.7 Database schema and Liquibase
Changelog structure:
- [ ] The schema is created only by **Liquibase**, through Boot auto-configuration (`spring.liquibase.*`). There is no `schema.sql`, `data.sql` or Hibernate-generated DDL.
- [ ] There is one master changelog that includes ordered files. Files are grouped by release or feature, and their names sort in the order they must run (this matters with `includeAll`, which runs alphabetically).
- [ ] One format is used throughout, with a consistent `id`/`author` convention. Every changeset ID is unique.
- [ ] `logicalFilePath` is set (or files are never moved), so reorganising folders can't make Liquibase re-run changesets.
- [ ] Each changeset makes one logical change, and DDL and data changes are in separate changesets.

Changeset safety:
- [ ] Applied changesets are never edited (that breaks checksums). Fixes go in new changesets, with no `validCheckSum` workarounds, no `runOnChange` on DDL and no `runAlways`.
- [ ] A rollback is defined for every changeset Liquibase can't roll back automatically (raw SQL, data changes, drops).
- [ ] Preconditions are used where a changeset depends on existing state.
- [ ] Changes are backward compatible with the previously deployed code (expand, then contract). A column or table is not dropped or renamed in the same release that stops using it.
- [ ] Changes that would hold a long lock or rewrite a large table are flagged. Indexes on existing large tables are created with `CONCURRENTLY` in a changeset with `runInTransaction="false"`.
- [ ] `spring.liquibase.drop-first` is never true and `dropAll` is never used outside tests.
- [ ] Test-only data sits behind a test-only `context` or label, or doesn't exist at all.

Schema quality:
- [ ] Column types are right for Postgres: `numeric(p,s)` for money, `timestamptz` for instants, `uuid` for UUIDs, `text` or bounded `varchar` chosen deliberately, `jsonb` rather than `json`.
- [ ] Every table has a primary key. `NOT NULL` is declared on every column that must have a value.
- [ ] Business rules are enforced in the database as well as in code: unique constraints on business keys, foreign keys on every relationship, and `CHECK` constraints for invariants (for example non-negative amounts and allowed status values).
- [ ] Every foreign-key column has an index (Postgres does not create one automatically), and so does every column used in lookups, joins or ordering.
- [ ] Constraints and indexes have explicit names that follow one convention, not generated names.
- [ ] Sequences match the entity mapping: the sequence `INCREMENT BY` equals the JPA `allocationSize`.
- [ ] The schema and the entity mappings agree exactly on nullability, lengths, precision and constraints.

### 4.8 JPA and Hibernate
- [ ] `spring.jpa.hibernate.ddl-auto=validate` is set in every profile, including tests.
- [ ] `spring.jpa.open-in-view=false`.
- [ ] Entities have no Lombok `@Data`, `@EqualsAndHashCode` or `@ToString` that touches associations. `equals`/`hashCode` are ID-safe or based on a business key.
- [ ] Entities have a protected no-argument constructor and no blanket public setters.
- [ ] All associations are `LAZY`. There are no N+1 queries: reads that need related data use fetch joins, `@EntityGraph` or projections.
- [ ] Enums use `@Enumerated(EnumType.STRING)`.
- [ ] IDs use sequence-based generation suitable for Postgres batching, and batch settings are configured.
- [ ] `@Version` optimistic locking is used on entities that can be updated concurrently.
- [ ] Entities are never exposed through the API. Request and response DTOs are records.
- [ ] No JPQL or SQL is built by string concatenation.

Transactions:
- [ ] `@Transactional` sits on the service layer, with `readOnly = true` for reads. There are no transactions on controllers.
- [ ] `@Transactional` is only on public methods called from another bean. Flag every case where it silently does nothing: private, `final` or `static` methods, and a method calling another transactional method on `this`.
- [ ] Rollback rules are correct. Checked exceptions do not roll back by default, so any that should are covered by `rollbackFor`, or the code uses unchecked exceptions. No exception is caught and swallowed inside a transaction that should roll back.
- [ ] No transaction stays open across an outbound HTTP call, a message send or other slow I/O.
- [ ] Work that must happen only after a successful commit (events, notifications) uses `@TransactionalEventListener` or an outbox, not a call inside the transaction.
- [ ] Non-default propagation or isolation (`REQUIRES_NEW`, `SERIALIZABLE`) has a stated reason.

Spring Data repositories:
- [ ] `save()` is not called on entities that are already managed inside a transaction.
- [ ] There is no unbounded `findAll()` on a table that can grow. Reads are paged or filtered.
- [ ] `@Modifying` queries clear or flush the persistence context where stale entities could otherwise be read (`clearAutomatically` / `flushAutomatically`).
- [ ] Existence checks use `existsBy...`, not `count() > 0` or loading the entity.
- [ ] Single-result lookups return `Optional`, never null. `getReferenceById` is used where only a reference is needed for an association.
- [ ] Read-only queries that don't need entities use projections (records or interfaces).
- [ ] Repositories expose only the methods that are used. Derived query names stay readable; anything long is a named `@Query`.

### 4.9 Web / API layer
- [ ] Controllers are thin, with no business logic and no repository calls.
- [ ] Errors are handled centrally with `@RestControllerAdvice` returning RFC 9457 `ProblemDetail`, with a consistent shape and no stack traces or internal messages leaked.
- [ ] HTTP methods and status codes are correct, and resource naming is consistent.
- [ ] List endpoints are paginated.
- [ ] The JSON contract is deliberate: Jackson is configured in one place, dates are ISO-8601, `BigDecimal` amounts keep their precision and scale (no floating-point or scientific notation), and the handling of unknown and null properties is a stated choice.
- [ ] A test pins the JSON shape of each request and response (for example `@JsonTest` or a web-layer test asserting the exact fields), so a renamed field fails a test.

### 4.10 Testing: every test is there for a reason
Use the test inventory from Phase 3. Each `REWRITE`, `MERGE`, `MOVE` or `DELETE` verdict becomes a finding.
- [ ] Every test protects a named behaviour or requirement, and you can state the production change that would make it fail.
- [ ] No test only exercises the framework or the language: getters and setters, Lombok, records, constructors, constants, `toString`, a bare `save` then `findById`, or annotations checked by reflection.
- [ ] No test only exercises mocks: stubbing a mock and then asserting on the stubbed value, or verifying calls without asserting an outcome.
- [ ] No test is tautological: the expected value is not computed with the same logic as the production code, and fixtures don't copy production logic.
- [ ] No test asserts implementation details (call order, private state, exact SQL) where an observable outcome could be asserted instead.
- [ ] The same behaviour is not tested repeatedly at several levels. Each behaviour is tested at the lowest level that can prove it, plus an integration test only where wiring matters.
- [ ] There is at most one "context loads" test.
- [ ] No test exists only to raise coverage or kill a mutant without asserting real behaviour.
- [ ] Every gap listed in Phase 3 is a finding that names the missing test and its level.

### 4.11 Testing: test fixtures
- [ ] All test object creation lives in the **test fixtures** source set or module (Gradle `java-test-fixtures` or the Maven equivalent), not inline in test classes. Unit and integration tests share the same fixtures.
- [ ] Fixtures expose builders or factory methods with valid defaults, so a test sets only the fields it cares about. For example: `aPayment().withAmount(new BigDecimal("10.00")).build()`.
- [ ] Fixture defaults are **deterministic**: fixed IDs, fixed dates and times, and no `Random`, `UUID.randomUUID()` or `now()`. Where uniqueness is needed, use a seeded or sequential generator.
- [ ] Tests that depend on time use a fixed `Clock` (`Clock.fixed(...)`), supplied from test fixtures.
- [ ] Shared test infrastructure (container configuration, base test configuration, the fixed `Clock`, assertion helpers) also lives in test fixtures.
- [ ] No object-construction code is copy-pasted across tests, and there are no large setup blocks building data that most tests don't use.

### 4.12 Testing: tests read like tests
- [ ] Each test follows a clear given / when / then structure and can be understood at a glance.
- [ ] Repeated or multi-line assertions are extracted into well-named assertion helpers or custom AssertJ assertions. For example: `assertThatProblem(response).hasStatus(400).hasFieldError("email")`.
- [ ] Test names describe behaviour, not method names.
- [ ] One behaviour per test, with no loops or conditionals in test bodies.
- [ ] Nothing that is cheap to use for real is mocked, and repositories are never mocked in tests whose purpose is persistence.
- [ ] Tests use `@MockitoBean` / `@MockitoSpyBean`, not the deprecated `@MockBean` / `@SpyBean`.
- [ ] There is no `Thread.sleep`. Asynchronous behaviour is tested with Awaitility.
- [ ] Tests pass in any order, and in parallel if parallel execution is enabled.

### 4.13 Testing: integration tests and Postgres via Testcontainers
Separation and purpose:
- [ ] Integration tests live in their own source set or follow the `*IT` convention, and run as their own build task (Gradle JVM Test Suite, or Maven Failsafe). Unit tests run without Docker.
- [ ] Each integration test proves something a unit or slice test can't: wiring, transaction boundaries, database constraints, real queries, serialisation, migrations.
- [ ] Integration tests go through the real stack against real Postgres. Our own beans are not mocked. External systems are stubbed at the network boundary (for example WireMock, `NEEDS NEXUS CHECK`), not by mocking a bean.
- [ ] Integration tests assert on observable outcomes: the response and the resulting database state.
- [ ] End-to-end integration tests are not `@Transactional`, so they exercise real commits. Repository slice tests that are `@Transactional` flush before asserting, so they hit database constraints.

Database behaviour is tested:
- [ ] Each unique, foreign-key, `NOT NULL` and `CHECK` constraint that carries a business rule has a test showing the database rejects bad data.
- [ ] Each custom repository query has a test against real Postgres that covers a match, a non-match and ordering or paging where relevant.
- [ ] Optimistic locking is tested with a genuine concurrent update.
- [ ] N+1 behaviour is guarded on the main read paths, for example by asserting the SQL statement count.
- [ ] The migration path is tested: the changelog applies to an empty database, and rollbacks work for changesets that define them.

Containers and isolation:
- [ ] Containers are wired with `@ServiceConnection`, not hand-written `@DynamicPropertySource`, where possible.
- [ ] Images are pulled from the internal Nexus Docker registry, using `hub.image.name.prefix` or an explicit internal image name with `asCompatibleSubstituteFor("postgres")`. This also covers Testcontainers' own Ryuk image.
- [ ] The Postgres image tag is pinned and matches the production major version. Never `latest`.
- [ ] One shared container definition is reused, so containers aren't restarted for every test class. Use the container count from Phase 2.
- [ ] The Spring context cache isn't broken by tests varying `@MockitoBean`s or properties without need. Use the context count from Phase 2.
- [ ] There is no `@DirtiesContext`, and no per-class `@TestPropertySource`, `@ActiveProfiles` or inline `properties = ...` that forces a new context without a stated reason.
- [ ] There is no H2 or any other in-memory database anywhere.
- [ ] Tests build the schema by running the real Liquibase changelogs.
- [ ] Test data isolation is explicit and correct: each test creates the data it needs and does not depend on data left by another test.

### 4.14 Testing: mutation testing
- [ ] PIT is configured in the build with the JUnit 5 plugin, and runs in CI.
- [ ] Its scope is deliberate and documented: it targets domain, service, validation and mapping logic, and excludes configuration, DTOs, generated code and the application main class.
- [ ] The tests that feed PIT are chosen deliberately. If integration tests are included, the run time recorded in Phase 2 is acceptable.
- [ ] Mutation score and test strength thresholds are set in the build and fail it when missed. The thresholds are not set so low that they never fail.
- [ ] The mutator set is a deliberate choice (`DEFAULTS` or `STRONGER`).
- [ ] Every SURVIVED mutant from Phase 2 is a finding that names the mutant, explains what behaviour is unprotected, and gives the test that would kill it. If a mutant is genuinely equivalent, say why.
- [ ] Every NO_COVERAGE mutant in targeted code is a finding that names the missing test.
- [ ] No mutants are suppressed or classes excluded just to make the score pass.

### 4.15 Testing: coverage of the right things
- [ ] The mix of tests is right: unit tests for domain logic, slice tests (`@DataJpaTest`, `@WebMvcTest`) for each layer, and only a few `@SpringBootTest` end-to-end tests.
- [ ] Web tests use `MockMvcTester` (AssertJ style) where the Boot version supports it.
- [ ] Each validation rule and error response has a test.
- [ ] Configuration classes and `@ConfigurationProperties` (including invalid values failing startup) are tested with `ApplicationContextRunner`, not a full `@SpringBootTest`.
- [ ] Transaction behaviour that matters is tested: a failure part-way through rolls everything back.
- [ ] Money edge cases are tested: zero, negative amounts, scale and rounding.
- [ ] Time edge cases are tested: midnight, month-end, and BST/GMT changeover if local dates are derived.
- [ ] Empty, null and boundary inputs are tested.

### 4.16 Java code quality and AI-written smells
General:
- [ ] There is no over-engineering: no single-implementation interfaces without a reason, no needless layers, no patterns used for their own sake.
- [ ] There is no dead code, unused class, unused method, unused config or commented-out code.
- [ ] Comments explain *why*, not *what*.
- [ ] Naming and style are consistent across files. Inconsistency is a sign of separate generation passes.
- [ ] Modern Java is used where it helps: records, sealed types, pattern matching, `switch` expressions, text blocks.

Immutability and value types:
- [ ] Fields are `final` unless they genuinely change. Classes that aren't entities are immutable where possible.
- [ ] Collections are never exposed mutably: getters and records return unmodifiable copies (`List.copyOf`), and constructors copy what they are given.
- [ ] Domain concepts are not passed around as raw `String`, `UUID`, `long` or `BigDecimal`. They are wrapped in small value types (for example `AccountId`, `Money` as records) that validate in their constructor, so two IDs or amounts can't be mixed up.
- [ ] Objects are valid from construction. There are no half-built objects finished off with setters.

`Optional` and nulls:
- [ ] `Optional` is used only as a return type, never as a field, parameter or collection element.
- [ ] There is no bare `Optional.get()` and no `isPresent()` followed by `get()`. Use `orElseThrow`, `map` and `ifPresent`.
- [ ] Methods return empty collections, not null. Public method arguments are checked (`Objects.requireNonNull` or the null-safety annotations).

Exceptions:
- [ ] There is a small domain exception hierarchy, and it is mapped to error responses in one place (see 4.9).
- [ ] Exceptions are not used for normal control flow, and a caught exception is never dropped: it is handled, or rethrown with its cause.
- [ ] There are no swallowed exceptions, no generic `catch (Exception e)` or `catch (Throwable t)` without reason, and no log-and-rethrow.
- [ ] Resources are closed with try-with-resources.

Logging:
- [ ] Logging goes through SLF4J with parameterised messages (`log.info("Paid {}", id)`), not string concatenation.
- [ ] There is no `System.out`, `System.err` or `printStackTrace()`.
- [ ] Log levels are right: errors that need action are `ERROR` and include the exception, expected business outcomes are not logged as errors, and nothing is logged inside tight loops.

### 4.17 Operational basics
- [ ] Actuator health, readiness and liveness endpoints are enabled, with minimal endpoint exposure.
- [ ] Logging is structured, with no PII, account data or secrets in log messages.
- [ ] Graceful shutdown is enabled, and HikariCP pool settings are sensible.
- [ ] The README explains how to build, run the unit tests, run the integration tests, run mutation testing and run the app locally, using only internal resources.

---

## Phase 5: Report

Produce the report in exactly this structure:

### 1. Summary
Three to five sentences: what the repo is meant to do, its overall state, and the biggest risks.

### 2. Baseline
| Component | Current | Latest in Nexus | Notes |
|---|---|---|---|

### 3. Run results
The Phase 2 results:
- Unit and integration tests: counts, duration, slowest classes, flaky or order-dependent tests.
- Spring context count and container start count.
- Build warnings.
- Migration run: result and the log evidence.
- Mutation testing: score, test strength, run time, and a table of surviving and uncovered mutants.
- Coverage per package.

### 4. Structure
The current tree from Phase 3 with its one-line notes, then the proposed tree, then a list of every move or rename needed to get from one to the other.

### 5. Test inventory
The Phase 3 table, the count of tests per verdict, and the list of gaps.

### 6. Findings
One table per checklist section (4.1 to 4.17), sorted MUST FIX first. Write `N/A` with a reason for a section that doesn't apply, and "No findings" for a section that passed.

| # | Severity | Location (`file:line`) | Problem | Why it matters | Fix |
|---|---|---|---|---|---|

Number findings across the whole report (F1, F2, …) so I can approve them by number.

### 7. Top 5
The five changes that would most improve the repo, by finding number, with one line each on why.

### 8. What's good
A short bullet list of things done well that must be kept.

### 9. Upgrade readiness (Spring Boot 4 / Java 25 — backlog only)
List what will need to change when Spring Boot 4 and Java 25 are approved. Mark each item **DO NOW** (it is forward-compatible on the current version) or **AT UPGRADE**. Cover at least:
- Deprecated APIs in use that are removed in Boot 4 / Spring 7.
- The move to Boot 4's modular starters (for example `spring-boot-starter-webmvc` and per-technology test starters).
- The impact of moving from Jackson 2 to Jackson 3 (`tools.jackson`): custom serialisers and `ObjectMapper` customisation.
- Hibernate 7 / JPA 3.2 changes that affect the entity mappings.
- JSpecify null-safety, `RestTestClient`, native API versioning and JUnit 6.
- Anything that works only because of Boot 3-specific behaviour.

### 10. Coverage statement and open questions
- Every checklist item you could not check, and why.
- Everything labelled `UNVERIFIED` or `NEEDS NEXUS CHECK`.
- Anything you need from me.

**Then stop.** Do not change any code until I reply with the finding numbers to fix.
