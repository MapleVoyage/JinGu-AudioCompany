# 金钴 Audio Company
**JinGu Audio Company** — a local-first Android audio workbench
> Gold (Au) · Cobalt (Co) — rare, resilient, and exactly what this app is about: **mastering your sound.**
[English](#english) · [简体中文](#简体中文) · [繁體中文](#繁體中文)
![Platform](https://img.shields.io/badge/Android-Kotlin%20%2B%20Compose-3DDC84?style=for-the-badge&logo=android&logoColor=white) ![UI](https://img.shields.io/badge/UI-Material%203-6750A4?style=for-the-badge) ![Version](https://img.shields.io/badge/version-1.2.1-F4A261?style=for-the-badge) ![Offline](https://img.shields.io/badge/100%25-on--device-2EA44F?style=for-the-badge)
**⬇ Download APK:** [JinGu-AudioCompany-1.2.1.apk](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.apk)  
**📦 Source snapshot:** [JinGu-AudioCompany-1.2.1.zip](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.zip)
---
## 📸 Screenshots
| Home | Convert & Embed | Tools |
|:---:|:---:|:---:|
| <img src="screenshot-01-home.jpg" width="270" alt="Home"> | <img src="screenshot-02-convert.jpg" width="270" alt="Convert and embed"> | <img src="screenshot-03-tools.jpg" width="270" alt="Tools"> |
| Parametric EQ & Spectrum | Multitrack Studio | Recording & Metronome |
|:---:|:---:|:---:|
| <img src="screenshot-04-eq.jpg" width="270" alt="Parametric EQ"> | <img src="screenshot-05-multitrack.jpg" width="270" alt="Multitrack studio"> | <img src="screenshot-06-record.jpg" width="270" alt="Recording"> |
<p align="center">  
<img src="screenshot-07-settings.jpg" width="270" alt="Settings and Morandi themes">
</p>
---
## English
**JinGu Audio Company** is a local-first Android audio workbench. Format conversion, tag / cover / lyric embedding, parametric EQ tuning, multitrack production and recording all live in one app — and everything is processed on your phone. Your audio is never uploaded.
The name comes from two elements hidden in “Audio Company”: **Au (gold)** and **Co (cobalt)** — rare, resilient, and exactly what the app is about: **mastering your sound**.
### What problem it solves
Most people end up with scattered audio: mismatched formats, missing covers, no lyrics, uneven loudness. The usual fix is five or six different tools and a fresh decode at every step. JinGu Audio Company folds all of it into a single **Audio Object** — the audio stream, metadata, cover, lyrics and spectrum analysis are decoded once, and every later operation works on that same result.
### ✨ Features
- **Import & Convert** — All mainstream audio formats in; choose sample rate, bit depth and bitrate. Five built-in presets: Lossless Archive, Universal Compatibility, Car, Podcast and Hi-Res Preserve. Fine-tune by hand and save your own presets. Original metadata is kept by default.
- **Metadata & Embedding** — Edit title, artist, album, year, track, genre, composer / lyricist / arranger, ISRC, BPM, key and more. Crop cover art to 1:1 and compress it to a target size. Lyrics in LRC or plain text, with timeline validation and offset correction.
- **Tuning** — 10 / 15 / 31-band parametric EQ: drag nodes, pinch to zoom the frequency axis, long-press to type exact values, double-tap to reset. The input spectrum and the predicted curve after tuning are overlaid in real time and follow every change. Compressor, limiter, stereo width, loudness normalization and clipping protection are all included. Presets such as Pop, Rock, Vocal, Podcast and Night Listening show their use cases and the bands they touch on long-press.
- **Recording** — The input device is detected automatically (built-in mic, wired headset, USB, Bluetooth), with a peak meter and anti-clipping advice before you record. Monitor pan, metronome (BPM, time signature, accents, Tap Tempo, count-in). Takes can be trimmed, faded in / out, lightly denoised and loudness-normalized.
- **Multitrack Studio** — A multitrack timeline with per-track mute, solo, volume and pan. Clips can be dragged, split and snapped to the beat grid. Landscape phones get the full timeline; portrait focuses on a single track. Export the whole mixdown or separate stems.
- **Batch Processing** — Select multiple files or an entire folder, then run a preflight (count, size, estimated time, name collisions, unsupported formats). Queue up conversion, metadata writes, cover and lyric embedding; pause, resume, cancel and retry. The queue is persisted and picks up after an interruption.
- **Look & Feel** — Material 3 dynamic color with five low-saturation Morandi presets: Hazy Blue, Dusty Rose, Grey-green, Oatmeal and Smoky Purple. Light and dark themes follow the system. Layouts are tuned for landscape phones, large tablets and portrait tablets, with a dual-pane sidebar on wide screens. All UI copy is bilingual Chinese / English — the English is rewritten by context, not translated word for word.
- **Privacy** — No data is collected by default. Crash logs stay on the device unless you export them. The network is used only when you tap “Search cover / lyrics”, against the unofficial NetEase Cloud Music API; fetched data is not redistributed, and copyright belongs to the original authors.
### 📂 Where exports go
On first launch the app creates its own folder under **Download**. Every export — converted files, tuning renders, recordings and mixdowns — goes there. The location can be changed in Settings and opened with a single tap.
### 🛠 Tech stack
- **Kotlin + Jetpack Compose + Material 3**
- Decoding through the system `MediaCodec`
- Self-written WAV / FLAC lossless encoders and AAC encoding
## 繁體中文

**金鈷 Audio Company** 是一個本地優先的 Android 音訊工作台。格式轉換、標籤與封面歌詞內嵌、等化器調音、多軌製作、錄音，全都裝在一個應用程式裡，所有處理都在手機上完成，音訊不上傳。

名字取自 Audio Company 的兩個字母對應的元素：**Au（金）** 與 **Co（鈷）**——稀有、堅韌，也正好是它想做的那件事：掌控聲音。

### 它解決什麼問題

大多數人手機裡總有一堆散落的音訊：格式不統一、封面缺失、歌詞沒有、音量忽大忽小。常見的做法是裝五六個工具來回搬檔案，每一步都要重新解碼一次。金鈷把它們收進一個「音訊物件」裡：音訊流、中繼資料、封面、歌詞、頻率響應分析只解碼一次，後續所有操作都基於同一份結果。

### 主要功能

- **匯入與轉換** — 支援主流音訊格式匯入，可調整取樣率、位元深度、位元率。內建五套預設：無損歸檔、通用相容、車載、播客、Hi-Res 保留；也能手動微調後存成自己的預設。轉換預設保留原始中繼資料。
- **中繼資料與內嵌** — 標題、演出者、專輯、年份、曲目、曲風、作曲／作詞／編曲、ISRC、BPM、調號等欄位都能修改；封面可裁切成 1:1 並壓縮到指定尺寸；歌詞支援 LRC 與純文字，附時間軸校驗和偏移校正。
- **調音** — 10 / 15 / 31 段參數等化，節點可拖曳、雙指縮放頻率軸、長按輸入數值、點兩下復位；即時看到輸入頻譜與調音後的預測曲線疊在一起。壓縮、限幅、立體聲寬度、響度正規化、削波保護一應俱全。流行、搖滾、人聲、播客、夜間聽歌等預設，長按可看適用場景與會動到的頻段。
- **錄音** — 自動辨識輸入裝置（內建麥克風、有線耳機、USB、藍牙），錄音前有峰值表和防削波建議；支援耳返聲像分配、節拍器（BPM、拍號、重音、Tap Tempo、預備拍）。片段可裁剪、淡入淡出、輕量降噪、響度正規化。
- **多軌製作** — 軌道可靜音、獨奏、調音量與聲像；片段可拖曳、分割並吸附到節拍網格。橫向是完整時間軸，直向退化成單軌聚焦。可匯出整軌混音，也可分軌匯出。
- **批次處理** — 多選檔案或整個資料夾匯入，先做預檢（數量、大小、預估耗時、重名、不支援的格式），再排隊執行轉換、寫入中繼資料、內嵌封面與歌詞。可暫停、繼續、取消、重試；佇列會存到磁碟，中斷後能接著做。
- **用起來是什麼感覺** — Material 3 動態取色，附五套低飽和的莫蘭迪預設（霧霾藍、豆沙粉、灰綠、燕麥米、煙灰紫），淺色深色都跟手。手機橫向、平板大螢幕、直向平板都做過版面適配，寬螢幕會切成側欄雙欄。介面文案中英雙語，英文依語境重寫。
- **隱私** — 預設不收集任何資料；崩潰日誌只存在本地，只有你主動匯出才會離開裝置。只有你點「搜尋封面／歌詞」時才會使用網路，存取網易雲的非官方介面，抓到的資料不落盤、不分發，版權歸原作者。

### 匯出到哪裡

第一次開啟會在 Download 底下建立應用程式自己的資料夾，之後所有匯出——轉換結果、調音匯出、錄音、混音——都進這個資料夾。位置可以在設定裡修改，也能一鍵跳過去。

### 技術堆疊

Kotlin + Jetpack Compose + Material 3；音訊解碼用系統 MediaCodec，編碼走自研的 WAV / FLAC 無損編碼器與 AAC 編碼；錄音用 AudioRecord，DSP 是自己寫的 Biquad 與 FFT 鏈路，不上傳、不連網也能跑。

目前建置沒有內建 FFmpeg：ffmpeg-kit 已在 2025 年從 Maven Central 下架。解碼統一收在 `PcmDecoder` 介面後面，未來換回 FFmpeg 不需要改動業務層。

### 建置

需要 JDK 21、Android SDK 36。

```bash
git clone https://github.com/MapleVoyage/JinGu-AudioCompany.git
cd JinGu-AudioCompany
unzip JinGu-AudioCompany-1.2.1.zip
cd JinGu-AudioCompany-1.2.1
./gradlew :app:assembleRelease
```

簽章金鑰放在 `keystore/jingu-release.jks` 就會自動使用正式簽章，沒有則退回 debug 簽章（不可用於正式散佈）。

### 下載

- **APK（v1.2.1，已簽章 release）：** [JinGu-AudioCompany-1.2.1.apk](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.apk)
- **原始碼快照：** [JinGu-AudioCompany-1.2.1.zip](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.zip)（內含更詳細的中文 README）

### 已知限制

- 尚未內建 MP3 編碼器，通用相容預設會輸出 AAC 320 kbps
- 變速會同時改變音高，保持音高的變速還在開發
- 混音匯出單次上限 3 分鐘
- M4A 標籤寫入、自動化混音、桌面小工具尚未提供

---

**Au · Co — master your sound.** Made with Kotlin, Jetpack Compose & Material 3 · 100% local · 100% yours.
