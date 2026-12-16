# Three a Day

A small phone app that gives you **3 practical English words every day**, one from each level:

1. **Everyday**: common words and phrases you'll hear all the time (138 words)
2. **Useful**: a step up, the words that make your English sound natural and confident (104 words)
3. **Advanced**: rarer words that are still useful in real life (104 words)

Each word comes with a plain-English meaning, similar words, a "Use it" pattern, and 3 example sentences, each from a different real-life situation. You can also tap to hear it read aloud, mark words as learned, and keep a daily streak going.

It's a Progressive Web App (PWA). Once the site is online, you can add it to your phone's home screen and it opens full screen like a normal app. It also works offline.

## Put it online (one time)

GitHub Pages only works for **public** repos on the free plan. Pick one option:

**A. GitHub Pages (needs the repo to be public)**
1. Repo **Settings → General → Danger Zone → Change visibility → Public**.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, then choose branch `ccr-40c8e7e5-wznjmq` and folder `/ (root)`, and click Save.
3. After about a minute the app is live at `https://janson1212.github.io/daily_english/`.

**B. Keep the repo private: Netlify, Vercel or Cloudflare Pages (free)**
1. Sign in with GitHub and import this repo.
2. Leave the build command empty and set the publish directory to the repo root (`/`).
3. Every push to the branch updates the app automatically.

## Install on your phone

- **iPhone:** open the link in **Safari** → tap **Share** → **Add to Home Screen**.
- **Android:** open the link in **Chrome** → tap **Install** on the banner, or **⋮ → Install app**.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `words.js` | All the words. Add new ones here |
| `manifest.webmanifest` | App name, icon and colors for the home screen |
| `sw.js` | Makes the app open instantly and work offline. Bump `VERSION` when you change the app or the words |
| `icons/` | Home-screen icons |
