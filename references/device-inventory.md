# 參考：健康檢查與裝置屬性盤點（階段 6、7、13）

全部唯讀。這一步決定「能不能刷、要走哪條刷寫流程、能上哪種 GSI」。把結果整段抄進 process log。

## 階段 6：健康檢查

```bash
adb shell dumpsys battery
adb shell df -h /data /storage/emulated
adb shell "ls /storage; df -h /storage/* 2>/dev/null | grep -v emulated | grep -v self"
adb shell dumpsys thermalservice | head -30
```

`dumpsys battery` 判讀：

| 欄位 | 值 → 意義 |
|------|-----------|
| `status` | 2=charging、3=discharging、4=not charging、5=full |
| `health` | 2=good、3=overheat、4=dead、5=over voltage、7=cold |
| `level` | 百分比；**刷機前門檻 ≥ 50%**（充電中也算，但別在過熱時刷） |
| `temperature` | 單位 0.1°C（342 = 34.2°C）；充電時升溫正常，刷機避免高溫 |

空間：確認 `/data` 可用空間夠放 ROM 與備份；注意有無 SD 卡（`/storage` 只有 `emulated` 與 `self` 代表沒有外卡）。

## 階段 7：裝置屬性盤點

```bash
adb shell getprop | grep -i -E \
"ro.product.device|ro.product.model|ro.product.name|ro.boot.hardware.sku|\
ro.build.fingerprint|ro.build.version.release|ro.build.version.security_patch|ro.build.display.id|\
ro.semc.version|ro.semc.product|\
ro.oem_unlock_supported|sys.oem_unlock_allowed|\
ro.boot.flash.locked|ro.boot.verifiedbootstate|ro.boot.vbmeta.device_state|\
ro.treble.enabled|ro.vndk.version|\
ro.build.ab_update|ro.boot.slot_suffix|ro.boot.dynamic_partitions|\
ro.board.platform|ro.bootloader|ro.product.first_api_level"
```

屬性判讀表：

| 屬性 | 值 → 意義 |
|------|-----------|
| `ro.product.device` / `ro.boot.hardware.sku` | 機型碼；電信版（SO-05K、SOV38…）與全球版（H8314…）在此分辨 |
| `ro.build.fingerprint` | 原廠韌體指紋（廠商/型號/版本/build/patch）；跨刷判斷基準 |
| `ro.semc.version.*`（Sony） | `sw_variant`（如 DOCOMO-N1）、`cust`/`sw` 編號（XperiFirm 對照用） |
| `ro.board.platform` | SoC/平台代號（如 sdm845）；決定核心與 blob 來源 |
| `ro.boot.flash.locked` | 1=bootloader 鎖、0=解 |
| `ro.boot.vbmeta.device_state` | locked / unlocked（AVB 狀態） |
| `ro.boot.verifiedbootstate` | green=原廠簽章、yellow=自訂金鑰、orange=已解鎖、red=驗證失敗 |
| `ro.oem_unlock_supported` | 裝置是否支援 OEM 解鎖開關 |
| `sys.oem_unlock_allowed` | 開發者選項「OEM 解鎖」目前開/關。**只是 Android/FRP 層，不等於廠商政策** |
| `ro.treble.enabled` + `ro.vndk.version` | true + N → 可考慮對應世代的 arm64 GSI |
| `ro.build.ab_update` + `ro.boot.slot_suffix` | true + `_a`/`_b` → A/B 無縫更新，刷後注意 slot 與 copy-partitions |
| `ro.boot.dynamic_partitions` | true → Android 10+ 動態分割，system/vendor 等要用 fastbootd 刷 |
| `ro.product.first_api_level` | 出廠 Android 版本（26=Android 8.0）；影響 GSI 合規與 vendor 相容 |

由屬性推導的刷寫路線：

- **A/B + 動態分割** → recovery 多為 recovery-as-boot（刷進 boot ramdisk）；system/vendor 走 fastbootd。
- **A/B 非動態** → 有獨立 slot，無 super 分割；注意 copy-partitions 讓兩 slot 一致。
- **Treble + VNDK N** → GSI 選 arm64 + A/B，優先 vndklite 變體（若廠商標記為 VNDK-lite）。
- **bootloader 鎖定** → 一切刷寫前都要先解鎖（見 `unlock-policy.md`）。

## 階段 13：刷後驗證清單

刷完新系統後逐項確認，缺的記進 log（常見是相機、VoLTE、NFC 在非官方 ROM 不完整）：

- 開機完成、設定精靈可過
- SIM 辨識、通話、簡訊、行動數據、**VoLTE/VoWiFi**（3G 退場後尤其關鍵）
- Wi-Fi / 熱點、藍牙、GPS 定位
- 相機（非官方 ROM 常只剩基本功能，失去原廠降噪/慢動作）
- 指紋 / 臉部解鎖
- NFC（日系機另確認 FeliCa/おサイフケータイ，通常不可用）
- SafetyNet / Play Integrity（若需行動支付、銀行 app）
- 電池續航與待機耗電（deep sleep 是否正常）
