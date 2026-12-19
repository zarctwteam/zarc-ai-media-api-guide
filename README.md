# ZARC AI Media Pipeline Guide：一把 API 金鑰串接 Nano Banana 3、Midjourney v8.2、可靈 4.0 與即夢 2.5

> 官方原文與完整指南：[https://api.zarc.tw/articles/nano-banana-3-midjourney-kling-video-api-tw](https://api.zarc.tw/articles/nano-banana-3-midjourney-kling-video-api-tw)
> API 控制台與即時價目：[https://api.zarc.tw](https://api.zarc.tw)

這份指南面向台灣與華語區的 AI 開發者、自動化工程師與數位內容團隊，示範如何透過統一閘道 **[ZARC API](https://api.zarc.tw)** 整合 `94` 款歐美對話與熱門影音模型（含 `media` 專區 `42+` 款生圖、影片、語音與 4K 超分），告別多平台月租綁約與海外信用卡擋刷問題。

![圖 1](./img1.png)

## 為什麼改用統一 API 閘道？

| 比較面向 | 4 家官網各自訂閱 | ZARC `media` 統一閘道 |
| :--- | :--- | :--- |
| 月租與金流 | 各家綁定海外卡月費（合計易破 `NT$3,500/月`），未用點數月底歸零 | 綠界信用卡／ATM／超商代碼 **`NT$30`** 起按量儲值，餘額不過期 |
| 高解析度圖片 | 部分平台 2K / 4K 計費翻倍 | `gemini-nano-banana-3` 支援 **1K / 2K / 4K / 8K 單一透明美金實價**（不因高解析度翻倍加價） |
| 跨模型流水線 | 手動下載圖片再切換網站上傳轉影片 | 單一 OpenAI 相容端點串接出圖、轉片與 4K 超分 |
| 預算控管 | 網頁端難以替批次腳本設定台幣上限 | 可建立多把獨立 `media` Key 分別鎖定預算與白名單 |

![圖 2](./img2.png)

## 分組定價與端點規範

### 分組折扣一覽

| 分組 | 官價倍率 | 適用場景 |
| :--- | :--- | :--- |
| `lite` | **2.8 折（`0.28x`）** | 輕量測試、日常開發輔助 |
| `default` | **4.8 折起（`0.48x`；Gemini 直連 `7.8 折`）** | 主力對話、程式碼與運鏡 Prompt 撰寫 |
| `media` | **統一美金實價（按量計費）** | 生圖、影片、語音與 4K 超分專區 |
| `enterprise` | **8.8 折（`0.88x`）** | 企業官轉高穩定專線 |

### 端點路徑提醒

- **Claude Code 原生協議**：`https://api.zarc.tw`（**不加 `/v1`**）
- **Cursor / Cherry Studio / OpenAI 相容工具**：`https://api.zarc.tw/v1`（**要加 `/v1`**）
- **生圖端點**：`POST https://api.zarc.tw/v1/images/generations`
- **影片端點**：`POST https://api.zarc.tw/v1/videos`（非同步回傳 `task_id`）→ 輪詢 `GET https://api.zarc.tw/v1/videos/{task_id}`

## 推薦工作流：三階段降本流水線

![圖 3](./img3.png)

1. **Step 1｜靜態關鍵幀打底**：先用 `gemini-nano-banana-3` 或 `midjourney-v8.2-fast` 批量產圖確認構圖與光影。
2. **Step 2｜短秒數動效驗證**：透過 `kling-4.0`、`doubao-seedance-2.5`、`grok-imagine-video-1.5` 或 `minimax-h3` 先跑 `720p` 短秒數，降低抽卡廢片損耗。
3. **Step 3｜成品超分交付**：只把最終選中的影片丟進 `video-upscale` 升級至 4K，需要旁白時可直接搭配 `grok-tts` / `grok-voice-3.0`。

![圖 4](./img4.png)

## Quickstart 範例

![圖 5](./img5.png)

### Python｜Nano Banana 3 生圖（1K–8K 同價）

```python
import requests

API_KEY = "sk-your-media-key"

res = requests.post(
    "https://api.zarc.tw/v1/images/generations",
    headers={"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"},
    json={
        "model": "gemini-nano-banana-3",
        "prompt": "minimalist glass skincare bottle on sunlit marble, commercial macro photography, 8K",
        "size": "4K",
        "n": 1,
    },
    timeout=120,
)
print(res.json())
```

### Python｜非同步生片輪詢（Kling 4.0 / Seedance 2.5）

```python
import time
import requests

API_KEY = "sk-your-media-key"
HEADERS = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

task = requests.post(
    "https://api.zarc.tw/v1/videos",
    headers=HEADERS,
    json={
        "model": "kling-4.0",
        "prompt": "slow dolly-in shot, fine condensation droplets on glass bottle, studio lighting",
        "seconds": 5,
    },
    timeout=60,
).json()

task_id = task["id"]
while True:
    status = requests.get(f"https://api.zarc.tw/v1/videos/{task_id}", headers=HEADERS, timeout=30).json()
    if status.get("status") in ("succeeded", "completed"):
        print("Done:", status.get("url") or status)
        break
    if status.get("status") == "failed":
        raise RuntimeError(status)
    time.sleep(8)
```

### cURL｜Midjourney v8.2 Fast 測試

```bash
curl -X POST https://api.zarc.tw/v1/images/generations \
  -H "Authorization: Bearer sk-your-media-key" \
  -H "Content-Type: application/json" \
  -d '{"model":"midjourney-v8.2-fast","prompt":"minimalist cyberpunk workspace, isometric vector --ar 16:9"}'
```

## 常見問題（FAQ）

**Q：呼叫影音模型出現 `403` 或 `404 Model Not Found`？**  
A：請確認金鑰建立在 `media` 分組，且模型白名單包含目標模型。

**Q：影片任務需要等很久嗎？連結會不會失效？**  
A：高品質 AI 影片通常需 `60–180` 秒運算，建議每 `5–10` 秒輪詢一次 `GET /v1/videos/{task_id}`，切勿在 30 秒內重送 POST。產出的暫存 MP4 連結具時效性，完成後請立刻下載回本機保存。

**Q：台灣用戶怎麼儲值？有沒有月租費？**  
A：透過綠界支援信用卡、ATM 轉帳與超商代碼，最低 `NT$30` 起儲值，純按量計費且額度不過期。

---

完整教學與圖解請見官網文章：[https://api.zarc.tw/articles/nano-banana-3-midjourney-kling-video-api-tw](https://api.zarc.tw/articles/nano-banana-3-midjourney-kling-video-api-tw)
