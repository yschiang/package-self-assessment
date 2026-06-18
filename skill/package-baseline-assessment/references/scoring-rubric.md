# Package Baseline 評分基準（完整規則）

> 這是評分的 single source of truth。引導 owner 時依此判斷每個維度的分數、封頂、improvement。
> 核心精神：**封頂揪出 weakness，每個封頂 → 一條「立刻做」的 improvement。即使達標也要列出維度層 weakness。**

---

## 基本資料（先收集）

| 欄位 | 說明 |
|---|---|
| package_name | package 名稱 |
| product | 所屬產品 |
| release_manager | owner |
| release_frequency | `biweekly` / `monthly` / `quarterly`（決定門檻）|
| critical_level | `H`(full auto) / `M`(critical) / `L`(offline) —**分類標籤，不進算分** |

---

## 四個計分維度（T / D / M / C）+ 一個記錄維度（I）

四維基礎都是 **1–4**（等權）。C、D 各有 **bonus 第 5 分**（進總分，但門檻最高 16 = 基礎全滿即可過，bonus 是超額）。

各維度封頂**用意相同**（揪 weakness），但**機制不同**：T/M 是兩分數取 min、D 是單軸階梯、C 是門檻闸 + 階梯。

---

### T — 測試（覆蓋率 × 環境封頂 → min）

**覆蓋率是分子，環境是含金量。** 在爛環境刷高 coverage 要打折。

**覆蓋率級**（壞了會出事的關鍵流程，自動化測了多少）：

| 級 | 覆蓋率 |
|---|---|
| 4 | ≥ 80% |
| 3 | 60–79% |
| 2 | 30–59% |
| 1 | < 30% 或無 |

> 分母是「會出事的功能流程」，不是 code coverage。要 owner 給分母，例如 18/22。

**環境級**（測試最高跑在哪）：

| 級 | 環境 |
|---|---|
| 4 | shadow test（真實 production 或 production-like 鏡像流量）|
| 3 | stg / SiT（合成資料）|
| 1 | 只有 dev / 手動 |

（環境級刻意跳過 2，不影響 min。）

**最終 T = min(覆蓋率級, 環境級)**

**封頂 → improvement：**
- 被環境封頂 → 「建 production-like shadow test，覆蓋率才算數」
- 被覆蓋率封頂 → 「補關鍵流程自動化測試，從 X/Y 拉到 ≥80%」

---

### D — 部署安全（單軸：rollback SOP 進場券 + 曝險手法 + 自動/手動）

**底線：沒有 rollback SOP → 一律 1 分**（不管 canary 多強）。

| 分數 | 標準 |
|---|---|
| 5 ⭐ | Canary + 自動 rollback，**且近兩年真的自動縮回過（有 incident 紀錄）** ← bonus |
| 4.5 | Canary / 漸進式上線 + 自動 rollback（機制到位）|
| 4 | Canary / 漸進式上線（手動 rollback SOP）|
| 3.5 | 小量 pilot + 自動 rollback |
| 3 | 小量 pilot（手動 rollback SOP）|
| 2 | 有 rollback SOP，但全量上線（無 pilot、無 canary）|
| 1 | 全量直上無 canary，**或** 沒有 rollback SOP |

> 自動 rollback 比手動高半級。TTR 參考：自動 ≈15分、手動 ≈30分（這是佐證對照，不是級距 —分數看機制不看分鐘數）。
> 第 5 分是 bonus（實證徽章）：4.5 = 機制到位，5 = 真的救回來過。

**封頂 → improvement：**
- 卡 1（沒 SOP）→ 「補 rollback SOP —最優先，這是進場券」
- 卡 2（有 SOP 但全量）→ 「導入 pilot 或 canary，縮小爆炸半徑」
- 卡 3/4（手動）→ 「rollback 自動化（signal 觸發），可 +0.5」

---

### M — 監控（TTD × 能力封頂 → min）

**TTD 級**（多久發現）：

| 級 | TTD |
|---|---|
| 4 | ≤ 30 分 |
| 3 | ≤ 60 分 |
| 2 | ≤ 120 分 |
| 1 | > 120 分 |

**能力級**（監控撐得起多快）：

| 級 | 監控 |
|---|---|
| 4 | SLI/SLO + 4 golden signals + 相依/元件監控 + 自動告警 |
| 3 | 4 golden signals + 自動告警 |
| 2 | 只有 metrics/log，靠人看 |
| 1 | 無監控 |

