# Read-only Entity Pattern Project Plan

## 目的

本文件用來追蹤期末專案中 Read-only Entity Pattern 的修改與驗證進度。

目標不是產生完整專案，而是完成一個最小可展示閉環：

1. 將 Read-only Entity Pattern 加入 ezddd-java skill。
2. 用 JSON spec 描述一個需要 read-only entity 的案例。
3. 讓 AI 根據更新後的 skill 產生最小示範程式碼。
4. 用測試證明產出的程式碼真的實作到 Read-only Entity Pattern。

## 根據 PDF 修正後的定義

根據 `Read-only Entities.pdf` 的核心概念，Read-only Entity 不是單純的 DTO，也不是單純把 Entity mutation methods 改成 package-private。

本專案採用的定義：

> Read-only Entity 是 Aggregate 對外回傳內部 Entity 時使用的只讀保護版本。它保留 Entity 的 identity 與可讀狀態，但外部 caller 不能透過它修改 Entity，也不能透過它取得可修改的 nested Entity 或 Entity collection。

這個 pattern 要解決的問題是：

- Aggregate 內部可能持有 mutable child entity。
- 如果 Aggregate 直接回傳 mutable entity，外部 caller 可能繞過 Aggregate Root 的 command、domain event、`when()` handler，直接改內部狀態。
- 這會破壞 Aggregate Root 應該維護的 business rule / invariant。

因此真正要展示的重點是：

- Aggregate Root 在回傳內部 Entity 前，必須轉成 read-only version。
- Read-only version 只暴露 query methods。
- 如果 query method 回傳另一個 Entity，也要回傳該 Entity 的 read-only version。
- 如果 query method 回傳 Entity collection，要回傳不可修改 collection，且元素也要是 read-only version。
- Query use case 最後仍回 DTO，不直接把 domain entity 當 API response。

## PDF 提到的兩種實作方式

PDF 提到 Read-only Entity Pattern 至少有兩種實作方式：

1. Special Case / inheritance
   - `ReadOnlyProject extends Project`
   - 查詢方法可以繼承或覆寫。
   - 會修改狀態的 command method 要覆寫成丟例外。
   - 回傳 nested entity / collection 的 query method 要改成回傳 read-only version。

2. Proxy / composition and delegation
   - `ReadOnlyProject` 或 `ReadOnlyProjectView` 包住原本的 `Project`。
   - 查詢方法 delegate 給原本 Entity。
   - 不提供 mutation methods，或 mutation methods 呼叫時丟例外。
   - nested entity / collection 一樣要遞迴轉成 read-only version。

本專案建議先做第 2 種：Proxy / composition，加上一個 read-only interface 作為 Java 型別邊界。

原因：

- 比 inheritance 更不容易把 mutable Entity 本體暴露出去。
- 比單純 `DefinitionOfDone implements ReadOnlyDefinitionOfDone` 更貼近 PDF 的「外部拿到 read-only version」。
- 比較容易用測試證明 Aggregate 回傳的不是 mutable entity 本體。

建議結構：

```java
public interface ReadOnlyDefinitionOfDone {
    DefinitionOfDoneId getId();
    String getName();
    String getCriteria();
}

final class ReadOnlyDefinitionOfDoneView implements ReadOnlyDefinitionOfDone {
    private final DefinitionOfDone delegate;

    ReadOnlyDefinitionOfDoneView(DefinitionOfDone delegate) {
        this.delegate = Objects.requireNonNull(delegate);
    }

    public DefinitionOfDoneId getId() {
        return delegate.getId();
    }

    public String getName() {
        return delegate.getName();
    }

    public String getCriteria() {
        return delegate.getCriteria();
    }
}
```

Aggregate 對外回傳：

```java
public Optional<ReadOnlyDefinitionOfDone> getDefinitionOfDone() {
    return Optional.ofNullable(definitionOfDone)
            .map(ReadOnlyDefinitionOfDoneView::new);
}
```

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

本分支以 `.agents/skills/...` 作為 Codex 版 skill 修改目標。`.claude/skills/...` 是 repo 既有的 Claude 版 skill；若最後需要同時支援兩邊，再把完成後的規則同步過去。

