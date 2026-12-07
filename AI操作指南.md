# JPO 卷宗下載器 — AI 操作指南（jpo-fw-cli）

版本: v0.3.1

本文件是給 **AI 代理**（Claude、ChatGPT、Codex、Copilot…）讀的操作合約。
使用者只要把這份文件整份交給 AI，AI 就能透過命令列下載日本專利案的審查卷宗
（拒絶理由通知書、査定等發送書類、意見書・手続補正書），輸出為還原官方版面的 HTML（可選 PDF）。
人類使用者請看 `使用說明.md`。

---

## 1. 你（AI）在操作什麼

- `jpo-fw-cli.exe` 與視窗版 `JPO-FW-Downloader.exe` 在同一個資料夾，共用同一份 `config.json`
  （JPO API 帳號與密碼）、預設輸出資料夾 `output\`，以及本日配額的本機計數。
- 安裝版預設位置：`%LOCALAPPDATA%\JPO-FW-Downloader\jpo-fw-cli.exe`。
  安裝時若勾選「加入 PATH」，任何目錄直接打 `jpo-fw-cli` 即可。
- 免安裝版：解壓資料夾內的 `jpo-fw-cli.exe`。
- 資料來源是日本特許庁（JPO）的「特許情報取得 API」，需要使用者自己向 JPO 申請的帳號與密碼。
  帳密由使用者先在視窗版「設定」填好，或設環境變數 `JPO_API_USER`／`JPO_API_PASSWORD`。
  **你不需要也不應該知道帳密**：不要要求使用者把密碼貼給你，也不要自己猜或產生帳密。
  所有輸出、記錄、錯誤訊息都已遮蔽帳密（見第 9 節）。
- 這個 API **每天有配額**（第 7 節），用完當天就不能再下載。請把配額當成使用者的錢在花。

## 2. 一律加 `--json`

```
jpo-fw-cli --json <子命令> [參數]
```

- `--json` 放在子命令前或後都可以（`jpo-fw-cli download 2017561614 --json` 同義）。
- stdout **只有一個 JSON 物件**（UTF-8、一行）；進度與記錄訊息全部走 stderr，可忽略。
  這條合約涵蓋一切：用法錯誤（`kind: usage`）、`--version`、`--help`、非預期例外（`kind: internal`）。
- 每個物件都有 `ok`（布林）、`cmd`（子命令名；用法錯誤且無法判定時為 `null`）、`version`（工具版本）。
- 失敗時另有 `kind`（錯誤類別）、`error`（說明文字）、`retry`（重試政策，見第 5 節）。
- exit code：
  - `0` 成功（`ok: true`）
  - `1` 遠端或執行失敗：`auth` / `quota_exceeded` / `rate_limited` / `not_found` / `network` / `jpo_api` / `write_failed` / `download_incomplete` / `render_failed` / `pdf_failed` / `partial` / `internal`
  - `2` 本機就能判定、可修正後再試：`usage` / `config` / `invalid_number` / `input_file`

## 3. 子命令

| 子命令 | 用途 | 打 API（耗配額） | 寫檔 |
|---|---|---|---|
| `reference` | 印出全部參數、預設值、狀態值、錯誤類別與對應動作、規則、exit code | 否（離線） | 否 |
| `normalize <號碼…>` | 只做號碼正規化（看工具怎麼判讀你給的號碼） | 否（離線） | 否 |
| `quota` | 顯示本日配額殘量（本機估計） | 否（離線） | 否 |
| `download <號碼…>` | 下載一或多案的卷宗 | 是 | 是 |
| `batch <清單檔>` | 從清單檔批次下載多案 | 是 | 是 |
| `rerender <案件資料夾…>` | 用已下載的原始 ZIP 離線重新產生 HTML（工具升級後用） | 否（離線） | 是（覆寫該資料夾的 HTML） |

**建議流程：先 `reference` 一次記住合約 → `quota` 看殘量夠不夠 → `download`（少數幾案）或 `batch`（多案）。**
號碼沒把握時先 `normalize`，它不耗配額。

### 號碼格式

| 類型 | 例子 | 說明 |
|---|---|---|
| 出願番号（申請號） | `2016018070`、`2016-018070`、`特願2016-018070`、`特願2016-18070`、`JP2016018070` | 直接下載。序號不足 6 位自動補零 |
| 公開番号 | `特開2017-106700`、`特表2019-500000` | 自動互查換成出願番号（另耗 1 次 `numref` 配額）。**一定要帶「特開」或「特表」前綴**：10 碼裸數字一律當出願番号 |
| 特許（登録）番号 | `特許第6059834号`、`特許6059834`、`6059834` | 7 碼裸數字視為特許番号；自動互查換成出願番号（另耗 1 次 `numref`） |

- 全形數字、全形橫線、空白、逗號都容忍（會先去掉再解讀）。
- **不支援**：和曆年號（`平成28-018070` 請自行換算成 `2016-018070`）、WO／PCT 國際申請號、外國號碼
  （請先查出對應的日本出願番号）。年份須在 1960–2099；序號不可全為 0。

### 參數

| 參數 | 適用 | 預設 | 說明 |
|---|---|---|---|
| `--endpoints LIST` | `download`／`batch` | `refusal,dispatch,application`（全部） | 逗號分隔，只抓部分書類時用來省配額。`refusal`＝拒絶理由通知書；`dispatch`＝査定等發送書類（特許査定、拒絶査定、補正の却下の決定…）；`application`＝申請人提出的意見書・手続補正書 |
| `--out DIR` | `download`／`batch` | 程式資料夾旁的 `output\` | 輸出根目錄；每案在其下建子資料夾。相對路徑以**你執行指令時的目前目錄**為準 |
| `--pdf` | `download`／`batch` | 不轉 | 另以 Microsoft Edge 把每份 HTML 轉成同名 PDF |
| `--merge` | `download`／`batch` | 不合併 | 另合併成一份帶書籤的 `JP{出願番号}_全卷.pdf`（隱含 `--pdf`） |

- 號碼格式在讀設定之前就先檢查：`download` 給的號碼**只要有一個**格式錯，整個指令就回 `invalid_number`
  （不打 API、不需要帳密），請修正後重下。`batch` 清單檔裡的無效行則略過、列在 `invalid_lines`。
- 同一指令裡重複的號碼（同類型同號）自動略過。
- 參數名不接受縮寫（`--jso`、`--end` 都是用法錯誤），請照全名打。
- `reference`／`normalize`／`quota`／`rerender` 不寫新檔到輸出資料夾，**沒有** `--out`。
- 強烈建議 `download`／`batch` 都給 `--out`，指到使用者指定的工作資料夾，事後才找得到檔案。
- 只有 HTML 是一定會產出的成品；`--pdf`／`--merge` 需要系統有 Microsoft Edge（Windows 內建）。

### batch 清單檔

- UTF-8 文字檔（記事本存的 UTF-8 BOM 也可以），**一行一筆**；`#` 開頭為註解行，空行略過。
- 每行會先去掉空白與逗號再**整行**當成一個號碼解讀。所以兩個號碼寫在同一行，不是整行無效，
  就是**被併成另一個號碼**（例如 `2016 1` 會被讀成 `特願2016-000001`）。一行一筆就不會有這個問題。
