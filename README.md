# 📒 Life Ledger

**Your personal diary, trading journal and life-lessons tracker in a single HTML file.**
Plan your day, build habits, track goals, journal every trade, manage money and risk, and keep your trading psychology in front of you, on phone and desktop, with no server and no sign-up.

> Your data stays in **your browser** (and optionally your **own** Google Sheet). Nothing is sent anywhere else.

---

## ✨ Features

| Area | What you get |
|---|---|
| ⚡ **Dashboard** | All-round daily score, recent activity from every tab, 12 live tiles (Diary, Checklists, Watchlist, Market Knowledge, Trading Styles, Market Plan, Goals, Money, Trades, Learning, Strengths, Notes), daily mindset quote, today's market plan, task & habit score, goals progress, risk & money status, week view, overdue warnings |
| 🎯 **Goals** | Milestones, progress history, linked habits, tap-to-expand cards, duplicate goal |
| 🔥 **Habits** | Weekly consistency grid, streaks, drag to reorder, daily reminders |
| 📔 **Diary** | Real notebook with page-flip. Left page = previous day, right page = selected day split into Morning / Afternoon / Evening / Night. Rich text (headings, sub-headings, bold, highlight, colours, bullets, checklists), mood, special-day ribbon, calendar + search, full look customisation |
| 📋 **Daily Plans** | Tasks with priority, time of day, repeat (daily / weekdays / weekly / monthly / yearly / custom days), bulk actions for overdue tasks |
| 🗺️ **Market Plan** | Pre-market bull / bear / neutral scenarios, key levels, post-market analysis, duplicate plan |
| 🏛️ **Market** (hub) | One tab with four sub-tabs: Checklists, Watchlist, Trading Styles and Market Knowledge |
| ✅ **Checklists** | Day, Trading and time-based Market Analysis checklists. Daily / weekly / monthly / yearly, tick boxes, notes, auto-create for the next period, copy / duplicate |
| ⭐ **Watchlist** | Search F&O stocks, reason for adding, 11-star bearish ↔ neutral ↔ bullish strength, evening review, hit rate |
| 🧭 **Trading Styles** | Intraday / Swing / Long-term plans by bullish, bearish or sideways market, for Stocks, Futures, Options Buyer or Options Writer (CE / PE), with rating, confidence, improvements and results log |
| 🎓 **Market Knowledge** | Daily "what I learned", institution and algo thinking, tags, recall mode with spaced review, learning streak |
| 📈 **Trading** | Risk settings, position-size calculator, strategies with pre-trade rule checklists, win / loss / drawdown stats |
| 📓 **Trade Journal** | Live and Paper trades, ongoing trades with live P&L, filters, R:R, duplicate trade |
| 💰 **Money Tracker** | Income & expenses, categories, budgets, calendar heatmap, duplicate entry |
| 🧘 **Psychology & ✨ Motivation** | Your own rules and quotes that rotate on the dashboard |
| 🧠 **Learning** | Searchable learning journal with tags |
| 📊 **Analytics** | All-tabs section (daily score, diary words & mood, knowledge, checklists, watchlist bias, strategies, market-plan follow rate, money, all-activity heatmap), task / habit trends, P&L curve, drawdown, activity heatmap, pie charts |
| 🧾 **Log** | Last 150 activities (added / edited / deleted / completed) across every tab, filter + search, tap an entry to jump to that item. Stored locally and synced to your Sheet |
| 📅 **Calendar** | Tasks, habits, trades and money in one monthly view |
| 💪 **Strengths** | Strengths & weaknesses with a self-assessment radar |
| 📝 **Notes** | Colourful sticky-note board |
| 🤖 **Assistant** | Optional chat + voice helper with an on-device Gemma 3 270M model (see below) |

### Quality-of-life
- 📴 **Offline mode**: a header pill and banner show when the internet is gone. Keep editing; changes are saved on the device and uploaded to your Sheet automatically when you are back online
- ☁️ **Automatic sync, no prompts**: opening the app pulls the Sheet to the device; if unsent offline changes exist they are merged with the Sheet and uploaded instead; every edit uploads a moment later
- 📲 **Installable & offline (PWA)**: add it to your home screen; a service worker keeps the app and assistant files available with no internet
- ⏱ **Header clock** in 12-hour AM/PM format (seconds hidden on phones to save room), visible on mobile too
- 🌙 Dark / ☀️ Light theme
- 🔎 Global search
- ↺ **Popup recovery**: if a popup closes by accident, your half-filled details come back automatically; the **↺** button resets it to a fresh form
- 🛡️ Selecting text in a popup and releasing the mouse outside no longer closes it
- 📋 Duplicate buttons on goals, market plans, strategies, trades and money entries

