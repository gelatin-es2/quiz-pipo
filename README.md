# quiz-pipo

Quiz engine for the Pipo/NeuroOctoMusical funnel. Single HTML file, zero dependencies, 100% client-side.

---

## Structure

```
quiz-pipo/
├── index.html          — full engine (CSS + JS inline)
├── quiz-config.json    — questions, pixel ID, redirect URL (Elvis edits this)
├── assets/             — images referenced in option.image fields
├── vercel.json         — deploy config (cache headers, clean URLs)
└── .gitignore
```

---

## How to edit questions

Open `quiz-config.json`. The schema is:

```json
{
  "meta": {
    "pixelId": "1234567890",        ← your Meta pixel ID
    "gtmId": "GTM-XXXXXXX",         ← your GTM container ID (or remove)
    "redirectUrl": "https://...",   ← URL after quiz completes
    "quizTitle": "Quiz"             ← browser tab title (optional)
  },
  "questions": [
    {
      "id": "q1",                   ← unique string, used in pixel events
      "question": "Your question?",
      "options": [
        { "label": "Option A", "value": "a" },
        { "label": "Option B", "value": "b" }
      ]
    }
  ],
  "completion": {
    "heading": "Heading on final screen",
    "subheading": "Subtext below heading",
    "ctaLabel": "CTA button text",
    "ctaNote": "Small note below button"
  }
}
```

**Important:** after editing `quiz-config.json`, you must also update the
**inline copy** inside `index.html` (search for `<script id="quiz-config-inline"`).
The inline copy is what actually runs — the JSON file is a canonical reference
and a future-proof fallback.

> Tip: copy the full contents of `quiz-config.json` and paste it inside the
> `<script id="quiz-config-inline" type="application/json">` block in `index.html`.

---

## How to set the Meta Pixel ID

Two places to update (keep them in sync):

1. `quiz-config.json` → `meta.pixelId`
2. `index.html` → inside the `<script id="quiz-config-inline"...>` block, same field

The pixel fires:
- `PageView` on load
- `ViewContent` on each question (with `content_name: questionId`)
- `Lead` on completion screen render
- `InitiateCheckout` on CTA click (just before redirect)

All pixel calls are wrapped in `try/catch`. If the pixel fails (adblock, network error),
the quiz continues normally — the user is never blocked.

---

## How to set GTM

Same as pixel: update `meta.gtmId` in both files.
GTM receives a `quiz_complete` dataLayer event on completion.

---

## How to test locally

No build step required. Two options:

**Option A — Python (built-in)**
```bash
cd C:\Users\Elvis\projects\quiz-pipo
python -m http.server 8000
# open http://localhost:8000
```

**Option B — Node serve**
```bash
npx serve .
# open the URL it prints
```

**Test UTM passthrough:**
```
http://localhost:8000/?utm_source=fb&utm_medium=cpc&utm_campaign=pipo_test
```
Open DevTools → Application → Local Storage → check `quiz-pipo-state` and `quiz-pipo-state:utms`.
Complete the quiz and confirm the redirect URL includes your UTMs.

---

## How to simulate slow 3G (DevTools)

1. Open Chrome DevTools → Network tab
2. Throttling dropdown → "Slow 3G"
3. Reload the page
4. Verify: the quiz renders immediately (no spinner, no fetch required during questions)

---

## How to test on iPhone (without a device)

**Option 1 — BrowserStack Live** (recommended)
- browserstack.com/live — free trial available
- Test on real Safari iOS

**Option 2 — ngrok (quick)**
```bash
npx ngrok http 8000
# opens a public HTTPS URL — open on your phone
```

**Option 3 — Chrome DevTools device emulation**
- DevTools → Toggle Device Toolbar → select iPhone 14 or similar
- Not a substitute for real device, but catches most layout issues

---

## localStorage keys

| Key | Value |
|-----|-------|
| `quiz-pipo-state` | JSON: `{ currentIndex, answers[] }` — quiz progress |
| `quiz-pipo-state:utms` | String: `utm_source=fb&utm_medium=...` — captured UTMs |

To reset state manually (DevTools Console):
```js
localStorage.removeItem('quiz-pipo-state');
localStorage.removeItem('quiz-pipo-state:utms');
location.reload();
```

---

## Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import the `quiz-pipo` GitHub repo
3. No build command, no output directory — leave both blank (Vercel serves the root)
4. Click Deploy

That's it. Every push to `main` triggers automatic redeployment.

---

## Adding images to options

1. Put the image in `assets/` (e.g., `assets/option-sim.webp`)
2. Add `"image": "assets/option-sim.webp"` to the option in the JSON
3. The engine preloads the next question's images while the user reads the current one

Image support in option buttons is schema-ready but not yet rendered in the UI.
If you need it, let the developer know — it's a small addition to `swapContent()`.

---

## Debug checklist

| Symptom | Check |
|---------|-------|
| Quiz doesn't advance | Open Console — look for JS errors |
| UTMs missing in redirect | Check `quiz-pipo-state:utms` in localStorage |
| Pixel not firing | Expected behind adblock — check with adblock disabled |
| Page blank on load | Check that `quiz-config-inline` block is valid JSON |
| User stuck on same question after reload | Expected behavior — localStorage resume is working |