- 三種號碼可混貼；重複的號碼自動略過。
- 無法辨識的行不會中止批次，會列在 `invalid_lines`（附行號）。

## 4. 輸出 JSON 形狀

`--version`
```json
{"ok": true, "cmd": "version", "version": "0.3.1"}
```

`--help`（`for` 是子命令名，頂層說明時為 `null`；`usage` 是給人看的文字）
```json
{"ok": true, "cmd": "help", "version": "0.3.1", "for": "download", "usage": "…", "hint": "…"}
```

`normalize`（可一次給多個號碼；任何一個無效時 `ok: false`、`kind: invalid_number`，`numbers` 仍逐一列出）
```json
{"ok": true, "cmd": "normalize", "version": "0.3.1",
 "numbers": [{"raw": "特開2017-106700", "valid": true, "number_type": "publication",
              "value": "2017106700", "display": "特開2017-106700", "needs_lookup": true,
              "warnings": [], "error": null}]}
```
- `number_type`：`application`／`publication`／`registration`；無效時 `valid: false`，
  `number_type`／`value`／`display` 為 `null`，`error` 說明原因。
- `needs_lookup: true` 表示下載時要先互查換成出願番号（耗 1 次 `numref`）。

`quota`
```json
{"ok": true, "cmd": "quota", "version": "0.3.1",
 "date_jst": "2026-12-07",
 "remaining": {"refusal": 197, "dispatch": 197, "application": 197, "numref": 98, "progress": 795},
 "daily_limits": {"refusal": 200, "dispatch": 200, "application": 200, "numref": 100, "progress": 800},
 "reset": "每日日本時間 00:00（台灣時間 23:00）歸零",
 "note": "本機估計：…"}
```

