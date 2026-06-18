---
name: package-baseline-assessment
description: >-
  Guide a package owner through a Package Baseline self-assessment (上線成熟度自評) and produce a scored report,
  a machine-readable JSON block for consolidation, and a sheet-pasteable table row. Use this skill whenever
  someone wants to assess, score, or self-evaluate a package's release maturity, deployment readiness, or
  baseline — including phrases like "package baseline 自評", "幫我評這個 package", "上線成熟度", "release maturity
  assessment", "我要做 baseline 評分", or when an engineer describes their package's testing/deployment/monitoring/
  change-automation setup and wants to know where it stands or what to improve. Trigger this even if the user
  just starts describing their CI/CD, canary, rollback, monitoring, or test coverage in an evaluative context —
  the whole point is to drive improvement actions on weaknesses, so don't wait for the exact words "baseline".
  This is a self-improvement tool with no external consequence (not for ranking or performance review).
---

# Package Baseline 自評

引導一個 package owner 完成上線成熟度自評，產出三種 output：**人看的報告** + **可 consolidate 的 JSON** + **可貼回 sheet 的表格行**。

**第一步永遠先讀 `references/scoring-rubric.md`** —那是評分的完整規則（各維度級距、封頂、門檻表、improvement 對應）。本檔只講「怎麼引導 + 怎麼輸出」，分數判斷一律依 rubric。

## 核心精神（影響你怎麼引導）

這**不是考績**，是給團隊認清自己、攻擊 weakness 的工具，無外部後果。所以：

- **引導語氣是協助反思，不是審問。** owner 老實填對自己最有用。
- **封頂揪 weakness，每個封頂 → 一條「立刻做」的 improvement。**
- **即使達標，也要列出維度層 weakness**（改善清單才是這工具的重點）。

## 引導流程（一問一答，但不冗長）

逐維度問，但**合併相關問題、能從前文推斷的就不要重問**。目標是 owner 答得輕鬆，不是逐格盤問。每維度大致一輪對話。

### Step 0 — 基本資料
先一次問齊 package 基本資料（name / product / owner / release frequency / critical level）。frequency 和 critical level 給選項讓他選。

### Step 1~4 — 四個維度（T → D → M → C）
每個維度：
1. 用**白話問**他的現況（不要直接丟級距表叫他選 —那是要他做你的工作）。例如 T 不要問「你覆蓋率第幾級」，要問「會出事的關鍵流程大概幾條？自動化測了幾條？這些測試最高跑在哪個環境（dev / SiT / stg / shadow）？」
2. **自己依 rubric 判級**，包含封頂計算（min / 進場券 / 門檻闸），把判斷講給他聽（「覆蓋率 70% 是 3，但只在 SiT 所以被環境封頂在 3」）。
3. **要一行佐證**（連結或一句話）。沒佐證 → 標 `unverified`。
4. **若被封頂 → 當場確認對應的 improvement action**（從 rubric 取，可請他補上時程/負責人）。

> 一次問一個維度即可，不要三個維度的問題一起丟。但若 owner 在某維度的回答已經順帶答了下一維度（例如講部署時提到 rollback），就不要重問。

### Step 5 — I（實際影響，不計分）
問近兩年最嚴重一次 impact（給 S1–S5 + 無紀錄）。**無紀錄要請他對標哪一列 + 寫理由**（依 rubric 引導，別替他選最寬的）。

### Step 6 — 算分 + gating + improvement
- 加總 T+D+M+C。
- 用 I × frequency 查門檻表，判 ✅達標 / ⚠️低於門檻。
- 產生**自動 improvement 清單**：**(A) 維度層**（每個封頂一條，按優先級：地基 > 解鎖基礎 > bonus）+ **(B) 最短路徑**（若無封頂但低於門檻）。
- **即使達標，仍列出維度層 weakness。**

### Step 7 — 追問 owner 自填的 rp-specific improvement
列完自動 improvement 後，**追問一句**：
> 「除了上面規則點出的，這個 package 有沒有你自己知道、特有的改善項或約束想記下來？（例如：等某團隊的 API 改完才能上 canary、這季要先遷移 legacy parser、跟某系統的相依要先解耦……可跳過）」

讓 owner 補 0 到多條，每條收集：
- `action`（**必填**）：要做什麼
- `dimension`（選填）：關聯哪個維度 T/D/M/C，或填「其他」—方便彙總歸類
- `note`（選填）：為什麼 / 卡在哪 / 約束
- `target_date`（選填）：預計何時

這些跟自動 improvement **分開存**（JSON 的 `owner_improvements`），呈現時**分兩區**。

## 三種 Output（全部產出）

算完後產出三個 artifact：**HTML 結果快照**（人看、可存檔分享）、**JSON**（consolidate 用）、**sheet 表格行**。HTML 給人看、JSON 給機器讀，同一次評估同源。

