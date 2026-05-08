# Deterministic Agentic Coding for Java/Spring

Best-practice guide for setting up a Spring Boot project that constrains AI-generated code
through architecture enforcement, convention files, and structured workflows — reducing
the stochasticity of prompt-based coding and the review burden on senior engineers.

## Principle: Determinism Through Constraints, Not Prompts

The core idea: **make the agent's job substitution, not creation.** Instead of "write a feature",
the agent fills in well-defined slots within a pre-architected skeleton. Architecture tests and
conventions are the real specification; the AGENTS.md just tells the agent where the slots are.

The agent never merges. It creates a PR. Architecture tests are the deterministic reviewer.

---

## Module Package Structure

Every domain module follows this structure:

```
com.example.order/
├── api/                              ← @NamedInterface("api") — PUBLIC
│   ├── OrderApi.java                 ← Public interface (other modules call this)
│   ├── events/                      ← Domain events published by this module
│   │   └── OrderSubmittedEvent.java
│   └── package-info.java            ← @NullMarked
├── internal/
│   ├── application/
│   │   ├── OrderService.java         ← @ApplicationService (orchestration)
│   │   └── package-info.java
│   ├── domain/
│   │   ├── models/
│   │   │   ├── Order.java            ← Sealed interface / aggregate root (@Domain)
│   │   │   ├── DraftOrder.java       ← Record
│   │   │   └── ...
│   │   ├── ports/
│   │   │   └── OrderRepositoryPort.java  ← Interface for persistence
│   │   ├── exceptions/
│   │   └── package-info.java
│   ├── infra/
│   │   ├── persistence/
│   │   │   ├── OrderDataAdapter.java ← Implements OrderRepositoryPort (Nullables)
│   │   │   ├── OrderEntity.java      ← @Entity (@Infrastructure)
│   │   │   ├── OrderMapper.java      ← Entity ↔ Domain (internal to adapter)
│   │   │   ├── OrderRepository.java  ← Spring Data JPA
│   │   │   └── OrderConfig.java      ← @Bean wiring
│   │   ├── web/
│   │   │   ├── OrderController.java  ← Implements generated OpenAPI interface
│   │   │   ├── OrderRequestMapper.java  ← OpenAPI request → domain model
│   │   │   ├── OrderResponseMapper.java ← Domain model → OpenAPI response
│   │   │   └── package-info.java
│   │   ├── messaging/               ← (future: Kafka producers/consumers)
│   │   └── package-info.java
│   └── package-info.java
└── package-info.java                 ← @ApplicationModule(type=CLOSED) + @NullMarked
```

### Package Roles

| Package | Role | May Depend On | Referenced By |
|---|---|---|---|
| `api/` | Public contract | `internal/domain/models/` | Other modules |
| `internal/application/` | Orchestration | `internal/domain/`, `api/` (other modules) | `internal/infra/web/` |
| `internal/domain/models/` | Pure domain logic | Nothing outside `domain/` | `application/`, `infra/` |
| `internal/domain/ports/` | Interfaces | `internal/domain/models/` | `application/`, `infra/persistence/` |
| `internal/infra/persistence/` | Data access | `domain/ports/` (implements), JPA | Spring config |
| `internal/infra/web/` | HTTP layer | `application/`, OpenAPI models | Spring config |

### Key Invariants

- **`api/` is the ONLY package other modules may import.** Enforced by Spring Modulith.
- **`domain/` has ZERO infra imports.** Enforced by ArchUnit + jMolecules.
- **`application/` depends on port interfaces, not adapter implementations.** Enforced by ArchUnit.
- **Entity types (`@Entity`) never leave `infra/persistence/`.** Enforced by ArchUnit.
- **Web models never leak into domain.** Enforced by ArchUnit.

---

## Spring Modulith Configuration

### Module Declaration

Every module's root `package-info.java`:

```java
@NullMarked
@ApplicationModule(
    type = ApplicationModule.Type.CLOSED,
    allowedDependencies = {
        "sites :: api",      // Only depend on sites module's public API
        "contractors :: api" // Only depend on contractors module's public API
    },
    displayName = "Observation"
)
package com.example.order;

import org.jspecify.annotations.NullMarked;
import org.springframework.modulith.ApplicationModule;
```

### Named Interface Declaration

Each module's `api/package-info.java`:

```java
@NamedInterface("api")
package com.example.order.api;

import org.springframework.modulith.PackageInfo;
```

This makes `api/` the only accessible package for other modules. Spring Modulith's
`verify()` will fail any build that accesses `internal/` from another module.