`download`（`batch` 形狀相同，另多 `list_file`、`summary.invalid_lines`、`invalid_lines`）
```json
{"ok": true, "cmd": "download", "version": "0.3.1",
 "endpoints_requested": ["refusal", "dispatch", "application"],
 "summary": {"cases": 1, "by_status": {"done": 1}},
 "stopped": null,
 "quota_remaining": {"refusal": 196, "dispatch": 196, "application": 196, "numref": 100, "progress": 799},
 "notes": [],
 "cases": [{
   "input_raw": "特願2017-561614", "app_no": "2017561614",
   "title": "ＬＡＤＡＲシステム及び方法", "filing_date": "20160223", "registration_number": "6570658",
   "status": "done", "kind": null, "retry": null, "error": null,
   "output_dir": "D:\\work\\jpo\\2017561614_ＬＡＤＡＲシステム及び方法",
   "endpoints": [
     {"endpoint": "refusal", "status": "done", "error": null,
      "html_files": ["official_JP2017561614_20180808_拒絶理由通知書.html",
                     "official_JP2017561614_20190225_拒絶理由通知書.html"],
      "skipped_duplicates": []},
     {"endpoint": "dispatch", "status": "done", "error": null,
      "html_files": ["official_JP2017561614_20190702_特許査定.html"],
      "skipped_duplicates": [
        {"src_name": "06118341717-jpntce.xml", "same_as_endpoint": "refusal",
         "same_as": "official_JP2017561614_20180808_拒絶理由通知書.html"},
        {"src_name": "06119079665-jpntce.xml", "same_as_endpoint": "refusal",
         "same_as": "official_JP2017561614_20190225_拒絶理由通知書.html"}]},
     {"endpoint": "application", "status": "skipped", "error": null, "html_files": ["…"],
      "skipped_duplicates": []}],
   "trial_events": [],
   "pdf_files": [], "merged_pdf": null, "pdf_error": null,
   "notes": []}]}
```
- `html_files`／`pdf_files` 是檔名，位於該案的 `output_dir` 內；`merged_pdf` 是全卷 PDF 的完整路徑
  （給了 `--merge` 且有產出時才有，否則 `null`）。
- `skipped_duplicates`（v0.3.1 起，每個端點都有，通常是空陣列）：這個端點 ZIP 裡**內容與同一次執行中先處理的端點
  完全相同**、因此沒有另外輸出 HTML 的書類。`src_name` 是 ZIP 內的檔名，`same_as` 是已輸出的那份 HTML 檔名
  （在 `same_as_endpoint` 端點的 `html_files` 裡）。最常見的是 `dispatch` 端點也附上已發出的拒絶理由通知書
  （見第 8 節）。這**不是錯誤**，該端點的 `status` 照常是 `done`／`skipped`；PDF 與全卷 PDF 也只收一份。
- `pdf_error`：給了 `--pdf`／`--merge`，但有 PDF 沒轉出來或全卷沒產出時的原因；此時該案 `kind` 為 `pdf_failed`。
  沒給 `--pdf`／`--merge` 時為 `null`。
- `trial_events`：本案有審判・異議或裁判事件時列出（`event_type`、`number`、`doc_count`、`first_doc`、`last_doc`）。
  **這些事件的書類不在本工具能下載的範圍**，案件 `notes` 會提醒到 J-PlatPat 補查。
- `quota_remaining`：執行完後的本機估計殘量（同 `quota`）。
- `notes`（頂層）：例如「本批預估需要的配額超過本機估計殘量」這類提醒；工具不會因此預先停下。
- 某個端點 `not_found` 是正常現象（例如還沒收過拒絶理由的案件打 `refusal` 端點），只要至少一個端點有書類，
  案件就是 `done`。
