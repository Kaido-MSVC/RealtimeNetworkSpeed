# v1.4.0 發布驗證紀錄

日期：2026-12-17。基於 v1.3.3，主視窗改為分頁介面，「流量統計」改為摘要卡片與每日流量圖並取代「歷史流量」對話方塊，隨附的 Qt 由 6.12.0 更新為 6.12.1。既有設定鍵與歷史資料格式不變。變更內容見 [CHANGELOG.md](CHANGELOG.md)。

## 附件與 SHA-256

| 檔案 | 大小（bytes） | SHA-256 |
| --- | --- | --- |
| `RealtimeNetworkSpeed-1.4.0-Windows-x64-Setup.exe` | 9,677,615 | `00ff2a1830a00dfb35c33459723e8f0d56a29a466eba398780ca5ee37a8a7ae9` |
| `RealtimeNetworkSpeed-1.4.0-Windows-x64-Portable.zip` | 13,817,801 | `5352e477d75ded97a17368b128e2e1d82c8430ec55f2c76108ac545cd014cb77` |
| `qtbase-everywhere-src-6.12.1.tar.xz` | 51,507,200 | `cd837bb9fd631e20439a04eaa0c2f252f19ad92fdf5adf10229d0fbc2fab2d53` |

Qt 原始碼包取自 <https://download.qt.io/official_releases/qt/6.12/6.12.1/submodules/qtbase-everywhere-src-6.12.1.tar.xz>，與官方 `.sha256` 檔的值一致。原始碼 ZIP 的內容須與 `v1.4.0` Tag 相同，建立 Tag 後才產生；其 SHA-256 以 Release 附件的 `SHA256SUMS.txt` 為準。

## 建置

Visual Studio 2026 18.13.2、MSVC 14.52.37025（cl.exe 19.52.37032.0）、Qt 6.12.1、CMake 4.5.1、Windows SDK 10.0.28000.0、Release x64，以預設 `build-and-test.ps1` 完整流程及 `build-installer.ps1` 執行。

- CTest traffic-logic、units-and-ui 2/2 通過；乾淨 PATH 隔離 UI 啟動測試通過。
- 正式 EXE FileVersion／ProductVersion 1.4.0，347,136 bytes；dumpbin 確認 Dynamic base、NX、High Entropy VA、Control Flow Guard、CET compatible。
- payload 26 檔。`windeployqt` 這次會附上 18.9 MB 的 `vc_redist.x64.exe`；執行階段 DLL 已逐檔隨附，打包腳本改為移除它。

## 可攜版與安裝版實測

可攜版解壓到新目錄，安裝版以靜默模式安裝到新目錄，再啟動其中的正式 EXE，以 UI Automation 操作。PATH 只含 Windows 系統目錄，設定與歷史導向隔離位置。兩種版本結果相同，全部通過：

- 解壓或安裝後的 26 檔與 `dist` 逐檔雜湊相同；Qt 與 CRT 全部由程式資料夾載入。
- 三個分頁都能切換並顯示內容；迷你視窗能開啟，主視窗縮至系統匣時仍保持顯示。
- 關閉時縮至系統匣後程式繼續執行；系統匣圖示及提示文字存在，啟動圖示可還原主視窗。
- 重複啟動只喚醒原視窗；正常關閉的結束代碼為 0，分頁選擇與歷史檔已保存，重新啟動後圖表立即顯示既有歷史。
- 安裝版：登錄版本 1.4.0，捷徑目標正確；移除後登錄、捷徑與安裝目錄都已清除，設定與歷史保留。
- 使用者真實設定、歷史與備份 3 檔，以及既有封裝，雜湊都不變。

實測時發現並修正：啟動後第一分鐘每日流量圖沒有套用目前網卡，圖表空白。已加入回歸測試，上列附件為修正後重新產生並重新實測的版本。

## 介面檢查

- 「流量統計」分頁的自動檢查：卡片合計、7／30 天選擇的套用與還原、換網卡後圖表範圍同步、其他歷史範圍可選、420×300 可捲動、F10 與 Escape 取消。
- 每次取樣的更新不重繪圖表；每分鐘計時及跨日會重繪。
- 箭頭顏色以像素檢查，沒有偏橘的色邊。
- 125% 與 150% 顯示比例以環境變數 `QT_SCALE_FACTOR` **模擬**：箭頭清楚，並與數字對齊；自動測試在兩種比例下也全部通過。截圖使用同源的驗證程式與測試資料。

## 限制

- EXE 與安裝包未簽章；未在乾淨 VM 或 Windows 10 測試。
- 沒有在實際設為 125%／150% 的螢幕上測試。
- 系統匣圖示以 UI Automation 啟動，未測試右鍵選單，也未人工確認 Windows 通知的呈現。
- 每日流量匯出只檢查選單有 7 天／30 天／全部三項；CSV 內容由既有歷史測試涵蓋，存檔對話方塊未自動操作。
