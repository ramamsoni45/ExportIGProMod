# 🚀 IG Export Pro

> A powerful, privacy-first browser extension for extracting Instagram followers and following lists directly into clean **CSV** and **Excel (XLSX)** files with **unlimited exports**, **queue processing**, and **multi-username support**.

---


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
   - **Delay**: Keep **Random delay range** enabled (`1000ms - 3000ms`) for best safety.
   - **Type**: Select **Followers** or **Following**.
   - **Auto-Save**: Ensure **Auto-save CSV** is checked for instant downloads.
4. **Start Extraction**: Click **"Start parsing"**.
5. **Download**: As soon as extraction finishes, your `.csv` file will download automatically, or you can manually click **Save to CSV** / **Save to XLS/Excel**.

---

## 👥 Multiple Usernames Support

**IG Export Pro** supports extracting data for **multiple usernames** in a single session!

### Single Mode
- Export followers/following for **one username** at a time.
- Quick and straightforward for single profile exports.

### Queue Mode ⭐
- Enter **multiple usernames** separated by commas or one per line.
- The extension will **automatically process** each username in sequence.
- Each export is saved as a separate CSV/Excel file with the username in the filename.
- Perfect for batch operations and bulk data collection.

**Example:**
```
@user1
@user2
@user3
```

Or:
```
@user1, @user2, @user3
```

All exports will be completed and downloaded automatically!

---

## 🛡️ Best Practices & Rate Limits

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

This extension is an independent open-source tool developed for personal data backup and research purposes. It is **not** affiliated with, endorsed, or sponsored by Instagram or Meta Platforms, Inc.
