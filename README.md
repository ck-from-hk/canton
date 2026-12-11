# 🎵 快快快樂學粵拼

**標準粵拼（Jyutping）⇄ 政府式香港拼音 雙碼表打字教學**

![Version](https://img.shields.io/badge/version-v0.89-blue) ![Platform](https://img.shields.io/badge/platform-Web%20%2F%20Offline-green) ![Build](https://img.shields.io/badge/build-無需工具-orange) ![SingleFile](https://img.shields.io/badge/單檔-HTML%20離線可玩-red)

> 🔥 **按此即可遊玩：<https://ck-from-hk.github.io/canton/>**
>
> 從「快快快樂學倉頡」fork 出來的粵拼／廣東拼音練習。教學 HTML 檔只含**粵拼**和**狹義香港拼音**。網上即用版已包含港式／「廣東」拼音合併字庫，js 自動掛載。現用碼表來源：[fcitx5-table-extra](https://github.com/fcitx/fcitx5-table-extra/tree/master/tables)（cantonhk.txt + cantonese.txt / jyutping.txt），鳴謝 fcitx5 無私分享 🙏

---

## 📋 目錄

- [快速開始](#-快速開始)
- [功能總覽](#-功能總覽)
- [雙碼表系統](#-雙碼表系統)
- [48 頁入門教材](#-48-頁入門教材)
- [操作說明](#️-操作說明)
- [自訂與外掛碼表](#️-自訂與外掛碼表)
- [觸控裝置支援](#-觸控裝置支援)
- [資料儲存說明](#-資料儲存說明)
- [鳴謝](#-鳴謝)
- [授權](#-授權)

---

## 🚀 快速開始

### 網上即用（最簡單）

直接開啟：**<https://ck-from-hk.github.io/canton/>**

已預載港式／廣東拼音合併字庫，開箱即用。

### 本機離線版

1. 下載 `index.html`
2. （可選）將 `jyut.js` / `canton.js` 放同一資料夾 → 開啟時自動掛接
3. 以瀏覽器（Chrome / Safari / Edge）開啟 `index.html`

> [!WARNING]
> **iOS 注意**：從 WhatsApp／檔案 App 直接點開時，系統預覽器會停用 JavaScript，只見靜態畫面——此屬 iOS 安全限制，並非程式故障。
> 請改用 **Safari 開啟部署網址**，或將檔案傳至電腦開啟。Android 以 Chrome 開啟即可完整執行。

---

## 🧩 功能總覽

主選單七項（可按 `1`–`7` 快速進入）：

| # | 功能 | 說明 |
|:-:|------|------|
| 1 | 軟體簡介 | 名詞辨析（粵拼？廣東拼音？港式拼音？）與使用指南 |
| 2 | 粵拼入門 | 48 頁聲韻雙版教材，↑↓ 捲動、←→ 翻頁 |
| 3 | 打字練習 | 六階漸進，即時速度／準確率統計 |
| 4 | 實力測驗 | 電腦命題五選一，或自訂命題（貼上／載入 .txt） |
| 5 | 粵拼查碼 | 輸入漢字即查雙系統編碼與來源 |
| 6 | 成績排行榜 | 本機保存最快 50 筆，可匯出當前生效碼表 |
| 7 | 音效 | 開關復古 DOS 提示音 |

### 測驗計分規則（貼近真實輸入法）

- 打滿**唯一碼** → 自動上屏，計正確
- 出現**重碼** → 必須以 `1`–`9` 或點擊候選字選字；直接按 Space **不保送**
- 「姓氏地名」題庫於政府式香港拼音模式自動剔除意譯／俗拼地名（如 Central、Mong Kok）
- 打完一頁如時間未到，自動**無限覆題**直到結束

---

## 🔀 雙碼表系統

一套介面、兩套碼表、隨時互切：

| 模式 | 說明 | 例子 |
|------|------|------|
| 標準粵拼（Jyutping） | 語言學學會方案（1993），一音一碼，手機電腦輸入法採用 | 陳 `can4`、張 `zoeng1` |
| 政府式香港拼音 | 身分證英文姓名與街道地名採用 | 陳 `Chan`、張 `Cheung` |

- 任何畫面按 **`Tab`** 即時切換，練習、測驗、查碼途中均有效
- 測驗途中切換後，新碼表未收錄的字元自動以灰色跳過，不中斷作答
- 程式會自動由粵拼碼**推導**未收錄字元的單一港式對應碼（音節一致性推導，遇歧義寧缺勿錯）

<details>
<summary>📖 名詞辨析：粵拼？廣東拼音？港式拼音？（點擊展開）</summary>

| 名稱 | 涵義 |
|------|------|
| 廣東拼音／粵語拼音 | 泛稱，涵蓋所有以拉丁字母拼寫粵語的方案 |
| 粵拼（Jyutping） | 語言學學會方案（1993），一音一碼；坊間亦稱「粵語拼音方案」 |
| 政府式香港拼音 | 殖民地時期「標準羅馬字」省略送氣符號簡化而來；亦稱「政府拼音」「港式英文拼音」 |
| 近親方案 | 耶魯（Yale）、劉錫祥（Sidney Lau）、廣州話拼音方案等，可經外掛碼表擴充支援 |

</details>

---

## 📖 48 頁入門教材

| 頁數 | 內容 |
|------|------|
| P.01–P.20 | 19 聲母＋零聲母專講，每頁四大字例＋延伸字例＋發音對比防錯 |
| P.21–P.42 | 22 組共 58 個韻母專講（長短音、入聲、圓唇音），附國際音標 |
| P.43 | 九聲六調與入聲標調規律 |
| P.44 | 香港人五大懶音正音救星（n/l、ng/零聲母、gw/kw、-n/-ng、-t/-k） |
| P.45 | 高頻口語字 24 例＋聲母簡拼速打技巧 |
| P.46 | 香港 100 大姓氏＋40 個人名用字對照 |
| P.47 | 全港鐵車站＋十八區地名對照總集（附意譯地名特例警示） |
| P.48 | 五日速成特訓路線 |

**目錄頁快捷鍵**：直接按聲母字母（`a`–`z`）即跳至對應聲母專講頁。

---

## ⌨️ 操作說明

| 按鍵 | 作用 |
|------|------|
| `A`–`Z` | 輸入拼音 |
| `Space` / `Enter` | 確認（唯一碼自動上屏） |
| `Backspace` | 修正 |
| `Tab` | 切換 粵拼 ⇄ 港式 |
| `↑` / `↓` | 選單選項；教材／簡介／排行榜上下捲動 |
| `←` / `→` | 教材翻頁；練習切題；測驗候選翻頁 |
| `PageUp` / `PageDown` | 翻頁 |
| `1`–`9` | 測驗重碼選字 |
| `-` / `=`、`[` / `]` | 測驗候選翻頁 |
| `?` | 反查當前字碼 |
| `Esc` | 退出／清除（測驗中須雙重確認） |

畫面底部 `Enter`｜`Esc`｜`↑`｜`↓` 四個 DOS 按鈕等同實體鍵盤，滑鼠／觸控皆可點按。

---

## 🗂️ 自訂與外掛碼表

### 預設碼表（自動掛接）

同目錄放置以下檔案即自動載入：

| 檔案 | 模式 | 匯出變數 |
|------|------|----------|
| `jyut.js` | 標準粵拼 | `window.EXTERNAL_CHINESE_TT`（載入時捕捉） |
| `canton.js` | 政府式香港拼音 | `window.EXTERNAL_CHINESE_TT`（載入時捕捉） |

內建 `jyut.js`／`canton.js`（碼表 v0.91；程式版本 v0.89）皆匯出 `window.EXTERNAL_CHINESE_TT`，程式於載入時逐個捕捉。自訂碼表亦可改用 `window.JYUT_TABLE`／`window.CANTON_TABLE`，支援字串、物件、陣列三種形式；載入狀態於「測驗設定」頁顯示診斷訊息。

`jyut.js` 四種寫法任選其一：

    window.JYUT_TABLE = "陳 can4\n張 zoeng1";                       // 逐行字串
    window.JYUT_TABLE = ["陳 can4", "張 zoeng1"];                   // 陣列逐行
    window.JYUT_TABLE = { "陳": ["can4", "caa4"], "張": "zoeng1" }; // 物件（一字多碼）
    window.JYUT_TABLE = { "can4": "陳", "zoeng1": "張" };           // 反向映射

### 手動外掛（測驗設定 → 外掛字庫）

- 選取 `.txt` / `.cin` / `.yaml` / `.yml` 碼表檔，綁定**粵拼**或**港拼**
- 支援格式：`字=碼`、`碼 字`、YAML `字: 碼` / `碼: 字`、同行多碼
- **UTF-8 與 Big5 自動解碼**
- 存入 **IndexedDB** 永久記憶，下次開啟自動套用，並解鎖練習第六階「外掛字庫」

### 排行榜匯出

排行榜頁可一鍵匯出**當前生效**之碼表（內建教材字庫＋預設碼表＋外掛合併結果）為 `jyut.js` / `canton.js`，方便備份或分發。

---

## 📲 觸控裝置支援

- 進入練習／測驗時自動彈出**純英文 QWERTY 虛擬鍵盤**
- 右上藥丸按鈕循環切換 **原大／置左 40%／置右 40%**
- 橫屏自動切換頂部錨定縮放模式（visualViewport 精準計算，不遮擋）
- 接上實體鍵盤打字 → 虛擬鍵盤自動隱藏；點觸螢幕或右下角「⌨ 喚出鍵盤」→ 隨時喚回
- 虛擬鍵盤 ◀ ▶ 鍵兼任翻頁／切題／候選翻頁

---

## 💾 資料儲存說明

| 資料 | 儲存位置 | 說明 |
|------|----------|------|
| 外掛碼表 | IndexedDB（`jyutping_kv`） | 大型碼表亦安全；有 localStorage 後備 |
| 排行榜成績 | localStorage | **只存本機**，不上傳、不同步裝置 |
| 登錄姓名 | localStorage | 下次測驗自動填入 |

> [!NOTE]
> 清除瀏覽器「網站資料」即會全部消失。換裝置／換瀏覽器所見排行榜互不相通。

---

## 🙏 鳴謝

本程式現用碼表來源：**[fcitx5-table-extra](https://github.com/fcitx/fcitx5-table-extra/tree/master/tables)** — Fcitx 5 額外碼表集

- `cantonhk.txt`（較接近政府式香港拼音）
- `cantonese.txt` (「廣東」拼音）
- `jyutping.txt`（粵拼）

特別鳴謝 **Fcitx5 專案無私分享** 🙏，使本教學程式得以覆蓋龐大的日常用字。

本作為《快快快樂學倉頡》之粵拼 fork，重用了其經驗證的音效引擎、虛擬鍵盤架構與自適應縮放機制。

---

## 🗂️ 目錄結構

- `index.html` — 主程式（快快快樂學粵拼）
- `jyut.js`／`canton.js` — 標準粵拼／政府式香港拼音碼表
- `multi-1.js`～`multi-4.js` — 測驗題庫
- `合併輸入法工具及例子/` — 輸入法生成工具、`.cin` 碼表與 IME zip（來源與授權見下）
- `temp/` — 測試用目錄（內容不納入版本控制）

---

## 📄 授權

- 程式碼：[MIT License](LICENSE)
- 碼表內容：源自 [fcitx-table-extra](https://github.com/fcitx/fcitx-table-extra/tree/master/tables)／[fcitx5-table-extra](https://github.com/fcitx/fcitx5-table-extra/tree/master/tables) 的碼表資料；上游 README 明示「All the data file is now in public domain」（資料檔屬 public domain，上游程式碼則為 GPL，本 repo 未包含其程式碼）

### `合併輸入法工具及例子/` 檔案來源與授權

以下檔案的碼表資料源自 [fcitx/fcitx-table-extra 的 `tables/`](https://github.com/fcitx/fcitx-table-extra/tree/master/tables)（`cantonhk.txt`、`cantonese.txt`、`jyutping.txt` 等），再由專案擁有人以自己 GitHub 上的生成器（本目錄的 `IME_AllInOne_Studio.html`／`快快快樂學輸入法generator.html`）整合、排序及輸出。檔案本身無作者或授權標示。

| 檔案 | 內容 | 來源與授權 |
|------|------|------|
| `HK_Cantonese.cin` | 「香港及廣東拼音」碼表，25,552 行 | 上游 public domain 資料，經擁有人生成器整合輸出 |
| `HK_JD_Jyut_Big.cin` | 「港拼兼容粵拼」碼表，65,722 行 | 上游 public domain 資料，經擁有人生成器整合輸出 |
| `JyutPing_Big.cin` | 「粵拼_大」碼表，61,423 行 | 上游 public domain 資料，經擁有人生成器整合輸出 |
| `HK_Cantonese-Windows-IME.zip` | Windows IME 安裝包：`install_ime.bat`／`uninstall_ime.bat`、x64 `HK_and_IEd_Cantonese.dll`（447 KB 二進制）及 UTF-16 碼表（約 51,698 行）；以 admin 權限把 DLL 複製到 Program Files 並以 `regsvr32` 註冊「港式及教院式拼音」（zh-HK） | 碼表資料同上（public domain，經生成器整合）；DLL 為生成器產出的二進制檔，zip 內無源碼及授權標示 |

> [!WARNING]
> `HK_Cantonese-Windows-IME.zip` 解壓後涉及以管理員（admin）權限安裝。安裝前請先核對來源與內容，只在信任的電腦上執行；一般使用建議改用 `.cin` 以 DIME／RIME 掛載。
- 本程式為入門chatbots交互打磨寫成的教學之作，與任何商業打字教學軟體無關，沒有任何逆向工程

---

🔥 **按此即可遊玩：[https://ck-from-hk.github.io/canton/](https://ck-from-hk.github.io/canton/)**
