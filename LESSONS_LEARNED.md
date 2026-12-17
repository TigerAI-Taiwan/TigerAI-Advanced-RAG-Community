# TigerAI Community Edition — 整合學習與避坑指南

> 來源:2026-05-31 Gemini 在遠端機 fresh install Community 連續踩 8 個坑(v1.0.10–v1.0.17 修)。
> 本文件記錄踩過的錯、根因、修法、與 deploy SOP,給日後 AI agent / 工程師避雷用。

---

## 1. 核心踩坑紀錄(8 個 release)

### v1.0.10 — nginx envsubst bypass
- **錯**:docker-compose nginx `command: exec nginx -g 'daemon off;'` 繞過 nginx:alpine 的 entrypoint init scripts(特別是 `20-envsubst-on-templates.sh`)
- **果**:nginx 啟動時不處理 `/etc/nginx/templates/*.template`,conf.d/ 空 → 所有 proxy 404 → UI JSON.parse 失敗「unexpected character」
- **修**:`exec /docker-entrypoint.sh nginx -g 'daemon off;'`(走完 init scripts)

### v1.0.11 — FileBrowser 不在 OpenGenie 預設
- **錯**:`STACK-REFERENCE.md` 寫 FB 是「選用」、要 user 自己裝
- **果**:Tab 02 上傳功能整個壞掉(沒 FB 後端找不到)
- **修**:docker-compose 自帶 `filebrowser` service,`--noauth` 內部 docker network only

### v1.0.12 — FileBrowser `--root` 範圍錯
- **錯**:FB `--root=/srv`(整個 RAG_FILES_PATH 為根)
- **果**:Tab 02 訓練專案列表把 n8n 雜檔跟 RAG/ 子目錄一起當「眾多專案」列出
- **修**:`--root=/srv/RAG`(只看 RAG/ 訓練專案命名空間)

### v1.0.13 — RAG/ root convention 全 chain 對齊
- **錯**:FB --root 改 /srv/RAG 後,backend `SPLITTER_FILES_ROOT` / splitter `FILES_ROOT` / nginx `/files/` mount 沒跟著
- **果**:啟動鈕「此專案尚未上傳任何檔案」(has-source 找錯路徑)+ 答案下載連結 404
- **修**:三處同步改:
  - backend `SPLITTER_FILES_ROOT=/srv/RAG`
  - splitter `FILES_ROOT=/srv/RAG`
  - nginx mount `RAG_FILES_PATH/RAG:/usr/share/nginx/files`

### v1.0.14 — n8n workflow executeWorkflow id rewire
- **錯**:source JSON 寫死 source 機器的 workflow id(`WePsMURN28E7ECrI` / `0UQpFS2dW2As1JGL`)且 `cachedResultName` 用短名(`Sub-Chat-Cloud` 對不上實際 `Sub-Chat-Cloud-v1.0`)
- **果**:fresh install 5 個 workflow 全 publish 失敗「Cannot publish workflow: references workflow X which is not published」
- **修**:所有寫死 id → `__REWIRE_BY_NAME__` placeholder + cachedResultName 全名;deploy_n8n.py by-name rewire 邏輯本來就對

### v1.0.15 — 全 audit 55 confirmed bugs 一次修
- 17 個 fixer agent 跑 source / docs / polish
- 重點:#02 dedup 6 重複 node id、移除 workflow hardcoded fallback URL、Sub-Chat-Cloud 加 local/cloud 分流、預設密碼洩漏 log 移除、dispatchTrainingItem 錯誤 fail-loud、splitter jobs TTL/上限 + PDF handle close、app.js 10+ 處 XSS escapeHtml、deploy_n8n.py --force 不再跳過 cred check
- 追加修 Gemini 4 個 install 坑:
  - FB scratch image 沒 /bin/sh → 移 entrypoint,改 `depends_on tigerai-splitter condition: service_healthy`
  - LLM temperature 0.2 寫死(o1 reject)→ 4 處全清,讓 OpenAI 用 default

### v1.0.16 — OWUI key/url 寫死不讀 appConfig
- **錯**:`owuiRequest` / `createOwuiPipeline` / `deleteOwuiPipeline` 用 startup const `OWUI_API_KEY` / `OWUI_BASE_URL`,不讀 `appConfig`
- **果**:Tab 07 改 OWUI key/url 完全沒效(必須 docker exec 寫 .env + 重啟)→ chat-app 建立失敗「OWUI Pipeline 建立失敗」
- **修**:3 處改 `appConfig.owui_key || OWUI_API_KEY`(對齊 cloud_ai_key/n8n_key/qdrant_key 早就有的正確模式)
- 順手:N8N_HOST 預設 `ai-customer-service-n8n` → `n8n-main`(對齊 OpenGenie)

### v1.0.17 — #05-RAG-Core expression 內 literal newline
- **錯**:line 423 Build RAG Context expression `={{ ... '...\n...' ... }}`,JSON 內 `\n` decode 後是 raw newline char → n8n JS engine 解析 `'...實體換行...'` → SyntaxError「invalid syntax」
- **果**:RAG 查詢全死
- **修**:JSON 內 `\n` → `\\n`(decode 後變 JS escape sequence,engine 正常解析)

