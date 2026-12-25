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
