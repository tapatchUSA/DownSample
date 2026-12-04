<p align="center"><img src="downsample-icon.png" width="112" alt="DownSample icon"></p>
<h1 align="center">DownSample</h1>
<p align="center"><b>Shrink any video or audio. GPU-fast, no FFmpeg.</b></p>
<p align="center">Video & Audio Shrinker · Windows 10/11 · x64 · ~4 MB · Free for personal use</p>
<p align="center"><a href="https://github.com/tapatchUSA/DownSample/releases/latest"><b>⬇ Download DownSample 1.0.8</b></a> &nbsp;·&nbsp; <a href="https://tapatch.com/tools/downsample/">tapatch.com/tools/downsample</a></p>

<p align="center">
<img src="screenshots/downsample-v1.0.0-queue.png" alt="DownSample v1.0.0 — Batch queue"><br>
<img src="screenshots/downsample-v1.0.0-preview.png" alt="DownSample v1.0.0 — Preview" width="49%"> <img src="screenshots/downsample-v1.0.0-settings.png" alt="DownSample v1.0.0 — Settings" width="49%">
</p>

> Built because every 'small file' tool either bundles FFmpeg, uploads your video, or chokes through a folder one file at a time. DownSample uses the GPU encoder Windows already ships and runs the whole queue in parallel.

## What it does

DownSample shrinks videos and audio to save disk space — without FFmpeg and without uploading anything. It drives Windows Media Foundation — the OS's own licensed H.264 / AAC — and encodes on your GPU's hardware blocks (NVIDIA, AMD, or Intel iGPU) via Direct3D 11. Drop in files or a whole folder, pick a target height (4K down to 240p or custom), aspect ratio, quality, and audio bitrate, then shrink the entire queue in parallel across every CPU and GPU you have. Preview your settings on a single file first, keep or replace originals, and add a name suffix. No bundled codec, no network, no telemetry — your media never leaves the machine.

