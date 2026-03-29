# 閩南語 / 中文語音聊天機器人

閩南語（台語）與中文的雙向語音辨識（ASR）、翻譯、語音合成（TTS）系統，支援即時 WebSocket 串流。

---

## 功能特色

| 功能 | 說明 |
|------|------|
| **語音辨識 (ASR)** | 支援中文（Whisper）與閩南語（wav2vec2）語音轉文字 |
| **中閩翻譯** | 字典比對 + 神經網路（M2M100）雙層翻譯策略 |
| **語音合成 (TTS)** | 閩南語文字轉語音（MMS-TTS），含漢字→羅馬字轉換 |
| **即時串流** | WebSocket 即時語音辨識與語音對話 |

---

## 系統架構

```
瀏覽器 / Client
    │
    ├─ REST API  ──→  FastAPI (routes.py)
    │                    ├─ ASRService    (Whisper / wav2vec2)
    │                    ├─ TTSService    (MMS-TTS + Taibun)
    │                    └─ TranslationService (字典 + M2M100)
    │
    └─ WebSocket ──→  websocket_routes.py
                         └─ StreamingService (即時緩衝 + 靜音偵測)
```

---

## 快速開始

### 環境需求

- Python 3.9+
- macOS / Linux（Windows 未測試）
- 磁碟空間：至少 **6 GB**（模型檔案約 3–5 GB）
- 記憶體：建議 **8 GB RAM** 以上
- GPU 非必要，CPU 亦可執行（速度較慢）

---

### Step 1｜Clone 專案

```bash
git clone <repo-url>
cd MIn_nan_ASR2_ZH_tw-chatbot
```

---

### Step 2｜建立虛擬環境

```bash
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
# venv\Scripts\activate         # Windows
```

> 建議使用虛擬環境避免套件衝突。

---

### Step 3｜安裝依賴套件

```bash
cd backend

# 一般環境（Intel Mac / Linux）
pip install -r requirements.txt

# Apple Silicon（M1 / M2 / M3）
pip install -r requirements_m1.txt
```

安裝完成後可驗證：

```bash
python -c "import fastapi, torch, transformers; print('OK')"
```

---

### Step 4｜啟動後端伺服器

```bash
# 確保在 backend/ 目錄下
cd backend
python run.py
```

看到以下訊息表示啟動成功：

```
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

> **首次啟動**會自動從 HuggingFace 下載模型（共約 3–5 GB），
> 請確保網路連線，下載完成後會快取至 `/model_cache/`，後續啟動無需重新下載。

確認服務正常：

```bash
curl http://localhost:8000/health
# 預期回應：{"status": "ok", ...}
```

---

### Step 5｜開啟前端介面

直接用瀏覽器開啟專案根目錄下的 `Website/index.html`：

```
MIn_nan_ASR2_ZH_tw-chatbot/
└── Website/
    └── index.html   ← 用瀏覽器開啟這個
