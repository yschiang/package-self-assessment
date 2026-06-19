# Package Baseline 自評 — 完整包

一套讓團隊認清自己、驅動改善的 package 上線成熟度自評工具。**無外部後果、不作考績。**

## 包內容

```
.
├── README.md                          ← 你正在看的
├── 交接prompt-package-baseline自評.md   ← 貼進新對話即可開跑（免安裝）
├── .claude-plugin/
│   ├── marketplace.json               ← Claude Code marketplace 定義
│   └── plugin.json                    ← plugin 定義（name / version / author）
├── commands/
│   └── package-baseline.md            ← /package-baseline 指令（明確入口）
├── skills/
│   └── package-baseline-assessment/   ← Anthropic Skill（自動觸發 + plugin 內含）
│       ├── SKILL.md                   ← 引導式自評工作流
│       ├── references/
│       │   └── scoring-rubric.md      ← 完整評分規則（SSOT）
│       └── assets/
│           └── result-snapshot-template.html  ← 白底結果快照模板
├── docs/
│   └── Package-Baseline-自評指南-v3.4.md  ← 人看的評分基準文件
└── sample/
    └── SAMPLE-EQP-DATA-COLLECTOR-baseline.html ← 填好值的結果快照範例
```

## 安裝（Claude Code plugin）

這個 repo 本身就是一個 Claude Code **marketplace**。在 Claude Code 裡跑兩行即可裝起來：

```
/plugin marketplace add yschiang/package-self-assessment
/plugin install package-baseline-assessment@package-self-assessment
```

裝好後有兩種觸發方式：
- 直接打 **`/package-baseline`** 指令；或
- 自然講「幫我評這個 package」「package baseline 自評」「上線成熟度」就會**自動觸發**。

**更新**：之後我 push 新版到 GitHub，同事跑 `/plugin marketplace update package-self-assessment` 就拿到最新 rubric。版本號見 `plugin.json`。

## 三種用法（擇一）

**A. 最快 —用交接 prompt（不需安裝）**
開新對話，把 `交接prompt-...md` 裡「===」以下整段貼上，填上 package 名即可。Claude 會一問一答帶你跑完，產出 HTML 快照 + JSON + 表格行。完全自包含，不依賴其他檔。

**B. 裝成 Plugin（長期用、自動觸發、可更新）**
依上面「安裝」一節跑兩行 `/plugin …` 指令即可。之後打 `/package-baseline`，或在對話講「幫我評這個 package」「package baseline 自評」就自動觸發。

**C. 純文件 —給人讀規則**
`docs/Package-Baseline-自評指南-v3.4.md` 是完整評分基準，可直接發給 owner 自己讀著填。

## 三種 output（每次自評都產出）
- **HTML 快照**：白底、可離線看、存檔分享（樣子見 sample/）
- **JSON**：結構化，多份收回貼給 Claude 可彙總成全體 weakness 地圖
- **Sheet 表格行**：tab 分隔，貼回試算表

## consolidate（彙總）
手動：收回各 owner 的 JSON，貼給 Claude 說「幫我彙總這幾份 package baseline 成 weakness 地圖」即可。

## 規則速覽
- 四維計分：**T** 測試（覆蓋率×環境封頂）、**D** 部署安全（rollback SOP 進場券+曝險+自動/手動）、**M** 監控（TTD×能力封頂）、**C** 變更自動化（CD/sanity 兩道門檻+precheck bonus）。
- 一維記錄：**I** 實際影響（不計分，決定門檻）。
- 基礎各 1–4，C/D 各有 bonus 第 5 分。總分 4–18，**及格門檻最高 16 = 基礎全滿即可過**。
- 門檻依「Impact × 發布頻次」動態縮放。
- 核心：**封頂揪 weakness → 每個封頂一條「立刻做」的 improvement**；owner 還能自填 package 特有的改善項。
