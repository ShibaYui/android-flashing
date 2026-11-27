# 參考：解鎖可行性與刷寫流程（階段 8、12）

階段 8 是唯讀判斷：對照廠商政策與階段 7 的屬性，產出「能不能解鎖、走哪條路、代價是什麼」。階段 12 才真的寫入，且每個寫入動作都要先經使用者確認（見 SKILL.md 的閘門）。

## 判定能否解鎖 bootloader

先記住：**`sys.oem_unlock_allowed=1` 不代表廠商允許解鎖**。那只是 Android 開發者選項/FRP 層；真正的政策由廠商決定，各家不同。

| 廠商 | 官方解鎖政策 | 怎麼查 |
|------|--------------|--------|
| Google Pixel | 最寬鬆，`fastboot flashing unlock` 直接解（電信補貼鎖版除外） | 開發者選項的 OEM unlocking 是否可開 |
| Sony（全球版） | 官方提供 unlock code（用 IMEI 在 opendevices 產生），但會抹 DRM 金鑰 | 服務選單 `*#*#7378423#*#*` → Service info → Configuration → **Rooting Status** 的「Bootloader unlock allowed」 |
| Sony（日本電信版 SO-xxx/SOV-xx） | 官方幾乎一律 **No**（TA 旗標鎖死）；Rooting status 顯示 No 即官方無解 | 同上服務選單；No = 官方不可解 |
| Samsung | 全球版開發者選項可解；**美國/部分電信版無此開關＝不可官方解**；解鎖熔斷 Knox（不可逆） | 開發者選項有無 OEM unlocking；區域（region/CSC） |
| Xiaomi/Redmi | 需綁小米帳號 + 官方 Mi Unlock 工具 + 等待期（數天到數週） | Mi Unlock 狀態、帳號綁定時間 |
| OnePlus/Oppo/Realme | 多數 `fastboot flashing unlock` 可解；部分新機收緊 | 開發者選項、機型年份 |
| Motorola/Nokia(HMD) | 官方解鎖頁產生 code；部分型號不提供 | 廠商官方解鎖頁 |
| 電信客製版（通用） | 無論品牌，電信補貼/客製版通常比全球版更嚴，常直接禁止 | 以「型號碼 + 電信商」查，不要套全球版結論 |

**判定輸出**應包含：can-unlock = yes / no / depends、信心度、依據（屬性 + 查到的政策 + 實機回報）、以及若 depends 時 yes 路徑和 no 路徑各是什麼。

## 官方解鎖不可行時

某些機型（尤其電信客製版）官方 No。此時通常只剩：

1. **社群非官方解鎖途徑**：部分平台有社群以漏洞取得解鎖能力。這類方法**高風險、常為特定韌體/bootloader 版本綁定、可能永久變磚**，且成熟度參差。處置原則：
   - 以**該機型專屬**的第一手回報為準（同型號、同韌體 build 的成功/失敗紀錄），不要拿姊妹機或同平台他機的成功當保證。
   - 把風險（變磚、無法復原、失去保固/DRM）明確講給使用者，**由擁有者自己決定**；agent 不替使用者承擔不可逆風險。
   - 確認方法來源、所需檔案（如特定版本 bootloader blob）與你的機型完全對應——用錯變體的檔案是最常見的變磚原因。
2. **改買可官方解鎖的全球版同機型**：最保險的退路，省去變磚風險。
3. **放棄解鎖、留原廠**：若最在意的是行動支付、相機原廠功能、保固，留原廠往往是正確選擇。

⚠ **付費代解 / 兜售 unlock code**：官方 code 本就免費（對不可解的機型也無效），市面付費「秒解」多為詐騙或盜用廠商簽章伺服器的灰色服務（伺服器關閉後失效、工具常帶惡意程式）。一律視為高風險，預設不推薦。

## 解鎖的共通後果（務必先講清楚）

- **觸發 factory reset**：使用者資料全清，先完成備份（見 `process-log-template.md`）。
- **保固可能失效**、**無法再收官方 OTA**。
- **Sony 類**：抹除 TA 分割的 DRM 金鑰，影響相機降噪/弱光、X-Reality、Widevine 可能 L1→L3（Netflix 等失去 HD），不可復原。
- **Samsung**：Knox 熔斷（e-fuse），Samsung Pay/Health/安全資料夾永久不可用。
- **行動支付安全元件**（日系 FeliCa/おサイフケータイ 等）：換 ROM 後是否保留多半無實證，預設當作會失去。

## 刷寫流程（階段 12，逐步確認）

通用順序，每一步都是寫入，都要先確認：

1. **備份**（階段 10 已做）：確認關鍵分割與資料都備妥。
2. **解鎖 bootloader**：依廠商方式；接受會清資料。
3. **刷/啟動 recovery**：A/B 動態分割多為 `fastboot boot <recovery>.img` 先啟動，再由選單寫入；非 A/B 有獨立 recovery 分割。
4. **刷 ROM**：`adb sideload <rom>.zip`（recovery 流程）或 fastboot/fastbootd（image 流程）。A/B 注意 slot 與 **copy-partitions**；動態分割用 **fastbootd**。
5. **格式化 data**：第一次刷或換加密方案時需要。
6. **開機驗證**：進階段 13。

每步記一個回滾點：出錯時能回到哪個狀態（重刷原廠韌體、切回另一個 slot、重跑哪一步）。

## 跨刷原廠韌體的注意事項

- **降級常被拒**（anti-rollback / S1 bootloader 版本檢查），可能卡 logo 或變磚。
- **電信版跨刷全球版原廠韌體**常因簽章/機型驗證失敗（`Failed to verify cms`、`Command not authenticated`），即使已解鎖也可能擋。
- 跨刷**原廠 stock**通常不觸及廠商鎖旗標，所以它不是解鎖手段。
- 自訂 ROM 的刷機腳本若有機型 grep，跨變體時需編輯腳本——但官方**簽章**的 OTA zip 不能這樣改。

## 三種「鎖」別搞混：bootloader 鎖、電信 SIM 鎖、Google FRP

| 鎖 | 住在哪 | 誰能解 | 刷機會不會解掉 |
|----|--------|--------|----------------|
| Bootloader 鎖 | bootloader／（Sony 在 TA 的 unlock-allowed 旗標） | 廠商 unlock code、或非官方 exploit | 這是刷機的**前提**，不是結果 |
| 電信 SIM 鎖（network personalization／NCK） | **數據機韌體 + 其 NV／TA 安全儲存**，不在 Android 分割 | 只有原電信發的解除碼（NCK）；舊式付費 box 服務多已失效 | **不會**。換 ROM 只動 system/vendor/boot，modem、TA、modemst/fsg 原封不動，插他家 SIM 照樣 `NETWORK_LOCKED`。解除碼在自訂 ROM 上一樣可輸入 → 兩者正交 |
| FRP（Google 帳號鎖） | persist／frp 分割 | 原帳號登入；官方不提供他法 | 解鎖 bootloader 通常需先關 OEM unlocking＝已過 FRP；刷機不清 FRP |

- ⚠ 使用者問「刷機能不能繞過電信鎖」時，答案幾乎永遠是**不能**；要他們先查 `getprop gsm.sim.state` 是否 `NETWORK_LOCKED`，再走原電信正規解鎖（許多電信已免費、含中古機）。
- ⚠ Sony 特別注意：TA 內 simlock／unlock-allowed 單元有 Sony 簽章，任何 hex 改寫或跨機匯入都會失效＝永久變磚；非官方 bootloader 解鎖（如 Xperable）明寫不動 TA，也就不動 SIM 鎖。
