# Voice-Synced Teleprompter (廣東話 / English 語音提詞器)

A lightweight, single-file web teleprompter that listens to your voice in real time and scrolls automatically as you speak. Supports **Cantonese (`yue-Hant-HK` / `zh-HK`)**, **English (`en-US` / `en-GB`)**, and **mixed Cantonese–English** scripts.

一個輕量、單一 HTML 檔嘅語音跟隨提詞器，即時聽住你講到邊就自動捲到邊。支援 **廣東話**、**英文** 同 **中英夾雜** 講稿。

---

## Features | 主要功能

- **Real-time Voice Tracking (語音跟讀捲動)**
  - Uses the browser's built-in **Web Speech API** (`continuous` + `interimResults`).
  - Matches Chinese characters individually and English words as whole tokens, with homophone / Traditional–Simplified tolerance for smoother Cantonese tracking.
  - Spoken words dim automatically; the current position stays highlighted and scrolls smoothly to the reading guide line.
  - Auto-reconnects when Chrome pauses continuous speech recognition after silence.
  - Click any word in the script to jump directly to that position.
- **Customizable Appearance (外觀自訂)**
  - Font size (`20px` – `110px`), line height, content width, and reading guide position.
  - 6 quick high-contrast color presets (black, dark grey, forest green, navy blue, warm cream, white) plus custom background & text color pickers.
  - Mirror mode (horizontal flip for beam-splitter teleprompter glass).
  - Collapsible toolbar for distraction-free presenting.
- **Fallback Auto-Scroll (備援自動捲動)**
  - Built-in smooth auto-scroll with adjustable speed for silent rehearsals or unsupported browsers.
- **Local Auto-Save (自動儲存)**
  - Your script and preferences are saved automatically in your browser's `localStorage`.

---

## Keyboard Shortcuts | 快捷鍵

| Key | Action |
| --- | --- |
| `Space` | Start / stop voice tracking (開始 / 暫停語音跟讀) |
| `R` | Reset to the beginning (重置到開頭) |
| `E` | Open script editor (編輯講稿) |
| `M` | Toggle mirror mode (鏡像翻轉) |
| `H` | Hide / show toolbar (隱藏 / 顯示工具列) |

---

## How to Use | 使用方法

1. Open the hosted page (e.g., via **GitHub Pages**) in **Google Chrome** or **Microsoft Edge** (best support for `yue-Hant-HK`).
2. Click **✎ 改稿** (`E`) to paste your script and click **套用並儲存**.
3. Select the recognition language:
   - **廣東話 (粵+EN)** for Cantonese or Hong Kong code-switched Cantonese/English scripts.
   - **English (US / UK)** for pure English scripts.
   - **中文 (香港)** as an alternative if `yue-Hant-HK` is unavailable on your device.
4. Click **🎤 開始跟讀** (`Space`) and allow microphone access when prompted.

### Local Testing | 本機運行

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/index.html` in Chrome.

---

## Why Host on GitHub Pages Instead of Google Apps Script?

Google Apps Script (`Code.gs`) is included for reference, but its Web App serves HTML inside a cross-origin sandboxed `<iframe>` that restricts microphone access (`not-allowed`) in Chrome. Hosting `index.html` on **GitHub Pages** (or any `https://` / `localhost` origin) gives the browser normal microphone permission access.

---

## Privacy | 私隱說明

- Your script and display settings are stored **only in your browser's `localStorage`**. Nothing is uploaded to any server or repository.
- Voice recognition relies on your browser's built-in Web Speech API.

---

## Files | 檔案說明

- `index.html` — Complete standalone teleprompter web app (HTML + CSS + JS in one file).
- `Code.gs` — Optional Google Apps Script wrapper (kept for reference).