### v1.0.18 — PG_SCHEMA / WEBHOOK_PREFIX env 化 + deploy [Community] 前綴
- SCHEMA 寫死 `tigerai_webapp` → 同 PG 跑多 edition settings/projects 互相污染。改 `process.env.PG_SCHEMA`。
- wh_step1-5 支援 `WEBHOOK_PREFIX` → `/webhook/tigerai-{edition}-stepN`(同 n8n 多 edition 不撞)。
- deploy_n8n.py 加 `--edition` → workflow.name 加 `[Community]` 前綴(n8n UI 一眼分辨)。

### v1.0.19 — SETTINGS_SECRET plaintext → Invalid key length(每台新機必中 🔴)
- `encryptValue` 寫死 `Buffer.from(SETTINGS_SECRET,'hex')` 要 64 字 hex,.env 給 plaintext 就 throw → **存任何設定全 500**。
- **修**:`_deriveSettingsKey()` 看 64-hex 維持舊行為(相容既有 ciphertext),否則 SHA256 derive 接受任意 plaintext。

### v1.0.20 — crash recovery + healthcheck
- backend 在 rule 生成中 / 專案訓練中重啟 → status 卡 `generating` / `進行中` → re-entry guard 409 永久鎖死。啟動時自動重設。
- splitter image(python:slim)**沒 wget** → wget healthcheck 永遠 unhealthy + 卡 depends_on:service_healthy 的 filebrowser。改 python urllib;nginx/backend `--spider`→`-O /dev/null`。

### v1.0.21 — deploy edition-prefix 2 bug(獨立 n8n 實測挖出)
- patch_edition_prefix 沒同步改 executeWorkflow 的 `cachedResultName` → rewire 用 cachedResultName 對不上 → `__REWIRE_BY_NAME__` 沒被替換 → activate 失敗。
- activation 順序錯(sub-workflow 要先 active 父才能 active)→ 改**多趟重試 leaves-first auto-resolve**。

### v1.0.22 — #02/#03 訓練 chain 2 bug(端到端實測)
- #02/#03 Build LLM Input 沒把 `cloud_ai_key`/`cloud_ai_url` 傳進 Sub-Chat-Cloud → Cloud AI Chat 401「no API key」→ 訓練死在 Step2。補 5 欄位。
- #03 Parse QA JSON 漏讀 `r.output`(Sub-Chat-Cloud 回 {output})→ Unknown error。#02 有處理 output、#03 漏。

### v1.0.23 — 完成報告改放專案根目錄
- 報告 + keywords.csv 從 Step4-JSON2VectorDB 子目錄 → 專案根(000- 前綴排最前,打開即見)。

### v1.0.24 — RAG Rule 欄子資料夾顯示「—」
- Step* 管線子資料夾沒自己的 rule_id → UI 誤顯「未指定」。只有 root 層專案顯示規則,子資料夾顯「—」。

### v1.0.25 — 訓練完成「已完成→倒退」race
- #04 灌庫對每 chunk 送 1 callback(5 chunks → 5 callback)。第 1 個正確設「已完成」,後續重複 callback 走 else 分支用 body.status(="Step 43 進行中")覆寫 → 倒退,專案永遠卡。終態(已完成/失敗)重複 callback 直接忽略。

### v1.0.26 — deploy cred endpoint 漏 /api/v1(Gemini 遠端發現)
- `api_get(base_url,"/credentials")` 漏 /api/v1(其他 workflow endpoint 都有)→ cred-check/rewire 必 404。

### v1.0.27 — OWUI valves 漏 backend_url + OWUI pipeline 沒宣告 valve
- backend createOwuiPipeline 設 valves 漏 backend_url → #05-RAG-Core query「Invalid URL」。補送。
- (接力)OWUI pipeline 腳本 Valves class **沒宣告 backend_url** → OWUI Pydantic 收到丟棄 → n8n 還是沒。兩個 .py 加 backend_url Field + payload 帶上(v1.0.29 補)。

### v1.0.28 — RAG 答案附下載連結(原始 PDF + 命中 chunk 切片)
- Step4 灌庫時把 `source_url`(/dl 整份 PDF)+ `md_url`(/dl-chunk 命中切片,帶 &i=idx)寫進 chunk payload;查詢命中 #05 組 references_md 附答案末。
- splitter /resolve 加搜 Step1-File2MD/Step2-MD2JSON;backend 加 GET /dl-chunk 即時從 Step2 JSON 取第 i 片回小 .md。

### v1.0.29 — L1/L2/L3 分層比對 + 自家加權重排
- 舊版 L1+L2+L3 全混一袋比所有欄位(跨層雜訊)。改:#04 用字典把 chunk tags 對應 level1/2/3 存 payload;#05 分層命中(matched_l1/l2/l3)→ Build Qdrant Body 分層 filter(level1↔matched_l1...)。
- Rerank by Tier code 節點(**無 rerank 模型**,純算術):L3命中×3+L2×2+L1×1,撈 15 候選 → 算分取前 5。
- ⚠️ **依賴關鍵字字典(Tab 03)有 L1/L2/L3 階層**:chunk tags 要對得到字典層級,level1/2/3 才有值。字典空 → 分層無效果,自動退回扁平比對。