**最終 M = min(TTD 級, 能力級)**

> 沒量過 TTD → 保守填 + 標「未驗證」。沒監控 = 1（不是「沒量過」）。

**封頂 → improvement：**
- 被能力封頂 → 「導入 4 golden signals + 自動告警（上3）」或「加相依監控 + SLI/SLO（上4）」
- TTD 本身慢 → 「縮短偵測：加關鍵指標告警、降 alert 延遲」

---

### C — 變更自動化（兩道硬門檻 + bonus）

**兩塊地基**：① CD（一條 pipeline 一鍵到底）② Sanity（部署後自動跑深層 functional test）。缺哪個亮 🔴。

| 分數 | 標準 |
|---|---|
| 5 ⭐ | 基礎 4 + **precheck 自動化** ← 現場無人達標的進階目標，bonus |
| 4 | 完整 workflow：CD + sanity 一條 pipeline 一鍵跑完 |
| 3 | 有 CD（一條 pipeline）+ 部署後驗證**但手動/淺層**（sanity 沒做到深層自動）|
| 2 | 有 pipeline 但人工跑（CD 不成立），或有 CD 但**完全無**部署後驗證 |
| 1 | 沒有 pipeline |

**門檻定義（不到 = 該項不算有）：**
- CD = 一條 pipeline 一鍵到底。零散/多條手動串 → 不算（壓 1–2）。
- Sanity = 部署後**自動**跑**深層 service-level functional test**。手動 or 淺層 smoke → 不算（壓 2–3）。

> 第 5 分是 bonus（precheck 自動化），跟 D 的 bonus 同性質。

**封頂 → improvement：**
- 卡 1 → 「建 pipeline」
- 卡 2 → 「pipeline 改 CD 一鍵到底」或「補部署後驗證」
- 卡 3 → 「sanity 升級成深層自動 functional test（解鎖 4）」
- 想拿 5 → 「precheck 自動化（進階）」

**⚠️ C-sanity vs M-monitoring 別重複計分：** C-sanity = 部署當下跑一次（gate）；M = 上線後持續盯（24×7）。同個 test 只在部署當下跑算 C，持續定時跑當監控才算 M。

---

### I — 實際影響（**不計分，只記錄；決定門檻高低**）

近兩年這個 package 上線造成的**最嚴重一次** impact：

| 等級 | 含義 |
|---|---|
| S1 | 最嚴重，user 報案 / 重大外部影響 |
| S2 | 嚴重，user 明顯受影響 |
| S3 | user 有感 impact |
| S4 | 輕微 |
| S5 | 只有內部 quality 問題，user 無感 |
| 無紀錄 | 近兩年沒出過事（或還沒上量 / L 級）|

> 數字越小越嚴重。
> **無紀錄怎麼填**（owner 自評對標 + 寫理由）：有完整防護只是剛好沒事 → S4/S5；還沒上量/流量小 → 建議 S2/S3（別因沒曝險就放過）；L 級 offline → 通常 S5。

---

## 算總分

**總分 = T + D + M + C**（範圍 4–18；基礎上限 16，C/D bonus 各 +1）

---

## 及格門檻（依風險動態調整，**最高 16 = 基礎全滿即可過**）

| Impact ＼ 頻次 | biweekly | monthly | quarterly |
|---|---|---|---|
| S1 | 16 | 15 | 14 |
| S2 | 15 | 14 | 13 |
| S3 | 14 | 13 | 12 |
| S4 | 13 | 12 | 11 |
| S5 | 12 | 11 | 10 |
| 無紀錄 | 依自評對標的 Impact 列，再查對應頻次 |

讀法：Impact 列 × 頻次行 → 交叉格 = 門檻。總分 ≥ 門檻 → ✅ 達標；< 門檻 → ⚠️ 低於門檻。

---

## Improvement 清單（gating 與改善的銜接）

**(A) 維度層**（封頂觸發）：每個被封頂的維度產生一條，按優先級排 —**地基（D 沒 SOP、C 沒 pipeline）最優先**，其次解鎖基礎，最後 bonus。

**(B) 最短路徑**：若**所有維度都沒被封頂、總分仍 < 門檻**，找「哪個維度 +1 最容易把總分推過門檻」，寫具體做法。

> 即使達標，維度層 weakness 清單仍要列出。

---

## 參考分級（次要，給 owner 對位置用，真正看門檻）

A ≥ 15｜B 12.5–14.5｜C 9–12｜D < 9
