# 金钴 Audio Company
**JinGu Audio Company** — a local-first Android audio workbench<br>
> Gold (Au) · Cobalt (Co) — rare, resilient, and exactly what this app is about: **mastering your sound.**
[English](#english) · [简体中文](#简体中文) · [繁體中文](#繁體中文)<br>
![Android](https://img.shields.io/badge/Android-Kotlin%20%2B%20Jetpack%20Compose-3DDC84?style=for-the-badge&logo=android&logoColor=white) ![UI](https://img.shields.io/badge/UI-Material%203-6750A4?style=for-the-badge) ![Offline](https://img.shields.io/badge/100%25-on--device-2EA44F?style=for-the-badge) ![Tracking](https://img.shields.io/badge/tracking-none-6E7781?style=for-the-badge)<br>
**[⬇ Download APK](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.apk)** · **[📦 Source snapshot](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.zip)**
## 📸 Screenshots
| Home | Convert & Embed | Tools |
|:---:|:---:|:---:|
| <img src="screenshot-01-home.jpg" width="280" alt="Home"> | <img src="screenshot-02-convert.jpg" width="280" alt="Convert & embed"> | <img src="screenshot-03-tools.jpg" width="280" alt="Tools"> |
| <img src="screenshot-04-eq.jpg" width="280" alt="Parametric EQ"> | <img src="screenshot-05-multitrack.jpg" width="280" alt="Multitrack studio"> | <img src="screenshot-06-record.jpg" width="280" alt="Recording"> |
| **Parametric EQ & spectrum** | **Multitrack studio** | **Recording** |
| <img src="screenshot-07-settings.jpg" width="280" alt="Settings and Morandi themes"> | | |
| **Settings · Morandi themes** | | |
## English
**JinGu Audio Company** is a local-first Android audio workbench. Format conversion, tag / cover / lyric embedding, parametric EQ tuning, multitrack production and recording all live in one app — and everything is processed on your phone. Your audio is never uploaded.<br><br>
The name comes from two elements hidden in “Audio Company”: **Au (gold)** and **Co (cobalt)** — rare, resilient, and exactly what the app is about: **mastering your sound.**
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
- `AudioRecord` for capture; a home-grown Biquad + FFT DSP chain
- Offline by design: no upload, and it runs without a network
No FFmpeg is bundled in this build: ffmpeg-kit was taken down from Maven Central in 2025. All decoding sits behind the `PcmDecoder` interface, so switching FFmpeg back in will not touch the business layer.
### 🚀 Build
Requires **JDK 21** and **Android SDK 36**.
```bash
git clone https://github.com/MapleVoyage/JinGu-AudioCompany.git
cd JinGu-AudioCompany
unzip JinGu-AudioCompany-*.zip
cd JinGu-AudioCompany-*/
./gradlew :app:assembleRelease
```
If `keystore/jingu-release.jks` is present, the release build is signed with it automatically; otherwise it falls back to a debug signature (not suitable for distribution).
### 📦 Downloads
- **APK** — signed release build: [download](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.apk)
- **Source snapshot** — [download ZIP](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.zip), includes a detailed Chinese README
### ⚠️ Known limitations
- No MP3 encoder is built in yet; the Universal Compatibility preset outputs AAC 320 kbps.
- Speed change also changes pitch; pitch-preserving time-stretch is still in progress.
- A single mix export is limited to 3 minutes.
- M4A tag writing, automation mixing and home-screen widgets are not available yet.
## 简体中文
**金钴 Audio Company** 是一个本地优先的 Android 音频工作台。格式转换、标签与封面歌词内嵌、均衡器调音、多轨制作、录音，全都装在一个应用里，所有处理都在手机上完成，音频不上传。<br><br>
名字取自 Audio Company 的两个字母对应的元素：**Au（金）** 与 **Co（钴）**——珍稀、坚韧，也正好是它想做的那件事：掌控声音。
### 它解决什么问题
大多数人手里有一堆散落的音频：格式不统一、封面缺失、歌词没有、音量忽大忽小。常见做法是装五六个工具来回倒文件，每一步都要重新解码一次。金钴把它们收进一个「音频对象」里：音频流、元数据、封面、歌词、频响分析只解码一次，后续所有操作都基于同一份结果。
### 主要功能
- **导入与转换** — 支持主流音频格式导入，可改采样率、位深、码率。五套内置预设：无损归档、通用兼容、车载、播客、Hi-Res 保留；也能手动微调后存成自己的预设。转换默认保留原始元数据。
- **元数据与内嵌** — 标题、艺术家、专辑、年份、曲目、流派、作曲 / 作词 / 编曲、ISRC、BPM、调号等字段都能改；封面可裁剪成 1:1 并压缩到指定尺寸；歌词支持 LRC 与纯文本，带时间轴校验和偏移校正。
- **调音** — 10 / 15 / 31 段参数均衡，节点可拖动、双指缩放频率轴、长按输数值、双击复位；实时看到输入频谱和调音后的预测曲线叠在一起。压缩、限幅、立体声宽度、响度归一、削波保护都在。流行、摇滚、人声、播客、夜间听歌等预设，长按能看到适用场景和会动哪些频段。
- **录音** — 自动识别输入设备（内置麦、有线耳机、USB、蓝牙），录音前有峰值表和防削波建议。支持耳返声像分配、节拍器（BPM、拍号、重音、Tap Tempo、预备拍）。录音片段可裁剪、淡入淡出、轻量降噪、响度归一。
- **多轨制作** — 轨道可静音、独奏、调音量声像，片段支持拖动与分割并吸附到节拍网格。横屏是完整时间线，竖屏退化成单轨聚焦。导出整轨混音，也可以分轨导出。
- **批量处理** — 多选文件或整个目录导入，先做预检（数量、体积、估算耗时、重名、不支持的格式），然后排队执行转换、写元数据、内嵌封面与歌词。可暂停、继续、取消、重试，队列落盘，中断后能接着做。
- **用起来是什么感觉** — Material 3 动态取色，附五套低饱和的莫兰迪预设（雾霾蓝、豆沙粉、灰绿、燕麦米、烟灰紫），浅色深色都跟手。手机横屏、平板大屏、竖屏平板都做过布局适配，宽屏会自己切成侧栏双栏。所有界面文案中英双语，英文是按语境重写的，不是直译。
- **隐私** — 默认不收集任何数据。崩溃日志只存在本地，只有你主动导出才离开设备。网络只在你自己点「搜索封面 / 歌词」时才会用——访问的是网易云的非官方接口，抓到的数据不落盘分发，版权归原作者。
### 导出到哪里
第一次打开会在 Download 下建一个应用自己的文件夹，之后所有导出——转换结果、调音导出、录音、混音——都进这个文件夹。位置可以在设置里改，也能一键跳过去。
### 技术栈
Kotlin + Jetpack Compose + Material 3；音频解码用系统 MediaCodec，编码走自研的 WAV / FLAC 编码器（无损）与 AAC 编码；录音用 AudioRecord，DSP 是自己写的 Biquad 与 FFT 链路，不上传、不联网也能跑。
当前构建没有内置 FFmpeg：ffmpeg-kit 已在 2025 年从 Maven Central 下架。解码统一收在 `PcmDecoder` 接口后面，将来换回 FFmpeg 不需要改业务层。
### 构建
需要 JDK 21、Android SDK 36。
```bash
git clone https://github.com/MapleVoyage/JinGu-AudioCompany.git
cd JinGu-AudioCompany
unzip JinGu-AudioCompany-*.zip
cd JinGu-AudioCompany-*/
./gradlew :app:assembleRelease
```
签名密钥放在 `keystore/jingu-release.jks` 就会自动用正式签名，没有则回退 debug 签名（不可用于正式分发）。
### 下载
- **APK**：已签名的 release 构建 — [下载](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.apk)
- **源码快照**：[下载 ZIP](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.zip)（内含更详细的中文 README）
### 已知限制
- 暂不内置 MP3 编码器，通用兼容预设会输出 AAC 320 kbps
- 变速会同时改变音高，保持音高的变速还在做
- 混音导出单次上限 3 分钟
- M4A 标签写入、自动化混音、桌面小组件尚未提供
## 繁體中文
**金鈷 Audio Company** 是一個本地優先的 Android 音訊工作台。格式轉換、標籤與封面歌詞內嵌、等化器調音、多軌製作、錄音，全都裝在一個應用程式裡，所有處理都在手機上完成，音訊不上傳。<br><br>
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
unzip JinGu-AudioCompany-*.zip
cd JinGu-AudioCompany-*/
./gradlew :app:assembleRelease
```
簽章金鑰放在 `keystore/jingu-release.jks` 就會自動使用正式簽章，沒有則退回 debug 簽章（不可用於正式散佈）。
### 下載
- **APK**：已簽章的 release 建置 — [下載](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.apk)
- **原始碼快照**：[下載 ZIP](https://github.com/MapleVoyage/JinGu-AudioCompany/raw/main/JinGu-AudioCompany-1.2.1.zip)（內含更詳細的中文 README）
### 已知限制
- 尚未內建 MP3 編碼器，通用相容預設會輸出 AAC 320 kbps
- 變速會同時改變音高，保持音高的變速還在開發
- 混音匯出單次上限 3 分鐘
- M4A 標籤寫入、自動化混音、桌面小工具尚未提供
**Au · Co — master your sound.** Made with Kotlin, Jetpack Compose &amp; Material 3 · 100% local · 100% yours.