## 建議示範範圍

先選一個小而清楚的示範，不做完整專案。

建議案例：

- Aggregate: `Product`
- Internal Entity: `DefinitionOfDone`
- Read-only Interface: `ReadOnlyDefinitionOfDone`
- Read-only View: `ReadOnlyDefinitionOfDoneView`
- Use Case: `GetProduct` 或 `GetProductDefinitionOfDone`
- Output: DTO，例如 `ProductDto` / `DefinitionOfDoneDto`

原因：

- 專案已經有 product 相關 JSON specs。
- `DefinitionOfDone` 很適合展示「內部可變，但對外只讀」。
- Query 最後仍轉 DTO，符合現有 `query.md` 規範。

## 階段 1：補 Read-only Entity Skill

- [ ] 閱讀 `Read-only Entities.pdf`，整理與本專案相關的 pattern 內容。
- [ ] 在 `AUTHORITY-REGISTRY.yaml` 註冊新的 authority topic，例如 `read_only_entity_pattern`。
- [ ] 新增 `.agents/skills/ezddd-java/references/patterns/domain/read-only-entity.md`。
- [ ] 在 `read-only-entity.md` 定義適用時機：Aggregate 對外回傳內部 Entity 或 Entity collection。
- [ ] 在 `read-only-entity.md` 明確列出 PDF 的兩種實作方式：Special Case / inheritance、Proxy / composition。
- [ ] 在 `read-only-entity.md` 指定本專案優先採用 Proxy / composition + read-only interface。
- [ ] 在 `read-only-entity.md` 補上 Aggregate getter 必須轉成 read-only version 的規則。
- [ ] 在 `read-only-entity.md` 補上 nested entity 也要轉成 read-only version 的規則。
- [ ] 在 `read-only-entity.md` 補上 entity collection 要 map 成 read-only collection 並使用 defensive copy 的規則。
- [ ] 在 `read-only-entity.md` 補上 mapper / DTO 邊界規則。
- [ ] 在 `read-only-entity.md` 補上禁止事項與檢查清單。

## 階段 2：同步既有 Skill 索引與 Pattern

- [ ] 更新 `.agents/skills/ezddd-java/SKILL.md` 的 Domain Layer pattern 表格，加入 Read-only Entity。
- [ ] 更新 `.agents/skills/ezddd-java/references/uc-executor/uc-workflow.md`，讓相關流程會載入 `read-only-entity.md`。
- [ ] 更新 `.agents/skills/ezddd-java/references/uc-executor/json-to-pattern-mapping.md`，加入 read-only entity spec 欄位對應。
- [ ] 更新 `entity.md`，補充 mutable entity 仍維持 package-private mutation methods，但這不等於完整的 Read-only Entity Pattern。
- [ ] 更新 `aggregate.md`，補充 Aggregate 對外 getter 應回傳 read-only view，而不是 mutable entity 本體。
- [ ] 更新 `query.md`，補充 Query 最終仍回 DTO，read-only entity 只作為 domain 到 mapper 的安全邊界。
- [ ] 視需要更新 `usecase-test.md`，補上 read-only entity 測試驗證模式。

## 階段 3：補 JSON Spec

- [ ] 新增 `.dev/specs/product/entity/read-only-definition-of-done.json` 或類似檔案。
- [ ] Spec 要描述目標 aggregate：`Product`。
- [ ] Spec 要描述目標 entity：`DefinitionOfDone`。
- [ ] Spec 要描述實作方式：`proxy`。
- [ ] Spec 要列出 read-only methods。
- [ ] Spec 要描述 Aggregate getter 回傳型別，例如 `Optional<ReadOnlyDefinitionOfDone>`。
- [ ] Spec 要描述 nested entity / collection 的轉換規則，即使本示範先沒有 nested entity，也要讓 skill 知道規則存在。
- [ ] Spec 要描述測試情境。

建議 spec 內容至少包含：