[![Watch on YouTube](https://img.youtube.com/vi/s6ncZLvSq0k/hqdefault.jpg)](https://www.youtube.com/watch?v=s6ncZLvSq0k)

## Features

A full batch transcoder in one tiny binary. Here are the highlights.

**⚡ GPU hardware encode**  
Encodes on your GPU's dedicated video block via Windows Media Foundation + Direct3D 11 — NVIDIA, AMD, or Intel iGPU. Run on GPU, CPU, or both together.

**🚫 No FFmpeg, no upload**  
Uses the H.264 / AAC codecs Windows already licenses — nothing bundled, nothing installed, nothing sent anywhere. Fully offline.

**📐 Resolution + aspect**  
Downscale by height — 4K, 2K, 1080p, 720p, 480p, 360p, 240p, or custom — keeping aspect ratio or stretching to 16:9, 4:3, 1:1, 21:9, or your own.

**🎚️ Quality + audio control**  
High / Balanced / Small / Tiny quality presets and audio bitrate from Auto down to off — dial the size-versus-quality trade-off exactly.

**📦 Parallel batch queue**  
Drop a whole folder (subfolders included) and shrink every file at once across all your CPU cores and GPUs. Sort by added, name, size, or space saved.

**👁️ Preview before committing**  
Try your settings on one file first and see the result before running the whole batch. Keep originals or replace them once a smaller copy is made.

## Limitations

- Windows 10/11 only. Encodes the formats Windows Media Foundation supports (H.264 / HEVC video, AAC audio in MP4/MOV and common containers); exotic or patent-encumbered formats without a Media Foundation codec aren't covered. Hardware-encode quality depends on your GPU's encoder.

## What's new in 1.0.8

- Same font and text sizes as the other TAPATCH apps, so most text is a little bigger
- New UI size in Settings → Size and window: text, buttons and panels get bigger or smaller together (60–200%). Ctrl + and Ctrl − work too, Ctrl 0 goes back to 100%
- The window opens where you left it, on the same screen and at the same size. Or pick Full screen under When the window opens
- The savings tag in the file list no longer overlaps the new file size

Release notes for every version are on the [Releases](https://github.com/tapatchUSA/DownSample/releases) page and in [release-notes/](release-notes/).

## Install

1. Download **DownSample-Setup-1.0.8.exe** from the [latest release](https://github.com/tapatchUSA/DownSample/releases/latest) or from [tapatch.com](https://tapatch.com/tools/downsample/).
2. Run it. The installer and the app come in 10 languages.
3. Accept the Terms of Service on first launch.

Windows may show a SmartScreen warning for new downloads. Click **More info → Run anyway**.

Or with [Scoop](https://scoop.sh):

```powershell
scoop bucket add tapatch https://github.com/tapatchUSA/packages
scoop install tapatch/downsample
```

## All versions

| Version | Released | Installer | VirusTotal | SHA-256 |
|---|---|---|---|---|
| [1.0.8](https://github.com/tapatchUSA/DownSample/releases/tag/v1.0.8) | 2026-11-27 | [DownSample-Setup-1.0.8.exe](https://github.com/tapatchUSA/DownSample/releases/download/v1.0.8/DownSample-Setup-1.0.8.exe) | [1 / 68](https://www.virustotal.com/gui/file/8ebaf3cc750aad856151709e974250da11c7ca6fa1dbf446a86e949ba334b310/detection) | `8ebaf3cc750aad85…` |
| [1.0.7](https://github.com/tapatchUSA/DownSample/releases/tag/v1.0.7) | 2026-11-11 | [DownSample-Setup-1.0.7.exe](https://github.com/tapatchUSA/DownSample/releases/download/v1.0.7/DownSample-Setup-1.0.7.exe) | [1 / 71](https://www.virustotal.com/gui/file/87281f6fc9f9951f0b1e8662c464a4b5ec75e23cadb7322ecb5186ac9e35977d/detection) | `87281f6fc9f9951f…` |
| [1.0.6](https://github.com/tapatchUSA/DownSample/releases/tag/v1.0.6) | 2026-11-07 | [DownSample-Setup-1.0.6.exe](https://github.com/tapatchUSA/DownSample/releases/download/v1.0.6/DownSample-Setup-1.0.6.exe) | [1 / 71](https://www.virustotal.com/gui/file/d30e633dfb1c43f886d4d055ca30de28fcd2ad8b3233f9d53678d89e9674bebd/detection) | `d30e633dfb1c43f8…` |
| [1.0.5](https://github.com/tapatchUSA/DownSample/releases/tag/v1.0.5) | 2026-11-05 | [DownSample-Setup-1.0.5.exe](https://github.com/tapatchUSA/DownSample/releases/download/v1.0.5/DownSample-Setup-1.0.5.exe) | [1 / 71](https://www.virustotal.com/gui/file/e394f5e51794e88d4170735af461ad5c67979443849c1105ee581b5f7b23250e/detection) | `e394f5e51794e88d…` |
| [1.0.4](https://github.com/tapatchUSA/DownSample/releases/tag/v1.0.4) | 2026-10-18 | [DownSample-Setup-1.0.4.exe](https://github.com/tapatchUSA/DownSample/releases/download/v1.0.4/DownSample-Setup-1.0.4.exe) | [0 / 70](https://www.virustotal.com/gui/file/8b484b062e3ddaab2ea73cd4da2ae0952f46de229a12a668808ba4df07c4a652/detection) | `8b484b062e3ddaab…` |
| [1.0.3](https://github.com/tapatchUSA/DownSample/releases/tag/v1.0.3) | 2026-10-17 | [DownSample-Setup-1.0.3.exe](https://github.com/tapatchUSA/DownSample/releases/download/v1.0.3/DownSample-Setup-1.0.3.exe) | [0 / 71](https://www.virustotal.com/gui/file/6db8b47042761b2b195e3d9f177d03a40a196d1cdc9a10a75645110cde3525b6/detection) | `6db8b47042761b2b…` |
| [1.0.2](https://github.com/tapatchUSA/DownSample/releases/tag/v1.0.2) | 2026-10-01 | [DownSample-Setup-1.0.2.exe](https://github.com/tapatchUSA/DownSample/releases/download/v1.0.2/DownSample-Setup-1.0.2.exe) | [0 / 68](https://www.virustotal.com/gui/file/ba0d3fc38c564ae9ed2074a2cba16bd910b012edf9a3ddde53cd13de067c8eeb/detection) | `ba0d3fc38c564ae9…` |
| [1.0.1](https://github.com/tapatchUSA/DownSample/releases/tag/v1.0.1) | 2026-09-30 | [DownSample-Setup-1.0.1.exe](https://github.com/tapatchUSA/DownSample/releases/download/v1.0.1/DownSample-Setup-1.0.1.exe) | [0 / 53](https://www.virustotal.com/gui/file/d51c6dc3eb2278dea16fc34a3454055b559465e64f51d20058e4833a658c2f8f/detection) | `d51c6dc3eb2278de…` |
| [1.0.0](https://github.com/tapatchUSA/DownSample/releases/tag/v1.0.0) | 2026-09-16 | [DownSample-Setup-1.0.0.exe](https://github.com/tapatchUSA/DownSample/releases/download/v1.0.0/DownSample-Setup-1.0.0.exe) | [0 / 70](https://www.virustotal.com/gui/file/a1fb71809ef00a69384ff226d37a0e8ce135b14cea8ab3ecbd3d79029567dbf1/detection) | `a1fb71809ef00a69…` |

## Security

Every installer is scanned on VirusTotal before release. DownSample 1.0.8: **1 / 68** engines flag it · [view report](https://www.virustotal.com/gui/file/8ebaf3cc750aad856151709e974250da11c7ca6fa1dbf446a86e949ba334b310/detection)

**SHA-256**
```
8ebaf3cc750aad856151709e974250da11c7ca6fa1dbf446a86e949ba334b310
```

## Built with

Rust · egui · eframe · Media Foundation · Direct3D 11

## License

Free for personal use. Business or commercial use requires a paid license (see [tapatch.com/terms](https://tapatch.com/terms/)). Full terms: [tapatch.com/terms/software](https://tapatch.com/terms/software/). Summary: [LICENSE](LICENSE).

This repository holds the official installers and release notes.

---

**[tapatch.com](https://tapatch.com)**: small tools, serious quality. Built solo, shipped with care.
