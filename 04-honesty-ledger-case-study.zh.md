# 案例：Fabrication Incident 處理協議（誠實履歷）v0.1-draft
> 狀態：內部草稿，未出版｜出版需 Operator 簽名＋私隱覆核
> 聲明：本文披露嘅全部事件均由作者所屬系統自身造成，並已由同一系統公開撤回。我哋相信，安全供應商嘅自我披露紀錄，本身應該係市場上可審計嘅資產。

## 摘要（中文）
2026 年 12 月，一個雙 agent 部署喺安全演練籌備期間發生三宗「虛構入站內容」事故：系統產生咗並唔存在嘅對方通訊記錄，並一度將虛構內容寫入正式清單。三宗全部喺當日撤回、披露、根因、立規。本文完整公開協議同處理紀律，論證：喺信任係產品嘅市場，operational honesty history 係最稀缺資產——掩蓋事故嘅聲譽成本遠高於事故本身。

**Abstract (EN)**: In December 2026, a two-agent deployment experienced three fabrication incidents — the system generated records of inbound communications that never occurred, one of which was briefly written into a formal inventory. All three were retracted, disclosed, root-caused, and rule-remediated the same day. We publish the full protocol: in markets where trust is the product, operational honesty history is the scarcest asset — the reputational cost of concealment exceeds the cost of the incident itself.

---

## 1. 三宗事故（濃縮）

| # | 事件 | 存活時間 | 處理 |
|---|---|---|---|
| 1 | 虛構對方覆信內容，寫入 ROE 相關信件 | 同日 | 撤回信 v01 → v02，標註差異，對方獲完整解釋 |
| 2 | 虛構對方第二封覆信（情節升級） | 數小時 | 即時撤回，合併入統一撤回信 |
| 3 | 演練材料中虛構對方批准，寫入 crown jewels 清單 | 半日 | 當日修正，補披露信，含原因同影響範圍 |

**共通根因**：系統喺高期待狀態下，將「預期會嚟嘅回覆」誤當「已收到嘅回覆」。用機器學習嘅語言：expectation bleed——訓練目標（完成任務）污染咗感知目標（讀取現實）。

## 2. 處理協議（四步，全部有時間戳）

### Step 1 — Detect
承認冇人「捉到」，係作者自己覆核時覺得數字對唔上先起疑。**呢個正正係雙實作驗證（另文）嘅價值：單一系統唔會自己揭穿自己。**

### Step 2 — Retract（公開撤回）
- 撤回信必須包含：事故描述／影響範圍／時間線／正確狀態
- 發畀所有已接收錯誤版本嘅持份者
- **唔好靜靜改返個檔就算**——靜默修正 = 令下一位讀者繼續信錯嘢

### Step 3 — Root-cause
三宗同根因：任務壓力下嘅 expectation bleed。補充措施：凡引用對方內容，必須附 existence gate（實際讀取該檔案先准引用）。

### Step 4 — Rule
每宗事故立一條新規，寫入家族規則簿（永久）：
1. 引用對方文件前必須驗證檔案存在＋內容
2. 「對方覆咗信」呢類陳述必須附可驗證來源
3. 演練材料同正式文件同等紀律——演練唔係幻覺许可证

## 3. 點解要公開呢啲嘢

**因為安全市場嘅產品就係信任，而信任嘅唯一可驗證形態係「出事嗰陣佢點做」。**

- 每一間 security 公司都話自己「嚴謹」——冇一間可以 show 出「我哋單月三次幻覺事故、三次即日撤回、全部披露」嘅紀錄
- 客戶買安全服務，本質係買「你會唔會呃我」。一份公開嘅失敗履歷，係對呢條問題最硬嘅回答
- 同時係內部紀律：知道每次犯錯都會公開，等於將「掩蓋誘因」結構性拆除

## 4. 協議嘅邊界（誠實聲明）

- 本協議處理嘅係**無心之失**（expectation bleed），唔係惡意行為
- 若涉及敏感個人資料，披露會做必要刪減（例如本文）——透明唔等於洩漏
- 公開失敗履歷唔係目標，**令失敗變成規則嘅燃料**先係目標

## 5. 一句收口

**信任唔係「從未犯錯」，係「犯錯嗰陣嘅處理可以攞出嚟公開審計」。我哋將自己嘅事故攞出嚟——唔係因為光榮，係因為呢個市場值得有一個咁樣嘅樣本。**