### Output 1 — HTML 結果快照（可離線看的成品）
**做法**：讀 `assets/result-snapshot-template.html`，把所有 `{{TOKEN}}` 換成這次的值，存成 `<package_name>-baseline.html` 放 outputs。這是**純展示、自包含**（值已填好，無下拉、無算分 JS），開檔即看。

填值要點：
- 分數欄位：`{{T_SCORE}}` 等填數字；`{{T_CLASS}}` 依分數填 `good`(≥4，bonus維度≥4.5) / `mid`(3) / `low`(<3) / `na`；`{{T_CALC}}` 填算式（如 `min(覆蓋率3, 環境3)=3`）。
- 封頂：`{{T_CAP}}` 填 weakness 文字，`{{T_CAP_CLASS}}` 填 `has`（一般封頂）/ `gap`（地基缺口如沒SOP沒pipeline）/ `none`（沒封頂時 cap 填「—」）。
- 佐證：`{{T_EVI}}` 填佐證；沒佐證時 `{{T_UNVERIFIED}}` 填 `<span class="unv">未驗證</span>`，有則留空。
- bonus：D/C 拿到第5分時 `{{D_BONUS}}` 填 `<span class="bonus-tag">BONUS</span>`，否則留空。
- stamp：`{{STAMP_CLASS}}` = `pass`/`fail`；`{{STAMP_TEXT}}` = `✅ 達標` / `⚠️ 低於門檻`。
- **重複區塊**：score 已有 5 列固定；improvement 兩區（自動 `IMP_AUTO` / 自填 `IMP_OWNER`）依筆數複製 `<li>`，**空的那區整個 `.imp-group` 刪掉**。自動 improvement 的 `{{IMP_TYPE_CLASS}}` = `t-foundation`/`t-unlock`/`t-shortest_path`/`t-bonus`。
- `{{DATE}}` 填今天；`{{IMPACT_DISP}}` 無紀錄填 `無→S2` 這種。

### Output 2 — JSON（consolidate 用）
**嚴格依此 schema，欄位名與型別不可改**。自動與自填 improvement **分兩個欄位**。
```json
{
  "package_name": "",
  "product": "",
  "release_manager": "",
  "release_frequency": "biweekly|monthly|quarterly",
  "critical_level": "H|M|L",
  "assessed_date": "YYYY-MM-DD",
  "scores": {
    "T": {"final": 0, "coverage_level": 0, "env_level": 0, "capped_by": "", "evidence": "", "verified": true},
    "D": {"final": 0, "capped_by": "", "evidence": "", "verified": true},
    "M": {"final": 0, "ttd_level": 0, "capability_level": 0, "capped_by": "", "evidence": "", "verified": true},
    "C": {"final": 0, "capped_by": "", "evidence": "", "verified": true}
  },
  "impact": {"level": "S1|S2|S3|S4|S5|none", "proxy": "", "rationale": ""},
  "total": 0,
  "threshold": 0,
  "passed": true,
  "improvements": [
    {"dimension": "T|D|M|C", "weakness": "", "action": "", "unlocks_to": 0, "priority": 1, "type": "foundation|unlock|shortest_path|bonus"}
  ],
  "owner_improvements": [
    {"action": "", "dimension": "T|D|M|C|other", "note": "", "target_date": ""}
  ]
}
```
- `capped_by`：沒被封頂填 `""`；被封頂填具體 weakness（如 `"環境只到SiT"`、`"手動rollback"`、`"無相依監控"`、`"sanity手動/淺層"`）。
- `verified`：有佐證連結/具體證明 = true；只有一句宣稱或空白 = false。
- `improvements[].type`：`foundation`(地基如沒SOP/沒pipeline) > `unlock`(解鎖基礎分) > `shortest_path`(補分過門檻) > `bonus`。`priority` 數字越小越優先。
- `owner_improvements`：owner 自填，`action` 必填，其餘選填可為 `""`。**這區是空陣列也要保留**（`[]`）。

### Output 3 — Sheet 表格行（可貼回試算表）
一行 tab 分隔，附表頭：
```
package_name	product	owner	frequency	critical	T	D	M	C	total	impact	threshold	passed	top_weakness	top_action	owner_improvement_count
```
（`top_weakness`/`top_action` 取自動 improvement 最高優先級那條；`owner_improvement_count` = 自填條數。）

## 重要提醒
- 分數判斷**一律依 rubric**，不要自己發明級距。
- 封頂計算別漏：T/M 取 min、D 看 rollback SOP 進場券、C 看兩道門檻。
- **C-sanity 和 M-monitoring 別重複計分**（部署當下 gate vs 上線後持續）。
- owner 給的覆蓋率要有分母；TTD 沒量過要標 unverified。
- 不要因為想讓 package 好看就放寬判級 —weakness 揪不出來，這工具就沒用了。
