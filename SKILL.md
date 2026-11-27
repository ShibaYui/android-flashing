---
name: android-flashing
description: >-
  給裝置擁有者在自己的 Android 手機／平板上換系統（刷機）的通用流程 skill：從 host 端裝 adb/fastboot、判讀 USB 模式、唯讀盤點裝置屬性（型號／變體／bootloader 鎖定／AVB／Treble／A/B／分割）、判定能否解鎖 bootloader、調查有哪些非官方 ROM（LineageOS、SODP/AOSP、GSI、Linux 手機 OS）、到實際解鎖→刷 recovery→sideload/fastboot→刷後驗證，每一步都記進 process log。當使用者要在某支實機上裝自訂 ROM、root、換 recovery、上 GSI 或 Linux、查「這支手機能刷什麼」、或要把一次刷機過程整理成可重用流程時使用。預設唯讀、只研究不動手；任何會寫入手機或不可逆的步驟一律先讓使用者確認。只處理使用者本人擁有的裝置。
---

# Android 裝置刷機通用流程

這個 skill 把「在一支實體 Android 裝置上換系統」整理成固定階段、判讀表與安全閘門，讓每次刷機都可重複、可追溯。它是**裝置擁有者在自己手機上操作**的工程流程，不是繞過他人裝置鎖的工具。

## 三條鐵律（每次都適用）

1. **預設唯讀**：盤點、調查、查屬性都不改動手機。凡是會寫入手機、解鎖、格式化、刷寫的指令，**先停下來讓使用者確認**，並說清楚後果與回滾點。使用者說「先研究／先不執行」時，連在手機上啟動 app（如服務選單）都改成給手動步驟，不要 `adb shell am start` 代勞。
2. **全程記錄**：每一步的指令、輸出、判讀、決策、時間都追加到該刷機專案的 `process-log.md`（格式見 `references/process-log-template.md`）。這份 log 既是回滾依據，也是日後複用的素材。這一點是本流程存在的主因，不可省略。
3. **只碰使用者自己的裝置**：確認是使用者本人擁有的手機。不協助繞過他人裝置的鎖定、FRP、帳號鎖或螢幕鎖。合法的擁有者刷機（換 ROM、root、上 GSI）才是本 skill 範圍。

## 階段流程

照順序走；每個階段的詳細指令、判讀值在對應的 `references/` 檔裡。前七階段全是唯讀，可以放心做完再談動手。

| # | 階段 | 性質 | 參考檔 |
|---|------|------|--------|
| 1 | **Host 工具檢查**：`which adb fastboot`；缺就依 OS 安裝 | 唯讀 | `references/host-and-connection.md` |
| 2 | **USB 實體偵測**（不靠 adb）：macOS `ioreg`、Linux `lsusb`，判 vendor/product/介面 class | 唯讀 | `references/host-and-connection.md` |
| 3 | **判讀手機 USB 模式**：僅充電／MTP／ADB／fastboot／EDL | 唯讀 | `references/host-and-connection.md` |
| 4 | **使用者端前置**：開發者選項→USB 偵錯、OEM 解鎖開關、改檔案傳輸、允許 RSA 指紋（給手動步驟） | 使用者操作 | `references/host-and-connection.md` |
| 5 | **ADB 連線確認**：`adb devices -l` 須為 `device`，再 `getprop` sanity check | 唯讀 | `references/host-and-connection.md` |
| 6 | **健康檢查**：電量（門檻 ≥ 50%）、`/data` 空間、SD 卡、溫度 | 唯讀 | `references/device-inventory.md` |
| 7 | **裝置屬性盤點**：型號/變體/carrier、韌體與安全更新、bootloader 鎖定、AVB、Treble/VNDK、A/B 與 slot、first_api_level、動態分割 | 唯讀 | `references/device-inventory.md` |
| 8 | **解鎖可行性判定**：對照廠商政策與本機屬性，產出 can-unlock 結論 | 唯讀判斷 | `references/unlock-policy.md` |
| 9 | **ROM 調查**：官方＋非官方來源、支援此變體嗎、活躍度、硬體支援矩陣 | 唯讀 | `references/rom-research.md` |
| 10 | **備份**：手動 pull、APK 清單、關鍵分割（IMEI/EFS/persist/modem）、注意 TA/DRM 無法備份 | 讀取手機 | `references/process-log-template.md` |
| 11 | **取得正確檔案**：ROM/recovery/原廠韌體，核對 SHA256，必要時先升到指定原廠版本 | host 端 | `references/rom-research.md` |
| 12 | **執行刷機**：解鎖→刷 recovery→sideload/fastboot→格式化 data→開機 | ⚠ 寫入 | `references/unlock-policy.md` |
| 13 | **刷後驗證**：開機、SIM/通話/VoLTE、Wi-Fi、相機、指紋、NFC、GPS、Play Integrity、電池 | 讀取手機 | `references/device-inventory.md` |
| 14 | **收尾記錄**：結果、未解的問題、回滾方式寫進 process log | 記錄 | `references/process-log-template.md` |

