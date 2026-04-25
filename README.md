# 🏥 ICD-10 AI Coder

> An AI-powered medical coding assistant that helps ICD-10 coders find accurate codes instantly — built as a single HTML file, deployable to GitHub Pages in minutes.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=flat-square&logo=github)](https://shagun.github.io/icd10-coder)
[![No Backend](https://img.shields.io/badge/Backend-None%20Required-green?style=flat-square)](.)
[![License](https://img.shields.io/badge/License-MIT-purple?style=flat-square)](LICENSE)
[![AI Powered](https://img.shields.io/badge/AI-Claude%20%26%20GPT--4o-orange?style=flat-square)](.)

---

## ✨ Features

### 4 Coding Modes
| Mode | Description |
|------|-------------|
| 📄 **Clinical Notes** | Paste full discharge summaries or progress notes — AI extracts all reportable ICD-10 codes |
| 🔬 **Disease Lookup** | Type a disease name and get the primary ICD-10-CM code plus common variants |
| 🩺 **Disease + Condition** | Combine a disease with its complication to get the most specific combination code |
| ✅ **Code Validator** | Enter any ICD-10-CM code to validate it with full description, chapter, billing status, and coding tips |

### More Highlights
- 🤖 **Dual AI support** — switch between **Claude (Anthropic)** and **GPT-4o (OpenAI)** with your own API key
- 🔒 **Privacy-first** — your API key never leaves your browser; no backend, no server
- 🌙 **Light / Dark theme** — auto-detects system preference, persists across sessions
- 📋 **Session History** — slide-in panel tracking your last 25 lookups (current session)
- ⭐ **Saved Codes** — bookmark codes to a persistent list via localStorage
- 📥 **Export CSV** — export results or saved codes to a `.csv` file
- 📋 **Copy All** — copy all suggested codes to clipboard in one click
- 🚀 **Quick Examples** — pre-filled example chips on every mode so you can test instantly
- 🎨 **Confidence visualization** — animated color-coded bars (High / Medium / Low)
- 🖥️ **Fully responsive** — works on desktop, tablet, and mobile

---

## 🖼️ Preview

| Light Mode | Dark Mode |
|:---:|:---:|
| *(Clinical Notes tab)* | *(Code Validator tab)* |

---

## 🚀 Getting Started

### Option 1 — GitHub Pages (Recommended)

1. **Fork** this repository or create a new repo and upload `index.html`
2. Go to **Settings → Pages**
3. Under **Source**, select `main` branch → `/ (root)`
4. Click **Save** — your app is live at `https://<your-username>.github.io/<repo-name>`

### Option 2 — Run Locally

```bash
# Just open the file in any browser
open index.html
# or on Windows
start index.html
```

No build tools, no npm install, no dependencies to manage.

---

## 🔑 API Key Setup

The app supports two AI providers. You need an API key from one of them:

### Claude (Anthropic) — Recommended
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Create an account and navigate to **API Keys**
3. Generate a new key (starts with `sk-ant-...`)
4. Paste it into the **API Settings** panel in the app

### OpenAI (GPT-4o)
1. Go to [platform.openai.com](https://platform.openai.com)
2. Navigate to **API Keys** and create a new key (starts with `sk-...`)
3. Paste it into the **API Settings** panel in the app

> **Your API key is never stored on any server.** It lives only in your browser session and is sent directly to the AI provider's API.

---

## 🧑‍⚕️ How to Use

### Clinical Notes
1. Select the **📄 Clinical Notes** tab
2. Paste a discharge summary, progress note, or op report
3. Click **Analyze & Get Codes** (or press `Ctrl+Enter`)
4. Review suggested codes with confidence ratings and rationale

### Disease Lookup
1. Select the **🔬 Disease Lookup** tab
2. Type a disease name (e.g., `Hypertension`, `Pneumonia`) or click a quick-example chip
3. Click **Find ICD-10 Code**

### Disease + Condition
1. Select the **🩺 Disease + Condition** tab
2. Enter the primary disease (e.g., `Type 2 Diabetes`)
3. Enter the condition/complication (e.g., `with chronic kidney disease, stage 3`)
4. Click **Get Specific Code** for the most precise combination code

### Code Validator
1. Select the **✅ Code Validator** tab
2. Enter any ICD-10-CM code (e.g., `E11.65`)
3. Click **Validate Code** to get: description, chapter, billing status, coding tips, official guidelines, and related codes

---

## 💡 Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl + Enter` | Submit current tab |
| `Escape` | Close side panel |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| UI Framework | [Tailwind CSS](https://tailwindcss.com) via CDN |
| AI (Option 1) | [Claude API](https://anthropic.com) — `claude-sonnet-4-6` |
| AI (Option 2) | [OpenAI API](https://openai.com) — `gpt-4o` |
| Storage | Browser `localStorage` (saved codes, theme preference) |
| Hosting | GitHub Pages |
| Backend | **None** |

Zero dependencies installed. Everything runs in the browser.

---

## 📁 Project Structure

```
icd10-coder/
└── index.html   ← The entire app (HTML + CSS + JS)
```

---

## ⚠️ Disclaimer

AI-generated ICD-10-CM codes are **suggestions only**. Always verify with:
- A certified professional coder (CPC / CCS)
- The official [ICD-10-CM Tabular List](https://www.cms.gov/medicare/coding-billing/icd-10-codes)
- AHA Coding Clinic guidelines

Do **not** use AI-generated codes directly for billing, claims submission, or official medical documentation without human verification.

---

## 👨‍💻 Developer

Built by **Shagun**

---

## 📄 License

MIT License — free to use, modify, and distribute.