- 一個號碼都沒成功時，失敗的案件同樣列在 `cases[]`，看各案的 `kind`。

`batch` 多出的欄位
```json
{"list_file": "D:\\work\\cases.txt",
 "summary": {"cases": 5, "by_status": {"done": 3, "not_found": 1, "cancelled": 1}, "invalid_lines": 1},
 "invalid_lines": [{"line": 4, "token": "abc", "error": "無法解析…"}]}
```

頂層 `ok`／`kind`（`download` 與 `batch` 相同規則）：
- 全部案件 `kind` 為 `null` 且沒有 `invalid_lines` 時 `ok: true`（無 `kind`）。
- 否則 `ok: false`，頂層 `kind` 依序取：
  1. `stopped` 不為 `null`（批次被停下）→ 就是 `stopped` 的值（`auth`／`quota_exceeded`／`rate_limited`）；
  2. 只有一案、且沒有 `invalid_lines` → 該案的 `kind`；
  3. 其他 → `partial`（請逐案看 `cases[].kind`）。
- `stopped` 不為 `null` 時，觸發停止的那一案 `status` 為對應的停止原因，之後的案件 `status` 為 `cancelled`、
  `kind` 為 `not_run`。

`rerender`
```json
{"ok": true, "cmd": "rerender", "version": "0.3.1",
 "dirs": [{"case_dir": "D:\\work\\jpo\\2017561614_ＬＡＤＡＲシステム及び方法",
           "ok": true, "kind": null, "retry": null, "error": null,
           "html_files": ["official_JP2017561614_20180808_拒絶理由通知書.html", "…"],
           "skipped_duplicates": [{"src_name": "06118341717-jpntce.xml", "same_as_endpoint": "refusal",
                                   "same_as": "official_JP2017561614_20180808_拒絶理由通知書.html"}, "…"]}]}
```
- `skipped_duplicates` 意思同 `download`（rerender 一律依 refusal → dispatch → application 的順序處理）。
- 資料夾不存在或底下沒有 `raw\*.zip` → 該項 `kind: input_file`；渲染失敗 → `render_failed`。
- 頂層 `kind`：只有一個資料夾時是它的 `kind`；多個時為 `partial`。

`reference`：`ok`、`cmd`、`version`，以及 `commands`（每個子命令的參數、預設值、是否打 API／寫檔）、
`number_formats`、`endpoints`（三個書類端點與說明）、`defaults`、`error_kinds`（每個 kind 的 `exit`、`retry`、`action`）、
`retry_values`、`exit_codes`、`case_status`、`endpoint_status`、`quota`（每日上限、歸零時點、每案耗用）、
`rules`、`output_layout`、`env`、`masking`。

錯誤物件（任何子命令）：`ok: false`、`cmd`、`version`、`kind`、`error`、`retry`；
`usage` 類另有 `usage` 文字；`download` 號碼格式錯另有 `invalid_numbers`（`[{"raw", "error"}]`）；
`batch` 清單檔沒有任何有效號碼時另有 `list_file`、`invalid_lines`。

## 5. 錯誤 `kind` 與你該怎麼做

`retry` 欄位的值：`never`（不要重試，回報使用者）、`after_fix`（修正指令、輸入或環境後可再試）、
`later`（稍後重跑同一指令；已下載的會跳過）、`per_case`（看各案或各項的 `kind`）。