階段 1–9 是「研究期」，純粹蒐集資訊與判斷，做完再把結論交給使用者決定要不要進階段 10 以後。多數使用者停在第 9 階段（知道能刷什麼、該怎麼刷）就夠了。

## 必停下來確認的閘門（階段 12 及其前置）

這些動作不可逆或有實質風險，**一定先向使用者說明後果、取得明確同意**再做，而且由使用者在手機上執行、或在清楚告知下逐步進行：

- **解鎖 bootloader**：幾乎所有裝置都會觸發 factory reset（資料全清）；Sony 類會抹除 TA 分割裡的 DRM 金鑰（相機降噪、Widevine L1→L3、無法復原）；Samsung 熔斷 Knox（保固與行動支付永久失效）；保固多半失效。
- **刷寫任何分割**（bootloader/recovery/boot/system/vendor/vbmeta）：刷錯檔案（錯變體、錯機型、錯 blob）可能永久變磚。動態分割要用 fastbootd，A/B 要注意 slot 與 copy-partitions。
- **格式化 / wipe data**：清空使用者資料；先確認備份已完成。
- **降級韌體**：許多機型會拒絕或變磚（anti-rollback），且電信客製版常無法跨刷原廠。

判斷「這個指令要不要停」的原則：**它會改變手機上的任何位元嗎？** 會，就停下來確認。只是讀取（getprop、dumpsys、df、pull、fastboot getvar）不用。

## 關鍵判斷捷徑

- **Android 的「OEM 解鎖」開關 ≠ 廠商允許解鎖**。`sys.oem_unlock_allowed=1` 只是開發者選項/FRP 層；真正的政策看廠商（Sony 服務選單的 Rooting status、Samsung 區域/KG、Xiaomi 帳號等待期、Google/Pixel 可直接解）。詳見 `references/unlock-policy.md`。
- **電信客製版（日本 SO-xxx/SOV-xx、美國 Verizon/AT&T 等）** 硬體可能與全球版相同，但韌體與解鎖政策不同，且常禁止官方解鎖。查資料要同時用當地語言來源。
- **裝置代號會跨品牌／跨機種撞名**（例：`apollo` 同時是 Sony Xperia XZ2 Compact 與 Xiaomi Mi 10T）。下載任何檔案前，用型號碼、OTA metadata 的 `pre-device`、或檔名裡的裝置碼三者交叉核對，絕不能只認代號。
- **官方 ROM 的簽章 zip 不一定能跨變體 sideload**：system 分割大小不同會 `Error 28`；電信版跨刷常見簽章驗證失敗。

## 何時整理成一份可複用產物

這個 skill 本身就是上一支手機的經驗抽象化而來。做完一次刷機（或一次完整調查）後，若使用者要沉澱成文件：

- 面向「怎麼操作這支機型」的長篇手冊 → 用 `hackmd-playbook` skill。
- 面向「調查結論：這支機能刷什麼」的報告 → 直接產 Markdown 報告（如 `rom-survey.md`），格式見 `references/rom-research.md` 末的報告骨架。
- 把新機型的新陷阱回饋進本 skill → 補到對應的 `references/` 檔，再 `bin/host-sync --apply`。

## 多代理 ROM 調查的注意事項

階段 9 若用多代理 workflow 平行查 ROM，`references/rom-research.md` 有完整的踩坑清單（權限提示分流、反爬蟲來源替代、彙整階段 token 上限、代理別亂寫工作目錄、唯讀禁令等）。先讀它再開 workflow。
