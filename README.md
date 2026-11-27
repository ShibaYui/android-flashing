# android-flashing

給裝置擁有者在自己的 Android 手機／平板上換系統（刷機）的 Agent Skill：讓 Claude Code 這類 AI 助理照固定階段、唯讀優先、每步留紀錄地陪你完成「這支手機能刷什麼」的調查，以及真正的解鎖與刷寫。

本文件對應版本 `89ce47b`（git commit，2026-11-27）。完整階段流程、判讀表與踩坑紀錄見 [SKILL.md](SKILL.md) 與 [references/](references/)。

## 白話版：這是什麼、怎麼用

想像你要幫自己的舊手機換一套新系統，旁邊站了一位資深師傅：他每動一步前先查清楚、會寫入手機的動作一定先問你，並且把每個指令、每個結果寫進工作日誌。這個 skill 就是那位師傅的「作業手冊」，裝進 AI 助理後，它會照手冊帶著你做。它看的是你用 USB 線接上電腦的手機，產出的是一份 `process-log.md` 紀錄，以及「能不能刷、能刷什麼、怎麼刷」的結論。

它做的幾件事：
1. **檢查電腦端工具**：確認 `adb`、`fastboot` 裝好，判讀手機目前是僅充電、檔案傳輸、ADB 還是 fastboot 模式。
2. **盤點手機**：唯讀抓型號、變體、bootloader 鎖定、AVB、Treble、A/B 等屬性，判斷能不能解鎖。
3. **查可用系統**：調查 LineageOS、AOSP、GSI、Linux 手機 OS 等非官方 ROM 是否支援這支機型的這個變體。
4. **陪你動手並記錄**：你明確同意後，才逐步解鎖、刷 recovery、sideload／fastboot、刷後驗證；每一步的指令、輸出與決策都追加到 `process-log.md`。

裝好以後（見下面的「安裝」與「快速上手」），每次只要在 Claude Code 裡打一句：

```bash
/android-flashing 我有一支自己的 <機型>，先研究它能刷什麼，不要動手
```

它會先做電腦端檢查與手機盤點，最後給你結論與下一步。想自己查：

```bash
/android-flashing 先確認電腦有沒有 adb、手機有沒有被認到        # 階段 1–5：工具與連線
/android-flashing 盤點這支手機的屬性，判斷能不能解鎖 bootloader   # 階段 6–8：屬性與解鎖可行性
/android-flashing 查這支手機有哪些非官方 ROM，列出來源與活躍度    # 階段 9：ROM 調查
```

它不做的事：不繞過別人手機的鎖（螢幕鎖、Google 帳號鎖 FRP、電信 SIM 鎖都不在範圍，刷機也解不掉 SIM 鎖）；不會在你沒同意時寫入手機（解鎖、刷寫、格式化一律先停下來確認）；不保證刷完相機、VoLTE、NFC 都能用，非官方 ROM 常有缺口。要先有的東西：一支你自己擁有的 Android 裝置、一條能傳資料的 USB 線，以及裝好 Claude Code 的電腦。

## 支援平台與下載

