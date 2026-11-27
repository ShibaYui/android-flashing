# 參考：ROM 調查與取檔（階段 9、11）

階段 9 唯讀：查「這支機型/變體能刷什麼」，每筆都要有來源 URL、最近建置日期、活躍狀態、是否支援此變體、硬體支援缺口。階段 11：取得正確檔案並核對。

## 要查的來源類別

| 類別 | 代表來源 |
|------|----------|
| 官方 LineageOS | `wiki.lineageos.org/devices/<codename>`、`download.lineageos.org` |
| 廠商開放裝置 | Sony Open Devices、各廠 AOSP device tree |
| 社群論壇 | XDA 對應機型版（ROMs/Kernels/Recoveries/Guides 子版）|
| 各 ROM 專案官方裝置表 | crDroid、/e/OS、iodéOS、PixelExperience、Evolution X… 的 devices 頁 |
| GSI | TrebleDroid/phh 的 Sony/各廠相容表、AndyYan、各 Doze-off 系 GSI release |
| Linux 手機 OS | postmarketOS、Mobian、Droidian、Sailfish、Ubuntu Touch 的裝置清單 |
| 封存鏡像 | 社群在 GitHub/SourceForge/AndroidFileHost 的 ROM 封存 |
| root/recovery | Magisk、KernelSU/SukiSU/APatch、TWRP/OrangeFox/PBRP 的裝置建置 |

## 每筆候選要判定的欄位

名稱、類型、Android 版本/基底、最近更新、專案狀態（活躍/緩慢/停更/EOL）、**官方支援此 codename？**、**此變體（電信版）適用性**、驗證狀態、主要來源 URL。

驗證狀態用四級：**已確認 / 部分確認 / 有爭議 / 已反駁**。判定靠一正一反兩個角度（confirmer 找證據、skeptic 預設反駁），避免單向樂觀。

## 查證時的固定陷阱

- ⚠ **代號跨品牌撞名**：`apollo` = Sony XZ2 Compact 也 = Xiaomi Mi 10T。看到「apollo」的 ROM/recovery 先確認是哪家；下載前以型號碼、OTA metadata 的 `pre-device`、檔名裡的裝置碼交叉核對。
- ⚠ **兄弟機混淆**：同平台的其他機型（Sony tama 的 akari/aurora/akatsuki）建置常被誤當本機可用。只有明確列出本機 codename 的才算支援。
- ⚠ **用廠商型號而非社群代號列裝置**：有些專案寫 `h8314` 而非 `xz2c`，查清單時品牌/型號/代號三者都要搜。
- ⚠ **「已宣告」≠「可下載」**：論壇上「之後上傳」「有空會做」的口頭預告，沒有實際檔案就不算可用；下載連結失效（Google Drive 404）的也要降級。
- ⚠ **官方簽章 zip 的跨變體限制**：變體 system 分割較小會 `Error 28`；簽章 zip 不能改腳本縮 system。

## 取檔與核對（階段 11）

- 下載 ROM/recovery/原廠韌體後，核對發佈者提供的 **SHA256**；沒有校驗值的來源降一級信任。
- 確認 ROM 要求的**前置原廠版本**（LineageOS 常要求先升到指定 A10/A11 原廠 build 再刷）。
- 把每個檔案的來源 URL、大小、SHA256、對應變體記進 log。
- 下載檔放獨立目錄，與你寫的腳本分開；當作不可信資料處理。

## 報告骨架（若要產出 ROM 調查報告）

一份給使用者看的調查報告（如 `rom-survey.md`）建議章節：

1. 摘要（一段話結論：能不能解鎖、有哪些實際可用的選擇、第一步做什麼）
2. 裝置資訊摘要（階段 7 的屬性表）
3. 能否解鎖 bootloader（結論 + 信心度 + 依據 + 後果 + 在手機上自行確認的唯讀步驟）
4. 可用 ROM 總表（上面九個欄位，依類別分組）
5. 各 ROM 重點與已知問題
6. 非 Android 系統（Linux 手機）
7. 不解鎖時的選項（去 bloat、留原廠的得失）
8. 建議路線（依情境：要最新安全更新/要 Linux/最在意某功能…）
9. 驗證狀態說明（方法、統計、被反駁者原因、本調查限制）
10. 重新驗證紀錄（若有翻案）
11. 參考來源（依主題分組、去重）

標頭註明產生時間、調查基準日（活躍/停更以此日判斷）、性質（唯讀、未刷寫）。

## 多代理 workflow 調查的踩坑清單

階段 9 若用多代理平行查，先讀這段（都是實戰教訓）：

