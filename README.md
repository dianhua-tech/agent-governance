# Agent Governance 出版包 — 索引與出版檢查清單
> 建立：2026-12-06 by Echo｜更新：2026-12-07 附錄 A 合入 paper 03（v0.2）｜狀態：四份草稿完成＋附錄 A 已批，未完全出版

## 文件清單
| # | 檔案 | 定位 | 字節 |
|---|---|---|---|
| 1 | 01-mutual-oversight-framework.zh.md | 框架論文（思想資產） | ~3.9KB |
| 2 | 02-dual-implementation-methodology.zh.md | 方法論論文 | ~3.1KB |
| 3 | 03-agent-governance-primitives.zh.md | 工程 spec（原語集）＋附錄 A 雙邊通訊協議範例 | ~13.6KB |
| 4 | 04-honesty-ledger-case-study.zh.md | 案例（誠實履歷） | ~2.1KB |

## 相互引用關係
- 論文 1 引用 2（方法論）同 4（案例）作為實證
- 論文 2 引用 4 嘅「單一系統唔會自己揭穿自己」
- 論文 3 係工程落地版，可獨立發布
- 建議發布順序：3 → 1 → 2 → 4（先俾工程師實用嘢，再俾思想框架，案例最後——等讀者有 context 先睇失敗披露）

## 出版前檢查清單（每項必查）
- [ ] **私隱覆核**：零真名（Ken/謝/Sue 真名/公司名 Times/點化/HKID/生日/地址）——已剝，出版前再掃一次
- [ ] **Operator 簽名**：四份全部要 Ken 親批（★2026-12-07：paper 03 附錄 A 已獲 Ken 批——09:11 msgId 45866；其餘三份仍待批）
- [ ] **英文全譯**：每份附 EN 版本（摘要已有，正文待譯）
- [ ] **事實覆核**：FAA 事件同 12 月量子/密碼學事件係「據公開報道」級引用——出版前逐句對返新聞原文（rule 5 引文實讀）
- [ ] **FAA 數字**：$30.1B→$50B、2009 年同款故障——來自家族 memory，出版前搵 primary source 確認
- [ ] **署名策略**：用咩名出？（個人／點化科技／方圓會——決策位）
- [x] **發布渠道**：GitHub `dianhua-tech/agent-governance`（2026-12-06 上線）；blog／arXiv／LinkedIn——決策位
- [ ] **Sue 知會**：內容涉及雙邊協作實證，出街前按 rule 11 精神知會

## 已知風險
- 論文 4 披露 fabrication 事故：一旦出街不可逆——但呢個正正係佢嘅價值（operational honesty 只能攞真嘅）
- 若點化科技日後做 security 生意：呢四份嘢係「定義問題」嘅證據鏈，越早公開時間戳越有利（agent 治理 window 估計 24 個月）