### Verification Test

```java
class ModulithTests {
    @Test
    void verifiesModularStructure() {
        ApplicationModules.of(Application.class)
            .verify();
    }
}
```

This single test covers:
- No inter-module cycles
- No cross-module access to `internal/` packages
- No violations of `allowedDependencies`

---

## jMolecules + ArchUnit: Intra-Module Layering

Spring Modulith handles inter-module boundaries. For intra-module layering (domain vs infra),
we add jMolecules annotations and ArchUnit rules.

### jMolecules Annotations

| Annotation | Applied To | Effect |
|---|---|---|
| `@Domain` | Domain models, aggregate roots | jMolecules DDD rule enforcement |
| `@ApplicationService` | Application service classes | Onion/Hexagonal layer enforcement |
| `@Infrastructure` | Controllers, repositories, adapters | Must not be referenced by domain |

### Architectural Rules (automatic with jMolecules on classpath)

When `jmolecules-archunit` is on the classpath, Spring Modulith's `verify()` automatically runs:
- `JMoleculesDddRules.all()` — validates aggregate roots, repositories, domain services

To enable hexagonal enforcement:
```java
@Test
void verifiesHexagonalArchitecture() {
    var hexagonal = JMoleculesArchitectureRules.ensureHexagonal(VerificationDepth.STRICT);
    ApplicationModules.of(Application.class)
        .verify(VerificationOptions.defaults().withAdditionalVerifications(hexagonal));
}
```

### Custom ArchUnit Rules (for what jMolecules doesn't cover)

```java
@AnalyzeClasses(packages = "com.example")
class IntraModuleArchitectureTests {

    @ArchTest
    static final ArchRule domain_must_not_depend_on_infrastructure =
        noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAPackage("..infra..");

    @ArchTest
    static final ArchRule web_must_not_depend_on_persistence =
        noClasses()
            .that().resideInAPackage("..web..")
            .should().dependOnClassesThat()
            .resideInAPackage("..persistence..");

    @ArchTest
    static final ArchRule services_must_depend_on_ports_not_adapters =
        noClasses()
            .that().areAnnotatedWith(ApplicationService.class)
            .should().dependOnClassesThat()
            .haveSimpleNameEndingWith("DataAdapter");

    @ArchTest
    static final ArchRule entities_must_reside_in_persistence =
        classes()
            .that().areAnnotatedWith(Entity.class)
            .should().resideInAPackage("..infra.persistence..");

    @ArchTest
    static final ArchRule controllers_must_reside_in_web =
        classes()
            .that().areAnnotatedWith(RestController.class)
            .should().resideInAPackage("..infra.web..");
}
```

### Full Enforcement Matrix

| Concern | Enforced By | Mechanism |
|---|---|---|
| No inter-module cycles | Spring Modulith | `verify()` |
| Cross-module access via `api/` only | Spring Modulith | `@NamedInterface("api")` + closed modules |
| Module dependency whitelist | Spring Modulith | `@ApplicationModule(allowedDependencies)` |
| Domain must not depend on infra | ArchUnit + jMolecules | Package rule + `@Domain`/`@Infrastructure` |
| Web must not depend on persistence | ArchUnit | Package rule |
| Services depend on ports, not adapters | ArchUnit | Annotation + naming rule |
| Entity classes in persistence package | ArchUnit | `@Entity` → package rule |
| Controllers in web package | ArchUnit | `@RestController` → package rule |
| DDD aggregate/repository patterns | jMolecules | Automatic via `verify()` |
| Hexagonal architecture | jMolecules + ArchUnit | `ensureHexagonal()` |

---

## Nullables Pattern (Testing Without Mocks)

### Pattern: Port-Level Nullables

The domain defines port interfaces using domain types. The infra adapter implements the port
and provides Nullables factory methods for testing.

```java
// internal/domain/ports/OrderRepositoryPort.java
public interface OrderRepositoryPort {
    List<Order> findAll();
    Optional<Order> findById(UUID id);
    Order save(Order order);
    void deleteAll();
}
```

