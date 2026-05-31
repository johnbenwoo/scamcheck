# 🚦 ScamCheck

**ScamCheck** is a dead-simple scam detection tool designed for seniors and non-English speakers. Upload or paste a screenshot of a suspicious iMessage, SMS, or MMS — get back an instant **red / yellow / green** verdict.

> Built for the abuelitas, not just the tech dorks.

---

## ✨ Features

- **3 input methods** — tap to upload, paste (⌘V / Ctrl+V), or drag & drop
- **Traffic light verdict** — 🔴 Likely Scam / 🟡 Be Careful / 🟢 Looks Safe
- **Plain-language summary** — fits on one smartphone screen, no jargon
- **Scrollable details** — reasoning shown below for those who want it
- **Demo or live analysis** — use instant simulated results, or opt into Claude vision analysis with your own API key
- **25 languages** — Spanish, Chinese, Vietnamese, Tagalog, Korean, Arabic, and 19 more
- **Senior UX** — large text, large touch targets, high contrast, WCAG AA compliant
- **Dark mode** — auto-detects system preference, manual toggle available
- **Zero install** — single HTML file, runs in any browser

---

## 🚀 Getting Started

Just open `scamcheck.html` in any browser. No server, no build tools, no dependencies.

```bash
open scamcheck.html
```

---

## 🔌 Live Analysis

By default, ScamCheck runs in **Demo** mode with simulated red/yellow/green results. Switch to **Live Claude** mode to analyze the screenshot with Anthropic's Messages API from your browser.

The API key is used only for the current browser session and is not stored in `localStorage`.

For a production deployment, put this call behind your own backend so API keys are never exposed in browser code.

## 🔌 Backend Ideas

### Option A — Vision API Proxy
```js
const base64 = previewImg.src.split(',')[1];
const response = await fetch('/api/analyze-screenshot', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ image: base64 })
});
const data = await response.json();
showResult(data.verdict, data);
```

### Option B — SMS/MMS via Twilio
Set up a Twilio number so users can **text a screenshot** to a phone number and get a reply:

1. Create a Twilio account and buy a number
2. Set the webhook to your backend endpoint
3. Receive MMS, run the image through the Vision API above
4. Reply with the verdict via Twilio SMS

---

## 🌐 Supported Languages

| Language | Code | Language | Code |
|---|---|---|---|
| English | en | Português | pt |
| Español | es | Kreyòl Ayisyen | ht |
| 中文 | zh | Русский | ru |
| Tiếng Việt | vi | Polski | pl |
| Tagalog | tl | Deutsch | de |
| 한국어 | ko | Italiano | it |
| العربية | ar | فارسی | fa |
| Français | fr | हिन्दी | hi |
| ગુજરાતી | gu | ਪੰਜਾਬੀ | pa |
| اردو | ur | 日本語 | ja |
| Монгол | mn | Українська | uk |
| ייִדיש | yi | Ελληνικά | gr |
| አማርኛ | am | | |

To add full translations, extend the `T` object in `scamcheck.html` with the language code and all string keys.

---

## ♿ Accessibility

- WCAG AA contrast on all text/background combinations
- Minimum 44×44px touch targets throughout
- Full keyboard navigation support
- `aria-label` on all interactive elements
- `prefers-reduced-motion` respected
- `aria-live` region for screen reader announcements on result

---

## 📁 File Structure

```
scamcheck/
├── scamcheck.html   ← entire app (single file)
└── README.md
```

---

## 📄 License

MIT — free to use, modify, and deploy.
