---
name: job-invest
description: 從 104人力銀行及台灣前幾大科技公司官網（台積電、聯發科、台達電、緯創、鴻海等）蒐集 AI 軟體工程師相關職缺，依類別分類整理，並附上簡短工作內容描述。當使用者詢問台灣 AI 軟體工程職缺、市場趨勢，或呼叫 /job-invest 時使用。
allowed-tools: WebSearch, WebFetch
---

# Job Invest — 台灣 AI 軟體工程師職缺分析

以繁體中文（zh-TW）回答。職缺名稱、技術名詞、工具名稱保留英文。

---

## 目標來源

### 求職平台
- **104人力銀行**（104.com.tw）— 台灣最大職缺資料庫，優先搜尋

### 台灣科技大廠官網（依市值 / 規模排序）
- 台積電（TSMC）— careers.tsmc.com
- 聯發科（MediaTek）— careers.mediatek.com
- 鴻海（Foxconn）— careers.foxconn.com
- 廣達（Quanta Computer）— quanta.com
- 緯創（Wistron）— wistron.com
- 台達電（Delta Electronics）— deltaww.com
- 研華（Advantech）— advantech.com

搜尋關鍵字聚焦：**AI 軟體工程師、機器學習工程師、LLM 工程師、生成式 AI、AI 應用工程師**（及英文對應）。

---

## 職缺分類定義

| 類別代號 | 類別名稱 | 判斷依據（關鍵字） |
|---|---|---|
| CAT-A | LLM / 生成式 AI | LLM、大語言模型、生成式 AI、Generative AI、RAG、prompt engineering、fine-tuning |
| CAT-B | AI 模型訓練 | 模型訓練、ML Engineer、pre-training、RLHF、AI 訓練基礎設施、GPU cluster |
| CAT-C | AI 應用開發 | AI 應用工程師、AI 功能開發、applied ML、推薦系統、影像辨識、NLP 應用、語音辨識 |
| CAT-D | MLOps / AI 平台 | MLOps、AI platform、模型部署、model serving、推論最佳化、AI infra |
| CAT-E | 資料工程 / 資料科學 | 資料工程師、Data Engineer、ETL、資料平台、特徵工程、資料科學家 |
| CAT-F | AI 嵌入式 / 邊緣 AI | Edge AI、嵌入式 AI、SoC AI 軟體、AI 晶片軟體、NPU 驅動 |

一個職缺只歸入最主要的類別，AI 優先順序：CAT-A > CAT-B > CAT-C > CAT-D > CAT-E > CAT-F。

---

## Step 1 — 搜尋職缺資料

在**同一輪**並行執行下列搜尋。今日日期從 context 取得，所有搜尋加上年份。

### 1-1 104人力銀行搜尋（WebFetch 優先）

直接抓取 104 搜尋結果頁：

```
WebFetch: https://www.104.com.tw/jobs/search/?keyword=AI+軟體工程師&order=11&asc=0&sr=99&page=1
WebFetch: https://www.104.com.tw/jobs/search/?keyword=機器學習工程師&order=11&asc=0&sr=99&page=1
WebFetch: https://www.104.com.tw/jobs/search/?keyword=LLM+工程師&order=11&asc=0&sr=99&page=1
WebFetch: https://www.104.com.tw/jobs/search/?keyword=生成式AI工程師&order=11&asc=0&sr=99&page=1
```

每頁抓取：職缺標題、公司名稱、工作地點、發布日期。

若 WebFetch 被拒，改用 WebSearch：
```
site:104.com.tw AI 軟體工程師 <今年年份>
site:104.com.tw 機器學習工程師 OR LLM工程師 <今年年份>
```

### 1-2 各大廠官網搜尋（WebSearch）

並行執行以下所有搜尋：

```
台積電 TSMC "AI" "軟體工程師" OR "software engineer" site:careers.tsmc.com
聯發科 MediaTek "AI" "軟體工程師" OR "machine learning" site:careers.mediatek.com
鴻海 Foxconn AI 軟體工程師 職缺 <今年年份>
廣達 Quanta AI software engineer 職缺 <今年年份>
緯創 Wistron AI 軟體工程師 OR machine learning engineer 職缺 <今年年份>
台達電 Delta Electronics AI software engineer embedded AI <今年年份>
研華 Advantech edge AI software engineer 職缺 <今年年份>
```

### 1-3 補充 WebFetch（若搜尋資料不足）

```
台積電: https://careers.tsmc.com/zh_TW/careers/SearchJobs/?jobCategory=Software
聯發科: https://careers.mediatek.com/zh-tw/jobs?query=AI
```

---

## Step 2 — 資料驗證

- 每筆職缺數量標明**來源平台**與**查詢日期**。
- 職缺數字來自搜尋摘要標記「來源摘要」；來自直接計數標記「直接計數」。
- 無法確認的欄位填「未能確認」，不猜測、不補推。
- 清楚區分**事實**（取自搜尋結果的資訊）與**推論**（分析判斷）。

---

## Step 3 — 輸出格式

### 標題區塊

```
📅 資料日期：<本輪搜尋最新資料日期>
🔍 資料來源：104人力銀行 / 各公司官網 Careers 頁面
```

---

### 3-1 分類職缺清單

每個類別一個區塊，格式如下：

```
#### 🏷️ <類別名稱>（<類別代號>）

| 公司 | 職缺名稱 | 工作內容簡述（1–2 句） | 所需技術 |
|---|---|---|---|
| 台積電 | AI 平台軟體工程師 | 開發台積電內部 AI/ML 平台，負責模型訓練與部署流程自動化。 | Python, Kubernetes, MLflow |
| 聯發科 | AI/ML 工程師 | 為 SoC 晶片設計 AI 推論軟體，優化 NPU 效能。 | PyTorch, TensorRT, C++ |
| … | … | … | … |

小計：X 筆職缺
```

若某類別無任何職缺，可省略該類別區塊。

---

### 3-2 各公司職缺數彙整

```
### 📊 各公司 AI 軟體工程師職缺數（估）

| 公司 | 職缺數（估） | 最多的類別 |
|---|---|---|
| 台積電 | X | LLM / 生成式 AI |
| 聯發科 | X | AI 嵌入式 / 邊緣 AI |
| … | … | … |
| **合計** | **X** | — |
```

---

### 3-3 趨勢觀察

```
### 📈 趨勢觀察

【最多職缺的類別】
列出前 3 名類別，附職缺數與佔比。

【各公司招募方向】
每間公司 1 句：該公司 AI 軟體工程師的核心需求方向。

【市場信號】
2–3 句：從這批職缺觀察到的整體趨勢（技術轉向、新興需求等）。
```

---

### 3-4 資料來源

```
來源：
- 104人力銀行 — <查詢日期>
- <公司名> Careers 頁 — <查詢日期>
- …
```

---

## Step 4 — "詳細說明" 模式

當使用者說「詳細說明」、「說詳細一點」、"explain more"，補充執行：

1. **完整 JD 摘要**：每類別挑 1–2 筆職缺，列出完整工作職責（3–5 條）與必備條件。
2. **薪資區間**（若 104 或公司頁面有揭露）：月薪或年薪範圍，標明來源。
3. **類似職缺比較**：同類別不同公司的職缺差異（工作內容深度、技術要求差異）。

同樣遵守 Step 2 驗證規則，結尾加上免責聲明。

---

以上為資訊整理與推論，非求職建議。
