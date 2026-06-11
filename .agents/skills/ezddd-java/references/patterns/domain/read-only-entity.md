---
name: read-only-entity-skill
description: |
  Generate Read-only Entity views for Aggregate-owned child entities.

  Triggered by:
  - Use case JSON spec with `readOnlyEntities[]`
  - Aggregate public accessor that returns an internal mutable Entity
  - Direct user request: "implement read-only entity pattern"

  Input: aggregate/entity specification with read-only accessors
  Output: ReadOnly{Entity}.java, ReadOnly{Entity}View.java, Aggregate accessor updates, mapper/test updates

  This skill embeds Read-only Entity Pattern rules for Aggregate-owned child entities.

allowed-tools: Read, Write, Edit, Bash, Glob
---

# Read-only Entity Pattern Skill

## Overview

Read-only Entity protects an Aggregate boundary when external code needs to observe an internal Entity.

Use this pattern when an Aggregate would otherwise return a mutable child Entity or a collection of child Entities. The Aggregate must return a read-only version instead, so callers can read identity and state without bypassing Aggregate Root commands, domain events, and `when()` handlers.

Read-only Entity is a domain boundary pattern. It is not a DTO, not an API response, and not a replacement for Query DTO rules.

---

## INPUT

| Source | Required Fields |
|--------|-----------------|
| JSON spec | `readOnlyEntities[]` entry with `entity`, `readOnlyMethods`, `aggregateAccessors[]` |
| Existing Aggregate | Internal entity field or collection field |
| Existing Entity | Public query methods and package-private mutation methods |

Optional fields:

| Field | Meaning |
|-------|---------|
| `implementation` | `proxy` by default; `specialCase` only when explicitly requested |
| `readOnlyInterface` | Interface name, default `ReadOnly{Entity}` |
| `readOnlyView` | Proxy/view name, default `ReadOnly{Entity}View` |
| `nestedReadOnlyEntities[]` | Nested entity return methods that must be converted recursively |
| `collectionRules` | Collection conversion rules |
| `mapperMethods[]` | Mapper methods from read-only view to DTO |
| `testScenarios[]` | Tests proving mutable entities do not leak |

---

## OUTPUT

| File | Location |
|------|----------|
| Read-only interface | `src/main/java/{rootPackage}/{aggregate}/entity/ReadOnly{Entity}.java` |
| Read-only proxy/view | `src/main/java/{rootPackage}/{aggregate}/entity/ReadOnly{Entity}View.java` |
| Aggregate accessor updates | `src/main/java/{rootPackage}/{aggregate}/entity/{Aggregate}.java` |
| Mapper updates | `src/main/java/{rootPackage}/{aggregate}/usecase/port/{Mapper}.java` |
| Pattern tests | `src/test/java/{rootPackage}/{aggregate}/entity/{Aggregate}ReadOnlyEntityTest.java` |

---

## Implementation Choice

Default to Proxy / Composition.

Generate a read-only interface plus a final view class that wraps the mutable Entity.

```java
public interface ReadOnlyProductGoal {
    ProductGoalId getId();
    String getTitle();
    String getDescription();
    List<GoalMetric> getMetrics();
    ProductGoalState getState();
}

final class ReadOnlyProductGoalView implements ReadOnlyProductGoal {
    private final ProductGoal delegate;

    ReadOnlyProductGoalView(ProductGoal delegate) {
        this.delegate = Objects.requireNonNull(delegate, "delegate cannot be null");
    }

    @Override
    public ProductGoalId getId() {
        return delegate.getId();
    }

    @Override
    public String getTitle() {
        return delegate.getTitle();
    }

    @Override
    public String getDescription() {
        return delegate.getDescription();
    }

    @Override
    public List<GoalMetric> getMetrics() {
        return List.copyOf(delegate.getMetrics());
    }

    @Override
    public ProductGoalState getState() {
        return delegate.getState();
    }
}
```

Use Special Case / Inheritance only when the spec explicitly asks for `implementation: "specialCase"`. Proxy is preferred because callers never receive the mutable Entity object typed as itself.

---

## CRITICAL RULES

### Rule 1: Trigger Only at Aggregate Boundary

Apply Read-only Entity when an Aggregate public method returns an internal Entity or collection of internal Entities.

```java
// WRONG: leaks mutable child entity
public ProductGoal getGoal() {
    return goal;
}

// CORRECT: returns read-only version
public Optional<ReadOnlyProductGoal> getGoal() {
    return Optional.ofNullable(goal)
            .map(ReadOnlyProductGoalView::new);
}
```

### Rule 2: Read-only Interface Contains Query Methods Only

The read-only interface must expose identity and query methods only.

```java
public interface ReadOnlyProductGoal {
    ProductGoalId getId();
    String getTitle();
    String getDescription();
    List<GoalMetric> getMetrics();
    ProductGoalState getState();
}
```

Never include mutation methods:

```java
public interface ReadOnlyProductGoal {
    void reviseDescription(String description); // WRONG
}
```

### Rule 3: Mutable Entity Mutation Methods Remain Package-Private

Do not make Entity mutation methods public for this pattern. Keep the existing Entity rule:

```java
public class ProductGoal {
    public String getTitle() {
        return title;
    }

    void reviseDescription(String description) {
        this.description = description;
    }
}
```