---

## 🤖 Assistant (optional, on-device AI)

Tap the **🤖 AI** pill in the header to open the chat. It works on phone and desktop. Nothing leaves your device.

**Header and panel**
- Switch on/off, 🗑️ clear chat, **–** minimize / **▢** maximize (remembered), ✕ close
- Chat box grows as you type: **Enter** sends, **Shift+Enter** adds a new line; ➤ becomes ⏹ while the AI is answering
- 🎤 voice input (and optional spoken replies / hands-free mode in *Settings & Model Status*)
- Quick chips: Summarize this tab, Today, Overall, Tip

**Mode button (beside 🎤): tap to cycle**

| Icon | Mode | What happens |
|---|---|---|
| ⚙️ | **Rules** | Instant commands only, no model. `/gemma` or `ai …` still asks Gemma |
| 🔀 | **Mixed** (default) | Rules answer commands first; anything else goes to Gemma |
| 🤖 | **AI only** | Every message goes to Gemma. Slash commands and Yes/No buttons still work |

Asking Gemma explicitly never changes your chosen mode.

**Answer length:** ⚡ Quick · ⚖️ Normal · 🔬 Deep (long structured analysis). Save an answer with **/save**, open **📚 Saved**, or **/download** it as `.md`.

**Slash commands:** `/gemma` (`/g`, `/ai`), `/quick`, `/normal`, `/deep`, `/save`, `/saved`, `/download`, `/stop`, `/clear`, `/help`.

**What it can do by rules (no model):** add / complete / delete tasks, goals, habits, money entries, notes and checklists across tabs, open tabs, and summarize any tab. Changes ask you to confirm first (switchable) and can be undone. The model never edits your data.

**Example questions**

⚙️ *Rules (instant, no model; changes ask you to confirm):*

| Type this | What happens |
|---|---|
| `add task call mom tomorrow at 6 pm` | Adds a task |
| `complete task call mom` · `reopen task …` · `delete task …` | Updates that task |
| `move task call mom to 12 Dec` | Changes its date |
| `tomorrow plan` · `overdue` | Lists tomorrow's tasks / overdue tasks |
| `add goal read 12 books by 31 December` · `set goal read to 40%` | Adds a goal / sets progress |
| `add habit walk` · `tick habit walk` | Adds a habit / ticks it for today |
| `spent 250 on lunch` · `earned 5000 salary` | Adds an expense / income |
| `how much did I spend on food this month` | Money total from your data |
| `diary good day` · `note: buy milk` | Adds a diary line / sticky note |
| `add learning: gap fill rules` | Adds a learning entry |
| `add RELIANCE to watchlist because breakout` | Adds a stock with a reason |
| `create checklist Morning: wake up, walk, plan` · `tick checklist item walk` | Makes a checklist / ticks an item |
| `summarize this tab` · `summarize goals` · `open money tab` | Instant summary / opens a tab |
| `undo` · `help` | Undoes the last change / lists commands |

🤖 *AI (Gemma; in Mixed, anything the rules do not match; in AI only, everything; or start with `/gemma`):*

| Type this | Answer comes from |
|---|---|
| `how do I add an expense?` | App guide (Money tab) |
| `where do I see my streaks?` | App guide |
| `what is Mixed mode?` | App guide |
| `/gemma summarize my pending tasks` | Your planner data |
| `/deep how am I doing overall?` | Your data, long structured analysis |
| `/quick what should I focus on today?` | Your data, one or two sentences |
| `/gemma give me one productivity tip` | General chat |
| `create 10 intraday trading checklist` | AI drafts items, you confirm before saving |

Tip: use rules to *change* things (they are exact) and Gemma to *explain, summarize or advise*. A small model can be wrong, so check numbers against the tab.

