<p align="center">
  <img src="assets/icon.png" width="120" alt="AI Subtitle Translator icon">
</p>

<h1 align="center">AI Subtitle Translator for Mac</h1>

<p align="center">
  Live subtitles for any call on your Mac, in your own language.<br>
  People speak English, you read it in Roman Urdu, Urdu, Hindi, Punjabi, Arabic and more.
</p>

<p align="center">
  <a href="https://github.com/Quaid5050/ai-subtitle-translator-mac/releases/latest/download/AI-Subtitle-Translator-mac.zip"><b>⬇ Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://ai-subtitle-translator-app.vercel.app">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Quaid5050/ai-subtitle-translator-mac/releases">All releases</a>
</p>

<p align="center">
  <img src="assets/preview.png" width="760" alt="AI Subtitle Translator preview">
</p>

## What it does

- **Works with any app** on your Mac: Google Meet, Zoom, Microsoft Teams, Discord in a browser, YouTube, webinars.
- **About a second behind:** the translated line appears 0.9 to 1.7 seconds after a sentence ends.
- **Floating glass panel** over every app. Drag it, resize it, pause, clear, hide or close it.
- **Call audio, your voice, or both**, with an echo filter so lines don't show twice.
- **Bring your own AI:** Groq (free key), OpenAI, OpenRouter or any OpenAI-compatible server.

## Install

### Easiest: one line in Terminal (no Apple warning)

Open **Terminal** (press ⌘ Space, type "Terminal"), paste this and press Return:

```bash
curl -fsSL https://ai-subtitle-translator-app.vercel.app/install.sh | bash
```

It downloads the latest release from this page, puts the app in Applications and opens it.
Run the same line again any time to update. [Read the script](https://ai-subtitle-translator-app.vercel.app/install.sh) first if you like.

### Or download the zip

1. **[Download the zip](https://github.com/Quaid5050/ai-subtitle-translator-mac/releases/latest/download/AI-Subtitle-Translator-mac.zip)** and open it.
2. Drag **AI Subtitle Translator** into your **Applications** folder.
3. Open it. The first time, macOS may say it cannot check the app for malicious software, because the app is not yet notarized by Apple:
   - Open **System Settings › Privacy & Security**, scroll down and press **Open Anyway**, then confirm.
   - You only do this once.
4. When asked, press **Allow** so the app can hear the call audio (and the microphone, if you use "My Voice").

## First use

1. In the **AI Model** tab, choose a provider and paste your API key. A free Groq key works well: [console.groq.com › API Keys](https://console.groq.com/keys).
2. Press **Test connection**.
3. In the **Subtitles** tab, pick **Translate to** (Roman Urdu, Urdu, Hindi…).
4. Press **Start** and join your call.

> Using Discord? Open it in Chrome (discord.com/app). The Discord desktop app hides its call audio from other apps.

## Requirements

- macOS 26 or later
- A free Groq key, or another AI provider key

## Privacy

- Speech is turned into text **on your Mac** with Apple's on-device speech model. No audio is uploaded.
- Only the short English text of each sentence is sent to the AI service you choose, for translation.
- Your API key is stored in the macOS Keychain.
- The subtitle panel is hidden from screen sharing and recordings.

---

This repository holds the downloads only. Questions or problems? [Open an issue](https://github.com/Quaid5050/ai-subtitle-translator-mac/issues).
