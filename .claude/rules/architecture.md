---
paths:
  - "**/src/main/**"
---

# Architecture

How production code is laid out. Each rule is the simplest one that keeps the code easy to change and easy to test.

## Layout

The code is split by feature first, then by role inside each feature. Create only the subpackages a feature needs.

```text
<base package>
├── <feature>             one per business area, e.g. customer
│   ├── controller        REST controllers
│   ├── dto               request and response records
│   ├── mapper            DTO ↔ domain and entity ↔ domain mapping
│   ├── service           services, their commands and result types
│   ├── repository        the repository interface we own, and its Postgres implementation
│   ├── entity            JPA entities or row classes
│   ├── type              tiny types and domain records
│   ├── validation        rules that check more than one value together
│   └── <sub-feature>     a sub-area with its own model, laid out the same way
├── <external system>     one per system we call, e.g. creditcheck
├── common                shared by every feature: exception, logging, web
├── config                Spring wiring: Clock, IdGenerator, Jackson, transactions
└── …Application
```

Inside a feature, each package uses only these:

| Package | May use | Never uses |
|---|---|---|
| `controller` | `service`, `dto`, `mapper`, `type` | `repository`, `entity` |
| `service` | `repository`, `type`, `validation`, gateway interfaces, `Clock`, `IdGenerator` | `controller`, `dto`, `entity`, `mapper` |
| `repository` | `entity`, `mapper`, `type` | `controller`, `service`, `dto` |
| `mapper` | `dto`, `entity`, `type` | `controller`, `service`, `repository` |
| `validation` | `type` | everything else |
| `type`, `dto`, `entity` | nothing else in the feature | |

Across packages:

- One feature uses another only through that feature's `service` and `type`. A sub-feature counts as a feature here.
- `common` never depends on a feature or an external system's package.
- Nothing depends on `config`.

## Types and rules

- Domain records are immutable, made of tiny types, created through `of()`, and live in `type`. If a value exists, it's valid, so nothing downstream checks it again.
- Validation sits where `new` can't get round it: in a record's compact constructor, or behind a private constructor in a class. `of()` is the readable way in, not the only guard.
- A tiny type rejects bad input with one dedicated exception type that names the field, so `common.web` can turn every rejection into a 400 in one place.
- A rule about one value lives in its tiny type. A rule that checks several values together (an end date after a start date, say) lives in `validation`, as a pure function over types.
- A business rule, if there is one, is a method on the domain record it's about, or a pure function in `type`. It does no I/O and never reads the clock; time is passed in. Plain CRUD may have no rules at all, and that's fine.
- No framework in `type` or `validation`: no Spring, JPA, Jackson or Bean Validation.

## Services

- One thin service per feature (e.g. `CustomerService`), with a method per operation the API offers. It loads through repositories, applies any rule, saves and returns. A business `if` belongs in `type` or `validation`, not here.
- Services work only in domain types, so they need no mapper.
- Create and update take a command record that groups their inputs as tiny types (e.g. `RegisterCustomer`). Lookups and deletes just take the ID.
- Time and new IDs always come from `Clock` and `IdGenerator`, never read or generated inline, so tests are deterministic.
- Constructor injection only. From Spring, a service carries `@Service` and `@Transactional`, and nothing else.
- If one operation grows real orchestration (several repositories, several branches), pull it into its own class in `service` then, not before.

## Results, not exceptions

- Every outcome an operation can expect, success and business failures alike (such as not found, or email already taken), is a case of one sealed result type. The controller maps it with a `switch` that has no `default`, so adding a case breaks the build until every caller handles it. That's the same compile-time safety the test builders give.
- A lookup that can only find or not find returns `Optional` instead.
- Exceptions are for the unexpected: bugs, infrastructure failures, and constraint violations the database catches as a backstop, such as two requests racing to register the same email. `common.web` maps those in one place.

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

## Controllers and DTOs

- A controller turns the request DTO into a command, or tiny types, with `of()`. It calls one service method and maps the result to a response. It holds no business logic and never calls a repository.
- DTOs are plain records and don't repeat the tiny types' rules with Bean Validation. One `@RestControllerAdvice` in `common.web` handles what's left: tiny type rejections (400) and unexpected exceptions.
- DTOs never reach `service` or `type`, and domain records are never serialised directly. That keeps the wire format in one place, where the contract tests pin it.

## Repositories and entities

- `repository` holds the interface the service uses (domain types in and out, only the methods used) and its Postgres implementation. A Spring Data interface, if there is one, is used only by that implementation.
- The implementation maps explicitly between entities and domain records, and translates constraint violations into domain exceptions. Entities never leave `repository` and `mapper`.
- For plain CRUD, `JdbcClient` or Spring Data JDBC keeps the mapping explicit, with no lazy loading or dirty checking to surprise anyone.
- A value that fails validation on its way out of the database is corrupt data, not bad input. The implementation rethrows it as an unexpected error, so the caller gets a 500 and not a 400.

## External systems

- Each system we call gets its own top-level package, named after the system.
- Features call it through a gateway interface we own (e.g. `CreditCheckGateway`), in our own types. The HTTP implementation (`HttpCreditCheckGateway`), its properties, client setup, resilience and wire DTOs stay inside the package.
- Outcomes the system can be expected to return (rejected, not found) are result types. Timeouts and server errors are exceptions.
- The package never depends on a feature.

## Existing code

Code written before these rules doesn't move all at once. When you change a class, move it towards this shape as part of the change, and say so in your summary.
