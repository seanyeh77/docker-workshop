# Docker Workshop：大綱

由既有的 70 張投影片整理而成，記錄每張現在的動畫與步數。之後要增刪或調整順序，先改這份再改簡報。

- 一列是一張投影片。動畫欄寫 `animated` 或 `static: 理由`，步數是點擊次數（static 寫 0）。
- 標題欄與投影片相同；提問頁、名詞定義頁與重複的標題另寫簡稱，方便辨識。
- 檢查（`scripts/` 在 slidev-decks skill 的目錄裡）：`uv run --no-project python scripts/new_deck.py --check OUTLINE-docker-workshop.md`

| # | 標題 | 聽眾此時的問題 | 首次出現的名詞（全名） | 動畫（animated / static: 理由） | 步數（clicks） | 多步驟分析 | 元件 | 資料來源 |
| --- | --- | --- | --- | --- | ---: | --- | --- | --- |
| 1 | Docker Workshop | 這場要學什麼？ | Docker | static: 封面只有標題與一句副標 | 0 |  | cover |  |
| 2 | 學習目標 | 結束時會做到什麼？ | Image、Container、Registry、Dockerfile、docker compose | static: 四項目標合起來是一條從封裝到部署的路線，需一次看到終點 | 0 |  | objectives |  |
| 3 | Q1 隨 git clone 取得的內容 | clone 之後就有完整的專案了嗎？ | commit、repository（聽眾已知） | animated | 1 |  | quiz |  |
| 4 | Intro to Docker | Docker 是什麼？ |  | static: 章節頁，三個小節標題一眼可讀，先看到整章範圍 | 0 |  | section |  |
| 5 | 同一份程式在不同電腦上的執行結果 | 為什麼在別人的電腦上跑不起來？ |  | animated | 4 | 對話一來一往，順序就是重點，逐句出現；第 4 次點擊沒有新內容（沿用現況） | ChatBubbles | 示意 |
| 6 | Docker 要解決的三個問題 | Docker 解決哪些問題？ |  | animated | 2 | 三個問題各自獨立，一次看一個，索引保留全貌 | focus | 示意 |
| 7 | git 管理程式碼，不管理執行環境 | 有 git 還不夠嗎？ | 執行環境 | static: 一句結論加一句說明，拆開後兩句都不完整 | 0 |  | statement |  |
| 8 | Docker 的核心元件 | Docker 由哪些東西組成？ | Image（封裝好的環境）、Container（執行實體）、Registry（Image 儲存庫）、Docker Hub | animated | 3 | 三個不同的名詞，每步搭配一則右側筆記 | deflist、Note |  |
| 9 | 名詞定義：Image | Image 的內容是什麼？ | Layer（Image 的一層） | static: Layer 堆疊的定義與 Ubuntu、Node、應用程式的例子互相對照，需同時看到 | 0 |  | definition |  |
| 10 | 名詞定義：Container | Container 之間會互相影響嗎？ |  | static: 「彼此獨立」的定義與 3 個 Container 的例子互相對照，需同時看到 | 0 |  | definition |  |
| 11 | Container 的生命週期 | Container 從哪裡來，最後到哪裡？ | pull、run、stop、rm | animated | 4 | 四個指令是先後不同的動作，依發生順序建出 | Lifecycle | 示意 |
| 12 | VM 與 Container 的差異 | Container 跟虛擬機有什麼不同？ | VM（Virtual Machine）、Hypervisor、Guest OS、Docker Engine、kernel | animated | 3 | 先共同底層，再 VM，再 Container，最後標出 Guest OS 的差異，順序即論證 | StackCompare | 示意 |
| 13 | Q2 Container 使用的 kernel | Container 裡的 kernel 是誰的？ |  | animated | 1 |  | quiz |  |
| 14 | Set up Docker | 怎麼開始用？ |  | static: 章節頁，三個小節標題一眼可讀，先看到整章範圍 | 0 |  | section |  |
| 15 | 執行第一個 Container | 環境能用了嗎？ | -L（連接埠轉送）、hello-world | animated | 3 | 連線、看版本、執行是三個不同的動作，觀眾逐一照打 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 16 | 驗證 Q2：Container 使用的 kernel | Q2 的答案怎麼驗證？ | uname -r、ubuntu、alpine | animated | 3 | 先印主機版本，再逐一比對兩個 Container | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 17 | Building Images | 怎麼做出自己的 Image？ |  | static: 章節頁，四個小節標題一眼可讀，先看到整章範圍 | 0 |  | section |  |
| 18 | 建立 Image 的兩種方式 | 有哪些做法？ | docker container commit、docker build | animated | 1 |  | focus |  |
| 19 | 以 commit 建立 Image 的流程 | commit 的做法要做哪些事？ | apk（Alpine 套件管理工具）、node-base | animated | 3 | 四個步驟各有一個指令，依操作順序 | focus |  |
| 20 | Q3 commit 對原本 Image 的影響 | commit 會改到原本的 alpine 嗎？ |  | animated | 1 |  | quiz |  |
| 21 | 實作：建立 node-base | 實際要打哪些指令？ | -it | animated | 5 | 五個指令依序照打，提示字元隨進出 Container 改變 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 22 | 名稱已被使用：重新進入原本的 Container | 再執行一次為什麼會出錯？ | docker start -ai | animated | 4 | 先看到錯誤，再進入、確認、離開 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 23 | 名稱已被使用：刪除後重新建立 | 想從頭來過該怎麼做？ | docker rm -f | animated | 3 | 錯誤、刪除、重建三個動作有先後 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 24 | 驗證 Q3：commit 不會修改原本的 Image | Q3 的答案怎麼驗證？ | which | animated | 2 | 先看 alpine 沒有輸出，再與 node-base 對照 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 25 | 同一 Image 的獨立 Container | 兩個 Container 會共用檔案嗎？ |  | animated | 2 | 先啟動 A 與 B，再只在 A 建立檔案，對照 B 仍為空 | ContainerStory | 示意 |
| 26 | 目前的 Image 與 Container（node-base） | 到目前為止有哪些東西？ |  | static: 回顧地圖，只有 alpine、base-container、node-base 三個已做過的方塊 | 0 |  | ImageMap | 示意 |
| 27 | 查看 node-base 的 Layer | commit 新增了什麼？ | docker image history | animated | 1 |  | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 28 | 重複 commit 與未命名的 Image | 同一個名稱再 commit 一次會怎樣？ | docker image prune、untagged | animated | 3 | 產生、列出、清除是因果相連的三步 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 29 | 實作：建立 sample-app | 怎麼把程式放進 Image？ | CMD | animated | 6 | 六個不同的指令依序照打，最後一步才驗證結果 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 30 | commit 指令的參數 | -c 與 -m 是什麼？ |  | animated | 4 | 每步說明指令中一個不同的參數 | AnnotatedCommand |  |
| 31 | 目前的 Image 與 Container（sample-app） | sample-app 從哪裡來？ |  | static: 沿用前一張地圖，新增的 app-container 與 sample-app 以框線標出，一眼可辨 | 0 |  | ImageMap | 示意 |
| 32 | commit 無法記錄建立過程 | commit 的做法有什麼缺點？ |  | static: 一句結論加一句說明，帶出 Dockerfile，沒有可拆的步驟 | 0 |  | statement |  |
| 33 | 實作：下載範例專案 | 接下來用哪個專案？ | git clone -b | animated | 3 | 下載、進入目錄、刪除舊檔依序照打 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 34 | 撰寫 Dockerfile | Dockerfile 怎麼寫？ | FROM、WORKDIR、COPY、RUN | animated | 4 | 每行是一個不同的指令，逐行加入並在右側說明 | Magic Move、Note |  |
| 35 | Dockerfile 與 Image Layer | 每一行對應到什麼？ |  | static: 五行指令與五個 Layer 一對一，需左右同時對照；各行已在前一張逐行說明 | 0 |  | LayerDiagram | 既有終端機輸出（沿用，未重跑） |
| 36 | commit 與 Dockerfile 的 Layer 比較 | 兩種做法的紀錄差在哪裡？ |  | animated | 2 | 先看 commit 的紀錄，再與 Dockerfile 的紀錄對照 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 37 | 常見錯誤：找不到 Dockerfile | build 為什麼失敗？ | docker build . | animated | 4 | 離開目錄、出錯、回到目錄、成功，順序就是原因 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 38 | 以 Tag 命名 Image | 怎麼替 Image 取名？ | Tag、latest | animated | 2 | 先命名，再列出確認 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 39 | Docker 與 git 的對應 | 這些指令跟熟悉的 git 有什麼關係？ | docker tag | animated | 4 | 每列是不同的操作，先看左側項目名稱再揭曉兩邊的指令 | compare |  |
| 40 | 目前的 Image 與 Container（my-image） | Dockerfile 的做法在地圖的哪裡？ |  | static: 上方是已看過的地圖，新增的只有 node:22-alpine 到 my-image 一條路徑 | 0 |  | ImageMap | 示意 |
| 41 | Building Images 重點整理 | 這一章要記得什麼？ |  | static: 五格都是本章已做過的指令，作為一頁總覽 | 0 |  | bento、Tile |  |
| 42 | 休息 | 何時繼續？ | docker restart | animated | 1 |  | TerminalTyping | 示意 |
| 43 | Running Containers | 怎麼讓 Container 當成服務執行？ |  | static: 章節頁，四個小節標題一眼可讀，先看到整章範圍 | 0 |  | section |  |
| 44 | 背景執行 Container | 怎麼讓它在背景執行？ | -d、docker ps | animated | 2 | 先啟動，再列出確認 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 45 | 停止、重啟與刪除 Container | 啟動之後怎麼管理？ | docker stop | animated | 3 | 四個指令各自獨立，一次看一個 | focus |  |
| 46 | 常見錯誤：Container 名稱衝突 | 同樣的指令為什麼不能再打一次？ |  | animated | 3 | 錯誤、刪除、重新執行三個動作有先後 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 47 | 以 prune 清除已停止的 Container | 舊的 Container 怎麼一次清掉？ | docker container prune | animated | 3 | 清除前、清除、清除後對照 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 48 | 環境變數 | 怎麼把設定傳進去？ | -e、.env、--env-file、postgres | animated | 4 | 先用 -e，再建立 .env、檢查內容、改用 --env-file | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 49 | Container 無法從外部連線 | 為什麼瀏覽器連不到？ |  | animated | 2 | 一問一答的對話，停頓就是重點 | ChatBubbles | 示意 |
| 50 | Port Mapping | Port 怎麼對應？ | Port Mapping | animated | 1 |  | PortMap | 示意 |
| 51 | 實作：Port Mapping | -p 怎麼寫？ | -p | animated | 5 | 先看隨機 Port 的結果，再刪除並固定為 3000 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 52 | 檢查點：todo app 可以連線 | 怎樣算成功？ |  | static: 一個瀏覽器畫面加一句判斷標準，供觀眾與自己的畫面比對 | 0 |  | BrowserMock | 示意 |
| 53 | 常見錯誤：Port 已被占用 | 再開一個為什麼失敗？ |  | animated | 2 | 先看到錯誤，再清除失敗的 Container | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 54 | 實作：新增 3 筆待辦事項 | 接下來要做什麼？ |  | static: 一個畫面加一句操作說明，三筆內容只是例子 | 0 |  | BrowserMock | 示意 |
| 55 | Q4 刪除 Container 後的資料 | 剛才新增的資料會留著嗎？ |  | animated | 1 |  | quiz |  |
| 56 | 刪除 Container 後的資料 | Q4 的答案怎麼驗證？ |  | animated | 2 | 先刪除，再重新啟動並回到瀏覽器查看 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 57 | 以 Volume 保存資料 | 資料要放在哪裡才不會消失？ | mount | animated | 3 | 消失、掛載 Volume、重建後仍在，依因果順序 | ContainerStory | 示意 |
| 58 | 名詞定義：Volume | Volume 是什麼？ | Volume | static: 定義與飯店寄放行李的類比互相對照，需同時看到 | 0 |  | definition |  |
| 59 | 實作：掛載 Volume | 指令怎麼打？ | docker volume create、-v | animated | 3 | 建立 Volume、刪除舊的、掛載啟動依序照打 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 60 | 檢查點：資料在重建後保留 | 怎樣算成功？ |  | static: 一個瀏覽器畫面加一句判斷標準，供觀眾與自己的畫面比對 | 0 |  | BrowserMock | 示意 |
| 61 | docker run 參數總覽 | 這一長串指令各是什麼意思？ |  | animated | 5 | 每步說明一個不同的參數 | AnnotatedCommand |  |
| 62 | Docker Compose | 每次都要打這麼長的指令嗎？ |  | static: 章節頁，三個小節標題一眼可讀，先看到整章範圍 | 0 |  | section |  |
| 63 | 從 docker run 到 compose.yaml | 怎麼不用每次重打？ | compose.yaml、services | animated | 4 | 指令逐步變長，最後改寫成檔案，變化過程就是重點 | Magic Move、Note |  |
| 64 | docker run 參數與 Compose 欄位 | 每個參數對應到哪個欄位？ | environment | animated | 5 | 每列是不同的參數，先看左側項目名稱再揭曉兩邊寫法 | compare |  |
| 65 | 實作：docker compose up | 怎麼啟動？ | docker compose up | animated | 2 | 先刪除舊的 Container 避免衝突，再啟動 | TerminalTyping | 既有終端機輸出（沿用，未重跑） |
| 66 | 檢查點：Compose 啟動完成 | 怎樣算成功？ |  | static: 一個瀏覽器畫面加一句原因，供觀眾與自己的畫面比對 | 0 |  | BrowserMock | 示意 |
| 67 | 重點整理 | 整場要記得什麼？ |  | static: 六格名詞與類比都已學過，並列才看得出彼此關係 | 0 |  | bento、Tile |  |
| 68 | 環境可以跟著程式一起交付 | 學會這些有什麼用？ |  | static: 一句結論加一句說明，回應 Q1，沒有可拆的步驟 | 0 |  | statement |  |
| 69 | 指令總表 | 之後要查指令時看哪裡？ |  | static: 十二個已用過的指令，供事後查閱，需一次看到全部 | 0 |  | reference |  |
| 70 | Q&A | 還有問題嗎？ |  | static: 結尾頁，只列出五個已學過的關鍵字 | 0 |  | end |  |
