# Maths Milestones — Launch Page

GCSE maths progress-checkpoint app for Years 8 & 9 (iPhone + iPad, iOS 17.4+). Static HTML/CSS, no build step.
Mirrors the structure of `shelfready/` and `little-voyages/` (launch page + standalone privacy page).

## Run

Open `index.html` directly or serve the folder:

```bash
# from this directory
python3 -m http.server 8000
# then http://localhost:8000
```

Deployed on GitHub Pages under `m-pax.net/maths-milestones/` (the `mpax.github.io/maths-milestones` folder).

## Where to edit

| What | Where |
|------|-------|
| **Product copy** | `index.html` — sections `#how` (4-step loop), `#honest` (coverage honesty), `#badges` (Creature Collection), `#faq` |
| **App Store URL** | `index.html` — the “Coming soon on the App Store” pills. Replace with real App Store badge/link when live. Contact CTA is `mailto:contact@m-pax.net` |
| **Screenshots** | `images/screenshots/` are real captures from `MathsMilestones/Screenshots/raw/` (iPhone 1320×2868 + iPad). Page embeds the 4 iPhone shots; iPad shots are included in the folder for later use |
| **Contact email** | Search `contact@m-pax.net` in `index.html` and `privacy.html` |
| **Canonical / OG URL** | `<link rel="canonical">`, `og:url`, `og:image` in `<head>` — `https://m-pax.net/maths-milestones/` |
| **Favicon / OG image** | `images/branding/icon.png` is the steps-and-flag app icon (1024, from `MathsMilestones/.../AppIcon.appiconset/icon-ios-marketing-1024x1024@1x.png`). Favicons generated with `sips -z`. Regenerate if the icon changes |
| **Effective date** | `privacy.html` — Effective date auto-renders (Version 1.0) |
| **Main site links** | `../index.html` — nav menu, apps grid card, footer “Education” section |

## Images

```
images/
  branding/
    icon.png               # Steps + gold-flag app icon (1024×1024) — also used for OG image
    icon-1024.png          # same source
    favicon-32.png / -16.png
    apple-touch-icon.png   # 180×180
    og-image.png           # currently the icon; replace with 1200×630 branded image for ideal social previews if desired
  screenshots/
    welcome.png            # “Ahead, on track, or below?” (iPhone)
    pick-year.png          # “Pick your year” (iPhone)
    topics.png             # Topics list (iPhone — also hero)
    topic-detail.png       # Algebraic fractions detail (iPhone)
    ipad-welcome.png       # iPad welcome (in folder, not yet embedded)
    ipad-topics.png        # iPad topics (in folder, not yet embedded)
```

Keep `loading="lazy"` (except hero) and `alt` text.

## Design tokens

Page theme derived from the app icon — deep navy `#0C2547`, navy-3 `#071A33`, milestone gold `#EAB647`, warm paper `#F7F5EF`. Edit `:root` in `index.html` `<style>` to adjust.

## Copy constraints (from the app spec — do not drift)

- Years 8 & 9 only in v1 · 9 checkpoints per year (3 terms × 3) · Edexcel-style GCSE pathway
- Every test exactly 30 Q / 45–60 marks / 3 sections of 10 · mix 6/3/1 + 2/6/2 + 1/3/6 = 9 Core / 12 Standard / 9 Challenge
- ≥2 GCSE-level Q per taught topic or honest shortfall — never pad / repeat / weaken
- Never test the untaught · solutions after attempt only · no partial scores mid-test
- Difficulty always visible (L1/L2/L3 + GCSE badge) · `difficultyBand` never rendered
- Only claims: mastery % + Ahead / On track / Below — no predicted GCSE grades, ever
- One shared interface — no parent mode, no parent-only number
- Data Not Collected · no accounts · offline is normal · only network = static pack host (anonymous GETs)
- One student per device · one resident year pack · original questions only
- Badges permanent one-way: Met → Grown (mastery 0.70) → Apex (Ahead); practise never earns
- iPhone + iPad, iOS/iPadOS 17.4+
- Bundle: `net.m-pax.MathsMilestones`
