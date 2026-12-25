# Skill-General 流程圖

依 [main 的 4ed90781](https://github.com/SyuanTsai/Skill-General/tree/4ed9078168d476aecb8befbba30ce5f032c42a9e) 靜態整理主要操作與分支，未實際執行外部操作。圖中省略部分例外處理，完整條件請見各節來源。

## 重構觀察

交接與記憶保存都需要確認目標及存取權，可共用解析邏輯。交接的版本比對與封存條件應獨立測試。其餘工具可單獨使用，章節順序不代表呼叫順序。

## manage-ai-memory

[skills/manage-ai-memory/SKILL.md](../skills/manage-ai-memory/SKILL.md)

```mermaid
flowchart TD
  A["讀取記憶契約"]
  B{"解析目標、權限與欄位對應"}
  X["停止外部存取"]
  C{"查找相關記錄"}
  D["回報內容與來源"]
  E{"確認寫入規則及範圍"}
  F["新增或更新並核對結果"]
  A --> B
  B -->|不明| X
  B -->|可讀| C
  C -->|回憶| D
  C -->|保存| E
  E -->|允許| F
  E -->|缺規則| X
```

<details>
<summary>階段速查｜讀取、執行、產出</summary>

|階段|讀取|執行|產出|
|---|---|---|---|
|定位|memory-contract.json|核對目標與權限|欄位對應|
|回憶|index-workflow.md|查找相關記錄|內容與來源|
|保存|memory-operations.md|依規則寫入並核對|保存結果|

</details>

## manage-task-handoff

[skills/manage-task-handoff/SKILL.md](../skills/manage-task-handoff/SKILL.md)

```mermaid
flowchart TD
  A["核對交接觸發條件與任務識別"]
  B["呼叫端提供記錄與來源版本"]
  C{"選擇操作"}
  D["還原進度與中斷狀態"]
  E["準備交接記錄"]
  F["依時鐘與完整清單選取"]
  G{"由呼叫端執行外部操作"}
  H["更新記錄狀態"]
  X["保留待處理狀態"]
  A --> B
  B --> C
  C -->|續接| D
  C -->|交接| E
  C -->|封存| F
  D --> G
  E --> G
  F --> G
  G -->|結果吻合| H
  G -->|版本不符| X
```

<details>
<summary>階段速查｜讀取、執行、產出</summary>

|階段|讀取|執行|產出|
|---|---|---|---|
|接收|task-handoff-contract.json|核對任務與版本|任務狀態|
|交接或續接|記錄、中斷點|HandoffRecordCore.psm1|交接內容或下一步|
|封存|時鐘、完整清單|篩選可封存項目|候選清單|
|回寫|storage-adapter-contract.md|比對呼叫端結果|更新狀態|

</details>

## review-agent-skills

[skills/review-agent-skills/SKILL.md](../skills/review-agent-skills/SKILL.md)

```mermaid
flowchart TD
  A["界定基準與變更的 Skill"]
  B["執行可用的固定檢查"]
  C["依審查方法核對指令與資源"]
  D{"需要情境測試？"}
  E["執行前向測試並記錄證據"]
  F["依嚴重度列出位置與修正方向"]
  A --> B
  B --> C
  C --> D
  D -->|是| E
  D -->|否| F
  E --> F
```

<details>
<summary>階段速查｜讀取、執行、產出</summary>

|階段|讀取|執行|產出|
|---|---|---|---|
|定界|基準、變更檔|執行專案檢查|檢查結果|
|審查|review-methodology.md|核對指令與資源|問題與位置|
|需要實測|forward-testing.md|測試情境|驗證證據|

</details>

## plan-production-change

[skills/plan-production-change/SKILL.md](../skills/plan-production-change/SKILL.md)

```mermaid
flowchart TD
  A["追蹤符號、介面與呼叫端"]
  B["核對領域規則與測試要求"]
  C["區分已確認影響與假設"]
  D{"判斷風險及不確定性"}
  E["列出精簡變更與驗證步驟"]
  F["拆分階段、風險與驗證條件"]
  G["交付計畫並註明適用的 TDD 順序"]
  A --> B
  B --> C
  C --> D
  D -->|低| E
  D -->|高| F
  E --> G
  F --> G
```

<details>
<summary>階段速查｜讀取、執行、產出</summary>

|階段|讀取|執行|產出|
|---|---|---|---|
|調查|程式碼、呼叫端|追蹤影響|相依清單|
|評估|領域與測試規則|分析風險|假設與驗證需求|
|規劃|複雜時讀full-plan-format.md|拆分工作與測試|變更計畫|

</details>

## investigate-datadog-logs

[skills/investigate-datadog-logs/SKILL.md](../skills/investigate-datadog-logs/SKILL.md)

```mermaid
flowchart TD
  A["確認 Datadog 站台、環境及時間範圍"]
  B["解析網址與篩選條件"]
  C{"依問題選擇資料"}
  D["搜尋日誌與樣式"]
  E["聚合與分組"]
  F["查詢 spans"]
  G{"核對證據與涵蓋範圍"}
  H["說明限制或改用獲准的替代途徑"]
  I["回報結果與可重現查詢"]
  A --> B
  B --> C
  C -->|事件| D
  C -->|趨勢| E
  C -->|追蹤| F
  D --> G
  E --> G
  F --> G
  G -->|不足| H
  G -->|足夠| I
```

<details>
<summary>階段速查｜讀取、執行、產出</summary>

|階段|讀取|執行|產出|
|---|---|---|---|
|定界|網址、時間、環境|解析篩選條件|查詢範圍|
|查證|logs或traces指南|查事件、聚合或追蹤|樣本與統計|
|判讀|樣本、涵蓋範圍|交叉核對|結論與缺口|

</details>

## verify-data-access-performance

[skills/verify-data-access-performance/SKILL.md](../skills/verify-data-access-performance/SKILL.md)

```mermaid
flowchart TD
  A["確認效能問題與資料庫規則"]
  B["分離功能驗證與效能測試"]
  C["建立測試資料後重設 SQL 計數"]
  D{"多次量測並記錄樣本"}
  E["比較至少兩種資料規模的查詢數"]
  F{"比較基準與修改後結果"}
  G["回報效能差異及功能驗證結果"]
  A --> B
  B --> C
  C --> D
  D -->|檢查 N+1| E
  D -->|其他| F
  E --> F
  F -->|證據不足| C
  F -->|可判讀| G
```

<details>
<summary>階段速查｜讀取、執行、產出</summary>

|階段|讀取|執行|產出|
|---|---|---|---|
|診斷|查詢、資料庫規則|定位瓶頸|量測基準|
|量測|測試資料|建資料後歸零並多次執行|耗時與SQL次數|
|比較|功能結果、樣本|N+1時比較不同規模|效能差異|

</details>

## operate-environment-authorized-sql

[skills/operate-environment-authorized-sql/SKILL.md](../skills/operate-environment-authorized-sql/SKILL.md)

```mermaid
flowchart TD
  A["從可信環境定位 CLI 與連線 ID"]
  B{"確認登入與實際環境"}
  X["交由使用者完成驗證"]
  C{"核對操作與環境政策"}
  Y["停止送出"]
  D["透過固定入口提交請求"]
  E{"查詢請求狀態"}
  F["回報服務結果與限制"]
  A --> B
  B -->|需登入| X
  B -->|已登入| C
  C -->|不允許| Y
  C -->|允許| D
  D --> E
  E -->|待處理| E
  E -->|結束| F
```

<details>
<summary>階段速查｜讀取、執行、產出</summary>

|階段|讀取|執行|產出|
|---|---|---|---|
|連線|部署資訊、連線ID|核對CLI與登入|實際環境|
|判斷|sql-policy.md|核對操作權限|允許或拒絕|
|執行|workflow.md|提交並追蹤請求|結果與狀態|

</details>