```java
// internal/infra/persistence/OrderDataAdapter.java
@Infrastructure
public class OrderDataAdapter implements OrderRepositoryPort {
    private final DataSource dataSource;

    private OrderDataAdapter(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    // Production factory
    public static OrderDataAdapter create(OrderRepository jpaRepository) {
        return new OrderDataAdapter(new RealDataSource(jpaRepository));
    }

    // Testing factories
    public static OrderDataAdapter createNull() {
        return new OrderDataAdapter(new StubbedDataSource(new HashMap<>()));
    }

    public static OrderDataAdapter createNull(Map<UUID, Order> initialData) {
        return new OrderDataAdapter(new StubbedDataSource(initialData));
    }

    // Domain-type methods (mapping happens internally)
    @Override
    public List<Order> findAll() {
        return dataSource.findAll().stream().map(mapper::toDomain).toList();
    }

    // ... similar for other methods

    // Internal DataSource interface — RealDataSource and StubbedDataSource
    private interface DataSource { ... }
    private record RealDataSource(OrderRepository jpaRepository) implements DataSource { ... }
    private record StubbedDataSource(Map<UUID, OrderEntity> data) implements DataSource { ... }
}
```

### Why Port-Level Nullables (Not Entity-Level)

The harderhat example has `ObservationDataAdapter.findAll()` returning `List<ObservationEntity>`.
This means the service must know about entity types — a layer violation. With port-level Nullables:

- **Port interface uses domain types** — `Order`, not `OrderEntity`
- **Service depends on port, not adapter** — `OrderRepositoryPort`, not `OrderDataAdapter`
- **Mapping is internal to the adapter** — entity ↔ domain conversion stays in persistence package
- **Tests create nulled adapter and inject as port** — never touch entity types

### Spring Wiring

```java
// internal/infra/persistence/OrderConfig.java
@Configuration
class OrderConfig {
    @Bean
    OrderRepositoryPort orderRepositoryPort(OrderRepository jpaRepository) {
        return OrderDataAdapter.create(jpaRepository);
    }
}
```

### Test Patterns

**Domain unit test (no Spring context needed):**

```java
class OrderServiceTest {
    private OrderRepositoryPort repository;
    private OrderService service;

    @BeforeEach
    void setUp() {
        repository = OrderDataAdapter.createNull();
        service = new OrderService(repository);
    }

    @Test
    void submitDraft_returnsPendingTriage() {
        // Create draft, then submit — pure domain logic test
    }
}
```

**Sociable controller+service test (with Spring MockMvc):**

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvcTester mockMvcTester;
    @Autowired JsonMapper jsonMapper;
    @Autowired OrderRepositoryPort orderRepository;

    @BeforeEach
    void setUp() {
        ((OrderDataAdapter) orderRepository).clear();
    }

    @TestConfiguration
    static class Config {
        @Bean
        OrderRepositoryPort orderRepositoryPort() {
            return OrderDataAdapter.createNull();
        }

        @Bean
        OrderService orderService(OrderRepositoryPort port) {
            return new OrderService(port);
        }
    }
}
```

### Testing Rules

- Every public API method must have at least one test per nullable branch
- Use `methodName_scenario_expectedBehavior` naming
- `@BeforeEach` must call `adapter.clear()` to prevent test pollution
- No Mockito. Use Nullables pattern exclusively.
- Domain logic gets pure unit tests (no Spring)
- Controller+Service gets `@WebMvcTest` with nulled adapter
- Persistence gets `@DataJpaTest` (separate from nullables tests)

---

## OpenAPI-First Controller Layer

### Approach

1. Maintain `api-spec/openapi.yaml` as the source of truth for the HTTP contract
2. Generate controller interfaces from the spec via `openapi-generator-maven-plugin`
3. Agent implements the generated interface, mapping to application service
4. Request/response models are generated; manual mappers convert between OpenAPI models and domain models

### Generated Controller Interface

```yaml
# api-spec/openapi.yaml
paths:
  /orders/creation:
    post:
      operationId: createOrder
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrderRequest'
      responses:
        '200':
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DraftOrderResponse'
```

Generates:

```java
// Generated — DO NOT EDIT
public interface OrderApi {
    ResponseEntity<DraftOrderResponse> createOrder(CreateOrderRequest request);
}
```

```java
// Hand-written implementation
@RestController
@RequestMapping("/orders")
class OrderController implements OrderApi {
    private final OrderService orderService;
    private final OrderRequestMapper requestMapper;
    private final OrderResponseMapper responseMapper;

