# 变更记录

## v0.9.0 - 2026-12-02

### 新增

收录 3 个近期新开源语音项目，项目总数 93 → 96：

- **blackbear-asr**（ASR / Apache 2.0）：支持台湾国语与台语的开源流式语音识别模型，专为实时字幕与语音指令设计。
- **hammseda**（ASR / CC-BY-4.0）：一个用于构建开源波斯语-英语代码切换ASR语音数据集的众包平台。
- **minutes**（meeting-app / Noncommercial）：一款Mac端私密会议记录应用，支持本地转录、说话人分离及全局语音听写。

### 变更

- 重新生成 `docs/index.html`：96 张卡片
- `01-asr.md` 主表与重点条目同步更新
- `10-meeting-desktop.md` 主表与重点条目同步更新

## v0.8.0 - 2026-11-16

### 新增

收录 2 个近期新开源语音项目，项目总数 91 → 93：

- **zyphra-textnorm**（tts / Apache-2.0）：支持 43 种语言的 TTS 文本正则化库，用 Rust 重写 NeMo 语法并消除 FST 运行时依赖
- **elevenlabs-dotnet**（tts / MIT）：ElevenLabs 官方 .NET/C# SDK，提供多语言 TTS 与流式音频的云端 API 集成

### 变更

- 重新生成 `docs/index.html`：93 张卡片
- `02-tts.md` 主表与重点条目同步更新

## v0.7.0 - 2026-11-09

### 新增

收录 1 个近期新开源语音项目，项目总数 90 → 91：

- **recordplease**（meeting-app / Windows 离线提词器，MIT）：Electron + Vosk，脚本跟着说话进度滚动，同时录屏/摄像头/麦克风且提词窗口不入画；完全离线、不接任何 AI 服务。属于 ASR 的应用层用法（用识别结果对齐滚动位置），不做转写与纪要，前身为 Ghostprompter

### 修正

- 修复三条 `one_liner` 被按 120 字符硬截断、断在词中间的问题（FlashDER、dafeiyu-rvc、recordplease），并补齐 `capabilities` 与 `note`
- 修复分类文档自动插入的两处格式错误：新增行落在表格空行之后导致表格断裂、列数与表头不匹配；以及末尾追加了模板化的「重点条目」空壳

### 变更

- 重新生成 `docs/index.html`：91 张卡片
- `10-meeting-desktop.md` 主表与重点条目同步更新

## v0.6.0 - 2026-11-04

### 新增

- **OpenLess**（meeting-app / 桌面语音输入）：按住热键说话、松开在光标处出润色文本，核心能力是把松散口语重组成结构化 AI prompt；Tauri 2 + Rust，macOS / Windows / Linux / Android / iOS，云 ASR 十余家 + 本地 Qwen3-ASR（仅 macOS），AGPL-3.0；项目数 89 → 90

### 说明

- OpenLess 归入「会议转写桌面应用」分类，该分类实际已容纳 Handy 等通用语音输入工具

## v0.5.0 - 2026-11-04

### 新增

收录 2 个近期新开源语音项目，项目总数 87 → 89：