```json
{
  "pattern": "readOnlyEntity",
  "implementation": "proxy",
  "aggregate": "Product",
  "entity": "DefinitionOfDone",
  "readOnlyInterface": "ReadOnlyDefinitionOfDone",
  "readOnlyView": "ReadOnlyDefinitionOfDoneView",
  "readOnlyMethods": [
    "getId",
    "getName",
    "getCriteria",
    "getNote",
    "getDefinedAt"
  ],
  "aggregateAccessors": [
    {
      "name": "getDefinitionOfDone",
      "returns": "Optional<ReadOnlyDefinitionOfDone>",
      "wraps": "DefinitionOfDone"
    }
  ],
  "collectionRules": {
    "entityCollectionsMustReturn": "List<ReadOnlyXxx>",
    "mustUseDefensiveCopy": true
  }
}
```

## 階段 4：AI 產生最小示範程式碼

此階段要刻意讓 AI 根據更新後的 skill 產生，而不是手動硬寫全部結果。

建議生成前使用明確指令：

```text
請根據更新後的 read-only-entity.md 與 .dev/specs/product/entity/read-only-definition-of-done.json，
產生最小可展示的 Product / DefinitionOfDone / ReadOnlyDefinitionOfDone /
ReadOnlyDefinitionOfDoneView / GetProduct use case / mapper / test。
不要產完整專案，不要產 controller，不要產 outbox infrastructure。
```

預期最小產物：

- [ ] `src/main/java/.../product/entity/ReadOnlyDefinitionOfDone.java`
- [ ] `src/main/java/.../product/entity/ReadOnlyDefinitionOfDoneView.java`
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

- [ ] `Product.getDefinitionOfDone()` 回傳 `ReadOnlyDefinitionOfDone` 或 `Optional<ReadOnlyDefinitionOfDone>`。
- [ ] `Product.getDefinitionOfDone()` 回傳的是 read-only view，不是 `DefinitionOfDone` mutable entity 本體。
- [ ] 外部 caller 不能透過 read-only type 呼叫 mutation methods。
- [ ] `DefinitionOfDone` 的 mutation methods 不是 public，符合既有 entity pattern。
- [ ] 若有 nested entity getter，必須回傳 nested read-only view。
- [ ] 若有 collection getter，回傳 `List<ReadOnlyXxx>` 並 defensive copy。
- [ ] Mapper 可以從 read-only interface 轉成 DTO。
- [ ] Query use case 最終 output 是 DTO，不是 domain entity。

建議測試名稱：

- [ ] `should_expose_definition_of_done_as_read_only_view`
- [ ] `should_not_return_mutable_definition_of_done_from_product`
- [ ] `should_not_expose_mutation_methods_through_read_only_interface`
- [ ] `should_map_read_only_definition_of_done_to_dto`
- [ ] `should_return_dto_from_query_use_case_not_domain_entity`

如果示範 collection：

- [ ] `should_return_unmodifiable_read_only_entity_collection`
- [ ] `should_convert_collection_items_to_read_only_views`

## 階段 6：成果整理

- [ ] 整理修改過的 skill files。
- [ ] 整理新增的 JSON spec。
- [ ] 整理 AI 產出的示範程式碼。
- [ ] 整理測試結果。
- [ ] 說明「先改 skill，再讓 AI 產生程式碼」的證據。

建議交付說明包含：

1. Read-only Entity Pattern 加入在哪些 skill 文件。
2. JSON spec 如何描述 entity、methods、read-only view 與 aggregate accessor。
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
- 不要把「Entity mutation methods 是 package-private」當成完整的 Read-only Entity Pattern；那只是既有封裝規則。
- 不要只做 interface type narrowing 卻沒有說明這是本專案的取捨；若要最貼近 PDF，建議用 read-only view/proxy 包住原 Entity。
- 不要為了展示而產完整 infrastructure。
- 不要只改 `entity.md`，也要讓 `SKILL.md` / workflow / authority registry 知道新 pattern。
- 如果修改 pattern/rule，必須先看 `AUTHORITY-REGISTRY.yaml`，遵守 Single Source of Authority。