    @Override
    public ResponseEntity<DraftOrderResponse> createOrder(CreateOrderRequest request) {
        var domainRequest = requestMapper.toDomain(request);
        var result = orderService.createDraft(domainRequest);
        return ResponseEntity.ok(responseMapper.toResponse(result));
    }
}
```

### Why This Matters for Determinism

- The OpenAPI spec is a **machine-verifiable contract** — CI can diff the spec against the code
- The agent can't drift on URL paths, HTTP methods, or request/response shapes
- Request/response models are generated, not hand-crafted (reduces variation)
- The only creative work is the mapper and the service method — well-bounded slots

### CI Validation

```bash
# Validate OpenAPI spec is consistent with implementation
mvn openapi-generator:generate
git diff --exit-code src/generated/  # Must match committed generated code
```

---

## Cross-Module Dependencies

Module A needs data from Module B. Instead of importing Module B's service directly,
use port interfaces defined in the consuming module's domain layer:

```java
// observations/internal/domain/ports/SiteLookupPort.java
public interface SiteLookupPort {
    boolean existsById(UUID siteId);
}
```

```java
// sites/api/SiteApi.java (public API)
public interface SiteApi {
    boolean existsById(UUID siteId);
}
```

The `observations` module declares a dependency on `sites :: api` and injects the
`SiteApi` implementation (which is a thin adapter over `SiteService`). In tests,
the port is nulled.

For event-driven communication, use Spring Modulith's `@ApplicationEventListener`
and domain events published through the `api/events/` package.

---

## AGENTS.md Template

Below is the canonical convention file template. Adapt for specific tools:
- `AGENTS.md` for opencode
- `CLAUDE.md` for Claude Code
- `.cursorrules` for Cursor

Keep one source of truth and copy/symlink to tool-specific files.

```markdown
# AGENTS.md — Agentic Coding Conventions

## Build & Test Commands
mvn clean install                    # Full build + all tests (includes architecture tests)
mvn test                              # Run all tests
mvn test -Dtest=ModulithTests         # Run module boundary + architecture verification
mvn test -Dtest=IntraModuleTests      # Run intra-module layering tests
mvn test -Dtest=OrderServiceTest      # Run single test class
mvn spring-boot:run                   # Run locally (H2 profile)

## Architecture (READ THIS BEFORE WRITING CODE)

### Module Structure
Every module has exactly this structure:
  api/                    — PUBLIC. Other modules may import from here ONLY.
  internal/
    application/          — @ApplicationService classes. Orchestration layer.
    domain/models/        — @Domain sealed interfaces, records, value objects. ZERO infra imports.
    domain/ports/         — Interfaces the domain needs implemented (repo, external service).
    domain/exceptions/    — Domain-specific exceptions.
    infra/persistence/    — @Infrastructure. Implements domain ports. Entities, JPA repos, DataAdapters.
    infra/web/            — @Infrastructure. Controllers (implement OpenAPI interface), mappers.
    infra/messaging/      — @Infrastructure. Kafka producers/consumers (future).

### Absolute Rules (enforced by CI — build WILL fail)
1. domain/ classes MUST NOT import from infra/ (ArchUnit + jMolecules)
2. web/ classes MUST NOT import from persistence/ (ArchUnit)
3. @Service classes MUST depend on Port interfaces, not DataAdapter directly (ArchUnit)
4. @Entity classes MUST reside in infra/persistence/ (ArchUnit)
5. @RestController classes MUST reside in infra/web/ (ArchUnit)
6. Modules MUST NOT import another module's internal/ package (Spring Modulith)
7. All packages MUST have @NullMarked package-info.java (JSpecify)
8. DataAdapter MUST implement a Port interface from domain/ports/ (ArchUnit)

### Nullables Pattern (Testing Without Mocks)
Every infra adapter follows the Nullables pattern at the Port boundary:
- Port interface in domain/ports/ uses domain types (never entity types)
- DataAdapter implements Port, mapping internally between domain types and entities
- create(realDependency) — production wiring
- createNull() — in-memory stub for testing
- createNull(initialData) — pre-populated in-memory stub

### Testing Rules
- @WebMvcTest + nulled adapter = sociable test of Controller+Service
- Pure unit tests for domain logic with nulled ports (no Spring context)
- @DataJpaTest for persistence layer only
- NO Mockito. Use Nullables pattern.
- Test naming: methodName_scenario_expectedBehavior
- Every @Nullable branch must have a test
- @BeforeEach must clear nulled adapter state

### Model Isolation
- Domain models (records, sealed interfaces) live in domain/models/
- JPA entities live in infra/persistence/ — NEVER leak into domain or web layers
- API response/request models are generated from openapi.yaml — live in generated/
- Mappers: domain↔entity in persistence/, domain↔request/response in web/

### OpenAPI-First Controllers
- API contract is defined in api-spec/openapi.yaml
- Controller interfaces are generated: mvn openapi-generator:generate
- Implement the generated interface in infra/web/
- Request/response → domain mapping happens in web/ mapper classes

