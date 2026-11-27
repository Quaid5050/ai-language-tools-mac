<p align="center">
  <img src="assets/icon.png" width="120" alt="AI Language Tools icon">
</p>

<h1 align="center">AI Language Tools for Mac</h1>

<p align="center">
  Every call, video and email, in the language you know best.<br>
  Live translated subtitles for anything playing on your Mac, plus AI writing tools in every app.
</p>

<p align="center">
  <a href="https://github.com/Quaid5050/ai-language-tools-mac/releases/latest/download/AI-Subtitle-Translator-mac.zip"><b>⬇ Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://ai-language-tools.vercel.app">Website</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Quaid5050/ai-language-tools-mac/releases">All releases</a>
</p>

<p align="center">
  <img src="assets/preview.png" width="760" alt="AI Language Tools: live subtitles over a call">
</p>

## What it does

### Live subtitles: they speak, you read it in yours
- **Any audio on your Mac:** Google Meet, Zoom, Teams, Discord in a browser, YouTube, movies, webinars.
- **18 spoken languages in, 23 out:** Roman Urdu, Urdu, Hindi, Roman Hindi, Punjabi, Pashto, Sindhi, Bengali, Arabic,
  Persian, Turkish, Chinese, Spanish, French, German, Portuguese, Russian, Italian, Japanese, Korean, Indonesian,
  Malay, and "English, improved".
- **About a second behind:** each line appears roughly a second after the sentence ends.
- **Call audio, your voice, or both**, with an echo filter so lines don't show twice.
- **Floating glass panel** over every app: drag, resize, pause, clear, hide. AI on or off right on the panel.
- **Private on screen:** the panel is left out of screenshots, recordings and screen sharing.

### Writing tools, in any app
- **Select text, press ⌃ Space:** fix grammar, rewrite, translate or summarise, in place or in a popup with a
  follow-up chat.
- **✨ on selected text:** select text in a page, chat or PDF and a ✨ appears; pick a command.
- **Typing assistant:** mistakes are underlined as you type, like a spell checker; hover for the fix and why.
- **Your shortcuts, your commands:** set any hotkey for subtitles (⌃ ⌥ S), the Writing popup and each command you
  create, edit and reorder (for example ⌃ ⌥ R "Polite reply").

### Your choice of AI
- **Apple Intelligence on your Mac:** free, no key, nothing leaves your Mac.
- **Groq** (free key), **OpenAI**, **OpenRouter**, or any OpenAI-compatible server you run (https, or http on this Mac
  or your local network).

## Install

### Easiest: one line in Terminal (no Apple warning)

Open **Terminal** (press ⌘ Space, type "Terminal"), paste this and press Return:

```bash
curl -fsSL https://ai-language-tools.vercel.app/install.sh | bash
```

It downloads the latest release from this page, puts the app in Applications and opens it.
[Read the script](https://ai-language-tools.vercel.app/install.sh) first if you like.

### Or download the zip

1. **[Download the zip](https://github.com/Quaid5050/ai-language-tools-mac/releases/latest/download/AI-Subtitle-Translator-mac.zip)** and open it.
2. Drag **AI Language Tools** into your **Applications** folder.
3. Open it. The first time, macOS may say it cannot check the app for malicious software, because the app is not yet
   notarized by Apple:
   - Open **System Settings › Privacy & Security**, scroll down and press **Open Anyway**, then confirm.
   - You only do this once.
4. When asked, press **Allow**: system audio (for subtitles), the microphone (if you use "My Voice") and
   Accessibility (for the writing tools in other apps).

### Updates

The app checks this page for new releases and offers them itself. It installs an update only when it is signed like
the app you have and is the version it offered; if an install fails, the app you have keeps working.

## First use

1. The first window walks you through it: permissions, then your AI. Apple Intelligence needs nothing; for Groq,
   paste a free key from [console.groq.com › API Keys](https://console.groq.com/keys).
2. **Subtitles:** pick **Translate to**, press **Start** (or ⌃ ⌥ S) and play your call or video.
3. **Writing:** select text anywhere and press ⌃ Space.

> Using Discord? Open it in Chrome (discord.com/app). The Discord desktop app hides its call audio from other apps.

## Requirements

- macOS 26 or later
- Apple Intelligence, or a key for Groq (free), OpenAI, OpenRouter or your own server

## Privacy

- **Nothing recorded:** speech becomes text on your Mac with Apple's on-device speech model; no audio is saved or sent.
- **Only text leaves your Mac,** and only to the AI service you chose. With Apple Intelligence, nothing leaves it.
- **Password fields are never read,** and text a password manager copies is never sent to the AI.
- **Your clipboard comes back** after the app pastes; a password manager's clipboard is cleared, not put back.
- **Keys in the Keychain,** never written to a file or a log.
- Text from other apps is never written to the app's log.

---

This repository holds the downloads only. Questions or problems?
[Open an issue](https://github.com/Quaid5050/ai-language-tools-mac/issues).
