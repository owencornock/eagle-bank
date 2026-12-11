---
paths:
  - "**/src/main/**"
---

# Architecture

How production code is laid out. This is a small CRUD API, so each rule is the simplest one that keeps the code easy to change and easy to test.

## Layout

Three packages, split by layer only, with no per-feature packages. Every resource sits side by side in them.

| Package | Holds |
|---|---|
| `domain` | records, tiny types, business rules |
| `application` | services, their command and result types, the repository interfaces they use |
| `adapter.web` | controllers, request and response DTOs, mapping, error handling |
| `adapter.postgres` | repository implementations, SQL, row mapping |
| `adapter.config` | Spring wiring: `Clock`, the `IdGenerator` implementation |

- Dependencies point inwards: `adapter` → `application` → `domain`, never the other way.
- Revisit this if the API outgrows it. Once there are more than a handful of resources, or parts that change independently, move to package-by-feature and keep these three layers inside each feature.

## Domain

- Domain objects are immutable records made of tiny types, created through `of()`. If a value exists, it's valid, so nothing downstream checks it again.
- Validation sits where `new` can't get round it: in a record's compact constructor, or behind a private constructor in a class. `of()` is the readable way in, not the only guard.
- A tiny type rejects bad input with one dedicated exception type that names the field, so the web adapter can turn every rejection into a 400 in one place.
- A business rule, if there is one, is a pure function over domain values. It does no I/O and never reads the clock; time is passed in. Plain CRUD may have no rules at all, and that's fine.
- No framework in the domain: no Spring, JPA, Jackson or Bean Validation annotations.

## Application

- One thin service per resource (e.g. `CustomerService`), with a method per operation the API offers. It loads through repositories, applies any domain rule, saves and returns. A business `if` belongs in the domain, not here.
- Create and update take a command record that groups their inputs as tiny types (e.g. `RegisterCustomer`). Lookups and deletes just take the ID.
- A service depends on the domain, on repository interfaces we own (they live in `application` and have only the methods used), on `java.time.Clock` and on `IdGenerator`. Time and new IDs always come from those two, never read or generated inline, so tests are deterministic.
- Constructor injection only. From Spring, a service carries `@Service` and `@Transactional`, and nothing else.
- If one operation grows real orchestration (several repositories, several branches), pull it into its own class then, not before.

## Results, not exceptions

- Every outcome an operation can expect, success and business failures alike (such as not found, or email already taken), is a case of one sealed result type. The controller maps it with a `switch` that has no `default`, so adding a case breaks the build until every caller handles it. That's the same compile-time safety the test builders give.
- A lookup that can only find or not find returns `Optional` instead.
- Exceptions are for the unexpected: bugs, infrastructure failures, and constraint violations the database catches as a backstop, such as two requests racing to register the same email. The web adapter maps those in one place.

```java
// Illustrative. Map onto the real domain types.
public sealed interface RegisterResult {
    record Registered(Customer customer) implements RegisterResult {}
    record EmailTaken(Email email) implements RegisterResult {}
}

// In CustomerService
@Transactional
public RegisterResult register(RegisterCustomer command) {
    if (customers.existsByEmail(command.email())) {
        return new EmailTaken(command.email());
    }
    var customer = Customer.of(CustomerId.of(ids.next()), command.name(), command.email(), CustomerStatus.ACTIVE);
    customers.save(customer);
    return new Registered(customer);
}

// In the controller. No default branch, so a new result won't compile until it's mapped.
return switch (customerService.register(command)) {
    case Registered registered -> ResponseEntity.status(HttpStatus.CREATED).body(CustomerResponse.from(registered.customer()));
    case EmailTaken emailTaken -> ResponseEntity.status(HttpStatus.CONFLICT).body(ErrorResponse.emailTaken(emailTaken.email()));
};
```

## Adapters

Adapters translate, and do nothing else.

- **Web.** A controller turns the request DTO into a command, or tiny types, with `of()`. It calls one service method and maps the result to a response. It holds no business logic and never calls a repository.
- Validation rules live in tiny types only. DTOs are plain records and don't repeat those rules with Bean Validation. One `@RestControllerAdvice` handles what's left: tiny type rejections (400) and unexpected exceptions.
- DTOs never reach `application` or `domain`, and domain objects are never serialised directly. That keeps the wire format in one place, where the contract tests pin it.
- **Postgres.** The adapter implements the repository interface, maps explicitly between rows and domain records, and translates constraint violations into domain exceptions. Whatever the persistence tech, its types (JPA entities, Spring Data interfaces, row classes) never leave the adapter. For plain CRUD, `JdbcClient` or Spring Data JDBC keeps the mapping explicit, with no lazy loading or dirty checking to surprise anyone.
- A value that fails validation on its way out of the database is corrupt data, not bad input. The adapter rethrows it as an unexpected error, so the caller gets a 500 and not a 400.

## Existing code

Code written before these rules doesn't move all at once. When you change a class, move it towards this shape as part of the change, and say so in your summary.