## When Adding New Code

### Task: Add a Domain Concept
1. Create sealed interface + records in internal/domain/models/
2. Create port interface in internal/domain/ports/ (if persistable)
3. Add jMolecules @Domain annotation to models
4. Write unit tests in domain/ with nulled port implementation
5. Run: mvn test -Dtest=IntraModuleTests (verify layer compliance)

### Task: Add a REST Endpoint
1. Add path + schema to api-spec/openapi.yaml
2. Run: mvn openapi-generator:generate
3. Implement generated interface in internal/infra/web/
4. Add request/response mappers in internal/infra/web/
5. Add service method in internal/application/ (if not existing)
6. Add port method in internal/domain/ports/ (if not existing)
7. Implement port in internal/infra/persistence/DataAdapter
8. Write @WebMvcTest with nulled adapter
9. Run: mvn test (verify all tests pass)

### Task: Add an Infra Adapter
1. Ensure port interface exists in internal/domain/ports/
2. Create DataAdapter implementing port in internal/infra/persistence/
3. Nullables pattern: create/createNull/createNull(initialData)
4. Create Entity + Mapper in internal/infra/persistence/
5. Add Liquibase migration in db/changelog/
6. Wire in @Configuration class in internal/infra/persistence/
7. Write @DataJpaTest
8. Run: mvn test -Dtest=IntraModuleTests

