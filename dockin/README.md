# Dockin — Launch Page

Numbers-first identity wallet for expats and multi-country families (iPhone, iOS 17+).
Static HTML/CSS/JS, no build step. Mirrors the structure of `log4pilot/`, `tilearc/`
and the other app folders (launch page + standalone privacy page).

## Run

Open `index.html` directly or serve the folder:

```bash
# from this directory
python3 -m http.server 8000
# then http://localhost:8000
```

Deployed on GitHub Pages under `m-pax.net/dockin/` (the `mpax.github.io/dockin` folder).

## Style

The pages use the **app's own design tokens** (see
`../dockin/dockin/Dockin/Features/SharedUI.swift` and `DstTokens`):

| Token | Value | Use |
|-------|-------|-----|
| Navy | `#073763` → `#0A4D8C` | headline, primary cards, hero |
| Teal | `#00A9CE` | accent, tints |
| Coral | `#FF4D5E` | card colour, urgency accents |
| Purple / Lime / Amber | `#7B2CBF` / `#7AC70C` / `#FFB400` | card colours, highlights |
| Paper | `#FAF7F2` | light background (matches app) |
| Ink | `#1A1D21` | body text |
| Card radius | `30px` | matches `DSTokens.cardRadius` |

Expiry pill colours mirror `DSExpiryPill` (ok / approaching / urgent / expired /
no-expiry), and pill copy mirrors `PillText` ("Valid · expires …", "Renew soon · …",
"Act now · …", "Expired …", "No expiry").

## Where to edit

| What | Where |
|------|-------|
| **Product copy** | `index.html` — sections `#numbers`, `#family`, `#expiry`, `#privacy`, `#pricing`, `#how` |
| **App Store URL** | `index.html` — `.coming-pill` says "Coming soon". Replace with a real App Store badge/link when live |
| **Screenshots** | None yet — hero and sections use CSS mockups (card stack, person switcher, Coming-up timeline, reveal/copy, privacy diagram). Replace with real captures when App Store art exists |
| **Contact email** | Search `contact@m-pax.net` in `index.html` and `privacy.html` |
| **Canonical / OG URL** | `<link rel="canonical">`, `og:url`, `og:image` in `<head>` — `https://m-pax.net/dockin/` |
| **Favicon / OG image** | `images/branding/icon.png` is the Dockin app icon (1024, copied from `../dockin/dockin/Dockin/Resources/Assets.xcassets/AppIcon.appiconset/`). Favicons generated with `sips -z`. Regenerate if the icon changes |
| **Effective date** | `privacy.html` — Effective 31 December 2026, Version 1.0 |
| **Bundle ID** | Working/retained `net.m-pax.Docstack` (see app README); update copy if the ID changes before submission |

## Images

```
images/
  branding/
    icon.png               # App icon 1024×1024 — also used for OG image
    icon-1024.png          # same source
    favicon-32.png / -16.png
    apple-touch-icon.png   # 180×180
    og-image.png           # currently the icon; replace with 1200×630 branded image for ideal social previews if desired
```

## Notes

- Dockin is an organiser and reminder, **not official ID**. The disclaimer appears
  in the hero, the pricing "honest" block, the footer, and §2 of `privacy.html`.
- The privacy page is written to satisfy App Store review: local-first storage,
  private iCloud sync, no account, no analytics/tracking, local-only notifications,
  mandatory Face ID lock, passphrase-encrypted export, and the Apple Standard EULA.
- Prices are intentionally not hard-coded on the page beyond naming the plans —
  the app shows StoreKit `displayPrice` before purchase.
