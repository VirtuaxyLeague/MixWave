<p align="center">
  <img src="docs/images/logo.png" alt="MixWave" width="360">
</p>

<h3 align="center">一套軟體，取代 OBS + vMix 兩套並開</h3>

<p align="center">
  OBS 的操作方式，加上 vMix 的「先看、先聽、先調」。<br>
  推流頻道不設上限、各自獨立，一路斷線不影響其他頻道。
</p>

<p align="center">
  <a href="https://github.com/MiJiou/MixWave/releases/latest"><img src="https://img.shields.io/github/v/release/MiJiou/MixWave?label=%E4%B8%8B%E8%BC%89%E6%9C%80%E6%96%B0%E7%89%88&style=for-the-badge&color=2bb9a0" alt="下載最新版"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=for-the-badge&logo=windows" alt="Windows 10 / 11 x64">
  <img src="https://img.shields.io/badge/OBS%20%E5%BC%95%E6%93%8E-33.0.3-302E31?style=for-the-badge&logo=obsstudio" alt="OBS 引擎 33.0.3">
</p>

<p align="center">
  <b>繁體中文</b> ｜ <a href="#english">English</a>
</p>

<p align="center">
  <img src="docs/images/main-window.png" alt="MixWave 主視窗：左邊綠框是預覽，右邊紅框是節目" width="100%">
  <br><sub>左邊綠框是「預覽」，右邊紅框是「節目」：觀眾看到的和你正在調的，永遠分得清楚。</sub>
</p>

---

## 為什麼用 MixWave

很多直播主同時開著 OBS 和 vMix：OBS 好上手、來源多；vMix 能先在預覽裡調好、先用耳機聽過再切上節目。兩套一起開，吃資源又容易手忙腳亂。

MixWave 把兩邊的長處放進同一套軟體：

- **熟悉 OBS 的人不用重學**：場景與來源、工作室模式、屬性與濾鏡、選單和右鍵選單，都照 OBS 的習慣。
- **vMix 的優點一個都沒拿掉**：上節目前先看、先聽、先調；耳機預先監聽；直立推桿混音器；轉場推桿。
- **兩邊都沒有的**：推流目的地不設上限而且各自獨立，內建連線監控與開播前檢查。

## 功能亮點

### 🎬 導播與切換
- 內建 **OBS Studio 33.0.3 引擎**，右鍵「新增」就有 OBS 的各種來源：顯示器、視窗、遊戲擷取、視訊擷取裝置、音訊輸入／輸出、網頁、圖片、影片、文字、投影片放映等。
- **工作室模式**：預覽固定綠色、節目固定紅色，狀態同時有文字，不只靠顏色。
- **硬切、淡化、轉場**，加上手動 **轉場推桿**；快速轉場可以自己加。
- 面板可以自由拖曳、併成分頁、**拉出成獨立視窗**；版面可以存好幾組並鎖定。

<p align="center"><img src="docs/images/source-menu.png" alt="右鍵新增來源選單" width="260"></p>

### 📡 推流與錄影
- **推流目的地不設上限**：YouTube、Facebook、Twitch 有預設，也可以自訂 RTMP／RTMPS。同時推 6 個以上頻道也沒問題。
- **每一路各自獨立**：某一路斷線會自動重連，其他頻道不受影響；停止時會說明原因。
- **串流金鑰加密保存**（Windows DPAPI），畫面上預設遮蔽，也不會寫進記錄檔。
- 編碼支援 **H.264、HEVC、AV1**，自動偵測顯示卡硬體編碼器，多個頻道可以共用同一組編碼。
- 錄影預設 MKV，可以 **暫停、自動分割、加章節標記**，再重新封裝成 MP4。
- **開播前檢查**，開播前先確認設定沒問題。

### 🎧 音訊
- **直立推桿混音器**，每一軌標出「播出中／預覽中／待命／靜音／監聽中」。
- **耳機預先監聽（PFL）**：訊號還沒上節目前，就能先用耳機聽。
- **聲道矩陣**、對嘴延遲、按住說話／按住靜音。
- **麥克風 AI 降噪**（DeepFilterNet）。
- **VST3 效果器**：每個效果器在獨立程序執行，就算效果器當掉，那一路會自動改送原聲，直播不會中斷。
- **響度正規化** 和 **說話壓低**（講話時自動把背景音樂壓小）。

### 📼 播放清單（不用裝 VLC）
- 內建 **vMix 式播放清單**：播出中新增、刪除、調順序，**都不會打斷正在播的那一支**。
- 下一支會先載好，接得很順；支援循環、隨機、自動播下一個，按兩下就能跳播。

### 🔤 多國語言文字
- 文字來源改用 **DirectWrite**：中文、日文、韓文和各種語言都能正確顯示，支援 .otf 字型、彩色表情符號、直書、行距和字距。
- 字型缺字時會自動用備用字型補上，不會變成方塊。
- 內附 **粉圓** 和 **源泉圓體**，字型檔也可以直接指定，不用先裝進 Windows。

### 💬 多平台聊天室
- 把 **YouTube、Twitch、Facebook** 的聊天室合併成一個清單，每則留言標出平台和頻道。
- 可以直接回覆、刪除、逾時、封鎖。
- **精選留言佇列**：先在面板裡預看，再把留言放上畫面。