- **diarization**：Fastest and exact DER (Diariza（MIT）
- **voice-conversion**：A RVC v1 voice conversion mode（CC BY-NC 4.0）

### 变更

- 重新生成 `docs/index.html`：89 张卡片
- `05-diarization.md` 主表与重点条目同步更新
- `08-voice-conversion.md` 主表与重点条目同步更新

## v0.4.0 - 2026-11-04

### 新增

- **Open-OmniVoice-TTS**（tts）：把 OmniVoice 包成 OpenAI 兼容 `/v1/audio/speech` 的自托管服务，Docker 部署，RTX 3080 一句话约 0.34 秒、约 4GB 显存，默认带 12 个 LibriVox 开放音色；项目数 86 → 87

### 待核实

- 仓库地址据作者 `hypersniper05` 与项目名推定，GitHub 禁止自动访问，本次未能直连验证
- 代码许可未确认；底层 OmniVoice 权重为 CC-BY-NC 4.0，非商用

## v0.3.0 - 2026-11-03

### 新增

收录 9 个 2026 年 10–11 月新开源语音项目，项目总数 77 → 86：

- **ASR**：Nemotron 3.5 Transcribe（NVIDIA，OpenMDW-1.1）、Ming-3.0-asr-tiny（蚂蚁百灵，MIT）、Audio8 ASR Infinite（Apache-2.0）
- **TTS**：Ming-3.0-tts（MIT）、Fish Audio Drama 3（Community License v1.0）、Audio8-TTS-Realistic（Apache-2.0）
- **端侧**：Gradium Phonon（代码 MIT OR Apache-2.0，权重 31m 为 Apache-2.0 / 40m 及多语为 CC BY-NC 4.0）
- **语音 Agent**：Dograh（BSD-2）、Gradbot（MIT OR Apache-2.0）

### 变更

- `Fish-Speech` 条目更新为 `Fish-Speech / Drama 3`，许可明确为 Fish Audio Community License v1.0（年收入低于 50 万美元可免费商用）
- 重新生成 `docs/index.html`：86 张卡片，许可分布 可商用 62 / 需逐项确认 5 / 禁止商用 2 / 待确认 17
- `docs/01-asr.md`、`02-tts.md`、`04-voice-agent.md`、`06-on-device.md` 主表与重点条目同步补齐

### 未收录说明

- **Block Dessa**（全双工语音模型）未收录：只有 demo 与 waitlist，无权重、无代码、无 API、无参数规模，收录会污染"可商用/可自托管"的判断

## v0.2.0 - 2026-10-27

- 新增 `docs/index.html`：单文件静态索引页，77 个项目卡片化展示，支持分类筛选、关键词搜索、许可筛选
- 新增 `build_page.py`：从 `data/projects.yaml` 自动生成索引页，改数据即改页面，避免手改 HTML
- 索引页首屏加入许可风险分布条（可商用 55 / 需逐项确认 3 / 禁止商用 2 / 待确认 17）

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 `主.次.修订`。

## [0.1.0] - 2026-10-27

### 新增

**仓库初始化**，建立 11 个分类与结构化登记表：

- `docs/01-asr.md` — ASR：FunASR、SenseVoice、Qwen3-ASR、GLM-ASR、Whisper 系（whisper / faster-whisper / WhisperX / whisper.cpp）、Parakeet、Moonshine、Vosk、WeNet、Voxtral、CocktailASR-1、MOSS-Transcribe-Diarize
- `docs/02-tts.md` — TTS：Qwen3-TTS、OmniVoice、CosyVoice、IndexTTS、GPT-SoVITS、F5-TTS、OpenVoice v2、Coqui/XTTS、Kokoro、Piper、MeloTTS、Chatterbox、Fish-Speech、Spark-TTS、Pocket TTS
- `docs/03-speech-to-speech.md` — 全双工 / 端到端：Moshi、Hibiki、Unmute、Qwen-Omni、GLM-4-Voice、Step-Audio 2、Ultravox、MiniCPM-o
- `docs/04-voice-agent.md` — 编排：LiveKit Agents、Pipecat、Vocode、Bolna、TEN Framework、Rasa
- `docs/05-diarization.md` — 说话人：pyannote.audio、3D-Speaker、DiariZen、sherpa-onnx、NeMo、WeSpeaker、MOSS-Transcribe-Diarize
- `docs/06-on-device.md` — 端侧：sherpa-onnx（v2.0.0）、whisper.cpp、llama.cpp、CTranslate2、ONNX Runtime、Moonshine、Vosk、TEN VAD
- `docs/07-audio-frontend.md` — 音频前端：Silero VAD、TEN VAD、FSMN-VAD、WebRTC VAD、DeepFilterNet、RNNoise、ClearerVoice-Studio、Demucs、SpeexDSP
- `docs/08-voice-conversion.md` — 变声：RVC、Seed-VC、so-vits-svc、kNN-VC、Step-Audio-EditX
- `docs/09-speech-translation.md` — 翻译：SeamlessM4T / SeamlessStreaming、Hibiki、Whisper+NLLB 级联
- `docs/10-meeting-desktop.md` — 会议桌面应用：Meetily、Liberty、Talktrace、Conversationaly、Auricle、meeting-summarizer、Whisper Meeting Assistant、meeting_transcript、Handy，以及 VoiceStudio（debpalash / mjlzz）辨析
- `docs/11-datasets-eval.md` — 数据集与评测口径，含"自建 30–50 条评测集"的分层构造方法

### 说明

- `data/projects.yaml` 收录 80+ 条结构化条目，代码许可与权重许可分列
- 初始版本的会议应用部分来自 2026-10 的一份专项梳理（见 `docs/00-原始梳理-会议转写与VoiceStudio.txt`），已重组为可维护的表格与条目
- 所有条目 `verified` 为 `2026-10`，星数与版本号仅在有来源时记录

### 待办

- [ ] 补充 `docs/` 中标注 `unknown` 的许可证信息
- [ ] 增加"语音数据标注工具"分类（Label Studio、Praat、ELAN）
- [ ] 增加"语音评测/测试工具"分类（如自动 WER 计算脚本）
- [ ] 建立每周自动扫描新项目的流程
