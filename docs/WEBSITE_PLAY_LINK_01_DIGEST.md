# WEBSITE-PLAY-LINK-01 — digest (14 Dec 2026)

"Coming soon" / "Early access" hata kar asli Google Play link. Merge aur production deploy founder ka GO.

## Kya-kya badla

| Jagah | Pehle | Ab |
|---|---|---|
| Home hero | "Get early access" → #get-app | Sirf official Google Play badge → Play (`utm_medium=hero`) (15-Dec: button hataya) |
| Home header (nav) | "Early access" → #get-app | "Get the app" → Play (`nav`) |
| Home chapters menu, ch. 12 | "Early access" | "On Google Play" |
| Home get-app section | "Get early access" + Android "Coming soon" | "Get the app" + Play badge → Play (`getapp`); iPhone "Coming soon" → `/download#iphone` |
| Content pages header (layout) | "Early access" → /download | "Get the app" → Play (`nav`) |
| Pricing header | "Early access" → /download | "Get the app" → Play (`nav`) |
| Footer (har page) | "Get the app" → /download | "Get the app" + Play badge → Play (`footer`); copyright line me "Google Play and the Google Play logo are trademarks of Google LLC." |
| /download | early access + "Coming soon on Google Play" | "Get Nirmand on Google Play" · badge (`download`) · desktop par QR · iPhone: "Coming soon on iPhone" + "Tell me when the iPhone app is ready" (mailto ops@nirmand.com, subject "iPhone app"). Apple badge nahi. |
| Pricing page | — | Ek line: "You can also buy Bricks and Pro inside the app through Google Play." (`pricing`). Buy buttons waise hi. |
| /download/android | — | 307 → Play, `utm_medium=short_link` (WhatsApp / SMS ke liye; 15-Dec) |
| /d/:city | — | 307 → Play, referrer `utm_source=instagram&utm_medium=news_page&utm_campaign=<city>` |

Gate ki wajah se do aur chhoti line badli (ye "early access" text inhi me tha):
- `help.html` FAQ "When can I download the app?": ab "Nirmand is on Google Play for Android phones. Get the app. The iPhone app is coming soon." (sirf website wali help; app ke andar wali copy me ye FAQ pehle se nahi hai.)
- `buy.html`: button "Get early access" → "Get the app".
- `buy.html` (15-Dec, Krishna): heading ab "You can buy Bricks and Pro inside the app through Google Play." + Play badge
  (`utm_medium=buy`). Meta description bhi wahi baat kehta hai; intro se "checkout opens together with the app" hataya.
  Daam ka koi naya daawa nahi.

Andar ka kaam:
- `site.config.json`: `app.android_url` = `https://play.google.com/store/apps/details?id=com.nirmand.app` (khaali tha). Baaki config same.
- `scripts/build.mjs`: har jagah ka Play link isi ek URL se banta hai; QR code build ke waqt SVG banta hai (`/assets/img/qr-google-play.svg`). Agar vercel.json ke short links kabhi doosri jagah jaayein to build fail.
- QR library: `scripts/vendor/qrcode-generator.mjs` (npm `qrcode-generator@2.0.4`, MIT, bina badle). Koi bahar ki QR service nahi.
- Badge: `assets/img/google-play-badge.png`, Google ki official file (play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png), bina badle (sha256 f72611e2…34849).
- Koi tracking script nahi. Legal pages ka text nahi chhua. Instagram footer link (nirmandnews.indore) nahi chhua.

## Grep ka saboot (built site, `public/`)

```
$ grep -rIl -i "early access\|early-access\|coming soon on google play\|opens with the app launch" public/
(kuch nahi mila, exit 1)

$ grep -rIo "Coming soon on iPhone" public/ | sort | uniq -c
      3 public/download.html:Coming soon on iPhone     (meta description x2 + page text)
```

Play links (har ek curl se khola, sab ka title "Nirmand: New Way to Build Home"):
```
utm_medium%3Dhero      → Nirmand: New Way to Build Home
utm_medium%3Dnav       → Nirmand: New Way to Build Home
utm_medium%3Dgetapp    → Nirmand: New Way to Build Home
utm_medium%3Dfooter    → Nirmand: New Way to Build Home
utm_medium%3Ddownload  → Nirmand: New Way to Build Home
utm_medium%3Dpricing   → Nirmand: New Way to Build Home
utm_medium%3Dbuy       → Nirmand: New Way to Build Home
utm_medium%3Dshort_link → Nirmand: New Way to Build Home
/d/idr ka final URL    → Nirmand: New Way to Build Home
```
QR decode (jsQR): `https://play.google.com/store/apps/details?id=com.nirmand.app&referrer=utm_source%3Dwebsite%26utm_medium%3Ddownload`

## Redirect test

Vercel docs (aaj padhe): https://vercel.com/docs/project-configuration/vercel-json (redirects) aur
https://vercel.com/docs/routing/redirects/configuration-redirects. Docs me `:param` ko destination ki query me lagane ka
seedha example nahi hai, isliye Vercel ka apna routing code (`@vercel/routing-utils` 6.6.2, jo vercel.json ko routes me
badalta hai) chala kar dekha: `%3D:city` → `%3D$1` ban jaata hai. Local test usi code se:

```
/download/android → 307 https://play.google.com/store/apps/details?id=com.nirmand.app&referrer=utm_source%3Dwebsite%26utm_medium%3Dshort_link
/d/idr            → 307 https://play.google.com/store/apps/details?id=com.nirmand.app&referrer=utm_source%3Dinstagram%26utm_medium%3Dnews_page%26utm_campaign%3Didr
```
`/d/<city>` me sirf `a-z 0-9 -` (40 tak) chalte hain; `/d/a%26b` jaisa kuch redirect nahi hota.
Docs ke hisaab se aane wali query bhi saath jaati hai (jaise Instagram ka `fbclid`): Play use ignore karta hai.
Preview deploy (https://nirmand-website-git-claude-charming-ramanujan-dq2319-nirmand1.vercel.app) Vercel Deployment
Protection ke peeche hai: bina login har path 302 → vercel.com/sso-api deta hai, isliye wahan redirect main khud nahi dekh
paaya. Vercel me login karke `/download/android` aur `/d/idr` kholiye: Play listing khulni chahiye.

## Screenshots (`docs/play-link-01/`)

home-hero-390 · home-hero-1440 · home-getapp-390 · home-getapp-1440 · download-390 · download-1440 ·
home-footer-390 · home-footer-1440 · pricing-line-1440 · buy-390 · buy-1440 (15-Dec ke baad dobara liye). Mobile (390) par QR chhupa hai, sirf badge; desktop par QR dikhta hai.

## Founder ke faisle (15-Dec, Krishna) — ho gaye

1. `/download/android` → `utm_medium=short_link`; /download page ka badge `download` hi hai.
2. Home hero me sirf Play badge; "Get the app" button hataya. Header ka "Get the app" waise hi.
3. `/buy` heading badli + Play badge (`utm_medium=buy`).

Abhi bhi khula: `/buy` par "What you will be able to buy" (website ke ₹ daam, Razorpay) waise hi hai, kyunki website
checkout (`buy.checkout_url`) abhi band hai. `/buy` waise bhi edge par `/pricing` par redirect hota hai, ye page sirf fallback hai.