## DO NOT
- Import Entity types in domain/ or application/ classes
- Import persistence classes in web/ classes
- Use Mockito — use Nullables pattern
- Create cross-module imports to internal/ packages
- Write controller tests that mock the service — use nulled adapters
- Skip running architecture tests before committing
- Edit generated OpenAPI code — edit api-spec/openapi.yaml and regenerate
- Add a dependency between modules without listing it in allowedDependencies
```

---

## CI Quality Gates

These run on every PR. An agent's output must pass all gates to be mergeable.

| Gate | Tool | What It Checks |
|---|---|---|
| Module boundaries | Spring Modulith `verify()` | No cross-module internal access, no cycles |
| Intra-module layering | ArchUnit + jMolecules | Domain doesn't depend on infra, etc. |
| Null safety | JSpecify + NullAway | @Nullable correctness |
| Formatting | Spotless | Consistent style |
| OpenAPI contract | openapi-generator diff | Controller matches spec |
| Test coverage | JaCoCo | Minimum coverage threshold |
| Build | `mvn clean install` | All of the above + compilation |

```bash
# Full quality gate (runs in CI)
mvn clean install
mvn test -Dtest=ModulithTests          # Module boundary verification
mvn test -Dtest=IntraModuleTests       # Architecture layering rules
```

---

## Task Types and Deterministic Workflows

Instead of free-form prompting ("write feature X"), define structured task types with
step-by-step procedures. Each step is verifiable.

### Task Type: "Add Domain Concept"

| Step | Action | Verification |
|---|---|---|
| 1 | Create sealed interface in `domain/models/` | Compiles, `@Domain` annotation |
| 2 | Create record implementations | Sealed permits list complete |
| 3 | Create port interface in `domain/ports/` | Interface uses domain types only |
| 4 | Add `@ApplicationModule(allowedDependencies=...)` if cross-module | Modulith verify passes |
| 5 | Write unit tests with nulled port | Tests pass |
| 6 | Run ArchUnit tests | No layer violations |

### Task Type: "Add REST Endpoint"

| Step | Action | Verification |
|---|---|---|
| 1 | Add path + schema to `openapi.yaml` | Valid YAML |
| 2 | `mvn openapi-generator:generate` | Generated interface exists |
| 3 | Implement controller in `infra/web/` | Implements generated interface |
| 4 | Create request/response mappers in `infra/web/` | No domain model leakage |
| 5 | Add service method in `application/` | Uses port, not adapter |
| 6 | Add port method + adapter impl if needed | DataAdapter implements Port |
| 7 | Write `@WebMvcTest` with nulled adapter | Tests pass |
| 8 | Run all tests | Build green |

### Task Type: "Add Infra Adapter"

| Step | Action | Verification |
|---|---|---|
| 1 | Ensure port interface exists in `domain/ports/` | Port uses domain types |
| 2 | Create DataAdapter implementing port in `infra/persistence/` | Nullables: create/createNull |
| 3 | Create Entity + Mapper in `infra/persistence/` | Entity never leaked outside package |
| 4 | Add Liquibase migration | Schema matches entity |
| 5 | Wire `@Bean` in Config class | Spring context loads |
| 6 | Write `@DataJpaTest` | Persistence tests pass |
| 7 | Run ArchUnit tests | No layer violations |

---

## Dependencies

| Dependency | Purpose | Scope |
|---|---|---|
| Spring Boot 4.x | Framework | Main |
| Spring Modulith 2.x | Module verification, events, documentation | Main + Test |
| jMolecules | DDD + architecture annotations | Main |
| jmolecules-archunit | Auto DDD rules in verify() | Test |
| ArchUnit | Custom intra-module layering rules | Test |
| JSpecify | Null safety annotations | Main |
| NullAway (or checker) | Compile-time null checking | Main (annotation processor) |
| Spotless | Code formatting | Build |
| OpenAPI Generator | Controller interface generation | Build |
| SpringDoc OpenAPI | Runtime API docs | Main |
| JaCoCo | Test coverage | Build |
| Liquibase | Database migrations | Main |

---

## File Structure Overview

```
├── api-spec/
│   └── openapi.yaml                          ← Source of truth for HTTP contract
├── src/
│   ├── main/
│   │   ├── java/com/example/
│   │   │   ├── Application.java
│   │   │   ├── order/                         ← Module: order
│   │   │   │   ├── api/                       ← @NamedInterface("api")
│   │   │   │   │   ├── OrderApi.java
│   │   │   │   │   └── events/
│   │   │   │   │       └── OrderSubmittedEvent.java
│   │   │   │   ├── internal/
│   │   │   │   │   ├── application/
│   │   │   │   │   │   └── OrderService.java
│   │   │   │   │   ├── domain/
│   │   │   │   │   │   ├── models/
│   │   │   │   │   │   │   ├── Order.java
│   │   │   │   │   │   │   └── DraftOrder.java
│   │   │   │   │   │   ├── ports/
│   │   │   │   │   │   │   └── OrderRepositoryPort.java
│   │   │   │   │   │   └── exceptions/
│   │   │   │   │   │       └── OrderNotFoundException.java
│   │   │   │   │   └── infra/
│   │   │   │   │       ├── persistence/
│   │   │   │   │       │   ├── OrderDataAdapter.java
│   │   │   │   │       │   ├── OrderEntity.java
│   │   │   │   │       │   ├── OrderMapper.java
│   │   │   │   │       │   ├── OrderRepository.java
│   │   │   │   │       │   └── OrderConfig.java
│   │   │   │   │       └── web/
│   │   │   │   │           ├── OrderController.java
│   │   │   │   │           ├── OrderRequestMapper.java
│   │   │   │   │           └── OrderResponseMapper.java
│   │   │   │   └── package-info.java          ← @ApplicationModule + @NullMarked
│   │   │   └── ...other modules...
│   │   └── resources/
│   │       ├── application.yaml
│   │       └── db/changelog/                   ← Liquibase migrations
│   └── test/
│       ├── java/com/example/
│       │   ├── ModulithTests.java             ← Module boundary verification
│       │   ├── IntraModuleArchitectureTests.java ← ArchUnit layering rules
│       │   ├── order/
│       │   │   ├── OrderServiceTest.java       ← Pure domain unit tests
│       │   │   └── infra/
│       │   │       ├── web/
│       │   │       │   └── OrderControllerTest.java ← @WebMvcTest
│       │   │       └── persistence/
│       │   │           └── OrderRepositoryTest.java  ← @DataJpaTest
│       │   └── FullFlowIntegrationTest.java
│       └── resources/
├── AGENTS.md                                  ← opencode conventions
├── CLAUDE.md                                  ← Claude Code conventions (symlink/copy)
├── .cursorrules                               ← Cursor conventions (symlink/copy)
├── pom.xml
└── README.md
```

---

## Transferability to Existing Projects

This approach is designed to be transferable to existing codebases:

1. **Incremental adoption**: Start by adding ArchUnit tests to existing code. Red violations
   guide where to refactor.

2. **Module boundary first**: Add Spring Modulith `@ApplicationModule` annotations and
   `@NamedInterface("api")` on public packages. Run `verify()` and fix violations.

3. **Layer separation next**: Introduce `internal/domain/ports/` and have existing DataAdapters
   implement new port interfaces. Tests shouldn't change since they already use Nullables.

4. **OpenAPI last**: Add `openapi.yaml` by extracting existing controller contracts. Generate
   interfaces and gradually implement them.

Each step is independently valuable and can be applied without requiring the others.