這是純文字的 skill 目錄（一份 `SKILL.md` 加五份 `references/*.md`），不需編譯。從 [GitHub repo](https://github.com/ShibaYui/android-flashing) 取得：`git clone`，或在 repo 頁面用 Code → Download ZIP 下載後解壓。下表是各 Agent Host 讀取 skill 的目錄，把整個目錄放進去或建立 symlink 即可。

| Agent Host | 放置目錄 | 驗證狀態 |
|------|------|------|
| Claude Code | `~/.claude/skills/android-flashing/` | 本版實測 |
| Codex CLI | `~/.codex/skills/android-flashing/` | 同一格式，未隨本版實測 |
| Cursor | `~/.cursor/skills/android-flashing/` | 同一格式，未隨本版實測 |
| OpenCode | `~/.config/opencode/skills/android-flashing/` | 同一格式，未隨本版實測 |

執行 skill 的電腦另需 `adb` 與 `fastboot`（Google platform-tools）在 `PATH` 上；macOS 用 `brew install --cask android-platform-tools`，Linux 與 Windows 的安裝方式見 [references/host-and-connection.md](references/host-and-connection.md)。macOS 的 USB 偵測用內建 `ioreg`，Linux 需要 `lsusb`（usbutils）。

## 校驗

沒有二進位檔，校驗是確認檔案齊全、沒被改動。下載或 clone 後執行：

```bash
# macOS / Linux
# 1. 六個檔案都在：SKILL.md 與 references/ 下的 device-inventory、host-and-connection、process-log-template、rom-research、unlock-policy
ls SKILL.md references/*.md

# 2. skill 名稱正確，第二行應為 name: android-flashing
head -2 SKILL.md

# 3. 用 git clone 的話，commit 應為 89ce47b
git log -1 --format=%h
```

```powershell
# Windows：同樣三件事
Get-ChildItem SKILL.md, references\*.md
Get-Content SKILL.md -TotalCount 2
git log -1 --format=%h
```

## 安裝

以 Claude Code 為例；其他 Host 只是目錄不同（見上表）。

```bash
# 1. 直接 clone 到 skills 目錄（或已 clone 在別處時改用 ln -s <repo 路徑> ~/.claude/skills/android-flashing）
git clone https://github.com/ShibaYui/android-flashing.git ~/.claude/skills/android-flashing

# 2. 確認裝對
ls ~/.claude/skills/android-flashing/SKILL.md
```

重新啟動 Claude Code 後輸入 `/android-flashing`，自動完成清單出現這個名稱即安裝成功。

## 快速上手

```bash
# 1. 電腦端先有 adb／fastboot（macOS 範例；Linux／Windows 見 references/host-and-connection.md）
brew install --cask android-platform-tools

# 2. 為這次刷機開一個專案目錄，process-log.md 會寫在這裡；在目錄內啟動 Claude Code
mkdir -p ~/flash/<機型> && cd ~/flash/<機型> && claude

# 3. 用 USB 線接上手機，說出需求（第一次先研究、不動手）
/android-flashing 我有一支自己的 <機型>，先研究它能刷什麼，不要動手
```

階段 1 到 9 全是唯讀，跑完你會拿到「能不能解鎖、有哪些 ROM、建議路線」。要進入備份與刷寫（階段 10 以後），再明確告訴它要動手；每個會寫入手機的步驟它都會再停下來問一次。

## 設定檔

這個 skill 沒有設定檔，不讀 `~/.config` 或環境變數。它只會在你啟動 Claude Code 的專案目錄寫出下列檔案：

| 檔案 | 位置 | 用途 |
|------|------|------|
| `process-log.md` | 專案目錄 | 每一步的指令、輸出、判讀、決策與時間，格式見 [references/process-log-template.md](references/process-log-template.md) |
| `rom-survey.md` | 專案目錄（選配） | 階段 9 的 ROM 調查報告，骨架見 [references/rom-research.md](references/rom-research.md) |
| `backup/` | 專案目錄（階段 10，經你確認後） | `adb pull` 的使用者資料與第三方 app 清單 |

`process-log.md` 可能含 IMEI、序號等敏感資料；要分享前先遮蔽。

## 結束碼

這不是執行檔，沒有結束碼。流程會在下列幾個點停下來等你決定，看到停下來先對照這張表：

| 停止點 | 意義 | 你要做的事 |
|------|------|------|
| 階段 4 使用者端前置 | 要在手機上開 USB 偵錯、改檔案傳輸模式、允許 RSA 指紋 | 照它給的步驟在手機上操作，完成後回報 |
| 階段 5 `adb devices` 非 `device` | `unauthorized`＝手機還沒按允許；`offline`＝連線異常；沒裝置＝還沒進 ADB 模式 | 手機上允許、換線或插孔、回階段 3／4 |
| 階段 8 can-unlock 為 no 或 depends | 廠商政策不允許官方解鎖，或要視變體、區域而定 | 決定走非官方途徑（高風險）、改買可解鎖版本，或留原廠 |
| 階段 9 結束（研究期結束） | 已知能刷什麼、怎麼刷；多數人到這裡就夠 | 決定是否進備份與刷寫 |
| 階段 12 寫入閘門 | 解鎖、刷寫分割、格式化、降級韌體，不可逆或可能變磚 | 讀完它列出的後果與回滾點，明確同意後才繼續 |

## 版本紀錄

- `89ce47b`（2026-11-27）：首版。14 個階段的流程、三條鐵律與寫入閘門，加上 host 連線、裝置盤點、解鎖政策、ROM 調查、process log 範本五份參考檔。
- 查目前安裝的版本：在 skill 目錄執行 `git log -1 --format=%h`（用 ZIP 下載的沒有這項，請記下下載日期）。
- 變更紀錄：repo 尚無 `CHANGELOG.md`，見 [GitHub commits](https://github.com/ShibaYui/android-flashing/commits/main)。

## 授權

MIT License，版權所有 2026 Yu1，全文見 [LICENSE](LICENSE)。可自由複製、修改、放進自己的 skill 集合或商用，只要保留版權與授權聲明。

免責聲明：本 repo 只是流程文件，不是保證。解鎖 bootloader、刷寫分割、格式化、降級韌體都可能清除資料、失去保固、抹除 DRM 金鑰或讓裝置永久無法開機。所有操作由裝置擁有者自行決定並承擔後果，作者不負任何責任；LICENSE 內的 AS IS 條款同樣適用。

## 回報問題

到 [GitHub Issues](https://github.com/ShibaYui/android-flashing/issues) 回報。請附上：skill 版本（`git log -1 --format=%h` 的輸出或下載日期）、Agent Host 與版本（如 `claude --version`）、電腦作業系統、手機型號碼與變體（如電信版型號），以及 `process-log.md` 中相關段落（遮蔽 IMEI 與序號）。
