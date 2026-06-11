# JSON Spec → Pattern Mapping Reference

> **Version**: 2.0 | **Date**: 2026-02-10
> **Purpose**: Map JSON spec fields to code generation targets

---

## Spec Type Detection (from `uc-workflow.md` Step 0.2)

| Rule | Top-Level Keys | Detected Type |
|------|---------------|---------------|
| 1 | `"useCase"` + `"domainEvent"` | COMMAND |
| 2 | `"query"` + `"projections"` | QUERY |
| 3 | `"reactor"` + `"events"` | REACTOR |
| 4 | `"readOnlyEntities"` | Supplement current COMMAND/QUERY generation |

COMMAND sub-types (based on `method` field):
- **Constructor**: `method` contains "constructor" → needs `aggregates[]`
- **Method-call**: `method` contains "." → does NOT need `aggregates[]`

> **`domainEvent` format**: accepts both string and array, normalize to array.

---

## Read-only Entity Supplement Fields

Use `spec.readOnlyEntities[]` when a command/query spec needs a read-only Aggregate accessor for an internal child Entity.

| JSON Field | Code Generation Target | Pattern File |
|------------|----------------------|-------------|
| `spec.readOnlyEntities[].implementation` | `proxy` preferred, `specialCase` explicit opt-in | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].entity` | Internal child Entity to protect | `patterns/domain/entity.md` |
| `spec.readOnlyEntities[].readOnlyInterface` | `ReadOnly{Entity}.java` interface | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].readOnlyView` | `ReadOnly{Entity}View.java` proxy/view | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].readOnlyMethods[]` | Query methods exposed on read-only interface | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].aggregateAccessors[]` | Aggregate public accessor updates | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].aggregateAccessors[].name` | Accessor method name | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].aggregateAccessors[].returns` | Accessor return type, e.g. `Optional<ReadOnlyX>` | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].aggregateAccessors[].wraps` | Mutable Entity field/type wrapped by the read-only view | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].nestedReadOnlyEntities[]` | Nested Entity return conversions | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].collectionRules` | Unmodifiable read-only collection rules | `patterns/domain/read-only-entity.md` |
| `spec.readOnlyEntities[].mapperMethods[]` | Mapper methods from read-only interface to DTO | `patterns/usecase/query.md` |
| `spec.readOnlyEntities[].testScenarios[]` | Tests proving mutable Entity does not leak | `patterns/testing/usecase-test.md` |

Load `patterns/domain/read-only-entity.md` before generating Aggregate accessors or mapper methods when this array exists.

---

## Command UseCase Spec Fields

| JSON Field | Code Generation Target | Pattern File |
|------------|----------------------|-------------|
| `spec.useCase` | UseCase interface name | `patterns/usecase/command.md` |
| `spec.behavior` | Javadoc on UseCase | — |
| `spec.aggregate` | Aggregate class name | `patterns/domain/aggregate.md` |
| `spec.aggregateId` | AggregateId value object | `patterns/domain/value-object.md` |
| `spec.method` | Aggregate method to invoke | — |
| `spec.domainEvent` | Event record name | `patterns/domain/domain-event.md` |
| `spec.repository` | Repository dependency name | — |
| `spec.input[]` | `Input` inner class fields | `patterns/usecase/command.md` |
| `spec.output` | Return type description | — |
| `spec.aggregates[]` | Aggregate Root class | `patterns/domain/aggregate.md` |
| `spec.aggregates[].attributes[]` | Aggregate fields + PO columns | `patterns/infrastructure/persistent-object.md` |
| `spec.aggregates[].attributes[].constraint` | Field initialization logic | — |
| `spec.domainEvents[]` | Sealed interface + records | `patterns/domain/domain-event.md` |
| `spec.domainEvents[].attributes[]` | Event record parameters | — |
| `spec.entities[]` | Entity classes | `patterns/domain/entity.md` |
| `spec.valueObjects[]` | Record types | `patterns/domain/value-object.md` |
| `spec.enums[]` | Enum definitions | — |
| `spec.constructorPreconditions[]` | `requireNotNull()` checks | `patterns/testing/contract-test.md` |
| `spec.constructorPostconditions[]` | `ensure()` checks + event verification | `patterns/testing/contract-test.md` |
| `spec.domainModelNotes[]` | Design context (informational) | — |

---

## Query UseCase Spec Fields

| JSON Field | Code Generation Target | Pattern File |
|------------|----------------------|-------------|
| `spec.query` | Query UseCase interface name | `patterns/usecase/query.md` |
| `spec.behavior` | Javadoc on UseCase | — |
| `spec.input[]` | `Input` inner class fields | `patterns/usecase/query.md` |
| `spec.output` | Output class name | — |
| `spec.dependencies[]` | Injected service dependencies | — |
| `spec.projections[]` | Projection interface + impls | `patterns/usecase/query.md` |
| `spec.projections[].input[]` | Projection method signature | — |
| `spec.dataTransferObjects[]` | DTO record classes | — |
| `spec.dataTransferObjects[].fields[]` | Record parameters | — |
| `spec.mappers[]` | Mapper classes in `usecase.port` | — |
| `spec.mappers[].location` | **Package path** (CRITICAL) | — |
| `spec.mappers[].methods[]` | Mapper method signatures | — |
| `spec.testDataSetup` | Test setup steps | `patterns/testing/usecase-test.md` |
| `spec.testScenarios[]` | Test methods | `patterns/testing/usecase-test.md` |
| `spec.testScenarios[].given[]` | Test precondition setup | — |
| `spec.testScenarios[].when` | Test action | — |
| `spec.testScenarios[].then[]` | Assertions | — |

---

## Reactor Spec Fields

| JSON Field | Code Generation Target | Pattern File |
|------------|----------------------|-------------|
| `spec.reactor` | Reactor interface name | `patterns/usecase/reactor.md` |
| `spec.service` | Service class name | — |
| `spec.interface_location` | Interface package path | — |
| `spec.service_location` | Service package path | — |
| `spec.events[]` | Subscribed event types | — |
| `spec.events[].source` | Full event class path | — |
| `spec.events[].fields[]` | Event payload access | — |
| `spec.dependencies[]` | Injected dependencies | — |
| `spec.inquiries[]` | Inquiry interface + impls | `patterns/usecase/query.md` |
| `spec.inquiries[].queryLogic` | JPA query implementation | — |
| `spec.actions[]` | Service method body | — |
| `spec.errorHandling[]` | Error handling strategy | — |
| `spec.testScenarios[]` | Test methods | `patterns/testing/usecase-test.md` |

---

## Important Notes

### Mapper Location (QUERY — CRITICAL)
- **Must respect `spec.mappers[].location` field** — typically `usecase.port`
- Wrong package placement = Gate 2.5 violation
