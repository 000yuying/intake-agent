# intake-agent

以 Go 打造的 AI 需求整理工具，串接 Telegram、Slack 等多種平台，將零散訊息轉為需求規格草稿，經使用者確認後自動儲存為 Markdown 文件，支援 Claude、Gemini 與 Codex。

## 這個專案解決什麼問題？

需求經常散落在聊天訊息、Issue 或工作單中，需要有人重新整理，才能交給工程師開發與 QA 驗收。intake-agent 協助完成第一輪整理：你用日常語言描述需求，AI 產生草稿，你確認內容後，系統再將文件存檔。

產出的「需求規格」（spec）包含需求概述、驗收條件與範圍外項目，讓團隊更容易對齊要做什麼、如何確認完成，以及這次不處理什麼。AI 產出仍需人工審閱，尤其要確認驗收條件是否符合實際需求。

## 依你的角色開始閱讀

| 角色 | 建議先看 | 可以了解什麼 |
| --- | --- | --- |
| PM／需求提出者 | [使用流程](#使用流程)、[文件內容](#文件內容) | 如何提出需求、確認草稿與取得文件 |
| QA | [驗收情境](#驗收情境)、[目前限制](#目前限制) | 正常流程、取消、逾時與需要留意的行為 |
| 工程師 | [本機啟動](#本機啟動)、[專案結構](#專案結構) | 如何設定、執行、測試與找到程式碼 |

## 使用流程

```text
在已串接的平台描述需求
        ↓
AI 整理需求規格草稿，回覆到原平台
        ↓
閱讀草稿，回覆 ok 或 no
        ↓
ok：儲存 Markdown 文件，回覆檔案路徑
no：捨棄草稿，重新描述需求
```

例如，在 Telegram 傳送：

> 希望登入頁加入「忘記密碼」，讓使用者透過電子郵件重設密碼。

收到草稿後，檢查流程、驗收條件與範圍是否正確，再由**同一位使用者在原對話中**回覆 `ok`。若內容不符合預期，回覆 `no`，再重新傳送完整需求。

- 確認期限為 **10 分鐘**；逾時後需要重新傳送需求。
- `ok`、`no` 不分大小寫，前後空白會自動忽略；請以單獨一則訊息傳送。
- 一般文字會觸發新的草稿，並不會接續修改上一份草稿。
- 確認後回覆的是服務端檔案路徑，文件由管理輸出目錄的人員取得或分享。

## 文件內容

AI 會依以下結構產生 Markdown 草稿；實際文字依需求與模型回應而異。

| 區塊 | 用途 |
| --- | --- |
| 需求概述 | 說明要解決的問題與預期功能 |
| 驗收條件 | 列出可以測試或明確判斷是否完成的標準 |
| 範圍外 | 說明本次不處理的相關項目 |

檔案儲存在 `output.repo_path` 與 `output.dir` 組合的目錄下，名稱包含時間與來源平台，例如：

```text
specs/2026-12-05-14-30-00-telegram.md
```

系統目前負責寫入檔案，沒有自動執行 Git commit、push 或建立 PR。

## 可串接的平台與 AI

「串接模組」（Adapter）負責接收平台訊息，再把草稿與確認結果回覆到平台。

| 平台 | 收取訊息方式 | 設定說明 |
| --- | --- | --- |
| Telegram | 主動向平台取得訊息，無需公開網址 | [Telegram](docs/requirements/adapters/telegram.md) |
| Slack | 事件通知，接收路徑 `/slack/events` | [Slack](docs/requirements/adapters/slack.md) |
| Discord | Bot 即時連線 | [Discord](docs/requirements/adapters/discord.md) |
| Google Chat | 事件通知，接收路徑 `/gchat/events` | [Google Chat](docs/requirements/adapters/gchat.md) |
| GitHub | Issue 與留言事件，接收路徑 `/github/events` | [GitHub](docs/requirements/adapters/github.md) |
| Jira | 工作單與留言事件，接收路徑 `/jira/events` | [Jira](docs/requirements/adapters/jira.md) |
| Notion | 定期讀取資料庫頁面的標題與文字屬性，並以留言回覆草稿 | [Notion](docs/requirements/adapters/notion.md) |

Notion 目前未接收頁面留言，因此尚無法透過留言完成 `ok`／`no` 確認；完整流程建議先以 Telegram 驗證。

AI 服務由 `ai.provider` 選擇，可填 `claude`、`gemini` 或 `codex`。`ai.model` 填入該服務可用的模型名稱，並以環境變數 `AI_API_KEY` 提供對應的 API 金鑰。一次啟動使用一組 AI 設定。

## 本機啟動

### 1. 準備環境

- Go **1.25.8 或以上**（依 `go.mod` 宣告）。
- `make`；若未安裝，可使用下方提供的 Go 指令。
- 一組 AI API 金鑰，以及至少一個平台的 Bot 或應用程式憑證。
- 可連線至所選 AI 服務與平台的網路環境。

以下指令在專案根目錄執行。第一次啟動會下載 Go 套件。

### 2. 建立設定檔

```bash
cp configs/config.yaml.example configs/config.yaml
```

編輯 `configs/config.yaml`，第一次使用建議只啟用 Telegram：

```yaml
server:
  port: 8080

ai:
  provider: claude
  model: claude-sonnet-4-6

output:
  repo_path: .
  dir: specs/

adapters:
  telegram:
    enabled: true
    token: "填入 Telegram Bot Token"
  slack:
    enabled: false
```

這個設定會將文件寫入目前工作目錄的 `specs/`。模型名稱沿用專案設定範例，請依帳號可用的模型調整。若保留完整範例檔，請將未使用的平台設為 `enabled: false`；範例預設同時啟用 Telegram 與 Slack。

### 3. 設定 AI 金鑰並啟動

```bash
export AI_API_KEY="填入所選 AI 服務的 API 金鑰"
make start
```

未安裝 `make` 時，可改用：

```bash
go run cmd/intake-agent/main.go --config configs/config.yaml
```

看到 `intake-agent starting on :8080` 代表主程式已進入啟動流程；仍需確認後續沒有平台連線錯誤，並實際傳送需求測試。停止服務可在執行中的終端機按 `Ctrl+C`。

API 金鑰透過環境變數提供；設定檔中的 Bot Token 與其他憑證也應妥善保管，避免提交至版本庫。

### 4. 驗證第一份需求

在 Telegram 向 Bot 傳送一段需求，等待草稿，再回覆 `ok`。確認收到 `spec 已建立：...`，並在本機 `specs/` 找到對應檔案。

### 其他平台的公開網址

Slack、Google Chat、GitHub 與 Jira 會透過 **Webhook** 將事件送到服務；Webhook 就是平台主動通知你的服務有新訊息。這些平台需要可連入的公開網址，本機開發可使用：

```bash
ngrok http 8080
```

將產生的 HTTPS 網址加上對應路徑，例如 `https://你的網址/slack/events`，填入平台的事件接收設定。Telegram 目前使用主動取得訊息的方式，不需要 ngrok 或 Webhook。

## Docker 部署

專案提供 Dockerfile 與 Compose 設定，會將主機輸出目錄掛載至容器的 `/specs`，讓檔案保留在主機上。

**目前 Dockerfile 的建置環境為 Go 1.23，低於 `go.mod` 要求的 1.25.8；使用前需先更新 Dockerfile 的 Go 版本。**

完成上述調整後：

1. 準備 `configs/config.yaml`，填妥 AI 與平台設定。
2. 將 `output.repo_path` 設為 `/specs`，`output.dir` 設為 `.`。
3. 在終端機設定金鑰與主機儲存路徑，再啟動：

```bash
export AI_API_KEY="填入所選 AI 服務的 API 金鑰"
export SPECS_REPO_PATH="/主機上的需求文件目錄"
docker compose up -d --build
```

`SPECS_REPO_PATH` 未設定時，預設使用專案下的 `./specs`。更多設定請參考 [Docker 部署說明](docs/requirements/deployment/docker.md)。

## 驗收情境

以下情境建議使用 Telegram，由同一位使用者依序操作，每個情境重新傳送需求。

| 情境 | 操作 | 預期結果 |
| --- | --- | --- |
| 產生草稿 | 傳送一般需求文字 | 收到草稿及確認提示，尚未寫入檔案 |
| 確認儲存 | 收到草稿後，10 分鐘內回覆 `ok` | 收到檔案路徑，輸出目錄出現 Markdown 文件 |
| 取消草稿 | 收到草稿後回覆 `no` | 收到捨棄提示，不產生檔案 |
| 沒有待確認草稿 | 確認或取消後，再回覆 `ok` | 提示找不到待確認的 spec |
| 草稿逾時 | 收到草稿後，超過 10 分鐘再回覆 `ok` | 提示重新發送需求，不產生檔案 |
| 重新提出需求 | 收到草稿後，傳送另一段完整需求，等待新草稿再回覆 `ok` | 儲存最新草稿 |

## 目前限制

- 待確認草稿保存在記憶體，服務重新啟動後會消失。
- 同一組對話與使用者識別碼只保留一份待確認草稿；請等草稿回覆後再繼續操作。
- AI 整理的是單次訊息，沒有多輪需求修訂或跨訊息彙整功能。
- 平台模組啟動失敗時，主程式可能仍持續運作；啟動訊息不能取代實際收發測試。
- 輸出檔名精確到秒，同一來源在同一秒確認多份需求時，可能寫入相同檔名並覆蓋內容。

## 開發指令與專案結構

| 指令 | 用途 |
| --- | --- |
| `make start` | 使用預設設定檔啟動服務 |
| `make start CONFIG=你的設定檔路徑` | 指定設定檔啟動 |
| `make test` | 執行全部 Go 測試 |
| `make build` | 編譯執行檔至 `bin/intake-agent` |
| `go build ./...` | 檢查所有套件是否可成功編譯 |

```text
cmd/intake-agent/   程式入口，載入設定並啟動服務
configs/            設定檔範例
internal/adapter/   各平台的訊息收發
internal/ai/        AI 服務串接與需求草稿提示詞
internal/engine/    訊息分流、草稿確認與逾時處理
internal/output/    Markdown 檔案輸出
internal/config/    設定檔讀取
/docs/              架構、需求與各模組說明
```

想了解設計與擴充方式，可從[專案全貌](docs/PROJECT_MASTER_PLAN.md)與[需求文件索引](docs/requirements/README.md)開始；本機設定細節見[本機開發說明](docs/requirements/deployment/local.md)。