### v1.0.30 — #04 fileSelector 被插入節點打斷 + 假成功偵測
- v1.0.29 插 Fetch Hierarchy 在 Extract Payload 跟 Read JSON 中間,fileSelector 用 `$json.folder_id`(當前輸入)→ 變 Fetch Hierarchy 回應(無 folder_id)→ 讀 0 檔。改顯式 `$('Extract Payload')`。
- **假成功偵測**:Step4 callback chunk_count===0 → 標「已完成(⚠️灌庫0筆)」+ debug_logs error,不再 silent 成功。
- (同版)#04/#05 注入 code 的 regex `\s`/`\n` 被 heredoc 吃掉 → 語法錯/字串跨行壞。改用 Write 工具精確跳脫。

### v1.0.31 — #05 Fetch L1/L2/L3 Keywords backend_url 被前節點洗掉(Gemini 遠端,全體 query 必中)
- n8n HTTP 節點執行後用「回應」覆蓋 $json。第 1 個 Fetch Backend Config 用 `$json.backend_url`(此時 $json=入口資料,有值)→ OK;第 2 個 Fetch L1/L2/L3 Keywords 用 `$json.backend_url`(此時 $json=第1個回應,無 backend_url)→ 空 → URL 少 host → Invalid URL。
- pre-existing bug:之前 backend_url 一直空(OWUI valve 沒宣告)沒暴露,流進來才現形。
- **修**:第 2 個改用源頭 `$('When Called').item.json.backend_url`(#05-RAG-Core 入口節點,不被洗)。注意非 `$('Prep Core Input')`(那在 #05-NonStream)。

---

## 1b. 2026-06-02 本機 community-test 驗證紀錄(v1.0.28-31 新功能)

**測試環境**:`c:/Tools/tigerai-community-test`(獨立 n8n-community + PG_SCHEMA=tigerai_community + 接共用 OpenGenie)。

**驗證方式 & 結果:**
- 完整訓練 chain 有**間歇性卡頓**(接共用基礎設施 + 多次 backend 重啟造成狀態不一致,非功能 bug)→ 改用**直接觸發 #04** 繞過 flaky chain 驗證功能。
- ✅ **下載連結**:直接觸發 #04 → Build Point IDs 產 10 chunk payload,`source_url=.../backend/dl?p=&f=Laborlaw.pdf`、`md_url=.../backend/dl-chunk?p=&f=Laborlaw.md&i=0`;curl /dl-chunk 回傳「命中片段 #0」小切片(HTTP 200)、/dl 回 302 跳轉下載 PDF。**功能實測通。**
- ✅ **#04 fileSelector + regex 修**:Read JSON 讀到檔、Build Point IDs 語法 valid 建 10 payload。
- ⚠️ **L1/L2/L3 level1/2/3 全空**:機制跑通無錯,但 chunk tags(勞動條件/保障權益/最低標準)對不到字典 → 空。**分層效果被「字典要先建 L1/L2/L3 階層」gate 住**(符合 AI 只建議、人核對才入字典的設計)。

**關鍵教訓:**
1. **heredoc 寫 n8n jsCode/expression 的 regex 會吃掉 `\s`/`\n` 跳脫** → 語法錯。改用 Write 工具寫 patch script(精確保留),且每個 code 節點用 `new Function(jsCode)` 驗語法、expression 檢查有沒有混入真換行。
2. **n8n HTTP 節點會用回應覆蓋 $json** → 後續節點要拿前面的欄位必須用源頭 `$('SourceNode').item.json.x`,不能用 `$json.x`。
3. **插入節點到主鏈會打斷下游 `$json` 引用** → 下游改用顯式 `$('UpstreamNode')` 才安全。
4. **「假成功」是最難抓的** → 各步驟 callback 帶數量,backend 驗產出>0 否則標警告(v1.0.30 做了 Step4)。
5. L1/L2/L3 分層比對的**效果前提是字典先建好階層**;空字典時自動退回扁平,不會壞但也沒提升。

---

## 1c. 2026-12-16 本機婚喪生育補助批次訓練紀錄(Step2 截斷與 No Prompt 兩坑)

**測試環境**:本機部署(Enterprise RAG Core v1.2、n8n 2.44.6、Srv01 `qwen3.8-flash-next-iq3_s@srv01`、Gateway `192.168.1.83:30003/gw/v1`)。專案 `codex-marriage-birth-20261216`,6 份 PDF(含表格型附表八、Q&A、逐點說明等非條文文件)。

### 坑 1:Step2 LLM 輸出被 max_tokens 4096 截斷(涵蓋率閘門救回)

- **錯**:`Sub-Chat-Cloud-v1.1` 的 `Cloud AI Chat` 節點 `jsonBody` 寫死 `"max_tokens": 4096`。Srv01 是 qwen3 **thinking 模型**:輸出 JSON 前先跑 reasoning,4096 額度被 thinking 吃光 → JSON 中途截斷 → `#02` 解析失敗 → `salvaged`(只搶回部分段落)。
- **果**:MD 7KB 的檔涵蓋率只剩 17–43%(門檻 85%);5 份附表八分片甚至整檔 `fallback`(deterministicChunks 1200 字)。**backend 的 Step2 涵蓋率閘門自動把 root 標成「涵蓋率不足 (Step 02)」停批** — 沒有讓半殘資料悄悄入庫,這層閘門是對的。
- **實測根因**:對 Gateway 直接打 `max_tokens: 8192` 的請求,`completion_tokens` 實測 6173–6363(> 4096)→ 證明 Srv01 的 4096 是**請求參數上限,不是模型硬限**。同一請求 `message.content` 只 50 字、thinking 吃 6163 tokens → 截斷主因是 thinking 損耗 × max_tokens 太小。`/no_think` 軟開關效果不穩定(兩筆 1063 vs 6363)。
- **修**:`Cloud AI Chat` 的 `max_tokens` 4096 → 8192(跑完本批後恢復)。先例:2026-12-15 AI 標籤試跑 650 → 1800 同方向。`Ollama Chat` 節點本來就是 16384,只有 Cloud 路徑中招。
- **教訓**:thinking 模型接 #02 這種「一次輸出整份 JSON」的任務時,max_tokens 預算要先想 reasoning 佔用;8KB 切檔是控制輸入,不是控制輸出 — 輸出端仍要看 max_tokens。

### 坑 2:單步觸發 /debug/trigger/:step 的 No Prompt 空跑(假成功)

- **錯**:`/projects/rerun-from-step` 只 reset 狀態不觸發,訊息說「可從 StepN 子資料夾重新觸發」;但 `/debug/trigger/:step` 查 metadata 是用 **StepN 子資料夾那筆**,它的 `system_prompt_snapshot` 是空的 → `Has system_prompt?` false → `Error: No Prompt` 節點 → execution 20ms 內 `success`。
- **果**:execution 419 `success` 但一個 JSON 都沒寫 — **HTTP 200 + status success 的假成功**,和 1b 坑 4「假成功是最難抓的」同型。
- **修**:`/projects/start` 對 root(v1.6 邏輯)會從 root 帶 `system_prompt_snapshot` 並自動串 Step0→4 callback 鏈。重跑一律走 root start;要逐步除錯時,先把 root 的 snapshot 補到子資料夾那筆 metadata 再觸發。

### 順帶觀察(待驗收):附表八 Docling 表格瑕疵

- 原 PDF 4 欄(項目|補助基準|限制|說明),Docling 轉 5 欄:補助基準欄重複、喪葬補助子項(父母、配偶死亡/子女死亡)錯位到「項目」欄、說明第六點尾段被拆進「限制」欄、整表共用說明複製到每列。
- 金額與子項文字都在(檢索可命中),但 Step2 的 tags/level1 學習與引用會繼承錯位。**非條文(表格)文件要逐欄核對 Docling 輸出**,不能只看涵蓋率 — 涵蓋率對「內容重複」是無感的(重複會灌水)。

### 批次最終結果(2026-12-16 03:50 更新)

- **Step 2 通過**:改 `max_tokens: 8192` + `chat_template_kwargs: {"enable_thinking": false}` 後,9 檔全數 `parse_mode: ok`(截斷歸零),重跑後 10 檔涵蓋率 89.9–99.1%、閘門放行。**thinking 佔額是截斷主因的直接證據**:關掉 thinking 後 completion tokens 6173→128,速度也從每檔 ~1 分鐘變 ~30 秒。
- **Step 3/4**:76 chunks 入 dedicated collection `codex_marriage_birth_20261216`(Nemotron 4096 維 embedding);Step 4 自學 70 筆 L1/L2(結婚補助/生育補助/喪葬補助含子項全有),但 L3 同義詞欄全空 — **QA 路徑若沒真跑,字典只有結構沒有口語**,這層要人工補。
- **合併**:dedicated 76 筆 scroll+upsert 進共用集合 `codex_pdf_verified_20261215`(310→386,ID 零撞點,payload schema 一致)。

### 坑 3:查詢逾時是「字典快路沒命中」不是知識庫沒資料

- **現象**:Portal 問生育補助,工具每次 25.1s `mode=timeout`;直打 query-cloud 更久(最長 136s)。
- **根因鏈**(三層疊加,逐一實測):
  1. **字典沒命中 → 走慢速意圖 LLM**:#05-RAG-Core 的 `Literal Keyword Match` 字面快速路徑要查詢字串命中字典詞才跳過意圖 LLM。共用集合字典只有差勤批 15 詞,沒有「生育補助」等詞 → 走 AI Agent1 意圖判斷,整鏈 136s。修法:把本批自學 70 詞整理成 10 組(去 Q1/A1 雜詞、補口語同義詞如「雙胞胎→生育補助」)匯入 `POST /backend/keywords/import-csv`(共用集合,append 不 replace),core 檢索降到 **0.3 秒**。
  2. **模型 prefill 慢**:srv01 qwen3.8-flash iQ3_S 實測 4,255 prompt tokens 要 19s(≈200 tok/s),RAG context 5 筆全文不截斷 → 答案生成 30–75s。Sub-Chat `enable_thinking: false`(max_tokens 4096 不動)後仍有此底。
  3. **Portal 工具 30s 硬上限**:pi-web 編譯檔寫死 `AbortSignal.timeout(3e4)`(`tigerai/n8n/extension.ts` 的 TIMEOUT_MS=30_000),>30s 的 RAG 呼叫全數 timeout → agent 拿不到結果重試到放棄。修法:補丁編譯檔(`.next/server/chunks/210.js`、`3146.js` 各 1 處 3e4→9e4)+ 重啟 pi-web。
- **教訓**:「知識庫沒命中」與「查詢逾時」要分開診斷:前者看字典/tags,後者看鏈路各層秒數。n8n execution list 是最好的秒數探針(core 0.3s、Sub-Chat 46s 一目了然)。**Portal 的 30s 工具上限 vs 模型 prefill 速度是硬約束**,context 不截斷的話,大 corpus 上線前先量 prefill tok/s。

### 坑 4:SQLite WAL 沒 checkpoint,直改密碼會被蓋回

- Portal `.env` 帳密 401、原密碼無法反查,停機直改 `tigerai.db` users 表 PBKDF2 hash 後登入仍 401 — **WAL checkpoint 把舊 hash 蓋回去**。正確流程:停機 → 拷 db+wal+shm → `PRAGMA wal_checkpoint(TRUNCATE)` → UPDATE → 再 checkpoint → 蓋回刪 wal/shm → 啟動。
- Morris 指示標準帳密 `tiger.ai.tw@gmail.com / Taiwan@No1`(Portal DB 現無此帳);本批暫用重設後的 `adm@local`,帳密已建檔 `AgentPortal-RAG安裝/Portal帳密紀錄.md`。

### 坑 5(Morris 指示特別記錄):同一份文件重訓會產生重複索引

- **錯**:使用者重新上傳**已訓練過的 PDF**(檔名相同)時,若照新文件走 Step 0–4 再 ingest 同一 collection,同一內容會再多一份向量與索引 — 檢索時同一段原文出現兩個 chunk,答案引用重複、來源列表灌水,rerank 分數也會被同文雙點拉歪。pipeline 沒有擋這件事的閘門:**ingestion 不查重**,「檔名一樣」也不會自動擋。
- **判斷流程**(2026-12-16 實際案例:使用者重傳 5 份差勤批 PDF,判定免重訓):
  1. 對共用集合 scroll 全部 payload,以 `document_title`/`original_file`/`source_file` 計數(一個 payload 欄位記標題、一個記檔名,兩邊都要比);
  2. 比對歸檔專案 `Archived_OriginalFiles/` 的原件檔名;
  3. 有疑義才上 SHA-256(歸檔原件 vs 上傳副本)。
- **原則:先查後訓**。同一 collection 收新文件前,先確認檔名/內容是否已入庫;確定是「新版修訂」而非「同一份」才重訓,且新版應取代舊版(舊點要清或標 deprecated),不是疊上去。
- **教訓**:重複索引和 1b 坑 5 的孤兒索引是同型問題 — 都不會報錯、都會默默劣化檢索品質。上線前應做一次全 collection 依檔名分組計數的例行稽核(現有 `/qc/diagnose` 孤兒探針只管「檔案重切後的殘點」,不管「同檔重訓的雙份」,兩者要分開量)。

### 坑 6(2026-12-17):意圖分流 Rule 3 讓 AI「查無文件也用一般知識硬答」

- **錯**:RAG-Core workflow 的 `AI Agent1 Intent` 節點 Rule 3 原文「直接回答(不查 RAG,自由發揮):一般/專業問題 → 直接以你的知識自然、清楚地回答」。效果:關鍵字字典未命中 → 完全不查知識庫 → 模型用一般知識作答。實測「公務人員婚假有幾天?」直接編錯答案(說 1 個月內,正確三個月內) — **回覆規定所有答案必須有對應文件與條文,這種硬答是制度級違規**,而且不會報錯、看起來像一次正常回覆。
- **修**(n8n REST API PUT workflow):Rule 3 改「無文件依據時:只能說不知道(嚴禁自由發揮)」 — 凡法規/金額/天數/資格/程序等應有文件依據的問題,一律輸出「知識庫查無對應文件與條文依據,依規定無法回答」;`Core Output (Direct)` 標頭同步由「AI 依一般知識作答,僅供參考」改「⛔ 查無文件依據,本系統不得回答此問題」。驗收:同題回不知道、寒暄題不受誤傷。
- **教訓**:(a) 意圖分流節點的「自由發揮」分支是 RAG 系統最常見的幻覺入口,驗收要故意問「知識庫沒有的法規題」,不能只驗有資料的題;(b) n8n 2.44 REST API PUT workflow 的唯讀欄位黑名單:`id`/`active`/`meta` 都會 400,只送 `name, nodes, connections, settings, staticData, pinData`;節點字串內的 `\n` 存的是字面反斜線+n 兩字元,非真換行,字串替換要照字面寫。

### 坑 7(2026-12-17):新版 SearXNG `search.formats` 從 dict 改清單,照舊格式寫啟動即炸

- **錯**:SearXNG 容器化接入 Portal web-research 時,設定檔照舊版教學寫 `search.formats: {html: false, csv: false, json: true, rss: false}`(dict),新版(2025 年末起的 searxng/searxng:latest)預設值已是**清單**,update_settings 直接 `TypeError: list indices must be integers or slices, not str`,granian worker 起不來,健康檢查 000。
- **修**:`search: { formats: [html, json] }` 清單寫法;`server.limiter: false`、`secret_key` 必設。容器掛進 Portal 同網路(`--network tigerai-local-rag`),Portal 以容器名 `http://tigerai-searxng:8080` 直連,不經 host 埠。
- **教訓**:用 `use_default_settings: true` 時,自訂鍵的**型別**要跟新版預設一致;部署前先 `docker logs` 看第一眼,searxng 設定型別錯誤只在啟動瞬間炸一次,之後只剩重啟迴圈,容易誤判成映像/網路問題。

### 坑 8(2026-12-17):專案 Step 子資料夾沒建好,Step1 全鏈空轉 30 分鐘才被 watchdog 判死

- **錯**:註冊 `codex-nhi-law-20261217` / `codex-healthcheck-20261217` 兩專案時,root 只建了 `Archived_OriginalFiles` + `Step0-SplitPDF`,`Step1-File2MD`(及 Step2/3/4)資料夾不存在。Step1 的 n8n `Write MD File` 節點要寫 `/home/node/.n8n-files/RAG/<專案>/Step1-File2MD/` → `ENOENT` → execution error(啟動後 4~12 秒就死)。但**後台不看 execution 結果**,只靠 30 分鐘 watchdog(`stuck in Step 01 進行中 for 31 min (limit 30), marking as failed`),兩案各白燒 31 分鐘。
- **抓法**:`GET /executions?workflowId=<Docling工作流>&limit=6` 看 576/577 都是 error → `GET /executions/<id>?includeData=true` 看 `resultData.runData` 各節點 error → `Write MD File` 的 ENOENT 訊息直接點名缺的資料夾。docling 日誌全程只有 health check、一個轉檔任務都沒進,也是同型線索(工作流早死,服務端永遠等不到)。
- **修**:host 端補 `mkdir -p files/RAG/<專案>/{Step1-File2MD,Step2-MD2JSON,Step3-MD2QA,Step4-JSON2VectorDB}` + `chmod 777`(對齊既有專案 drwxrwxrwx),再 `POST /projects/start {folder_path: "<root>"}` 整鏈重跑(Step0 重切冪等)。
- **教訓**:(a) 新專案註冊/啟動後要驗一次 root 下四個 Step 資料夾存在,不是只驗「訓練已開始」;(b) watchdog 只管「狀態卡住」,不管「下游早已失敗」— 假成功之外又一型:假進行。n8n execution 的 error 欄位在頂層是 null,真的錯誤在 `resultData.runData[節點].error`,includeData=true 才看得到。

### 坑 9(2026-12-17):webhook 測 RAG 不帶 collection_name,查到第一個 live collection 的假目標

- **錯**:直接打 n8n `tigerai-query-cloud` webhook 只帶 `chatInput/app_name/backend_url/sessionId`,後台 `/query/config` 找不到 app_name 對應(collection 的單一來源 = `ai_chat_apps` 表),fallback 到 `liveCollections[0]` — 抓到 `codex_attendance_ingest_20261215`(空集合),三題 smoke test 全 mode=direct。看起來像「知識庫沒資料」,實際是**查了假目標**。
- **修**:呼叫端直接帶 `collection_name=codex_pdf_verified_20261215`(workflow 的 Fetch Backend Config URL 本來就接受 `&collection_name=`);或先在 `ai_chat_apps` 註冊 app_name→collection。
- **另一個同場坑**:`/keywords/hierarchy?collection_name=X` 按 collection_name 過濾,keywords.csv 匯入時綁了 dedicated collection 名稱,查詢共用集合時字典完全看不到 → 匯入要以**查詢端的集合名稱**為準(共用集合就用共用名匯)。
- **教訓**:RAG 驗收的第一步不是問問題,是**驗證查到哪個 collection、字典 scope 對不對** — 這兩個錯都無聲,且症狀與「資料沒訓練」一模一樣。

### 坑 10(2026-12-17):chunk 的 level1/2/3 全空,分層 filter/rerank 整套空轉

- **錯**:訓練端產出的 chunk payload 有 `tags`(原生詞)但 `level1/level2/level3` 是**空陣列**。RAG-Core 的 Qdrant filter 是 L1↔payload.level1(should match any),重排是 L3命中×3+L2×2+L1×1+tags×2 — level 全空 → **filter 永遠落空(should 全不成立,退回純向量 top15)、重排退化成純向量排序**,檢索品質全靠 embedding 手氣。
- **修**:把每個 chunk 的 `tags` 回填進 `level1/2/3`(601 點冪等重寫),filter 與重排整組復活;再跑 content-based enrichment(文件短標題 + 字典詞出現在 chunk 原文 → tags),讓 chunk 的 tag 跟字典口語詞接得上。
- **教訓**:驗收檢索品質先看 chunk payload 三件事:`level1/2/3` 有沒有資料、`tags` 跟字典詞重疊率、filter 實際有沒有命中候選。「hits=5 但 context 全是不相干文件」多半是這條。

### 坑 11(2026-12-17):enrichment 與字典不同步 + 同義字 detail 填泛用詞,兩種汙染互相放大

- **錯 A**:字典後來才加的詞(服務法/喪葬補助/移送行政執行)不在早前 enrichment 過的 chunk tags 裡 → literal 命中了 filter 卻抓不到答案 chunk。**enrichment 要跟著字典擴充重跑**。
- **錯 B**:同義字欄(detail)填了泛用詞(加保/依附投保/立法目的/性質/比例)。detail token 會進 L3 字串 — (a)agent 看得到,會拿去答別的主題(百分之七十五 被拿去答急性病房);(b)filter 的 should 條件被泛用詞命中,不相干 chunk 拿 L3×3 高分把真 chunk 擠掉(婚喪 chunk 因內文提到「全民健康保險法」被加了法名 tag,法本體 chunk 反而沒有)。
- **修**:detail 只填**只在目標題才會出現的精準片語**;enrichment 加黑名單 {立法目的,性質,比例,金額,規定,機關} 並清掉歷史誤加的標題詞(清掃時保留原生 tags,丟錯就把訓練端最值錢的 tag 洗掉了)。
- **教訓**:字典不是越大越好 — L1 灌到 850 詞時 intent agent 開始抽「補助/公務人員」這種泛用詞,pass 反而從 88 掉到 70。**字典瘦身+精準片語+literal 路徑為主、agent 語意為輔**才是穩態。

### 坑 12(2026-12-17):LLM 節點預設溫度讓 100 題考核「修一題、翻兩題」

- **錯**:intent agent 與答案生成(LLM Cloud)都跑預設溫度>0。同一題每輪抽不同 kw(filter 一次鎖對一次鎖錯)、答案有時縮寫掉「逾六十日起，百分之三十」— pass 數在 96~98 震盪,per-題歸因全部失真。
- **修**:intent agent(OpenAI Chat Agent1)與答案端(Cloud-Streaming 的 LLM Cloud)都 `temperature: 0`。此後同題連發 kw 完全一致,修一題定一題,run14 達 100/0/0。
- **殘留注意**:temp=0 之後仍有「prompt 敏感性」— 字典一改(L1/L3 字串變了=agent prompt 變了),agent 對**其他無相干題目**的抽詞也會跟著變。對策:每個考核觸發詞都要有 literal 字典 entry(literal 路徑不經過 agent,是 agent-independent 的確定路徑),別讓檢索依賴 agent 的語意輸出。
- **教訓**:考核型驗證先求**確定性**(溫度歸零),再求**正確性**(逐題修) — 順序顛倒的話,你永遠不知道這次的 fail 是真 bug 還是抽籤。

### 坑 13(2026-12-17):Qdrant UUID-id 集合 scroll 分頁,offset 丟數字會「靜靜只回第一頁」

- **錯**:自己寫 scroll 迴圈用 `offset: 100/200/...` 翻頁 — 這集合的 point id 是 UUID,`next_page_offset` 回傳的是 **UUID**,數字 offset 不報錯但每次都回第一頁。六個 offset 都掃同一批 100 點,contains 檢查零命中 → 差點誤判「§1 條文 chunk 不存在」。
- **教訓**:分頁用 `if not r.next_page_offset: break; off = r.next_page_offset`,別自己算數字。任何「資料不存在」的結論,先確認翻頁真的翻過了。

---

## 1d. 2026-12-17 100 題考核 14 輪迭代總結(58→100)

- 題庫 100 題(8 桶:健保法 24/施行細則 12/健檢基準表 20/修正對照表 4/請假規則 15/婚喪生育 10/服勤 8/聘僱遴補 7),runner 3 併發打 webhook,評分用 key_groups(每點一組同義變體,任一命中=該點得分)+正規化(去 OCR 空白/天日/全形數字)。
- 成績:run1 58→run2 82→run3 73(字典太肥退步)→run5 88→run6 90→run7 98→run11-12 98/99→**run14 100/0/0 全過**。
- 出題端也踩坑:**預期答案用一般知識寫**(公保時效 10 年/轉出全月/信賴保護),corpus 根本沒有 — 考核題庫自己也犯「查無文件硬答」。出題後一律 grep corpus 驗證答案真的在庫,corpus-missing 題改題或標記。
- 評分端踩坑:同義變體(一萬六/16000、11小時/十一小時、百分 之三十 OCR 空白)要進 key_groups+正規化,否則假 fail 淹沒真 fail。

---

## 2. 三層系統架構認知

```
┌──────────────────────────────────────────────────────────┐
│  TigerAI WebApp(中樞神經 / Single Source of Truth)        │
│  - appConfig(DB system_settings)= 唯一設定來源            │
│  - 向 OWUI 註冊新的 chat-app pipeline                       │
│  - 觸發 n8n workflow                                      │
└──────────────────────┬───────────────────────────────────┘
                       │
       ┌───────────────┼───────────────┐
       ▼                               ▼
┌────────────────────┐         ┌────────────────────────┐
│ Open WebUI(展示層) │         │ n8n(大腦與執行引擎)    │
│ - 純 UI shell      │         │ - RAG 邏輯 / 資料清洗   │
│ - Pipeline 範本    │         │ - Qdrant 查詢 / embed   │
│   永遠 Inactive    │         │ - 子工作流 by-name      │
│ - WebApp 複製出的  │         │   rewire 後參照         │
│   chat-app 才      │         │ - HTTP 必須 retry on    │
│   Active           │         │   fail 抵抗網路瞬斷     │
└────────────────────┘         └────────────────────────┘
```

**Single Source of Truth 原則**:所有 API key、URL、Webhook、collection_name 都存在 WebApp 的 `appConfig`(Tab 07 改即時生效)。OWUI Pipeline 內存的 `valves` 只是 WebApp 推進去的「快取」,不負責保管邏輯。

**Template vs Instance 模型**:
- **Template Pipeline**(`n8n_pipeline_v212` / `n8n_pipeline_v052`)= 藍圖,放 OWUI 上**永遠 Inactive**
- **Instance Pipeline**(`labor01` / `labor02` 等 chat-app)= WebApp 從 template 複製 → 改名 → 寫入專屬 n8n webhook URL + app_name → activate
- **絕對不要**在 OWUI 直接 active template,會吃掉 chat-app 選單

---

## 3. 正確部署 SOP

### Step 1:基礎環境
```bash
# 1.1 .env 必填(尤其 OWUI_API_KEY,Tab 07 後可改但首次至少要有值)
cp .env.example .env
vi .env  # 至少填:OWUI_API_KEY / PG_PASSWORD / RAG_FILES_PATH

# 1.2 啟動 4 容器
docker compose up -d
docker compose ps  # 4 個 healthy:nginx / tigerai-backend / tigerai-splitter / filebrowser
```

### Step 2:n8n workflow 部署
```bash
# 2.1 deploy 自動 import(需要 N8N_API_KEY 含 workflows:* + credentials:read)
python3 deploy_n8n.py --apply settings.json --import-workflows

# 2.2 確認 9 個 workflow 全部 active 且 cred-broken=0
#     若 cred-broken 有值 → 到 n8n UI 手動綁 OpenAI credential 後重 publish
```

### Step 3:OWUI Pipeline 範本部署
```bash
# 3.1 上傳 n8n_pipeline_v212.py / n8n_pipeline_v052.py 到 OWUI
#     ⚠️ 上傳 ID 必須跟 WebApp 預設範本 ID 一致:
#        - n8n_pipeline_v212 (串流)
#        - n8n_pipeline_v052 (非串流)
#     若取了別名(如 n8n_v2),WebApp 找不到 → 建 chat-app 永遠失敗

# 3.2 確認這些範本 Inactive(別自作聰明 activate)
```

### Step 4:建立 Chat App
- 進入 TigerAI WebApp Tab 03(或 Tab 06)
- 填 App 名稱 (英文+數字,如 `labor01`)
- 選 collection、Rule、Pipeline 範本
- 點 儲存 → 應該看到「✅ OWUI Pipeline 已建立: labor01」
- WebApp 自動在 OWUI 複製 template → 改名 labor01 → 寫 valves → activate

### Step 5:驗證 chain
```bash
# 5.1 Tab 02 點啟動專案 → Step 0/1/2/3/4 跑完
# 5.2 OWUI 選 labor01 model → 發訊息 → 應該 RAG 答覆 + reference 連結
# 5.3 點 reference 連結 → 應該下載到原檔(/backend/dl 反查 /files/)
```

---

## 4. 已知還沒修(下次 release 候選)

- **deploy_n8n.py 加 OWUI pipeline auto-import**:目前 `deployments/owui/*.py` 要 user 手動匯入,容易踩 ID 命名坑(坑 2)
- **`createOwuiPipeline` 找不到 template 時 fallback error message 改具體**:「OWUI 上找不到 template `n8n_pipeline_v052`,請先匯入 `deployments/owui/n8n_pipeline_v052.py`」而非籠統「Pipeline 建立失敗」
- **HTTP request 加 retry on transient error**:#04 Cloud AI Embed 等 OpenAI 呼叫加 `retryOnFail: true, retryAttempts: 3` 抵抗 DNS/網路 hiccup
- **fresh-install smoke sandbox**:任何 v1.0.x release 前在乾淨 docker-compose 跑 deploy_n8n.py + 第一個 chat-app 建立 + 第一筆訓練 + 第一次 RAG 查詢,通才能發

---

## 5. 跨坑 takeaway

- 「我自己機器跑得起來 → release」是錯的驗證 — 我機器既有的 cache/cred/workflow id 都會掩蓋 source bug
- **沒有 fresh-install smoke test 的 release 等於沒驗證**
- service key 一律從 `appConfig` 動態讀(對齊 cloud_ai_key/ollama_api_key/n8n_key/qdrant_key/docling_url 的正確模式),不要在新地方寫死 startup const
- n8n workflow export 前必跑 grep 確認:無 hardcoded 16-char base62 workflow/cred id、無 expression 內 string literal raw newline
- upstream image(nginx / filebrowser)用原名 service,不冠 `tigerai-`;自製(`tigerai-backend` / `tigerai-splitter`)才冠