**Smarter small-model answers (Gemma 3 270M)**
- A built-in **app guide** describes every tab, its buttons and settings, with sample answers. "How do I…" and "where is…" questions are answered from the matching guide entries
- Questions about your planner (tasks, money, trades…) get a compact snapshot of your own data, with the question last
- General chat gets a short prompt and low randomness, so replies stay on topic
- The bubble tag shows the source: guide, data or chat

**Model file (Gemma 3 270M)**
- Download once (~280 MB) or **load a local file** (`.gguf`, `.task` or `.litertlm`) from *Settings & Model Status*
- The model is stored inside the app (browser storage, protected from auto-cleaning when the browser allows it). On later starts the assistant only asks **Load now / Not now**. You do not pick the file again
- Desktop browsers can also keep a link to the file for a one-tap re-link if the stored copy was cleared; phones rely on the stored copy
- The model unloads when idle to save memory

**Privacy:** the assistant never reads or shows your Google Sync secret token, Web App URL or Hugging Face token. Questions about them are refused and any such text is hidden before it reaches the model.

---

## 🚀 Quick start

### Use it locally
1. Download `index.html`.
2. Open it in any modern browser. That's it.
3. For the **AI assistant** and offline install, serve the project files over `https://` or `http://localhost` (browsers block the model and storage on `file://`). Keep `llai-engine.js`, `sw.js` and `manifest.webmanifest` next to `index.html`.

### Host it free on GitHub Pages (access from phone & desktop)
1. Create a new GitHub repository.
2. Upload `index.html`, `llai-engine.js`, `sw.js`, `manifest.webmanifest` and `README.md`.
3. Go to **Settings → Pages**, choose **Deploy from a branch → `main` → `/ (root)`**, and save.
4. Open `https://<your-username>.github.io/<repo-name>/` on any device.

---

## ☁️ Sync between devices (optional)

The app can sync through **your own Google Sheet** using a small Google Apps Script web app.

1. Paste `Code.gs` into your Google Sheet (Extensions → Apps Script), set your own secret `TOKEN` there (never in GitHub), then deploy it as a web app and note its **Web App URL**.
2. In the app, open **Settings → Google Sheet Sync**.
3. Enter the URL and token, then click **Save & Connect**.
4. Repeat on each device. Changes upload automatically a few seconds after you make them and download when you return to the app.

The URL and token are saved only in that device's browser storage. They are never part of this repository.

---

## 💾 Backup & restore

Open **⬇️ Backup** (header or Settings) to choose exactly what to export:

- Pick sections (Tasks, Habits, Market Plans, Trades, Money, Goals, and more)
- Pick **a single year** to keep each JSON file small
- Year-based / partial files are **merged** on import, so nothing else is overwritten
- A full backup restores everything

Keep regular backups. Clearing browser data erases the local copy.

---

## 🔒 Privacy & security checklist

- ✅ All data lives in your browser's `localStorage` (and your private Google Sheet if you enable sync)
- ❌ **Never commit backup `.json` files** to a public repo
- ❌ **Never hard-code** the sync URL or token in the HTML
- 🔑 Use a long, random token (30+ characters)
- 🔐 Keep the Google Sheet private and use 2-step verification on your Google account
- ℹ️ GitHub Pages sites are public. Anyone with the link can open the app, but they will see an empty app because the data is not in the file.

---

## 🛠️ Tech

- Single file: plain **HTML + CSS + vanilla JavaScript**, with no framework and no build step
- Charts drawn on `<canvas>`
- Fonts: Space Grotesk, JetBrains Mono, Instrument Serif (Google Fonts)
- Storage: browser `localStorage`, optional Google Apps Script sync
- AI: Gemma 3 270M on-device via `llai-engine.js` (wllama / llama.cpp WebAssembly for phones and desktop, optional MediaPipe WebGPU and LiteRT-LM engines); the model is kept in the browser's private file storage
- PWA: `sw.js` caches the app shell; `manifest.webmanifest` makes it installable

---

## 🗂️ Project structure

```
.
├── index.html            # the whole app (including the assistant)
├── llai-engine.js        # on-device model loader / runner for the assistant
├── sw.js                 # service worker (offline cache)
├── manifest.webmanifest  # installable app info
├── Code.gs               # Google Apps Script for Sheet sync (keep the TOKEN as a placeholder!)
└── README.md
```

---

## ⚠️ Disclaimer

This is a personal journaling and planning tool. It is **not** financial advice, and nothing in it recommends any trade or investment.