Package-private mutation is necessary, but not sufficient. The Aggregate must still avoid returning the mutable Entity object.

### Rule 4: Nested Entity Returns Must Become Read-only

If a read-only view method needs to return another Entity, return that nested Entity's read-only interface.

```java
public interface ReadOnlyProject {
    ReadOnlyMember getLeader();
}

final class ReadOnlyProjectView implements ReadOnlyProject {
    @Override
    public ReadOnlyMember getLeader() {
        return new ReadOnlyMemberView(delegate.getLeader());
    }
}
```

Never return a mutable nested Entity:

```java
public Member getLeader() { // WRONG
    return delegate.getLeader();
}
```

### Rule 5: Entity Collections Must Be Read-only and Defensive

For collections of Entities, map each element to a read-only view and return an unmodifiable copy.

```java
public List<ReadOnlyProductGoal> getGoals() {
    return List.copyOf(goals.stream()
            .map(ReadOnlyProductGoalView::new)
            .toList());
}
```

Never return the mutable collection or mutable entity elements:

```java
public List<ProductGoal> getGoals() { // WRONG
    return goals;
}
```

For collections of immutable Value Objects or primitives, return `List.copyOf(...)`.

### Rule 6: Query Use Cases Still Return DTOs

Read-only Entity may be used inside the domain/usecase mapping boundary, but Query output must remain DTO wrapped in `CqrsOutput`.

```java
public static ProductGoalDto toDto(ReadOnlyProductGoal readOnly) {
    return new ProductGoalDto(
            readOnly.getId().value(),
            readOnly.getTitle(),
            readOnly.getDescription(),
            readOnly.getMetrics(),
            readOnly.getState().name()
    );
}
```

Never use a read-only entity as an API response or Query output:

```java
public interface SomeProductQueryUseCase extends Query<Input, ReadOnlyProductGoal> { // WRONG
}
```

### Rule 7: Do Not Expose the Delegate

The proxy/view must not expose the wrapped mutable Entity.

```java
final class ReadOnlyProductGoalView implements ReadOnlyProductGoal {
    private final ProductGoal delegate;

    ProductGoal unwrap() { // WRONG
        return delegate;
    }
}
```

---

## GENERATION STEPS

### Step 1: Identify Target Entity

Read `aggregate`, `entity`, `readOnlyInterface`, and `readOnlyView` from the spec. Default names:

| Missing Field | Default |
|---------------|---------|
| `readOnlyInterface` | `ReadOnly{Entity}` |
| `readOnlyView` | `ReadOnly{Entity}View` |
| `implementation` | `proxy` |

### Step 2: Generate Read-only Interface

Generate one method for each `readOnlyMethods[]` entry. Include only methods that return:

- primitives
- `String`
- immutable records
- Value Objects
- read-only interfaces for nested Entities
- unmodifiable collections of the above

### Step 3: Generate Read-only View

Generate `final class ReadOnly{Entity}View implements ReadOnly{Entity}` in the same `entity` package.

Constructor should be package-private unless tests or framework usage require public access.

### Step 4: Update Aggregate Accessors

For each `aggregateAccessors[]` entry:

- return `ReadOnly{Entity}` / `Optional<ReadOnly{Entity}>` / `List<ReadOnly{Entity}>`
- instantiate view inside Aggregate
- never return mutable Entity directly
- use `List.copyOf(...)` for collection accessors

### Step 5: Update Mapper

Mapper methods may accept the read-only interface:

```java
public static ProductGoalDto toDto(ReadOnlyProductGoal productGoal) {
    ...
}
```

Do not make usecase DTOs depend on mutable Entity types.

### Step 6: Generate Tests

At minimum, generate tests that prove:

- Aggregate accessor return type is read-only interface
- caller cannot call mutation methods through read-only type
- Aggregate accessor does not return mutable Entity type
- collection accessor is unmodifiable if applicable
- mapper converts read-only interface to DTO
- Query use case returns DTO, not domain/read-only Entity

---

## VERIFICATION CHECKLIST

- [ ] Read-only interface exists and contains query methods only.
- [ ] Read-only view wraps mutable Entity and does not expose delegate.
- [ ] Aggregate accessor returns read-only interface/view, not mutable Entity.
- [ ] Nested Entity returns are converted to read-only views.
- [ ] Entity collections are mapped to read-only views and returned as unmodifiable copies.
- [ ] Entity mutation methods remain package-private.
- [ ] Mapper accepts read-only interface when mapping Aggregate-owned Entity to DTO.
- [ ] Query output remains DTO wrapped in `CqrsOutput`.
- [ ] Tests verify no mutable Entity leaks through the Aggregate accessor.

---

## COMMON MISTAKES

| Mistake | Fix |
|---------|-----|
| Treating read-only Entity as DTO | Keep DTO in usecase/API layer; keep read-only Entity in domain boundary |
| Returning `ProductGoal` from Aggregate | Return `ReadOnlyProductGoal` or `Optional<ReadOnlyProductGoal>` |
| Only making mutation methods package-private | Also add read-only Aggregate accessor/view |
| Returning `List<ProductGoal>` | Return `List<ReadOnlyProductGoal>` with defensive copy |
| Returning nested mutable Entity from read-only view | Return nested read-only interface/view |
| Exposing `delegate` or `unwrap()` | Remove the method |

---