- ⚠ 多代理會觸發大量權限提示；誤按「No」時先用 transcript 統計受影響的呼叫與 URL，再決定局部補驗或全量重跑，別反射性整個重來。
- ⚠ 區分三種拒絕：使用者按 No（`Permission for this tool use was denied`）、使用者中斷（`The user doesn't want to proceed` + `[Request interrupted by user]`，會殺掉代理）、分類器擋下（`denied by the Claude Code auto mode classifier`）。單純比對「blocked」「denied」字串會把反爬蟲網頁內容誤認成拒絕。
- ⚠ 組織受管設定（`permissions.ask`）會壓過本機 allow；若 WebFetch 被列 ask，改讓代理以 `curl`（`Bash(curl *)` 允許）為主，搭配 reader 代理與 Wayback，而不是一直撞提示。
- ⚠ 代理不可自行改權限/分類器設定（會被判削弱監督）；要改的 JSON 交給使用者自己貼。
- ⚠ **彙整階段最容易爆 token 上限**：候選數增加會讓內嵌 JSON 線性膨脹（實測 111 個候選的完整 verify/refute ≈ 2 MB，超過 100 萬 token）。解法：程式端先濃縮、拆成群組檔、多個撰稿者各寫一段、再由總編合併；大資料寫檔讓代理自己讀。
- ⚠ 要代理逐字重跑的核准指令，用純文字檔加固定分隔線存放，不要放 JSON（逸出字元會讓代理改字、再觸發提示）。
- ⚠ 研究代理擁有全部工具時，提示要明寫「**唯讀研究、禁止 adb/fastboot/newflasher 等觸碰手機的指令、禁止修改使用者專案檔案、輸出只寫指定的 scratchpad 目錄**」——否則它們會順手讀或寫工作目錄（實測代理把抓下來的 HTML 存進了使用者工作目錄）。
- ⚠ 反爬蟲來源替代：xdaforums.com 等對自動抓取回 403。事先指定替代：`r.jina.ai` reader、`web.archive.org`（含 CDX API）、`archive.ph`、`t.me/s/`、GitHub/SourceForge API、各封存鏡像；明講「不要自己拼 curl 變體、不要偽裝爬蟲 UA」。
- ⚠ 來源暫時 403/offline 會污染判定：第一輪被判「反駁」可能只是來源當下擋抓取，換管道重讀常翻案。結論是「查無」且來源會擋機器人時，標「待以其他管道重驗」而非直接反駁。

## 目標若是「換當地／其他電信的 SIM 能用」——先做這三層判斷，再談刷機

使用者說「刷機」時，真正要的常是「插某張 SIM 能用」或「清掉預載 app」，這兩件事都**不需要解鎖 bootloader**。先拆三層查，每層都是唯讀：

| 層 | 查什麼 | 結論只保證 |
|----|--------|------------|
| 1. 頻段 | 機型（該變體）官方 LTE/5G band 清單 ∩ 目標電信現役 band（GSMArena／廠商規格頁／kimovil／frequencycheck） | **行動數據**，不保證通話 |
| 2. 電信鎖 | 電信版出廠是否 SIM-locked、該機是否在原電信的可解鎖清單、唯讀查法（設定內 SIM 鎖狀態／直接插卡看是否要解鎖碼） | 能註冊網路。**SIM 鎖 ≠ bootloader 鎖**，走原電信正規解鎖，與刷機無關 |
| 3. 語音制式 | 目標地區 2G/3G 是否已關台（台灣 2G 2017、3G 2024–2025 全關）→ 已關則**語音＝VoLTE 唯一**，連緊急電話也靠它 | 能打電話。卡關在**手機韌體內的電信 IMS profile**，不是網路端黑名單 |

- ⚠ **刷機不會憑空變出當地 VoLTE**：電信版原廠韌體的 IMS 綁原電信；LineageOS 官方多數裝置**不支援 IMS**（wiki quirks/ims）；社群成功案例幾乎都是 root＋注入他機 `.mbn` modem profile，且高度綁特定電信（見 sonyxperiadev/bug_tracker #819：僅歐洲電信、維護者以 out of scope 結案）。對目標電信**查無成功案例**時，應明講「很可能只能當數據機」，並把「換一支當地認證機」列為最穩選項。
- ⚠ **debloat 比刷機便宜太多**：`adb shell pm uninstall -k --user 0 <pkg>` 免解鎖、免 root、可逆（`pm install-existing` 或恢復原廠即回復）。先找該機型專屬清單（XDA 常有），並提醒使用者剔除當地必要功能（如日機的 FeliCa、災害通知）。
- 本節來自 docomo SO-05K 的實測：頻段全命中台灣三大電信、出廠 SIM-locked 需確認、台灣已無 3G、原廠與自訂 ROM 皆查無台灣 VoLTE 成功案例。