| kind | exit | retry | 意思 | 你該做的事 |
|---|---|---|---|---|
| `usage` | 2 | `after_fix` | 子命令或參數不對；或 `--out` 路徑含疑似帳密字串 | 看 `error` 與 `usage` 修正後再試 |
| `config` | 2 | `never` | 沒有設定 JPO API 帳號或密碼（`config.json` 壞掉時視同沒設；若環境變數帳密齊全則照常執行，頂層 `notes` 會提醒）；或 `config.json` 把 API 網址（`base_url`／`token_url`）改成不是 JPO 官方主機 `https://ip-data.jpo.go.jp` 的網址（v0.3.1 起：為免帳密送往別的主機，**整個指令不連線、沒有送出帳密**）；或設定檔／`JPO_DL_OUTPUT_DIR` 指定的輸出資料夾含疑似帳密字串 | 停下來請使用者在視窗版「設定」填帳密（或設環境變數）、刪掉 `config.json` 裡的網址欄位，或改輸出資料夾。**不要**猜、產生或索取帳密，也**不要**自己改 `config.json` |
| `invalid_number` | 2 | `after_fix` | 號碼格式無法辨識 | 修正格式；不確定時先用 `normalize` 確認 |
| `input_file` | 2 | `after_fix` | `batch` 清單檔讀不到、不是 UTF-8、或沒有任何有效號碼；`rerender` 的資料夾不存在或沒有 `raw\*.zip` | 修正路徑或清單檔 |
| `auth` | 1 | `never` | JPO 拒絕這組帳密（錯誤、過期或停用） | **立刻停止，絕對不要重試**（重試不會變好，只會多打 API）；批次會自動中止整批。回報使用者確認帳密 |
| `quota_exceeded` | 1 | `never` | JPO 回報今天這個 API 的配額已用完 | **今天不要再執行任何 `download`／`batch`**，換別的號碼也一樣會失敗；批次會自動中止整批。回報使用者：日本時間 00:00（台灣時間 23:00）後配額歸零，屆時重跑同一指令即可（已下載的會跳過） |
| `rate_limited` | 1 | `later` | JPO 回 HTTP 429（請求過快），已暫停 | **不要立刻重打**。至少等 5 分鐘再重跑同一指令；連續兩次仍 `rate_limited` 就停下回報使用者 |
| `not_found` | 1 | `after_fix` | 查無此案或三個端點都沒有書類：號碼打錯、未公開、平成以前的舊案，或案件還沒有任何審查書類 | 同一輸入不要重試。檢查號碼；公開番号要帶「特開／特表」前綴；案件 `notes` 若說「本案存在但三個端點都沒有書類」就是真的還沒有書類 |
| `network` | 1 | `later` | 連線失敗、逾時、JPO 伺服器忙碌（忙碌時工具已自動重試一次） | 等 1 分鐘後重試一次；仍失敗就回報 |
| `jpo_api` | 1 | `never` | 其他 API 錯誤或回應格式異常（可能是 JPO 改了 API） | 回報 `error` 原文 |
| `write_failed` | 1 | `after_fix` | 寫檔失敗：磁碟滿、沒有權限、防毒鎖檔、路徑過長 | 回報使用者或改用較短、可寫入的 `--out` 後重跑 |
| `download_incomplete` | 1 | `later` | 案件有部分端點下載失敗（其餘已存檔） | 重跑同一指令一次（已下載的端點會跳過、不耗配額）；同一端點仍失敗就把 `endpoints[].error` 回報使用者 |
| `render_failed` | 1 | `never` | 原始 ZIP 已下載，但轉成 HTML 時失敗（遇到工具不認得的格式） | 不要重下載（不會變好）。回報使用者；原始 ZIP 在 `raw\`，工具升級後可用 `rerender` 離線補做，不耗配額 |
| `pdf_failed` | 1 | `after_fix` | 給了 `--pdf`／`--merge`：HTML 都已產出，但有 PDF 沒轉出來或全卷沒產出 | 常見原因：系統沒有 Microsoft Edge、上一份全卷 PDF 還開在閱讀器裡被鎖住。排除後重跑同一指令（已下載的會跳過，只重做 PDF）；仍失敗就把 `pdf_error` 回報使用者。只需要 HTML 時可直接告訴使用者 HTML 已完成 |
| `partial` | 1 | `per_case` | 多案（或多個資料夾）中有未成功的，或清單有無效行 | 依 `cases[].kind`（或 `dirs[].kind`）各自處理；`invalid_lines` 修正後可另跑 |
| `internal` | 1 | `never` | 程式內部錯誤 | 回報 `error` 原文 |
| `not_run`（僅出現在 `cases[]`） | — | `later` | 批次中途被停下，此案未執行 | 排除 `stopped` 的原因後重跑同一指令（`quota_exceeded` 要等配額歸零） |

## 6. 狀態值

案件層 `cases[].status`：

| 值 | 意思 |
|---|---|
| `done` | 至少一個端點有書類，且沒有端點失敗（含先前已下載而跳過的） |
| `not_found` | 查無此案，或三個端點都沒有書類 |
| `invalid_number` | 號碼格式錯誤 |
| `network_error` | 有端點因網路、API 異常或寫檔失敗沒下載到（看 `kind`） |
| `rate_limited` | 被限流暫停 |
| `quota_exhausted` | 配額用完 |
| `auth_error` | 帳密遭拒 |
| `render_error` | 已下載但 HTML 轉換失敗 |
| `cancelled` | 未執行（批次被中止） |

端點層 `cases[].endpoints[].status`：`done`（本次下載）、`skipped`（`raw\` 已有 ZIP，未打 API、不耗配額，HTML 照樣重新產生）、
`not_found`（該端點沒有此案的書類，正常現象）、`network_error`、`rate_limited`、`quota_exhausted`、`auth_error`、`render_error`。

## 7. 配額與流量紀律（必須遵守）

- **每日配額**（日本時間 00:00＝台灣時間 23:00 歸零，帳號層級）：
  `refusal`、`dispatch`、`application` 各 200 次；號碼互查 `numref` 100 次；書目查詢 `progress` 800 次。
- **每案耗用**：`progress` 1 次（取發明名稱）＋每個要抓的端點 1 次；公開番号或特許番号另加 `numref` 1 次。
  `raw\` 已有 ZIP 的端點會跳過、不耗配額。**錯誤回應同樣扣配額**，所以不要拿同一個錯號碼反覆試。
- 所以一天最多約 200 案（三端點全抓）、其中公開／特許番号最多約 100 案。案子多時先 `quota`，
  只需要部分書類就用 `--endpoints` 省配額。
- `quota` 的數字是本機估計（每次呼叫在本機記帳、並用伺服器回報的殘量校正）。同一個帳號若同時被其他工具或
  其他電腦使用，實際殘量會比估計少——真正用完時工具會回 `quota_exceeded`。
- 工具內建**每秒最多 1 次**呼叫，你不需要自己 sleep。**不要同時執行兩個以上的 `jpo-fw-cli`**
  （也不要同時開視窗版下載）；多案請用一次 `download`（多個號碼）或 `batch`。
- **耗時**：每案約 5–8 秒（登入、書目、互查、三個端點各一次呼叫）；`--pdf` 每份 HTML 另加約 1–3 秒。
  50 案約 5–7 分鐘。請依案數設定你的指令逾時，或改成背景執行。
- **中斷是安全的**：被逾時砍掉或中途停止後，重跑同一指令會跳過 `raw\` 已有的 ZIP（不耗配額）續傳。
- 不要為了「確認一下」重複下載同一案；檔案都在 `output_dir`，先讀那裡。

## 8. 輸出位置與檔案

```
<--out 指定的資料夾，或程式資料夾旁的 output\>
└─ 2017561614_ＬＡＤＡＲシステム及び方法\              ← 出願番号_発明の名称（截 20 字；取不到名稱時只有號碼）
   ├─ official_JP2017561614_20180808_拒絶理由通知書.html  ← 官方版面渲染（主要成品；起案日_書類名）
   ├─ official_JP2017561614_51801919161_意見書.html       ← 申請書類沒有日期欄位，改用 ZIP 內序號
   ├─ official_JP…_generic.html                          ← 未見過的書類以簡易版面渲染，內容不漏
   ├─ official_JP….pdf                                   ← 給了 --pdf 才有（與 HTML 同名）
   ├─ JP2017561614_全卷.pdf                              ← 給了 --merge 才有（書籤＝日期＋書類名）
   ├─ raw\refusal.zip、dispatch.zip、application.zip     ← API 原始 ZIP（續傳與 rerender 的依據，勿刪）
   ├─ case_info.json                                     ← 書目與下載結果快照
   └─ download_log.jsonl                                 ← 下載稽核紀錄（含工具版本）
