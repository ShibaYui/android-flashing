# 參考：Host 工具、USB 偵測、連線（階段 1–5）

全部唯讀。目標是在不改動手機的前提下，確認「電腦端工具就緒」且「手機處於可用的 ADB 模式」。這兩件事要分開診斷——裝好 adb 不會讓手機自動進 ADB 模式。

## 階段 1：Host 工具檢查與安裝

```bash
which adb fastboot
adb version
```

缺工具時依 OS 安裝：

| OS | 安裝方式 |
|----|----------|
| macOS | `brew install --cask android-platform-tools`（裝好後 adb/fastboot/mke2fs/make_f2fs 連到 `/opt/homebrew/bin`） |
| Linux | 發行版套件（`sudo apt install android-tools-adb android-tools-fastboot` 等）或 Google 官方 platform-tools zip |
| Windows | Google platform-tools zip ＋ 對應 USB 驅動（Sony、Xiaomi、Google 各有自家驅動；fastboot 常需手動指定驅動） |

安裝來源優先 Google 官方 platform-tools，版本過舊的 adb 會有 sideload/協定相容問題。

## 階段 2：USB 實體偵測（不依賴 adb）

即使 adb 看不到裝置，也要先確認「實體有沒有接上、現在是什麼模式」。

```bash
# macOS：以 ioreg 為主
ioreg -p IOUSB -l -w0 | grep -E '"idVendor"|"idProduct"|"USB Product Name"|"USB Vendor Name"|"USB Serial Number"'
ioreg -r -c IOUSBHostInterface -l -w0 | grep -E '"bInterfaceClass"|"bInterfaceSubClass"|"bInterfaceProtocol"'

# Linux
lsusb
lsusb -v -d <vid>:<pid> 2>/dev/null | grep -E 'bInterfaceClass|bInterfaceSubClass|bInterfaceProtocol'
```

⚠ **macOS sandbox 下 `system_profiler SPUSBDataType` 與 `diskutil list external` 可能回傳空白**；一律改用 `ioreg`。

## 階段 3：判讀手機 USB 模式

用 USB 介面的 class/subclass/protocol 判斷手機當下在哪個模式（比看 PID 可靠，因為 PID 各廠不同）：

| interface class / subclass / protocol | 模式 |
|---|---|
| `255 / 66 / 1`（0xFF/0x42/0x01） | **ADB** |
| MTP（class 6 PTP，或廠商標示 MTP） | 檔案傳輸（還沒開 USB 偵錯） |
| `8 / 6 / 80`（Mass Storage / SCSI / Bulk-Only） | 僅充電（Sony 等會露出虛擬安裝光碟 CD-ROM） |
| `255 / 66 / 3` | **fastboot** |
| 單一 vendor-specific 介面、PID 特殊 | 可能是 EDL（9008）等下載模式 |

廠商 vendor ID 速查（十六進位）：Sony `0x0FCE`、Google `0x18D1`、Samsung `0x04E8`、Xiaomi `0x2717`、OnePlus/Oppo `0x22D9`、Huawei `0x12D1`、Fairphone/MediaTek 依機型。

PID 範例（同一支手機換模式 PID 會變）：Sony 僅充電 `0xEEEE`（安裝光碟）、Sony MTP+ADB 常見 `0x31F9`。

## 階段 4：使用者端前置（給手動步驟，不代勞）

這些都要使用者在手機上操作；agent 給清楚步驟即可：

1. **開 USB 偵錯**：設定 → 關於手機 → 連點「版本號碼」七次 → 系統 → 開發人員選項 → 開「USB 偵錯」。
2. **改 USB 模式**：下拉通知列的「透過 USB 充電」→ 改「檔案傳輸 / MTP」（有些機型要在這個模式才會露出 ADB 介面）。
3. **OEM 解鎖開關**（只有打算解鎖時才開）：開發人員選項 →「OEM 解鎖 / OEM unlocking」。⚠ 這只是 Android/FRP 層，不等於廠商允許解鎖（見 `unlock-policy.md`）。
4. **允許 RSA 指紋**：第一次 `adb` 連線時手機會跳授權對話框，勾「一律允許」再按允許。

## 階段 5：ADB 連線確認

```bash
adb devices -l
# 期望：<serial>   device   ... product:<x> model:<x> device:<x> transport_id:N
adb shell "getprop ro.product.model; getprop ro.build.version.release; getprop ro.build.version.security_patch; getprop ro.build.display.id"
```

`adb devices` 狀態判讀：

| 狀態 | 意義 | 處置 |
|------|------|------|
| `device` | 已授權、可用 | 繼續 |
| `unauthorized` | 手機上的 RSA 授權對話框還沒按允許 | 請使用者在手機上允許 |
| `offline` | 連線異常 | 拔插、換線/孔、`adb kill-server` |
| （無任何裝置） | 還沒進 ADB 模式 | 回階段 3/4 |

用 `getprop` 讀幾個屬性當「連線可實際使用」的 sanity check，不要只看 USB 列舉成功就當連上。
