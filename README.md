# 🌇 Senja — Mood Journal

> *Di penghujung hari, saat langit perlahan berubah jingga — singgahlah sejenak. Tuangkan rasa, baca irama hatimu, dan berdamai dengan hari yang telah kau lalui.*

A warm, private daily **journal + mood tracker** that turns scattered feelings into patterns you can actually see — and gives you a gentle **weekly AI reflection**.

> Built for the **Astro Personal AI Challenge**. A single HTML file, 100% client-side, no build step, no server. Double-click and it runs.

---

## 🚀 Live Demo

**▶ https://egaastronauts01.github.io/senja/**

Click **🎬 Demo** in the header to instantly fill the app with ~30 sample journals and explore the heatmap, trend, insights, and AI reflection. Use **🗑️ Clear all** inside the same dialog to reset.

---

## 💡 Why Senja

Journaling is easy to start and easy to quit — there's no feedback, so the habit fades. Senja makes it **light and rewarding**: jot a quick note, pick a mood, and immediately *see* your week as a color heatmap, a mood trend, and small honest patterns ("your toughest day is Thursday"). Once in a while, ask the AI for a warm, non-judgmental weekly reflection.

Because a journal is deeply personal, **privacy is the default**: everything lives in your browser, and AI runs **on-device first** so your words don't leave your machine when possible.

---

## ✨ Features

| | |
|---|---|
| **Daily journal + mood** | Multiple entries per day, 1–5 mood scale (😣😕😐🙂😄), free text, tags, optional back-dating |
| **Mood map (heatmap)** | ~18-week calendar colored by daily average mood; click a day to filter |
| **Mood trend** | Vanilla SVG sparkline (30 / 90 days), averaged per day |
| **Your Rhythms** (offline insights) | Best & toughest day, best time of day, longest streak, top tags & frequent words — all computed locally, no AI |
| **Stats** | Average mood, writing streak, % positive |
| **✨ Weekly reflection (AI)** | Warm, empathetic summary → insights → gentle suggestions → affirmation → reflective question. Saved to a reflection history; copy or **save as PDF** |
| **Search + filter** | Search text/tag/mood/date; click any tag or word to filter |
| **Writing prompts** | A gentle question to spark ideas (shuffle for another) |
| **On this day** | Resurfaces entries from the same date in earlier years |
| **Demo & data** | One-click demo dataset, clear-all, and JSON **export / import** (backup & move devices) |
| **PIN lock** | Optional PIN gate with **auto-lock after 5 min** of inactivity (light privacy, honestly labeled) |
| **Sunset / Sunrise theme** | Warm dark & light themes with a toggle |
| **Polish** | Gentle animations (respecting `prefers-reduced-motion`), responsive for phones, keyboard-accessible, focus states |

---

## 🤖 AI modes (privacy-first, hybrid)

Senja shows exactly which AI path it will use, right under the **Generate** button:

1. **🔒 On-device AI** — uses Chrome's built-in **Prompt API** (Gemini Nano) when available. **No API key, nothing leaves your device.** This is preferred.
2. **API-key AI (fallback)** — if on-device isn't available, you can add your own **Google Gemini API key** (stored only in your browser). You're warned and asked to **confirm** before any content is sent to Google. Model selection is resilient (tries `gemini-2.0-flash` → `gemini-flash-latest` → …).
3. **no AI detected** — the whole app still works fully offline; only the optional reflection is unavailable until you enable an AI path.

Get a free key at **[Google AI Studio](https://aistudio.google.com/apikey)** → paste it via the **⚙️ AI** button.

---

## 🖱️ How to use

1. Open the live demo (or download `index.html` and double-click it).
2. Pick a **mood**, write a few lines, add **tags**, and **Save journal**. (Add as many as you like per day.)
3. Watch the **Mood map**, **trend**, **stats**, and **Your Rhythms** fill in.
4. Tap **🎬 Demo** to populate sample data instantly.
5. (Optional) Tap **✨ Generate this week's reflection** — on-device if available, or set a Gemini key.
6. (Optional) Set a **🔒 PIN** and choose **🌙 / ☀️** theme.

---

## 🔐 Privacy

- **Local-first:** all journals, reflections, PIN, and settings are stored in your browser's `localStorage` only. No account, no server, no analytics.
- **On-device AI preferred:** reflection runs locally when your browser supports it.
- **Explicit consent for cloud:** using the Gemini fallback sends your last 7 days of entries to Google — only after a clear warning and confirmation.
- **No secrets in code:** your API key is never hard-coded; it lives only in your browser.
- **PIN is light privacy** (client-side gate), honestly **not strong encryption** — stated plainly in the UI.
- Use non-sensitive sample data for demos (the **🎬 Demo** dataset is fictional and safe).

---

## 🛠️ Tech

- **Single `index.html`** — inline CSS + vanilla JS, **no dependencies, no CDN, no build**.
- Data model: an array of entries `{ id, date, ts, mood, text, tags }` in `localStorage` (auto-migrates the older one-per-day format).
- Heatmap & trend are hand-rendered (CSS grid + inline SVG).
- Built incrementally across a **multi-conversation** workflow: MVP (offline core) → AI reflection (on-device + Gemini) → PIN → defer features (search, export/import, trend) → theming & animation → robustness, accessibility & insights → polish & bug-fixes.

---

## 📦 Run locally

No build needed:

```sh
# just open it
open index.html        # macOS
# or double-click index.html in your file manager
```

Everything works offline. The only network call is the **optional** Gemini fallback (if you choose to use a key).

---

## 🚢 Deploy

Pushing to `main` auto-deploys to **GitHub Pages** via `.github/workflows/deploy.yml` (publishes the repo root). Live at `https://egaastronauts01.github.io/senja/`.

---

Made with care for the Astro Personal AI Challenge. 🌇
