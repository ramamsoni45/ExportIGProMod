# 🚀 IG Export Pro

> A powerful, privacy-first browser extension for extracting Instagram followers and following lists directly into clean **CSV** and **Excel (XLSX)** files with **unlimited exports**, **queue processing**, **random safety delays**, and **mobile browser support**.

---

## ✨ Features

- **♾️ Unlimited Exports**: No 550 or 50 profile caps. Scrapes all followers and following without artificial paywalls or limitations.
- **📥 Single & Queue Batch Mode**:
  - **Single Mode**: Export followers/following for any single Instagram profile or URL.
  - **Queue Mode**: Paste multiple accounts (one per line or comma-separated). The tool extracts each profile sequentially, auto-saves its CSV, pauses for a safety cooldown, and automatically continues to the next account.
- **🎲 Random Safety Delay Range (5000ms – 9000ms)**: Randomizes request delays to emulate human behavior and avoid Instagram rate limit cooldowns.
- **⚡ Auto-Save CSV on Completion**: Automatically generates and downloads the `.csv` file upon extraction without requiring manual clicks.
- **🔔 Notifications & Audio Chime**: Native desktop/browser notifications and an audio chime sound when your extraction finishes.
- **📱 Mobile Browser Support**: Fully responsive layout designed for mobile Chromium browsers (Kiwi Browser, Lemur, Chrome on Android, etc.) with touch-friendly controls.
- **📊 Rich Data Fields**: Export User ID, Username, Full Name, Profile Pic URL, Verification Status, and more.

---

## 🛠️ Installation Guide

### Option 1: Chrome / Edge / Brave / Opera (Desktop)

1. **Download / Clone** this repository to your computer:
   ```bash
   git clone https://github.com/YOUR_USERNAME/ig-export-pro.git
   ```
   *(or click **Code > Download ZIP** on GitHub and extract it)*.
2. Open your browser and navigate to the Extensions page:
   - **Google Chrome**: `chrome://extensions`
   - **Microsoft Edge**: `edge://extensions`
   - **Brave**: `brave://extensions`
3. Enable **Developer mode** (toggle located in the top-right corner).
4. Click the **Load unpacked** button.
5. Select the folder containing `manifest.json` (the project directory).
6. **IG Export Pro** is now installed and ready to use! Pin it to your toolbar for quick access.

---

### Option 2: Android (Kiwi Browser / Lemur Browser)

1. Download the repository as a `.zip` on your Android device and extract it using a file manager.
2. Open **Kiwi Browser** or **Lemur Browser**.
3. Go to `chrome://extensions`.
4. Enable **Developer mode**.
5. Tap **+ (from .zip / .crx / folder)** or **Load unpacked** and select the extracted project folder.

---

## 📖 How to Use

1. **Log in to Instagram**: Open [instagram.com](https://instagram.com) in your browser and ensure you are logged into your account.
2. **Open IG Export Pro**: Click the extension icon in your toolbar, then click **"Export Instagram data"**.
3. **Configure Options**:
   - **Mode**: Choose between **Single Mode** or **Queue Mode**.
   - **Target(s)**: Enter username(s) like `@cristiano` or full Instagram profile URLs.
   - **Delay**: Keep **Random delay range** enabled (`5000ms - 9000ms`) for best safety.
   - **Type**: Select **Followers** or **Following**.
   - **Auto-Save**: Ensure **Auto-save CSV** is checked for instant downloads.
4. **Start Extraction**: Click **"Start parsing"**.
5. **Download**: As soon as extraction finishes, your `.csv` file will download automatically, or you can manually click **Save to CSV** / **Save to XLS/Excel**.

---

## 🛡️ Best Practices & Rate Limits

- **Avoid Aggressive Scraping**: Instagram monitors rapid API calls. We recommend using a random delay between `5000ms` and `9000ms` (or higher for large accounts).
- **Cooldown Mode**: If Instagram temporarily rate limits requests, the extension will automatically pause in **Cooldown Mode** and safely retry after the cooldown expires.
- **Account Safety**: For high-volume exports, consider using a secondary/throwaway Instagram account to protect your main profile.

---

## 📁 Repository Structure

```
├── _locales/           # Multi-language translations (54 languages)
├── css/                # Responsive CSS styles (export.css, popup.css)
├── html/               # UI pages (export.html, popup.html, welcome.html)
├── icons/              # Extension icons (16px, 32px, 48px, 128px, 300px)
├── images/             # Visual assets & tutorial graphics
├── js/                 # Extension logic (export.js, popup.js, background.js)
├── manifest.json       # Manifest V3 configuration
├── .gitignore          # Git ignore file
└── README.md           # Documentation
```

---

## ⚖️ Disclaimer

This extension is an independent open-source tool developed for personal data backup and research purposes. It is **not** affiliated with, endorsed, or sponsored by Instagram or Meta Platforms, Inc. Use responsibly in accordance with Instagram's Terms of Service.
