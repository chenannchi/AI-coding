# Read-only Entity Pattern Project Plan

## 目的

本文件用來追蹤期末專案中 Read-only Entity Pattern 的修改與驗證進度。

目標不是產生完整專案，而是完成一個最小可展示閉環：

1. 將 Read-only Entity Pattern 加入 ezddd-java skill。
2. 用 JSON spec 描述一個需要 read-only entity 的案例。
3. 讓 AI 根據更新後的 skill 產生最小示範程式碼。
4. 用測試證明產出的程式碼真的實作到 Read-only Entity Pattern。

## 目前理解

Read-only Entity Pattern 要解決的問題是：

Aggregate 內部可能持有 mutable child entity。如果 Aggregate 直接把 mutable entity 物件回傳給外部 caller，外部可能繞過 Aggregate command、domain event、`when()` handler，直接改掉內部狀態。

因此 pattern 應該讓：

- Entity 本身提供 read-only view，例如 `ReadOnlyDefinitionOfDone` interface。
- Mutable entity implements read-only interface。
- Aggregate 對外 getter 只回傳 read-only interface。
- Collection getter 回傳 read-only interface collection，並使用 defensive copy。
- Query use case 最後仍回 DTO，不直接把 domain entity 當 API response。

## 文件來源

專案規範要求文件優先，因此修改前要先參考以下文件：

- `.agents/skills/ezddd-java/SKILL.md`
- `.agents/skills/ezddd-java/references/AUTHORITY-REGISTRY.yaml`
- `.agents/skills/ezddd-java/references/uc-executor/uc-workflow.md`
- `.agents/skills/ezddd-java/references/uc-executor/json-to-pattern-mapping.md`
- `.agents/skills/ezddd-java/references/patterns/domain/entity.md`
- `.agents/skills/ezddd-java/references/patterns/domain/aggregate.md`
- `.agents/skills/ezddd-java/references/patterns/usecase/query.md`
- `.agents/skills/ezddd-java/references/patterns/testing/usecase-test.md`
- `Read-only Entities.pdf`

## 建議示範範圍

先選一個小而清楚的示範，不做完整專案。

建議案例：

- Aggregate: `Product`
- Internal Entity: `DefinitionOfDone`
- Read-only Interface: `ReadOnlyDefinitionOfDone`
- Use Case: `GetProduct` 或 `GetProductDefinitionOfDone`
- Output: DTO，例如 `ProductDto` / `DefinitionOfDoneDto`

原因：

- 專案已經有 product 相關 JSON specs。
- `DefinitionOfDone` 很適合展示「內部可變，但對外只讀」。
- Query 最後仍轉 DTO，符合現有 `query.md` 規範。

## 階段 1：補 Read-only Entity Skill

- [ ] 閱讀 `Read-only Entities.pdf`，整理與本專案相關的 pattern 內容。
- [ ] 在 `AUTHORITY-REGISTRY.yaml` 註冊新的 authority topic。
- [ ] 新增 `.agents/skills/ezddd-java/references/patterns/domain/read-only-entity.md`。
- [ ] 在 `read-only-entity.md` 定義適用時機。
- [ ] 在 `read-only-entity.md` 定義至少一種實作方式：read-only interface。
- [ ] 在 `read-only-entity.md` 補上 aggregate getter 規則。
- [ ] 在 `read-only-entity.md` 補上 collection defensive copy 規則。
- [ ] 在 `read-only-entity.md` 補上 mapper / DTO 邊界規則。
- [ ] 在 `read-only-entity.md` 補上禁止事項與檢查清單。

## 階段 2：同步既有 Skill 索引與 Pattern

- [ ] 更新 `.agents/skills/ezddd-java/SKILL.md` 的 Domain Layer pattern 表格，加入 Read-only Entity。
- [ ] 更新 `.agents/skills/ezddd-java/references/uc-executor/uc-workflow.md`，讓相關流程會載入 `read-only-entity.md`。
- [ ] 更新 `.agents/skills/ezddd-java/references/uc-executor/json-to-pattern-mapping.md`，加入 read-only entity spec 欄位對應。
- [ ] 更新 `entity.md`，補充 mutable entity 可以 implements read-only interface。
- [ ] 更新 `aggregate.md`，補充 Aggregate 對外 getter 應回傳 read-only view。
- [ ] 更新 `query.md`，補充 Query 最終仍回 DTO，read-only entity 只作為 domain 到 mapper 的安全邊界。
- [ ] 視需要更新 `usecase-test.md`，補上 read-only entity 測試驗證模式。

## 階段 3：補 JSON Spec