### 🗂️ 節目檔（.mwx）
- 每個節目存成一個 `.mwx` 檔，**打開就一次換好** 場景、推流、錄影、音訊、聊天室和快捷鍵。
- A 節目、B 節目一鍵切換，雙擊 `.mwx` 就能開啟。
- 金鑰在節目檔裡也是加密的，換電腦要重新輸入一次。

## 下載與安裝

1. 到 **[Releases](https://github.com/MiJiou/MixWave/releases/latest)** 下載 `MixWave-Setup-<版本>-x64.exe`。
2. 直接執行安裝檔，會裝在目前使用者的資料夾，不需要系統管理員權限。
3. 安裝檔目前沒有數位簽章，Windows SmartScreen 可能會顯示「Windows 已保護您的電腦」。請按 **「其他資訊」→「仍要執行」**。

<p align="center">
  <img src="docs/images/splash.gif" alt="MixWave 啟動動畫" width="480">
</p>

### 系統需求

| 項目 | 需求 |
|---|---|
| 作業系統 | Windows 10 或 Windows 11（64 位元） |
| 螢幕 | 建議 1920×1080 以上 |
| 顯示卡 | 建議使用支援硬體編碼的顯示卡（NVIDIA、AMD 或 Intel） |
| 其他 | Microsoft Edge WebView2 與 VC++ 執行階段，缺少時安裝檔會自動安裝 |
| 介面語言 | 繁體中文 |

## 常見問題

<details>
<summary><b>安裝時跳出「Windows 已保護您的電腦」，安全嗎？</b></summary>

這是因為安裝檔還沒有數位簽章，而且下載的人還不多，Windows 會對所有這類程式顯示警告。按「其他資訊」→「仍要執行」就能安裝。安裝檔的 SHA-256 寫在每個版本的 Release 說明裡，可以自行核對。
</details>

<details>
<summary><b>安裝時跳出要求系統管理員權限的視窗？</b></summary>

MixWave 本身不需要系統管理員權限。如果你的電腦缺少 Microsoft VC++ 執行階段，安裝檔會幫你安裝，這一步是微軟的安裝程式，可能會跳一次權限確認。
</details>

<details>
<summary><b>要付費嗎？</b></summary>

不用，可以免費下載使用。
</details>

<details>
<summary><b>可以直接用 OBS 的場景設定嗎？</b></summary>

MixWave 的操作方式和 OBS 一樣，但場景要在 MixWave 裡重新建立，存成 `.mwx` 節目檔。
</details>

<details>
<summary><b>怎麼解除安裝？</b></summary>

到 Windows「設定 → 應用程式 → 已安裝的應用程式」，找到 MixWave 移除即可。
</details>

<details>
<summary><b>遇到問題或想提建議？</b></summary>

歡迎到 [Issues](https://github.com/MiJiou/MixWave/issues) 回報，或來信 virtuaxyleague@gmail.com。
</details>

## 授權與聯絡

<p align="center"><img src="docs/images/about.png" alt="說明 → 關於 MixWave" width="560"></p>

- © 2026 擬光星河聯盟 Virtuaxy League，製作人 米啾 MiJiou。
- MixWave 使用以 GNU GPL 授權的元件（OBS Studio／libobs、FFmpeg、x264 等），整體依 GPL-3.0 散布。各元件的授權全文隨程式附上，也可以在「說明 → 關於 MixWave」查看。
- 如需對應的原始碼，請來信 **virtuaxyleague@gmail.com** 索取。
- 這個 repo 只提供安裝檔下載，不含原始碼。

---

<a id="english"></a>

## English

**MixWave** is a Windows live production app that replaces running OBS and vMix side by side. It works the way OBS does, and keeps vMix's "preview, listen and adjust before it goes live" workflow.

### Highlights

- **OBS 33.0.3 engine** with OBS-style scenes, sources, studio mode, properties and filters, so OBS users feel at home.
- **vMix-style control**: green preview and red program, headphone pre-fade listen (PFL), vertical-fader mixer with on-air status, channel matrix, cut, fade and transition with a T-bar.
- **Unlimited, independent stream destinations**: YouTube, Facebook, Twitch or custom RTMP/RTMPS. One destination dropping never affects the others, and each reconnects on its own. Stream keys are encrypted and masked.
- **H.264, HEVC and AV1** with hardware encoder detection; recordings can pause, split, carry chapter markers and remux to MP4.
- **Audio tools**: AI microphone noise suppression, crash-safe VST3 effects, loudness normalization and ducking.
- **Built-in vMix-style playlist** (no VLC needed): edit it while on air without interrupting the clip that is playing.
- **Multilingual text** rendered with DirectWrite: CJK and other scripts, .otf fonts, color emoji, vertical text and font fallback.
- **Multi-platform chat**: YouTube, Twitch and Facebook chat in one list, with moderation and a featured-message queue.
- **Show files (.mwx)**: switch your whole setup (scenes, outputs, audio, chat, hotkeys) by opening one file.

### Install

Download the latest installer from [Releases](https://github.com/MiJiou/MixWave/releases/latest) and run it. No admin rights are needed. The installer is not signed yet, so SmartScreen may warn you: choose **More info → Run anyway**.

Requires Windows 10 or 11 (64-bit). The interface is in Traditional Chinese.

### License

© 2026 Virtuaxy League. MixWave contains GPL-licensed components (OBS Studio/libobs, FFmpeg, x264) and is distributed under GPL-3.0. Corresponding source code is available on request at virtuaxyleague@gmail.com. This repository hosts installers only and contains no source code.
