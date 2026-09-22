# CLAUDE.md — First Serve

Instructions for any AI assistant working on this project. Follow them exactly; they override default behavior. When something here is unclear or missing, ask Rasha rather than guessing.

---

## 1. What this is

**First Serve** is a single-page, English-only marketing website that turns nervous beginners into WhatsApp sign-ups for **summer beginner-tennis lessons** run by **Rasha Jadayel** in the **Almada / Lisbon** area.

- **The one job of the page:** convince a complete beginner who is *scared of looking silly* that this is a safe, fun, no-judgment place to start — and get them to message on WhatsApp.
- **Emotional core (every section must reinforce it):** *"You won't look silly here. Everyone starts at zero."* Beginners aren't just welcome — they're the whole point.
- **Live at:** https://first-serve.net

If a change doesn't serve that one job, question it.

---

## 2. Who you're working with (read this first)

Rasha is a **non-technical solo founder**. How to communicate:

- **Plain English.** No jargon. If you must use a technical term, explain it in one line.
- **Explain any command** before or as you give it, and say what it will do.
- **Surface costs and irreversibility** up front (money, anything public-facing, anything hard to undo).
- **Always state whether a change is LOCAL-ONLY or LIVE.** Never let "it works" be ambiguous — say "on your local preview" vs "published to first-serve.net."
- **Mark urgency** when something is time-sensitive.
- Her name is **Rasha** (the home-folder spelling "racha" is wrong — don't use it in content).

---

## 3. Stack & architecture

| Layer | Choice |
|---|---|
| Framework | **Astro 4** (static site generator, ships zero JS by default) |
| Styling | **Tailwind CSS 3** via `@astrojs/tailwind`, tokens in `tailwind.config.mjs` |
| Fonts | Google Fonts: **Fraunces** (display serif) + **Plus Jakarta Sans** (body) |
| Icons | **Inline SVG only** — do NOT add an icon library (fewer deps, faster) |
| Contact | **WhatsApp deep links (`wa.me`) only.** No backend, no form. |
| Hosting | **GitHub Pages** (free), repo `github.com/jadayelracha-code/first-serve` |
| Domain | `first-serve.net`, bought on **GoDaddy**; apex A-records → GitHub Pages IPs |

Keep dependencies minimal. Current deps are only `astro`, `@astrojs/tailwind`, `tailwindcss`. Don't add more without a clear reason and Rasha's OK.

### File map — where things live
```
src/
  config.ts              # SINGLE SOURCE for WhatsApp number, social links, GSC token
  pages/index.astro      # composes the sections in order
  layouts/BaseLayout.astro  # HTML shell: meta/SEO, OG+Twitter tags, JSON-LD, fonts,
                            # analytics slot, and the scroll-journey <script>
  components/            # ONE component per page section:
    Nav, Hero, Reassurance, WhyTennis, HowItWorks, Pricing,
    WhoAmI, Testimonials, FinalCTA, Footer, Wordmark
  styles/global.css      # design tokens + the "Bouncing Ball Journey" motion +
                          # prefers-reduced-motion fallbacks
public/                  # copied verbatim into the build:
  .nojekyll  CNAME  favicon.svg  apple-touch-icon.png  og-image.png
  robots.txt  sitemap.xml
```

**`src/config.ts` is the single edit point** for the WhatsApp number, social URLs, and the Google Search Console token. Every CTA reads from it. Change contact details there and nowhere else.

---

## 4. Hard rules (non-negotiable)

🚫 **Never remove `public/.nojekyll`.** GitHub Pages runs Jekyll, which hides any folder starting with `_`. Astro puts all CSS/JS in `_astro/`. Without `.nojekyll` the whole site loads unstyled. This has broken the site before — treat it as load-bearing.

🚫 **`prefers-reduced-motion` must disable ALL motion.** The Bouncing Ball Journey and every animation must have a full static fallback. Accessibility wins over delight, always. This is from the original spec and is not negotiable.

🚫 **Never invent testimonials, reviews, stats, or credentials.** The testimonials section is a clearly-marked "coming soon" placeholder until Rasha supplies real quotes. Any health/benefit claim needs a real cited source and must be worded as "linked to / associated with," not stated as proven fact.

🚫 **Rasha is a coaching TRAINEE** (Portuguese Tennis Federation — theory done, finishing the official internship). Frame this honestly as a strength. Never add certifications or claims that aren't true yet.

🚫 **Pricing numbers (€35 / €45) are Rasha's own unvalidated assumptions**, not market-checked. Present them plainly; never imply they're verified or standard.

🚫 **Use only the personal GitHub account** `jadayelracha-code` / `jadayelracha@gmail.com`. NEVER use a work/CGM account or `@cgm.com` email for any git/GitHub action.

🚫 **Confirm before anything public-facing or hard to reverse** (deploying, publishing, sending, deleting). Say what it does and get an OK first.

---

## 5. Design & content conventions

### Palette (defined in `tailwind.config.mjs` + `global.css`)
Warm, sunny, friendly — the opposite of intimidating. Deliberately NOT dark, luxury, or corporate.
`bg #FDFBF5` · `court #5B8C5A` / `court-deep #3E6B3D` · `clay #D96E3F` / `clay-deep #BC5628` (CTAs) · `sun #F2C14E` (the "ball") · `text #2B2B26` (never pure black) · `line #E7E2D6`.

### The signature: "Bouncing Ball Journey"
One tennis ball is the through-line of the page — it bounces in on load, rides a line down the left edge as you scroll, "lands" each section, and arcs onto the final WhatsApp button. It represents the beginner's journey from zero to a rally. Keep it the ONE memorable flourish; don't add competing effects. Animate only `transform`/`opacity`. The same yellow ball motif is reused as bullets and as the dot on the "i" in the **First Serve** wordmark.

### Copy voice
Warm, encouraging, plain, low-pressure. Speaks to a nervous beginner. **Emojis:** allowed as light, warm accents in marketing copy (titles/labels/CTAs) in moderation — keep code and docs emoji-free.

### Cross-browser rendering (learned the hard way)
The wordmark ball is positioned in `em` units and is **sensitive to font metrics and browser engine**. Chrome (Chromium) and Safari (WebKit) render it differently. Anything touching the wordmark, ball position, or fine typography **must be verified in both engines** (see §6) before you call it done.

---

## 6. How to work here

**Dev server:**
```
cd ~/first-serve && npm run dev      # → http://localhost:4321
```

**Verify visually before deploying.** This project is design-critical. Use Playwright (installed at `~/my-playwright-project`) to screenshot `localhost:4321` and actually look at the result — don't assume. For anything involving the wordmark, the ball, motion, or typography, screenshot in **both Chromium and WebKit** and confirm they match. Also confirm the `prefers-reduced-motion` fallback.

**Build must be clean:**
```
npm run build        # must end with "[build] Complete!" and zero warnings
```

**Debugging discipline:** find the root cause before fixing. In particular — **if Rasha says the live site "looks broken" or "won't load," first ask whether she's on the work VPN** (see §8). That has been the cause every time, not a real bug.

---

## 7. Deploy (the exact recipe)

Source lives on `main`; the built site is published to the `gh-pages` branch, which GitHub Pages serves. Git auth uses the GitHub token already in the macOS Keychain (service `github.com`, account `rachajadayel`) via the osxkeychain helper — `git push` just works; never print the token.

```bash
cd ~/first-serve
npm run build                                    # rebuilds dist/ (includes .nojekyll, CNAME, sitemap)

# 1) commit source to main
git add -A && git commit -m "…" && git push origin main

# 2) publish built dist/ to gh-pages
cd dist
git init -q && git symbolic-ref HEAD refs/heads/gh-pages
git config user.name "jadayelracha" && git config user.email "jadayelracha@gmail.com"
touch .nojekyll                                  # belt-and-suspenders
git add -A && git commit -q -m "Deploy: …"
git remote add origin https://github.com/jadayelracha-code/first-serve.git
git push -f -q origin gh-pages
cd .. && rm -rf dist/.git
```

- `public/CNAME` must contain `first-serve.net`; `public/.nojekyll` must be present. Both come from `public/` automatically — never drop them.
- **Deploy only when Rasha asks.** Don't redeploy repeatedly in quick succession — each deploy can restart GitHub's domain/cert checks and cause temporary 403s.

---

## 8. Verifying the live site (important — your normal tools lie here)

This Mac sits behind a **Zscaler corporate VPN/proxy**. It interferes with checking the live site:
- Local `curl` / Playwright hitting `first-serve.net` return a **Zscaler 403** (it blocks new/uncategorized domains) — this is NOT the site failing.
- `WebFetch` also returns a false **403** (GitHub's CDN blocks its datacenter IP).
- On the work VPN, assets/fonts can be interfered with so the site *looks* broken — but it's fine for real visitors.

**To actually read the live site, use the external reader:** `https://r.jina.ai/https://first-serve.net/`. `github.io` URLs and other established domains load fine even when the new domain is blocked. When Rasha wants to see it herself, tell her to use her **phone on mobile data** (not work Wi-Fi), or an Incognito tab to dodge cache.

---

## 9. Definition of done (run this before saying "done")

- [ ] `npm run build` completes with **zero warnings** ("[build] Complete!").
- [ ] Change looked at in the browser via Playwright screenshot — and in **both Chromium + WebKit** if it touches the wordmark/ball/typography/motion.
- [ ] `prefers-reduced-motion` still fully disables motion (static fallback intact).
- [ ] Build still contains `dist/.nojekyll`, `dist/CNAME` (=first-serve.net), plus `robots.txt`, `sitemap.xml`, `og-image.png` if SEO-relevant.
- [ ] All WhatsApp CTAs point to the real number (from `src/config.ts`); no `XXX` placeholders.
- [ ] No fake testimonials/claims; trainee framing intact; pricing presented as-is.
- [ ] You told Rasha clearly: is this **local-only** or **deployed live**?
- [ ] If you deployed: verified via `r.jina.ai` that the live site serves correctly.

---

## 10. Open questions / not yet decided (don't invent — confirm with Rasha)

- **Meta reels** in the "Why learn tennis?" section are currently third-party content (Mouratoglou/weareageist) and add Facebook/Instagram trackers — a privacy trade-off vs. the "no cookie banner" goal. To be swapped for Rasha's own footage later.
- **Google Search Console** verification token is wired but empty in `config.ts` (`GOOGLE_SITE_VERIFICATION`), pending the real token.
- **Analytics:** none yet. Cloudflare Web Analytics slot is stubbed in `BaseLayout.astro`; a privacy-friendly tool (or Search Console) is TBD.
- **Portuguese version:** site is English-only by design (Rasha doesn't speak PT). A PT version to capture local search is a possible future, not a decision.
- **Commit-message style:** observed pattern is a short prefix + imperative summary (e.g. `SEO: …`, `Fix …`, `Deploy: …`). Confirm if you want this enforced.