```

或使用簡易 HTTP Server：

```bash
cd Website
python3 -m http.server 3000
# 瀏覽器開啟 http://localhost:3000
```

---

### 使用方式

**語音辨識（左側面板）**

1. 點擊「開始錄音」，說一段中文或閩南語
2. 點擊「停止錄音」，等待辨識結果
3. 辨識文字與翻譯結果會顯示在下方

**文字轉語音（右側面板）**

1. 在文字框輸入中文或閩南語
2. 選擇來源語言與目標語言
3. 點擊「合成語音」，播放閩南語音訊

---

### 常見問題

**Q：首次啟動很久沒反應？**
A：正在下載模型（3–5 GB），請耐心等候，終端機會顯示下載進度。

**Q：`torch` 安裝失敗？**
A：先確認 Python 版本 `python3 --version`，需要 3.9–3.11。M1 Mac 請使用 `requirements_m1.txt`。

**Q：瀏覽器無法錄音？**
A：Chrome / Firefox 需要 HTTPS 或 `localhost` 才允許麥克風存取，請勿使用 IP 位址開啟頁面。

**Q：API 回傳 500 錯誤？**
A：模型可能尚未載入完成，等待後端印出 `Application startup complete` 再使用。

---

## API 端點

| 方法 | 路徑 | 說明 |
|------|------|------|
| `GET` | `/health` | 服務健康檢查 |
| `POST` | `/api/v1/asr/transcribe` | 語音辨識（上傳音訊） |
| `POST` | `/api/v1/tts/synthesize` | 文字轉語音 |
| `POST` | `/api/v1/voice-conversion` | 全流程語音轉換（ASR → 翻譯 → TTS） |
| `GET` | `/api/v1/audio/{filename}` | 下載合成音訊 |
| `DELETE` | `/api/v1/audio/{filename}` | 刪除音訊檔案 |
| `GET` | `/api/v1/tts/history` | 語音合成歷史 |
| `POST` | `/api/v1/models/load` | 手動觸發模型載入 |
| `WS` | `/ws/asr` | 即時語音辨識串流 |
| `WS` | `/ws/voice-chat` | 即時語音對話 |

完整互動式文件：`http://localhost:8000/docs`

---

## 前端使用

直接用瀏覽器開啟 `Website/index.html`，確保後端伺服器已啟動。

- 左側面板：語音錄製 → ASR 辨識 → 中閩翻譯
- 右側面板：輸入文字 → TTS 合成閩南語語音

---

## 目錄結構

```
.
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── routes.py            # REST 端點
│   │   │   └── websocket_routes.py  # WebSocket 端點
│   │   ├── services/
│   │   │   ├── asr_service.py       # 語音辨識
│   │   │   ├── tts_service.py       # 語音合成
│   │   │   ├── translation_service.py # 翻譯
│   │   │   └── streaming_service.py # 即時串流
│   │   ├── models/schemas.py        # Pydantic 資料模型
│   │   ├── utils/async_helpers.py   # 非同步工具
│   │   ├── data/slang_dict.json     # 閩南語俚語字典
│   │   ├── config.py                # 設定管理
│   │   └── main.py                  # FastAPI 初始化
│   ├── tests/                       # 單元 + 整合測試
│   ├── model_cache/                 # 模型快取（自動下載）
│   ├── uploads/                     # 上傳音訊暫存
│   ├── outputs/                     # TTS 合成輸出
│   ├── run.py                       # 啟動入口
│   ├── Dockerfile
│   └── docker-compose.yml
└── Website/
    ├── index.html                   # 網頁前端
    ├── script.js                    # 前端邏輯
    ├── style.css                    # 樣式
    └── realtime_client.py           # Python CLI WebSocket 客戶端
```

---

## 執行測試

```bash
cd backend
pip install -r requirements-test.txt

# 執行所有測試
pytest tests/

# 含覆蓋率報告
pytest tests/ --cov=app --cov-report=html
```

---

## Docker 部署

```bash
cd backend

# 建立映像並啟動
docker-compose up --build

# 背景執行
docker-compose up -d --build
```

---

## 使用模型

| 用途 | 模型 | 來源 |
|------|------|------|
| 中文 ASR | `openai/whisper-base` | OpenAI |
| 閩南語 ASR | `emlinking/wav2vec2-large-xls-r-300m-tsm-asr-v6` | HuggingFace |
| 閩南語 TTS | `facebook/mms-tts-nan` | Meta |
| 翻譯 | `facebook/m2m100_418M` | Meta |
| 漢字羅馬化 | `taibun` | PyPI |
| 簡繁轉換 | `opencc` | PyPI |

---

## 設定

主要設定位於 `backend/app/config.py`，可透過環境變數覆蓋：

```bash
export DEVICE=cuda               # 使用 GPU（預設 cpu）
export MODEL_CACHE_DIR=/data/models
export CHINESE_ASR_MODEL=openai/whisper-small
```