- [ ] 新增 `.dev/specs/product/entity/read-only-definition-of-done.json` 或類似檔案。
- [ ] Spec 要描述目標 aggregate：`Product`。
- [ ] Spec 要描述目標 entity：`DefinitionOfDone`。
- [ ] Spec 要列出 read-only methods。
- [ ] Spec 要描述 Aggregate getter 回傳型別，例如 `ReadOnlyDefinitionOfDone`。
- [ ] Spec 要描述測試情境。

建議 spec 內容至少包含：

```json
{
  "aggregate": "Product",
  "entity": "DefinitionOfDone",
  "readOnlyInterface": "ReadOnlyDefinitionOfDone",
  "readOnlyMethods": [
    "getName",
    "getCriteria",
    "getNote",
    "getDefinedAt"
  ],
  "aggregateAccessors": [
    {
      "name": "getDefinitionOfDone",
      "returns": "Optional<ReadOnlyDefinitionOfDone>"
    }
  ]
}
```

## 階段 4：AI 產生最小示範程式碼

此階段要刻意讓 AI 根據更新後的 skill 產生，而不是手動硬寫全部結果。

建議生成前使用明確指令：

```text
請根據更新後的 read-only-entity.md 與 .dev/specs/product/entity/read-only-definition-of-done.json，
產生最小可展示的 Product / DefinitionOfDone / ReadOnlyDefinitionOfDone / GetProduct use case / mapper / test。
不要產完整專案，不要產 controller，不要產 outbox infrastructure。
```

預期最小產物：

- [ ] `src/main/java/.../product/entity/ReadOnlyDefinitionOfDone.java`
- [ ] `src/main/java/.../product/entity/DefinitionOfDone.java`
- [ ] `src/main/java/.../product/entity/Product.java`
- [ ] `src/main/java/.../product/usecase/port/DefinitionOfDoneDto.java`
- [ ] `src/main/java/.../product/usecase/port/ProductDto.java`
- [ ] `src/main/java/.../product/usecase/port/ProductMapper.java`
- [ ] `src/main/java/.../product/usecase/port/in/GetProductUseCase.java`
- [ ] `src/main/java/.../product/usecase/service/GetProductService.java`
- [ ] `src/test/java/.../product/entity/ProductReadOnlyEntityTest.java`
- [ ] `src/test/java/.../product/usecase/service/GetProductServiceTest.java`

## 階段 5：測試與驗證

測試不一定要覆蓋完整 Spring Boot 專案，但至少要能證明 pattern 成立。

必要驗證：

- [ ] `DefinitionOfDone` implements `ReadOnlyDefinitionOfDone`。
- [ ] `DefinitionOfDone` 的 mutation methods 不是 public。
- [ ] `Product.getDefinitionOfDone()` 回傳 `ReadOnlyDefinitionOfDone` 或 `Optional<ReadOnlyDefinitionOfDone>`。
- [ ] 外部 caller 不能透過 read-only type 呼叫 mutation methods。
- [ ] Collection getter 若存在，回傳 `List<ReadOnlyXxx>` 並 defensive copy。
- [ ] Mapper 可以從 read-only interface 轉成 DTO。
- [ ] Query use case 最終 output 是 DTO，不是 domain entity。

建議測試名稱：

- [ ] `should_expose_definition_of_done_as_read_only_view`
- [ ] `should_not_expose_mutation_methods_through_read_only_interface`
- [ ] `should_map_read_only_definition_of_done_to_dto`
- [ ] `should_return_dto_from_query_use_case_not_domain_entity`

## 階段 6：成果整理

- [ ] 整理修改過的 skill files。
- [ ] 整理新增的 JSON spec。
- [ ] 整理 AI 產出的示範程式碼。
- [ ] 整理測試結果。
- [ ] 說明「先改 skill，再讓 AI 產生程式碼」的證據。

建議交付說明包含：

1. Read-only Entity Pattern 加入在哪些 skill 文件。
2. JSON spec 如何描述 entity 與 methods。
3. AI 產生了哪些 Java 檔。
4. 測試如何證明 pattern 有被實作。
5. 為什麼沒有產完整專案：因為本次目標是最小 proof of concept。

## 建議 Commit 切法

- [ ] Commit 1: Add read-only entity pattern to ezddd-java skill.
- [ ] Commit 2: Add read-only entity JSON spec.
- [ ] Commit 3: Generate minimal read-only entity demo use case.
- [ ] Commit 4: Add tests and final verification notes.

## 注意事項

- 不要把 read-only entity 當成 API response。
- 不要讓 Query use case 回傳 domain entity。
- 不要讓外部 caller 拿到 mutable entity 本體。
- 不要為了展示而產完整 infrastructure。
- 不要只改 `entity.md`，也要讓 `SKILL.md` / workflow / authority registry 知道新 pattern。
- 如果修改 pattern/rule，必須先看 `AUTHORITY-REGISTRY.yaml`，遵守 Single Source of Authority。