```

- `dispatch` 端點的發送書類也包含已發出的拒絶理由通知書（與 `refusal` 端點的檔案逐位元組相同）。
  v0.3.1 起**同一份書類只輸出一份**：先處理的端點（預設順序 `refusal` → `dispatch` → `application`）保留，
  後面端點的那份不另產 HTML／PDF、也不進全卷 PDF，改列在該端點的 `skipped_duplicates`（見第 4 節）。
  判定「同一份」只看內容是否完全相同（含同資料夾的附圖）；內容有任何不同就兩份都輸出。
  只在**不同端點之間**去重：同一個端點 ZIP 裡的每一份都照常輸出（即使內容相同，例如重複送件）。
  `raw\` 的原始 ZIP 一律原樣保存，不受影響。
- 同日同書類名的第二份起（且沒有被上面的去重略過），檔名加 `-2`、`-3`。
- v0.3.0 以前下載過的案件資料夾可能還留著當時多產的 `…拒絶理由通知書-2.html`（與同名 PDF）；
  工具不會刪除既有檔案，重跑或 `rerender` 後它不會再出現在 `html_files` 裡，可請使用者自行刪除。
- HTML 已逐字對照官方版面驗收，是本工具的主要成品；PDF 由 Edge 轉出，右上角沒有頁碼。

## 9. 輸出遮蔽

- 為防帳密外洩，所有輸出都經過遮蔽：**已知的 JPO 帳號與密碼**（長度 6 以上；來自 `config.json` 或環境變數）
  在任何位置都整段換成 `***`；另外任何**連續 24 個以上、至少含一個英文字母的英數字串**（例如登入權杖）
  不論前後緊鄰什麼字元也整段換成 `***`。
- 形狀遮蔽的範圍：你輸入內容的回聲（號碼、路徑）、錯誤訊息、本機路徑（`output_dir`、`case_dir`、
  `merged_pdf` 等）、stderr 的進度與記錄。書目內容（`title`、`trial_events`）只遮已知帳密，不做形狀遮蔽，以免誤傷。
- 寫到磁碟的東西（`case_info.json`、`download_log.jsonl`）一律精確遮蔽已知帳密。
- 有任何欄位被遮過時，物件帶 `"redacted": true`。看到 `***` 是遮蔽，不是資料損壞；
  若路徑被遮，請用你自己給的 `--out` 推算位置，或直接列該資料夾。
- `--out` 你打的路徑文字若含上述字串會被直接拒絕（`kind: usage`），請換路徑；
  合法但很長的英數資料夾名（如 `PatentDownloadsWorkspace2026`）也會被擋，這是憑證保護的代價。
- 參數錯誤的訊息不會帶出你打的原始值（顯示為 `<值已略去>`），請對照你自己下的指令。

## 10. 已知資料特性（不是 bug）

- 涵蓋書類：拒絶理由通知書（`refusal`）；査定等發送書類（`dispatch`：特許査定、拒絶査定、補正の却下の決定…）；
  申請人提出的意見書・手続補正書（`application`）。
- **不涵蓋**：出願時的明細書全文、審判・異議・訴訟的書類（本案有這類事件時 `trial_events` 會列出）、外國案。
- 平成以前（約 1989 年前）的紙本時代舊案、未公開案查不到（`not_found`）。
- 日期一律 `YYYYMMDD` 字串。
- JPO API 不區分「號碼格式錯」與「查無資料」，所以工具在打 API 前先離線檢查格式；格式對但號碼不存在時是 `not_found`。

## 11. 範例

```
jpo-fw-cli --json reference
jpo-fw-cli --json quota
jpo-fw-cli --json normalize 特開2017-106700 特許第6059834号
jpo-fw-cli --json download 特願2017-561614 --out D:\patent-work\jpo
jpo-fw-cli --json download 2016018070 特開2017-106700 --endpoints refusal,dispatch --out D:\patent-work\jpo
jpo-fw-cli --json download 2017561614 --merge --out D:\patent-work\jpo
jpo-fw-cli --json batch D:\patent-work\cases.txt --out D:\patent-work\jpo
jpo-fw-cli --json rerender "D:\patent-work\jpo\2017561614_ＬＡＤＡＲシステム及び方法"
jpo-fw-cli --json --version
```

原始碼版同義：在專案根目錄執行 `python cli_launcher.py --json …`（或 `python -m jpo_downloader --json …`）。
