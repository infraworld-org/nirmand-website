# WEBSITE-SEO-01 — digest (15/16 Dec 2026)

"Nirmand" ki digital pehchaan + pricing ka sach. `WEBSITE_PRICING_TRUTH_01` isi me shaamil hai (alag nahi chala).
Base: `origin/main` @ `0f0ea3f` — PR #10 (WEBSITE-PLAY-LINK-01) **merge ho chuka tha** (15-Dec 12:53 UTC), isliye kaam shuru kiya.
Branch `claude/friendly-dirac-flhbb0`, draft PR. Merge / deploy founder ka.

Sirf white-hat: koi chhupa text, keyword ki bharmaar, nakli review / rating, doorway page ya khareeda link nahi.
Home ki nayi "home building app" line pehli screen par **dikhti** hai (kicker), chhupi nahi.

## Kya badla (file-wise)

| File | Badlaav |
|---|---|
| `site.config.json` | `seo.home` (title, description), `seo.hi` (Hindi title, description), `seo.google_site_verification`, `seo.bing_site_verification` (khaali). `social.facebook`, `social.google_business` (khaali). `company.hours_hi`, packs me `name_hi` / `tag_hi`. **Koi daam / ginti nahi badli.** `buy.checkout_url` khaali hi. |
| `scripts/build.mjs` | Ek constant `pricing.buy_line` + tax line `pricing.price_note`. Schema: `alternateName` badla, `sameAs` sirf company handles se, naya `MobileApplication` + `WebPage` node. Nayi build-jaanch: do indexable page ka ek jaisa title/description = error, `alt` ke bina `<img>` = error, 70 akshar se lamba title = warning. `/hi` banana (anuvaad-file se), `/hi` par English bacha = error. Sitemap me `/hi` + `xhtml:link` hreflang. |
| `src/index.html` | Title / description / og / twitter config se; verification meta (bhara ho to); hreflang 3 link; kicker "Nirmand · Home building app for Indian families"; header me "हिन्दी" switch; "how paying works" → "how buying works"; chapter-2 ki do tasveerein `fetchpriority="low" decoding="async"`. |
| `src/hi/home.hi.txt` | **Naya.** Home page ki har English line aur uski Hindi (≈330 jode). `/hi` isi se banta hai. |
| `src/partials/pricing-plans.html` | Plan buttons `/buy` ki jagah Play (`utm_medium=pricing`): "Buy Entry in the app", "Get Pro in the app". Gift ki line hatayi. Razorpay / UPI / cards line ki jagah buy line + tax line. |
| `src/partials/footer.html` | "Payments secured by Razorpay" hataya; "हिन्दी / English" switch; Facebook, Google Business Profile ke khaali-to-chhupe link. |
| `src/pricing.html` | Description se Razorpay hataya; "How paying works" (Razorpay, UPI, gift) → "How buying works" (app kholo → Google Play par bhugtaan → turant istemaal); FAQ: gift hataya, "Which payment methods work?" → "Where do I buy Bricks and Pro?", "added at checkout" → "added to the price"; purani "You can also buy…" line hatayi (ab buy line plan block me hai). twitter tags. |
| `src/pages/buy.html` (noindex fallback) | Razorpay line → buy line + tax line; "Razorpay payment ID" → "Google Play order number (it starts with GPA.)". |
| `src/pages/help.html` | Gift hataya; "How do I pay?" (Razorpay, UPI…) → "How do I buy Bricks or Pro?"; "added at checkout" → "added to the price"; payment ID → Google Play order number. |
| `src/pages/contact.html`, `about.html` | Payment ID → Google Play order number; About: "through the app and our website" → "inside the Nirmand app on Google Play". About ka title "About us" (pehle "About Nirmand · Nirmand", naam do baar). |
| `src/pages/download.html`, `delete-account.html` | Title chhote kiye (naam do baar na aaye). |
| `src/layout.html` | `twitter:title` / `description` / `image`. |
| `README.md`, `docs/SEO_PLAN.md` | Naye niyam likhe; SEO plan (Part F). |
| `proxy.ts` | **Anchhua (diff 0).** |
| Policy pages (privacy, terms, refund, delivery) | **Anchhue** — neeche table. |

## PART A: grep ki suchi (`razorpay|gift|checkout|pay with|payment method|upi|card|netbanking|buy now|pay\.nirmand`, `src/`)

CSS ke hits (`.pro-card`, `twitter:card`, `--card` …) gine nahi, wo text nahi hain. Policy pages alag table me.

| file:line (main par) | Aaj | Ab |
|---|---|---|
| `partials/pricing-plans.html:4` | "…never expire, and a pack can be gifted to a family member in that project." | "Bricks are bought for one project and never expire." |
| `partials/pricing-plans.html:12` | "Buy Entry" → `/buy` | "Buy Entry in the app" → Google Play (`utm_medium=pricing`) |
| `partials/pricing-plans.html:39` | "Get Pro for a project" → `/buy` | "Get Pro in the app" → Google Play (`pricing`) |
| `partials/pricing-plans.html:61` | "…Nothing more is added at checkout. Payments are processed securely by Razorpay: UPI, cards, net banking and wallets." | "Buy Bricks and Pro inside the Nirmand app on Google Play. Prices are the same as shown here. Prices shown are the final amount you pay on Google Play." |
| `partials/footer.html:46` | "Made in Indore · Payments secured by Razorpay" | "Made in Indore" |
| `pricing.html:7` | "…no auto-renewal; payments by Razorpay." | "…No auto-renewal. Buy in the app on Google Play." |
| `pricing.html:411` | "Pick the project … buy a Bricks pack as a gift…" | "Open the app: Get Nirmand on Google Play and open the project…" |
| `pricing.html:412` | "Pay with Razorpay: UPI, cards, net banking or wallets…" | "Pay on Google Play: … Google Play takes the payment at the price shown here; Nirmand never sees your card or bank details." |
| `pricing.html:422` | FAQ: "…buy a pack as a gift for a family member…" | "…they can be used only in that project." |
| `pricing.html:427` | FAQ "Is anything added at checkout?" | "Is anything added to the price?" → "No. Prices shown are the final amount you pay on Google Play." |
| `pricing.html:428` | FAQ "Which payment methods work? UPI, … through Razorpay." | "Where do I buy Bricks and Pro?" → buy line |
| `pages/buy.html:20` | "Payments are processed securely by Razorpay. …" | buy line + tax line |
| `pages/buy.html:25` | "…with your Razorpay payment ID." | "…mobile number … and the Google Play order number (it starts with GPA.)." |
| `pages/help.html:33` | "You can buy a pack as a gift…" | "…can be used only in that project." |
| `pages/help.html:41` | "How do I pay? … pay with Razorpay using UPI, a card, net banking or a wallet." | "How do I buy Bricks or Pro?" → buy line + "pay on Google Play" |
| `pages/help.html:42` | "Is anything added at checkout?" | "Is anything added to the price?" + tax line |
| `pages/help.html:43` | "Banks sometimes confirm … Razorpay payment ID." | "Google Play sometimes confirms … Google Play order number (it starts with GPA.)." |
| `pages/contact.html:23` | "…and the Razorpay payment ID." | "…and the Google Play order number (it starts with GPA.)." |
| `index.html:2200` (expenses demo) | "Ground floor slab · UPI" | **Jyon-ka-tyon.** Ye ठेकेदार ko UPI se diye bhugtaan ka udaharan hai (app ka kharch-hisaab), Nirmand ki kharid nahi. |
| `pages/about.html` (grep me nahi aaya) | "Nirmand sells only digital services, through the app and our website:" | "…inside the Nirmand app on Google Play:" (website par kharid nahi hoti, isliye) |

Kahin "Buy now" ya kahin na le jaane wala button nahi bacha; `href="/buy"` ab kisi page par nahi (`grep -l 'href="/buy"' public/` = kuch nahi).
iPhone: kharid / daam ki kisi line me iPhone ka vaada nahi. `/download` aur home ke get-app me PR #10 wala "Coming soon on iPhone"
jyon-ka-tyon hai (founder ne #10 me paas kiya tha) — **sawaal:** ise bhi hatana hai to bataiye, ek line ka kaam hai.

## Policy pages: sirf naapa, badla nahi (founder + CA ka faisla)

| Page · line | Aaj | Play ke baad kya hona chahiye (sujhaav) |
|---|---|---|
| privacy · 24 | "covers … the website nirmand.com and our checkout pages" | "checkout pages" hatao; kharid Google Play se hoti hai, ye likho |
| privacy · 50 | "…and the Razorpay order and payment IDs" | Google Play order number (GPA…) aur purchase ki jaankari |
| privacy · 51 | "Razorpay collects your payment details (card, UPI, net banking or wallet) directly…" | "Google Play collects your payment details; we never see your card, UPI or bank details" |
| privacy · 71 | "Our checkout pages use your browser's storage … Razorpay's payment…" | Website checkout band hai: ye line hatao |
| privacy · 109 | Processors table: "Razorpay · Payments · Order and payment details" | "Google (Google Play billing)" jodo; Razorpay tabhi rakho jab purane Razorpay records hon (CA batayein) |
| terms · 59 | "…for the price shown at checkout" | "…the price shown on Google Play" |
| terms · 69 | "You can also buy a pack as a gift for another member of that project…" | Gift ki line hatao (gift nahi) |
| terms · 79 | "Prices are shown in Indian rupees at checkout…" | "…on Google Play…" |
| terms · 80 | "Payments are processed by Razorpay. You can pay with UPI, cards…" | "Purchases are made through Google Play; Google Play's terms also apply" |
| terms · 123 | "…Google sign-in, Razorpay, WhatsApp and your phone's app store" | Razorpay hatao (app store pehle se likha hai) |
| refund · 34 | "The bank or Razorpay usually reverses it…" | Google Play ka naam |
| refund · 37 | "…different amount from the price shown at checkout" | "…shown on Google Play" |
| refund · 58 | "…the Razorpay payment ID or the UPI or bank reference number" | Google Play order number (GPA…) |
| refund · 60 | "Razorpay sends it to the same card, UPI or bank account…" | Refund Google Play ke through jaata hai; Play ke apne refund niyam aur samay Play Console help se pakka karke likho |
| delivery · 16 | "(or to the family member you gifted them to, in that project)" | Hatao (gift nahi) |
| delivery · 28 | "Keep the Razorpay payment ID from the confirmation." | "Keep the Google Play order number from your receipt email." |
| delivery · 35 | "…payments are accepted in Indian rupees through Razorpay." | "…through Google Play." |
| grievance · 31 | "Add screenshots, links or payment IDs if you have them." | Theek hai (kisi company ka naam nahi) |
| help + pricing FAQ "Can I get a refund?" | Refund policy ka saar ("full refund if a payment failed…") | Policy badle to ye do FAQ bhi saath badlein |

Built site me policy pages ki ginti: privacy razorpay=4 checkout=2 upi=2 · terms razorpay=4 gift=1 checkout=4 upi=1 · refund razorpay=3 checkout=1 upi=2 · delivery razorpay=3 gift=1.

## PART B: title / description (purana → naya, built site)

"(same)" = nahi badla. Duplicate title = 0, duplicate description = 0 (ab build-jaanch hai). Home title 46 akshar.

| Page | Title: purana | Title: naya | Description: purana | Description: naya |
|---|---|---|---|---|
| / | Nirmand · Your home, build together. | Nirmand: Home Building App for Indian Families | See your home before you build it. Nirmand is one app where your family, architect and contractor plan, preview and build your home together: 9,000+ real products, AI previews on your own walls, site management and accounts. | Plan your home with your family, see real products in your own room with AI, and keep site, contractor and payments in one place. Free on Google Play. |
| /pricing | Pricing: Bricks and Pro · Nirmand | (same) | Nirmand pricing: start free. Bricks for AI previews from ₹999, and Pro for one project at ₹2,600 for 365 days. No subscriptions, no auto-renewal; payments by Razorpay. | Nirmand pricing: start free. Bricks for AI previews from ₹999; Pro for one project at ₹2,600 for 365 days. No auto-renewal. Buy in the app on Google Play. |
| /about | About Nirmand · Nirmand | About us · Nirmand | Nirmand India Private Limited makes Nirmand, the app where your family, architect and contractor plan, preview and build your home together. Company details, what we do and what we sell. | (same) |
| /ai-content-policy | AI content policy · Nirmand | (same) | How Nirmand uses AI to create previews of products on photos of your rooms, how AI images are labelled, what they can and cannot show, and how to report misuse. | (same) |
| /community-guidelines | Community guidelines · Nirmand | (same) | The rules for Family Voice, shared projects and everything people post on Nirmand: be respectful, share honestly, protect privacy, and how to report a problem. | (same) |
| /contact | Contact us · Nirmand | (same) | Contact Nirmand India Private Limited: email, phone, working hours, registered office, and how to write to us about payments, privacy and complaints. | (same) |
| /delete-account | Delete your Nirmand account and data · Nirmand | Delete your account and data · Nirmand | How to delete your Nirmand account and data, what is deleted, what is kept and for how long. Nirmand app by Nirmand India Private Limited. | (same) |
| /delivery-policy | Delivery policy · Nirmand | (same) | Nirmand sells only digital services. Bricks and Pro are delivered to your project in the app as soon as your payment is confirmed. No physical shipping. | (same) |
| /download | Get the Nirmand app · Nirmand | Get the app on Google Play · Nirmand | Get Nirmand on Google Play, the app where your family, architect and contractor plan, preview and build your home together. Coming soon on iPhone. | (same) |
| /grievance | Grievance redressal · Nirmand | (same) | How to raise a complaint with Nirmand, where to send it, and how quickly we respond: acknowledgement within 24 hours, resolution within 7 days. | (same) |
| /help | Help and FAQs · Nirmand | (same) | Answers about the Nirmand app: projects, AI previews, Bricks, Pro, payments, refunds, privacy and deleting your account. | (same) |
| /news-policy | Nirmand News policy · Nirmand | (same) | Nirmand News brings short Hindi news about development in your city: where our facts come from, how we use AI, how we correct mistakes and how to complain. | (same) |
| /privacy | Privacy policy · Nirmand | (same) | How Nirmand India Private Limited collects, uses, shares and protects your personal data in the Nirmand app and on nirmand.com, and how to use your rights. | (same) |
| /refund-policy | Cancellation and refund policy · Nirmand | (same) | Nirmand&#39;s cancellation and refund policy for Bricks and Pro: when you get your money back, how to ask, and how long it takes. | (same) |
| /terms | Terms of use · Nirmand | (same) | The terms for using the Nirmand app and nirmand.com: accounts, projects, Bricks, Pro, AI previews, payments, your content and our responsibilities. | (same) |
| /hi | — | Nirmand (निर्मांड): घर बनाने का ऐप | — | घर की प्लानिंग परिवार के साथ करें, असली प्रोडक्ट AI से अपने ही कमरे में देखें, और साइट, ठेकेदार और पैसे का हिसाब एक जगह रखें। Google Play पर फ़्री। |

## PART C: JSON-LD (poora)

Badlaav: `alternateName` `['Nirmaan','Nirman']` → `['Nirmand App','Nirmand India','निर्मांड']` (`legalName` jyon-ka-tyon).
`sameAs`: pehle isme `news_instagram_indore` (news page) jud raha tha — **hataya**; ab sirf `instagram, linkedin, youtube, x,
facebook, google_business` (asli `https://` ho tab). Aaj ye sab khaali hain, isliye `sameAs` abhi nahi dikhta; URL bharte hi judega.
`MobileApplication`: Play listing ki category "House & Home" hai (play.google.com se dekha, `"applicationCategory":"HOUSE_AND_HOME"`),
uska schema.org / Google value `HomeApplication`. `aggregateRating` / review **nahi**.
Verification tag: `seo.google_site_verification` / `seo.bing_site_verification` khaali hain, isliye `<head>` me kuch nahi.

**Home (`/`):**
```json
{
 "@context": "https://schema.org",
 "@graph": [
  {
   "@type": "Organization",
   "@id": "https://nirmand.com/#org",
   "name": "Nirmand",
   "legalName": "Nirmand India Private Limited",
   "alternateName": [
    "Nirmand App",
    "Nirmand India",
    "निर्मांड"
   ],
   "url": "https://nirmand.com/",
   "logo": "https://nirmand.com/assets/img/logo-ink.png",
   "email": "ops@nirmand.com",
   "foundingDate": "2026-10-07",
   "address": {
    "@type": "PostalAddress",
    "addressLocality": "Indore",
    "addressRegion": "Madhya Pradesh",
    "addressCountry": "IN",
    "streetAddress": "Gajanan Bhawan, EC 63, Scheme No. 94 C, Opposite Bombay Hospital",
    "postalCode": "452010"
   },
   "contactPoint": [
    {
     "@type": "ContactPoint",
     "contactType": "customer support",
     "email": "ops@nirmand.com",
     "areaServed": "IN",
     "availableLanguage": [
      "en",
      "hi"
     ],
     "telephone": "+91 96699 29990"
    }
   ],
   "telephone": "+91 96699 29990",
   "identifier": {
    "@type": "PropertyValue",
    "propertyID": "CIN",
    "value": "U58202MP2026PTC087422"
   }
  },
  {
   "@type": "WebSite",
   "@id": "https://nirmand.com/#website",
   "url": "https://nirmand.com/",
   "name": "Nirmand",
   "publisher": {
    "@id": "https://nirmand.com/#org"
   },
   "inLanguage": [
    "en-IN",
    "hi-IN"
   ]
  },
  {
   "@type": "MobileApplication",
   "@id": "https://nirmand.com/#app",
   "name": "Nirmand",
   "operatingSystem": "Android",
   "applicationCategory": "HomeApplication",
   "installUrl": "https://play.google.com/store/apps/details?id=com.nirmand.app",
   "url": "https://play.google.com/store/apps/details?id=com.nirmand.app",
   "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "INR"
   },
   "publisher": {
    "@id": "https://nirmand.com/#org"
   }
  },
  {
   "@type": "WebPage",
   "@id": "https://nirmand.com/#webpage",
   "url": "https://nirmand.com/",
   "name": "Nirmand: Home Building App for Indian Families",
   "description": "Plan your home with your family, see real products in your own room with AI, and keep site, contractor and payments in one place. Free on Google Play.",
   "inLanguage": "en-IN",
   "isPartOf": {
    "@id": "https://nirmand.com/#website"
   },
   "about": {
    "@id": "https://nirmand.com/#org"
   },
   "mainEntity": {
    "@id": "https://nirmand.com/#app"
   }
  }
 ]
}
```

**Hindi (`/hi`):** pehle teen node (Organization, WebSite, MobileApplication) home jaise hi hain (diff se jaancha); sirf `WebPage` alag:
```json
{
 "@type": "WebPage",
 "@id": "https://nirmand.com/hi#webpage",
 "url": "https://nirmand.com/hi",
 "name": "Nirmand (निर्मांड): घर बनाने का ऐप",
 "description": "घर की प्लानिंग परिवार के साथ करें, असली प्रोडक्ट AI से अपने ही कमरे में देखें, और साइट, ठेकेदार और पैसे का हिसाब एक जगह रखें। Google Play पर फ़्री।",
 "inLanguage": "hi-IN",
 "isPartOf": {
  "@id": "https://nirmand.com/#website"
 },
 "about": {
  "@id": "https://nirmand.com/#org"
 },
 "mainEntity": {
  "@id": "https://nirmand.com/#app"
 }
}
```

**Local schema jaanch.** Google ka Rich Results Test offline nahi chalta; isliye schema.org ki asli shabdavali (v29.4) se apna checker:
har `@type` asli hai, har property us type ki hai, koi superseded nahi, `@id` reference page par hi hai, `applicationCategory`
Google ki suchi me hai. Checker ko jaan-boojh kar tooti copy di to dono galtiyan pakdi.
```
index.html: note: MobileApplication has no aggregateRating/review, so Google will not show it as an app rich result (on purpose: no fake ratings).
index.html: 1 JSON-LD block(s), 0 issue(s)
hi.html: note: MobileApplication has no aggregateRating/review, so Google will not show it as an app rich result (on purpose: no fake ratings).
hi.html: 1 JSON-LD block(s), 0 issue(s)
```
Saaf baat: rating ke bina Google app ka "rich result" (stars) nahi dikhayega. Ye jaan-boojh kar hai.

## PART D: hreflang (dono taraf) + sitemap

```
$ grep -o "<html lang|canonical|hreflang" public/index.html public/hi.html
public/index.html:<html lang="en">
public/index.html:<link rel="canonical" href="https://nirmand.com/">
public/index.html:<link rel="alternate" hreflang="en-IN" href="https://nirmand.com/">
public/index.html:<link rel="alternate" hreflang="hi-IN" href="https://nirmand.com/hi">
public/index.html:<link rel="alternate" hreflang="x-default" href="https://nirmand.com/">
public/hi.html:<html lang="hi">
public/hi.html:<link rel="canonical" href="https://nirmand.com/hi">
public/hi.html:<link rel="alternate" hreflang="en-IN" href="https://nirmand.com/">
public/hi.html:<link rel="alternate" hreflang="hi-IN" href="https://nirmand.com/hi">
public/hi.html:<link rel="alternate" hreflang="x-default" href="https://nirmand.com/">

$ grep "/(hi)?</loc>" public/sitemap.xml
<url><loc>https://nirmand.com/</loc><lastmod>2026-12-15</lastmod><priority>1.0</priority><xhtml:link rel="alternate" hreflang="en-IN" href="https://nirmand.com/"/><xhtml:link rel="alternate" hreflang="hi-IN" href="https://nirmand.com/hi"/><xhtml:link rel="alternate" hreflang="x-default" href="https://nirmand.com/"/></url>
<url><loc>https://nirmand.com/hi</loc><lastmod>2026-12-15</lastmod><priority>0.9</priority><xhtml:link rel="alternate" hreflang="en-IN" href="https://nirmand.com/"/><xhtml:link rel="alternate" hreflang="hi-IN" href="https://nirmand.com/hi"/><xhtml:link rel="alternate" hreflang="x-default" href="https://nirmand.com/"/></url>
```
`/hi`: `<html lang="hi">`, canonical khud (`/hi`), `og:locale` `hi_IN`. Header (home) me "हिन्दी" / (`/hi` par) "English",
footer (har page) me "हिन्दी / English". Hindi page par wahi design, wahi tasveerein, wahi Play badge aur Play link.

Hindi page kaise banta hai: `src/hi/home.hi.txt` me English line, phir `= ` aur Hindi. Build `src/index.html` (footer + pricing
ke saath) par ye jode lagata hai. English page ki koi line badle aur Hindi jodi na mile → build fail, line number ke saath.
`/hi` par koi English shabd bach jaaye → build fail, shabdon ki suchi ke saath (jaancha: ek jodi hata kar build chalaya, fail hua).
Latin me rehne diye: Nirmand, AI, Google Play, TV, UPI, TMT, PDF, WC, CIN, uPVC; company ka registered naam, CIN, pata, email, phone
(jaise registered hain); brand ke naam (Kajaria, Asian Paints…). Daam aur ginti config se hi aate hain.
Policy pages English me hain, isliye footer me "नीतियाँ (अंग्रेज़ी में)" likha hai.

Browser se jaancha (Playwright, 390 aur 1440 px): `/hi` poora scroll kiya, adhyay 04 ke har kamre aur catalog ke har point par click
kiya: console / page error 0; dikhne wala har text Hindi (brand ke naam chhod kar). Screenshot dekhe: Devanagari heading theek,
kuch kat-ta nahi. (Devanagari font phone ka apna; is container me screenshot ke liye Noto font daala, site me koi font nahi joda.)

## PART E: technical saaf-safai aur speed

- `robots.txt` jyon-ka-tyon (`Disallow: /buy`, sitemap link). Sitemap me `/hi` (priority 0.9), `lastmod` = build ki date
  (Vercel par har deploy ki asli date). Canonical har indexable page par; 404 `noindex` — gate jyon-ka-tyon.
- Har page (in-app copies samet, 29) par ek `h1`. Har `<img>` par `alt` (ab build-jaanch). Sajawati tasveerein `alt=""`.
- Pehli screen (naap): hero me Play badge (8K), ring ki pehli do screen `eager` (`projects-3.webp` 60K, `reel-1.webp` 104K),
  baaki ring + neeche ki tasveerein `loading="lazy"`. Adhyay 02 ki `house.webp` (196K) aur `living-marble.webp` (284K) scroll-scene
  ke liye `eager` hain: inhe lazy nahi kiya (scene me tasveer der se aati), sirf `fetchpriority="low" decoding="async"` diya taaki
  hero se mukabla na karein. Videos: `surfaces.mp4` (1.9 MB) `preload="metadata"`, `walkthrough.mp4` (2.5 MB) `preload="none"` — theek.
  HTML 370K (gzip 95K; Vercel compress karta hai). Header logo PNG 76K (141×30 dikhta hai) — chhota karna agle round ka kaam.
- Koi naya JS framework / runtime dependency nahi.

**Lighthouse (mobile, v12)** — is container me, local server (bina compression), **GPU nahi**:

| Page | Performance | Accessibility | Best practices | SEO | FCP | LCP | TBT | CLS | Weight |
|---|---|---|---|---|---|---|---|---|---|
| / | 32 | 100 | 96 | 100 | 4.2 s | 5.8 s | 96,420 ms | 0 | 2,056 KiB |
| /hi | 31 | 100 | 96 | 100 | 4.4 s | 7.4 s | 31,030 ms | 0 | 2,084 KiB |
| /pricing | 91 | 100 | 100 | 100 | 2.6 s | 2.9 s | 0 ms | 0.004 | 399 KiB |

Saaf baat: Accessibility 100 aur SEO 100 bharosemand hain. Home aur `/hi` ka **performance score (31–32) bharosemand nahi**: main-thread
ka bada hissa "Other" (118 s) hai, jo ring.js / 3D (WebGL) ke software-rendering se aata hai kyunki container me GPU nahi; `/pricing`
(bina WebGL) isi mahaul me 91 aaya. Asli number ke liye Vercel preview par PageSpeed Insights chalaiye. Phir bhi ring.js ke lambe
task (≈0.8–1 s yahan) asli phone par bhi bhaari ho sakte hain — agle round me naapne layak.

## PART F

`docs/SEO_PLAN.md` likha (catalog pages, Hindi guides, keyword suchi, kya NAHI karna, founder ke chhote kaam). Bana kuch nahi.

## Saboot

```
$ node scripts/build.mjs
Built 29 pages into public/ (172 files).
In-app copies (?app=1): 11 pages. Shown there as plain text, not links: none.
exit 0

marketing pages (public/*.html):
  index     razorpay=0 gift=0 checkout-opens=0 checkout=0 pay-with=0 payment-method=0 buy-now=0 pay.nirmand=0
  hi        razorpay=0 gift=0 checkout-opens=0 checkout=0 pay-with=0 payment-method=0 buy-now=0 pay.nirmand=0
  pricing   razorpay=0 gift=0 checkout-opens=0 checkout=0 pay-with=0 payment-method=0 buy-now=0 pay.nirmand=0
  buy       razorpay=0 gift=0 checkout-opens=0 checkout=0 pay-with=0 payment-method=0 buy-now=0 pay.nirmand=0
  help      razorpay=0 gift=0 checkout-opens=0 checkout=0 pay-with=0 payment-method=0 buy-now=0 pay.nirmand=0
  about     razorpay=0 gift=0 checkout-opens=0 checkout=0 pay-with=0 payment-method=0 buy-now=0 pay.nirmand=0
  contact   razorpay=0 gift=0 checkout-opens=0 checkout=0 pay-with=0 payment-method=0 buy-now=0 pay.nirmand=0
  download  razorpay=0 gift=0 checkout-opens=0 checkout=0 pay-with=0 payment-method=0 buy-now=0 pay.nirmand=0
policy pages (alag gine, badle nahi):
  privacy          razorpay=4 gift=0 checkout=2 upi=2
  terms            razorpay=4 gift=1 checkout=4 upi=1
  refund-policy    razorpay=3 gift=0 checkout=1 upi=2
  delivery-policy  razorpay=3 gift=1 checkout=0 upi=0
Play links on plan buttons:
      3 public/index.html:class="pk-buy" href="https://play.google.com/store/apps/details?id=com.nirmand.app&amp;referrer=utm_source%3Dwebsite%26utm_medium%3Dpricing"
      1 public/index.html:class="pro-buy" href="https://play.google.com/store/apps/details?id=com.nirmand.app&amp;referrer=utm_source%3Dwebsite%26utm_medium%3Dpricing"
      3 public/pricing.html:class="pk-buy" href="https://play.google.com/store/apps/details?id=com.nirmand.app&amp;referrer=utm_source%3Dwebsite%26utm_medium%3Dpricing"
      1 public/pricing.html:class="pro-buy" href="https://play.google.com/store/apps/details?id=com.nirmand.app&amp;referrer=utm_source%3Dwebsite%26utm_medium%3Dpricing"

Duplicate title (indexable): 0 · Duplicate description: 0
h1 per page (29 pages): sab 1
$ git diff --stat origin/main -- proxy.ts
(kuch nahi = diff 0)
```

Build-jaanch khud test ki: about ka title "Contact us" kiya → "same title as about"; QR `<img>` se alt hataya → "<img> without alt".
English sirf English pages par, Hindi sirf `/hi` par (build-jaanch + browser walk).

## Sawaal / saaf baatein

1. **iPhone "Coming soon"** (home get-app, `/download`, help) PR #10 ka hai, rehne diya. Hatana ho to bataiye.
2. **"GPA." order number**: Google Play ke order number "GPA." se shuru hote hain; help / contact / buy me yahi likha. Purane Razorpay
   kharidaar hon to unke liye bhi ek line chahiye ho sakti hai — bataiye.
3. **Plan buttons ka utm**: home aur /pricing dono ke plan buttons `utm_medium=pricing`. `/hi` par bhi wahi links (prompt: "wahi Play
   button"). Hindi page se kitne install aaye ye alag dekhna ho to `/hi` ke liye alag utm ek chhota badlaav hai.
4. **Play badge** `/hi` par bhi Google ka English badge hai (alt Hindi me). Google Hindi badge bhi deta hai; chahiye to bataiye.
5. Hindi copy me app ke feature naam Devanagari me likhe: ब्रिक्स, प्रो, फ़ैमिली वॉइस, माय सिलेक्शन्स, कैटलॉग. App ki screens English me hain.
6. Schema ki "House & Home" category Play page se padhi; Play Console me category badle to `PLAY_CATEGORY` (build.mjs) badlein.

## Hindi text (founder ke padhne ke liye, poora)

Config se aane wale Hindi:
- **Title:** Nirmand (निर्मांड): घर बनाने का ऐप
- **Description:** घर की प्लानिंग परिवार के साथ करें, असली प्रोडक्ट AI से अपने ही कमरे में देखें, और साइट, ठेकेदार और पैसे का हिसाब एक जगह रखें। Google Play पर फ़्री।
- **Kharid ki line:** ब्रिक्स और प्रो, Google Play पर Nirmand ऐप के अंदर खरीदें। दाम वही हैं जो यहाँ दिखाए गए हैं।
- **Daam ki line:** यहाँ दिखाया गया दाम ही Google Play पर आपका पूरा भुगतान है।
- **Samay:** सोमवार से शनिवार, सुबह 10 बजे से शाम 6 बजे तक
- **Pack ke naam:** एंट्री (शुरुआत), सीरियस, पावर (सबसे किफ़ायती); bachat "17% बचत", "25% बचत"

Home page ka Hindi, adhyay ke kram me (`[गिनती]` = page apne aap number bharta hai):

### header, chapters menu
- English
- Nirmand, सबसे ऊपर जाएँ
- हिस्से
- साइट
- रील्स
- AI प्रीव्यू
- कैटलॉग
- परिवार
- एक्सपर्ट
- दाम
- अध्याय
- अध्याय
- ऐप डाउनलोड करें
- स्क्रॉल
- अध्याय
- बंद करें
- Nirmand · आपका घर, मिलकर बनाइए।
- खाली दीवारों से तैयार घर तक।
- बारह अध्याय, उसी क्रम में जिसमें आप ऐप इस्तेमाल करेंगे।
- शुरुआत
- ऐप क्या है
- घर
- दरवाज़े के अंदर
- अपना प्रोजेक्ट बनाइए
- टाइप · नाम · कमरे, 3D में
- हर हिस्सा, एक-एक करके
- ऐप, कमरा-दर-कमरा
- प्रोडक्ट स्वाइप करें
- जो पसंद आए, शॉर्टलिस्ट करें
- आपका कमरा, AI प्रीव्यू
- फ़ोटो खींचिए · तैयार कमरा देखिए
- कैटलॉग
- {{catalogue.products}} प्रोडक्ट · {{catalogue.brands}} ब्रांड
- परिवार और एक्सपर्ट
- मिलकर तय करें
- माय सिलेक्शन्स
- आपके घर बनने की डायरी
- हर रुपया
- हिसाब में
- फ़्री · ब्रिक्स · प्रो
- Google Play पर

### 01 · the opening
- Nirmand · भारतीय परिवारों के लिए घर बनाने का ऐप
- घर की प्लानिंग, सामान चुनना, पहले से देखना और घर बनाना — सब एक ही ऐप में।
- पहले नक्शे से आख़िरी बिल तक। अपने घर, फ़्लैट, ऑफ़िस या दुकान का प्रोजेक्ट बनाइए; कमरा-दर-कमरा असली प्रोडक्ट चुनिए; AI से उन्हें अपने ही कमरे की फ़ोटो पर देखिए; परिवार के साथ फ़ैसला कीजिए; और आर्किटेक्ट व ठेकेदार के साथ साइट चलाइए, हर रुपये का हिसाब रखते हुए।
- Google Play पर पाएँ
- ऐप का पूरा वीडियो देखें
- ऐप क्या करता है: किसी कार्ड पर टैप करें, घूमती स्क्रीनें उसी पर रुक जाएँगी
- प्रोजेक्ट और कमरे
- घर, फ़्लैट, ऑफ़िस या दुकान, उसके हर कमरे के साथ।
- कैटलॉग और रील्स
- {{catalogue.brands}} ब्रांड के {{catalogue.products}} असली प्रोडक्ट, रील्स की तरह स्क्रॉल कीजिए। जो पसंद आए, शॉर्टलिस्ट कीजिए।
- फ़र्श-दीवार और AI प्रीव्यू
- हर कमरा, फ़र्श से छत तक। बस एक फ़ोटो, और AI दिखा देता है कि तैयार होकर कैसा लगेगा।
- फ़ैमिली वॉइस
- परिवार से पूछिए, सबकी हाँ लीजिए, मिलकर फ़ाइनल कीजिए।
- खर्च और साइट
- हर बिल, हर भुगतान और साइट का हर सामान, सब हिसाब में।
- आर्किटेक्ट और ठेकेदार
- आपके एक्सपर्ट उसी प्रोजेक्ट में, हर एक का अलग खाता।
- Nirmand ऐप की छह असली स्क्रीनें, धीरे-धीरे घूमती हुई। घुमाने के लिए खींचें।
- प्रोजेक्ट: हर घर, फ़्लैट, ऑफ़िस या दुकान अपने कमरों, टीम और बजट के साथ
- रील्स: असली प्रोडक्ट, कमरे में लगे हुए
- लिविंग रूम: फ़र्श, दीवारें, एक्सेंट वॉल और छत, हर एक का स्टेटस
- मेरे घर के लोग: मालिक, ठेकेदार और परिवार वाले
- खर्च: दुकानों पर, ठेकेदारों को और साइट पर कितना गया
- ठेकेदार का खाता: आए हुए बिल, दिया गया पैसा और बाकी रकम
- घुमाने के लिए खींचें
- स्क्रॉल करें · अंदर चलें

### 02 · the house
- तैयार घर: दो मंज़िला मकान, गहरे रंग की फ़ेशिया, ऊपर पत्थर लगा हिस्सा और धातु की जाली, हरी दीवार, काँच की रेलिंग और पक्का रास्ता
- तैयार लिविंग रूम: मार्बल का फ़र्श, लकड़ी के पैनल, कोव सीलिंग और झूमर
- 02 · घर
- तैयार घर
- चित्र · एक G+1 घर
- अंदर चलने के लिए स्क्रॉल करें
- घर में आपका स्वागत है
- लिविंग रूम · चित्र

### 03 · create your project
- 3 कदम में अपना प्रोजेक्ट बनाइए
- 03 · 3 कदम में अपना प्रोजेक्ट बनाइए
- टाइप → नाम → कमरे
- घर का 3D कटअवे: किचन, बाथरूम, बेडरूम, डाइनिंग एरिया, ड्रॉइंग रूम, लिविंग रूम और एंट्रेंस, ढाँचे पर, सामने रास्ता और लॉन
- अपना प्रोजेक्ट / बनाइए 3 कदम में।
- नए लिविंग रूम में अपने आर्किटेक्ट और ठेकेदार के साथ नक्शे पर फ़ैसला करता एक परिवार
- ऐप की स्क्रीन, कदम 1/3: आप क्या बना रहे हैं? घर, फ़्लैट, ऑफ़िस या दुकान
- कदम 1 / टाइप
- चुनिए क्या बना रहे हैं, उसे नाम दीजिए, अपने कमरे चुनिए।
- घर
- फ़्लैट
- ऑफ़िस
- दुकान
- प्रो · कुछ बड़ा बना रहे हैं?
- आगे देखने के लिए स्क्रॉल करें →
- ऐप की स्क्रीन, कदम 2/3: प्रोजेक्ट का नाम — प्रोजेक्ट का नाम और शहर
- तैयार लिविंग रूम, गहरी लकड़ी की पट्टियों वाली एक्सेंट वॉल के साथ
- नाम दीजिए / और जगह बताइए।
- कदम 2 / नाम
- प्रोजेक्ट का नाम और शहर, या एक टैप में अपनी लोकेशन डालिए।
- मेरी लोकेशन लें
- ऐप की स्क्रीन, कदम 3/3: आपके प्रोजेक्ट में कौन-से कमरे हैं? लिविंग रूम, ड्रॉइंग रूम, बेडरूम, ढाँचा, एंट्रेंस/फ़ोयर, डाइनिंग एरिया, बाथरूम, किचन
- अपने कमरे / चुनिए।
- कदम 3 / कमरे
- जो कमरे चाहिए, उन्हें चुनिए — बाद में बदल भी सकते हैं। हर जोड़ा गया कमरा घर का एक कमरा बनता है।
- कमरे कभी भी जोड़ें या हटाएँ
- लिविंग रूम
- ड्रॉइंग रूम
- बेडरूम
- ढाँचा
- एंट्रेंस/फ़ोयर
- डाइनिंग एरिया
- बाथरूम
- किचन
- 01 टाइप
- 02 नाम
- 03 कमरे

### 04 · surface by surface
- 04 · हर हिस्सा, एक-एक करके
- फ़र्श से छत तक,और उन पर लगने वाली हर चीज़।
- कोई भी कमरा खोलिए, ऐप उसका हर हिस्सा और हर सामान दिखाता है, हर एक का स्टेटस: शुरू नहीं हुआ, शॉर्टलिस्ट या फ़ाइनल। यह खुद ऐप है, कमरा-दर-कमरा।
- Nirmand ऐप की रिकॉर्डिंग: प्रोजेक्ट का हर कमरा, उसके हिस्सों और सामान के साथ
- लिविंग रूम · 26 हिस्से
- रोकें
- रिकॉर्डिंग रोकें
- कमरा 01 / 14
- 26 हिस्से और सामान
- इस प्रोजेक्ट में 14 कमरे208 हिस्से और सामानकिसी कमरे पर टैप करें, सीधे वहीं पहुँचें
- इस प्रोजेक्ट के कमरे

### 05 · reels
- प्रोडक्ट स्वाइप करें, जो पसंद आए शॉर्टलिस्ट करें
- 05 · रील्स और शॉर्टलिस्ट
- प्रोडक्ट स्वाइप कीजिए। / जो पसंद आए, शॉर्टलिस्ट कीजिए।
- {{catalogue.brands}} ब्रांड के {{catalogue.products}} प्रोडक्ट — असली प्रोडक्ट, सिर्फ़ सुंदर तस्वीरें नहीं।
- सारी एक्सेंट वॉल · 684
- सजावटी और 3D वॉल पैनल · 83
- प्लास्टर के उभरे म्यूरल · 27
- लगाएँ
- शॉर्टलिस्ट
- कमरे
- शॉर्टलिस्ट में जुड़ गया
- और देखने के लिए स्वाइप करें ↑

### 06 · AI preview
- AI प्रीव्यू, बनाने से पहले देख लीजिए
- AI प्रीव्यू: लकड़ी के पैनल, कोव सीलिंग और झूमर के साथ तैयार कमरा
- आपका कमरा: खाली कमरा, सामने से खींची फ़ोटो
- लिविंग रूम · सामने से
- फ़ोन स्थिर रखें…
- फ़ोटो सेव हो गई · लिविंग रूम · सामने से
- AI · आपके कमरे को समझ रहा है
- अपने कमरे की तुलना AI प्रीव्यू से करें
- तुलना के लिए खींचें
- पहले
- बाद में · AI प्रीव्यू
- 06 · आपका असली कमरा · AI प्रीव्यू
- फ़ोटो खींचिए। / तैयार कमरा देखिए।
- अपने असली कमरे की फ़ोटो खींचिए
- किसी भी एंगल से, काम किसी भी स्टेज पर हो। खाली दीवारें सबसे अच्छी हैं — वही कैनवास है।
- AI प्रीव्यू, आमतौर पर 20–40 सेकंड में
- आपका शॉर्टलिस्ट किया सामान, आपके ही कमरे की फ़ोटो पर लगा हुआ।
- सामने · बाएँ · दाएँ · अपना एंगल
- सिर्फ़ यह सामान · जगह चुनें · पूरे कमरे का मेकओवर
- आपके कमरे को समझ रहा है… 20–40 सेकंड
- नतीजा
- पूरे कमरे का मेकओवर · लिविंग रूम
- असली कमरे की फ़ोटो पर बना प्रीव्यू। पसंद आया · दोबारा बनाएँ · डाउनलोड · डिलीट। "माय क्रिएशन्स" में सेव।
- हर AI प्रीव्यू पर साफ़ दिखने वाला “AI प्रीव्यू” लेबल होता है। स्क्रीन पर रंग असली प्रोडक्ट से अलग दिख सकते हैं — खरीदने से पहले दुकान पर सैंपल ज़रूर देखें।

### 07 · catalogue
- लिविंग रूम मेंकिसी पॉइंट पर टैप करें।
- वही कमरा जो AI प्रीव्यू में था। देखिए उसके हर हिस्से के लिए कौन-सी कैटेगरी और ब्रांड हैं। बाथरूम, किचन, दरवाज़े, बिजली का सामान, हार्डवेयर और बहुत कुछ ऐप में है।
- इस कमरे की कैटेगरी
- AI प्रीव्यू वाला लिविंग रूम: कोव लाइट वाली छत और झूमर, लकड़ी के फ़्लूटेड पैनल, पेंट की हुई दीवार, पर्दे, सोफ़े और कालीन
- इंदौर में कैटलॉग टीम
- ऐप में आने से पहले जाँचा जाता है
- प्रोडक्ट
- ब्रांड
- कैटेगरी
- सब-कैटेगरी
- कैटेगरी पहले से भरी हुई
- अभी भरी जा रही हैं: बिजली का सामान, पाइप, काँच, औज़ार
- प्रोडक्ट फ़ोटो
- आवक → जाँच
- हर प्रोडक्ट ऐप में आने से पहले हमारी टीम जाँचती है
- कैटलॉग के कुछ ब्रांड
- ब्रांड के नाम उनके मालिकों के ट्रेडमार्क हैं। ये सिर्फ़ यह बताने के लिए दिए गए हैं कि Nirmand कैटलॉग में कौन-से प्रोडक्ट हैं; इसका मतलब ब्रांड के साथ साझेदारी या उनकी सिफ़ारिश नहीं है।

### 08 · family and experts
- परिवार से पूछिए, मिलकर तय कीजिए
- परिवार से पूछिए।मिलकर तय कीजिए।
- शॉर्टलिस्ट की हुई चीज़ शेयर कीजिए, सबकी राय और हाँ लीजिए, फिर फ़ाइनल कीजिए — सबको साथ लेकर।
- 2 की हाँ · 1 सुझाव
- 6 फ़ैसलों पर पूछा · 2 बार जवाब
- फ़ाइनल · लिविंग रूम · एक्सेंट वॉल
- लिविंग रूम की एक्सेंट वॉल — V-ग्रूव, हल्का ग्रे। कैसा लगा?
- आप · लिविंग रूम · एक्सेंट वॉल
- म
- अच्छा नहीं है… थोड़ा सादा लग रहा
- मम्मी · परिवार
- प
- मुझे पसंद आया 👍 TV के पीछे अच्छा लगेगा
- पापा · प्रोजेक्ट के मालिक
- ठ
- मंज़ूर — बजट में है
- ठेकेदार · टर्नकी
- ऐप की स्क्रीन: फ़ैमिली वॉइस, हर प्रोडक्ट पर सवाल और जवाब
- आपके एक्सपर्ट, / एक ही पन्ने पर।
- उन्हें अपने प्रोजेक्ट में बुलाइए — उन्हें वही कमरे, वही फ़ाइनल सामान, वही हिसाब दिखता है।
- आपके ठेकेदार
- प्रोजेक्ट के ठेकेदार · टर्नकी / मेन
- इ
- आपके इलेक्ट्रीशियन
- कारीगर · आज आएँगे
- अपने आर्किटेक्ट को बुलाइए
- परिवार · स्टाफ़ · दुकानदार
- मेरी साइट → ठेकेदार
- कॉल · व्हाट्सऐप
- काम की शिकायत दर्ज करें
- ऐप की स्क्रीन: आपके ठेकेदार का पेज, टर्नकी / मेन ठेकेदार, भुगतान का खाता और काम की शिकायत दर्ज करने का बटन
- साथ-साथ

### 09 · my selections
- माय सिलेक्शन्स, आपके घर बनने की डायरी
- आपके घर बनने कीडायरी।
- किसी भी दुकान पर जाइए, शॉर्टलिस्ट की हुई चीज़ का रेट लिख लीजिए, बिल लगा दीजिए। Nirmand आपके सबसे अच्छे रेट संभालकर रखता है — हर कैटेगरी में, हर चीज़ का सबसे सस्ता भाव।
- आपके सबसे अच्छे रेट
- हर कैटेगरी में, हर चीज़ का सबसे सस्ता भाव।
- कैटेगरी के हिसाब से देखें · 79 चीज़ें
- फ़्लोरिंग 14 · दीवार और पेंट 18 · बाथरूम 3 · दरवाज़े और खिड़कियाँ 3 · बिजली और लाइटिंग 1 · फ़र्नीचर और स्टोरेज 27
- रेट जोड़ें
- दुकान चुनिए, प्रति वर्ग फ़ुट या प्रति नग रेट लिखिए, नोट जोड़िए — छूट, किस चीज़ के साथ क्या मिल रहा है — और चुनिए कौन देख सकता है: सिर्फ़ मैं, परिवार, या सब।
- कागज़ात और साइट के नक्शे
- प्रोजेक्ट के सारे कागज़ एक जगह: रजिस्ट्री, नक्शे, बिल और रसीदें। फ़्लोर प्लान, एलिवेशन और लेआउट PDF, फ़ोटो या कैमरे से।
- 1 कमरे में शॉर्टलिस्ट · एंट्रेंस/फ़ोयर
- दुकानों के रेट · रेट जोड़ें
- सिर्फ़ मैं · परिवार · सब
- ऐप की स्क्रीन: माय सिलेक्शन्स — आपकी डायरी, सबसे अच्छे रेट और कैटेगरी के हिसाब से सामान
- ऐप की स्क्रीन: आइटम रेट — दुकान पर जाकर उसका रेट जोड़ें
- ऐप की स्क्रीन: रेट जोड़ें — दुकान, प्रति वर्ग फ़ुट रेट, नोट, कौन देख सकता है

### 10 · expenses
- हर रुपये का हिसाब
- हर रुपये काहिसाब।
- साइट का सामान, ठेकेदार को दिया पैसा, बिल और इनवॉइस — पैसा कहाँ गया, इसका आपका अपना हिसाब।
- इस प्रोजेक्ट पर खर्च
- दुकानें ₹2,14,500 · ठेकेदार ₹1,50,000 · साइट का खर्च ₹1,18,000
- हाल की एंट्री
- गुप्ता टाइल्स एंड सेनेटरी
- विट्रिफ़ाइड टाइल्स · 42 डिब्बे
- मुख्य ठेकेदार
- ग्राउंड फ़्लोर की छत · UPI
- वर्मा स्टील हाउस
- TMT सरिया · 1.2 टन
- नई चीज़ जोड़ें · शॉर्टलिस्ट से
- बिल की फ़ोटो · फ़ाइल लगाएँ
- सेव हो गया
- ऐप की स्क्रीन: दुकानों, ठेकेदारों और साइट का खर्च
- ऐप की स्क्रीन: साइट का सामान, बिल की फ़ोटो के साथ
- ऐप की स्क्रीन: साइट का सामान जोड़ें, बिल लगाकर

### 11 · pricing (home section and the pricing partial)
- फ़्री में शुरू कीजिए। / पैसे सिर्फ़ उसके, जो इस्तेमाल करें।
- प्लानिंग, प्रोडक्ट देखना, शॉर्टलिस्ट करना और अपना हिसाब रखना फ़्री है। पैसे सिर्फ़ दो चीज़ों के लगते हैं, और दोनों एक प्रोजेक्ट के लिए होती हैं: AI प्रीव्यू के लिए ब्रिक्स, और {{pricing.pro.days}} दिन तक फ़्री प्लान की सीमाएँ हटाने के लिए प्रो। न कोई सब्सक्रिप्शन, न अपने-आप रिन्यू।
- ब्रिक्स
- AI प्रीव्यू के लिए
- 1 ब्रिक = आपके कमरे की फ़ोटो पर किसी प्रोडक्ट का 1 AI प्रीव्यू। फ़ाइनल लुक, जिसमें कई मंज़ूर प्रोडक्ट एक ही तस्वीर में आते हैं, साइज़ के हिसाब से {{t.label}} पर {{t.bricks}} ब्रिक्स, लेता है। ब्रिक्स एक प्रोजेक्ट के लिए खरीदे जाते हैं और कभी ख़त्म (एक्सपायर) नहीं होते।
- {{k.name_hi}}
- {{k.tag_line_hi}}
- {{k.per_brick}} प्रति ब्रिक
- ऐप में {{k.name_hi}} खरीदें: {{k.bricks}} ब्रिक्स, Google Play पर
- पहले प्रोजेक्ट पर {{pricing.free.first_project_bricks}} ब्रिक्स फ़्री
- प्रीव्यू न बने तो उसका ब्रिक अपने-आप वापस
- ब्रिक्स कभी एक्सपायर नहीं होते
- बचत एंट्री पैक के प्रति ब्रिक दाम के मुकाबले है
- प्रो
- एक प्रोजेक्ट के लिए
- एक प्रोजेक्ट, {{pricing.pro.days}} दिन, फ़्री प्लान की कोई सीमा नहीं। एक बार भुगतान; रिन्यू तभी, जब आप चाहें।
- प्रति प्रोजेक्ट · {{pricing.pro.days}} दिन
- फ़्री प्लान की हर चीज़, बिना सीमा के
- अनगिनत कागज़ात, बिल, रसीदें, खर्च और काम की शिकायतें
- परिवार के {{pricing.pro.family}} लोग तक, फ़ैमिली वॉइस ग्रुप जितने चाहें
- जो भी बनाएँ, डाउनलोड और शेयर करें
- प्रो चालू रहते और प्रोजेक्ट बनाएँ
- हर प्रो भुगतान के साथ +{{pricing.pro.bonus_bricks}} ब्रिक्स
- ऐप में प्रो लें, Google Play पर
- अपने-आप रिन्यू नहीं होता। पहले रिन्यू करें तो नए {{pricing.pro.days}} दिन बचे हुए दिनों में जुड़ जाते हैं। प्रो ख़त्म होने पर कुछ भी डिलीट नहीं होता; प्रोजेक्ट फ़्री प्लान की सीमाओं पर लौट आता है। खरीदारी वापस नहीं होती, सिवाय फ़ेल या दोहरे भुगतान के: रिफ़ंड पॉलिसी देखें (अंग्रेज़ी में)।
- प्लान दिखाएँ
- फ़्री
- प्रोजेक्ट
- किसी भी प्रोजेक्ट पर प्रो चालू हो, तो और प्रोजेक्ट बनाएँ
- परिवार के लोग
- {{pricing.free.family}} तक
- परिवार के {{pricing.pro.family}} लोग तक। ठेकेदार और आर्किटेक्ट गिने नहीं जाते
- फ़ैमिली वॉइस ग्रुप
- {{pricing.free.per_module}} तक
- परिवार, ठेकेदार और आर्किटेक्ट के साथ जितने चाहें फ़ैमिली वॉइस ग्रुप
- कागज़ात
- हर कैटेगरी में {{pricing.free.per_module}}
- जितने चाहें कागज़ात अपलोड करें और सजाकर रखें
- दुकानों के कोटेशन
- खरीदने से पहले मिलान के लिए जितने चाहें कोटेशन
- सामान के बिल और चालान
- साइट पर सामान पहुँचे तो जितने चाहें बिल, डिलीवरी चालान और फ़ोटो
- दुकानों के भुगतान की रसीदें
- साफ़ हिसाब के लिए जितनी चाहें भुगतान रसीदें
- ठेकेदार और आर्किटेक्ट का हिसाब
- ठेकेदार और आर्किटेक्ट के जितने चाहें बिल और भुगतान रसीदें
- काम की शिकायतें
- ठेकेदार और आर्किटेक्ट के साथ जितनी चाहें शिकायतें दर्ज करें और उन पर नज़र रखें
- रोज़ का खर्च
- रोज़ के जितने चाहें खर्च, व्यवस्थित
- डाउनलोड और शेयर
- बंद
- बोनस ब्रिक्स
- हर प्रो भुगतान के साथ +{{pricing.pro.bonus_bricks}} ब्रिक्स
- फ़्री की सीमाएँ हर प्रोजेक्ट के लिए अलग हैं। सीमा पूरी हो या प्रो ख़त्म हो, जो कुछ जोड़ा है वह बना रहता है।
- {{hi.buy_line}} {{hi.price_note}}
- सारे प्लान, खरीदने का तरीका और सवाल-जवाब (अंग्रेज़ी में) →

### 12 · get the app
- आपका अगला अध्याय
- चलिए, बनाते हैंआपका घर।
- संपर्क करें →
- कॉपी
- {{company.hours_hi}}
- आईफ़ोन
- जल्द आ रहा है

### footer
- Nirmand होम पेज
- ईमेल: <a
- फ़ोन: <a
- रजिस्टर्ड ऑफ़िस: {{company.office_full}}
- प्रोडक्ट
- खर्च
- दाम और प्लान (अंग्रेज़ी में)
- कंपनी
- Nirmand के बारे में
- संपर्क करें
- मदद और सवाल-जवाब
- Nirmand न्यूज़
- Nirmand न्यूज़ इंदौर
- नीतियाँ (अंग्रेज़ी में)
- प्राइवेसी पॉलिसी
- इस्तेमाल की शर्तें
- कैंसलेशन और रिफ़ंड
- डिलीवरी पॉलिसी
- अकाउंट और डेटा डिलीट करें
- शिकायत निवारण
- AI कंटेंट पॉलिसी
- कम्युनिटी के नियम
- इंदौर में बना
- हिन्दी / English
- Google Play और Google Play लोगो, Google LLC के ट्रेडमार्क हैं।

### overlays (walkthrough)
- ऐप का वीडियो
- Nirmand · ऐप का वीडियो
- चलाएँ
- घर का नक्शा
- मंज़िलें
- हिस्सा
- पिछला हिस्सा
- अगला हिस्सा
- ← हिस्से

### scripts: words that the page writes while you scroll
- फ़ोकस हो गया · फ़ोटो खींचने के लिए टैप करें
- फ़ोन स्थिर रखें…
- कैमरा · लिविंग रूम · सामने से
- तैयार · 32 सेकंड
- आपके कमरे को समझ रहा है… 20–40 सेकंड
- कॉपी हो गया
- चुनें
- कॉपी
- रोकें
- चलाएँ
- रिकॉर्डिंग रोकें
- रिकॉर्डिंग चलाएँ
- चीज़ें
- · [गिनती] हिस्से और सामान
- कमरा '+(i<9?'0':'')
- / [गिनती] हिस्से और सामान
- [गिनती] हिस्से और सामानहर एक देखने के लिए ऐप खोलिए

_reels (product name, then where it goes)_
- टेक्सचर वाला प्लास्टर फ़िनिश, गर्म ग्रे
- एक्सेंट वॉल · टेक्सचर पेंट
- पीतल की पट्टी वाला फ़्लूटेड पैनल
- एक्सेंट वॉल · लूवर पैनल और वॉल मोल्डिंग
- वॉटरकलर म्यूरल, गहरे लाल से हल्के गुलाबी तक
- एक्सेंट वॉल · म्यूरल
- धातु की लाइनों वाली मिरर क्लैडिंग
- एक्सेंट वॉल · मिरर क्लैडिंग
- पीतल के साथ गद्देदार आर्ट-डेको पैनल
- एक्सेंट वॉल · फ़ैब्रिक पैनल
- गहरी लकड़ी की पट्टियों वाली दीवार
- एक्सेंट वॉल · लूवर पैनल
- जड़ों के डिज़ाइन वाली उभरी पत्थर की नक्काशी
- एक्सेंट वॉल · 3D वॉल पैनल

_the catalogue room: points on the AI-preview living room_
- छत और लाइटिंग
- फ़ॉल्स सीलिंग, कोव लाइट, झूमर, स्पॉटलाइट और पंखे।
- वॉल पैनल और लैमिनेट
- फ़्लूटेड पैनल, लूवर, लैमिनेट, विनियर और सजावटी शीट।
- पेंट
- इंटीरियर इमल्शन, टेक्सचर, लकड़ी के फ़िनिश और प्राइमर।
- खिड़कियाँ और पर्दे
- uPVC और एल्युमिनियम की खिड़कियाँ, झीने और ब्लैकआउट पर्दे, ब्लाइंड्स।
- फ़र्नीचर और सजावट
- सोफ़े, सेंटर टेबल, कालीन, लैंप और गद्दे।
- मार्बल, टाइल्स और फ़्लोरिंग
- इटैलियन और भारतीय मार्बल, विट्रिफ़ाइड टाइल्स, लकड़ी और पत्थर की फ़्लोरिंग।

_04 · the spaces of the recorded project, what each holds, and the surfaces and items in them_
- लिविंग रूम
- ड्रॉइंग रूम
- बेडरूम
- एंट्रेंस/फ़ोयर
- डाइनिंग एरिया
- बाथरूम
- किचन
- पूजा घर
- धुलाई की जगह
- स्टोर रूम
- लॉबी / गलियारा
- सीढ़ियाँ
- बालकनी
- टैरेस
- फ़र्श से छत तक, सोफ़े से TV यूनिट तक: हर हिस्सा और हर सामान, अपने स्टेटस के साथ।
- सोफ़ा, सेंटर टेबल और शेल्फ़, आसपास के फ़र्श, दीवार और छत के साथ।
- बेड, अलमारी और ड्रेसिंग टेबल, साथ में हर दीवार, लाइट और खिड़की।
- पहली नज़र: दरवाज़ा, लाइटिंग, शीशा, कंसोल और वॉटरप्रूफ़िंग।
- डाइनिंग टेबल और क्रॉकरी यूनिट, दीवारों, लाइट और पंखों के साथ।
- WC, वॉश बेसिन, शावर और बाथटब: फ़िटिंग और फ़र्श-दीवार साथ में।
- स्लैब, कैबिनेट, सिंक, चूल्हा और चिमनी, फ़र्श और दीवारों के साथ।
- मंदिर, एक्सेंट वॉल और लाइटिंग।
- वॉश बेसिन, एग्ज़ॉस्ट फ़ैन और आसपास के हिस्से।
- शेल्फ़ और स्टोरेज, दरवाज़े और लाइटिंग के साथ।
- एक्सेंट वॉल, शीशा, वॉल आर्ट और कंसोल।
- सीढ़ियाँ, रेलिंग और उनके साथ ऊपर जाती दीवारें।
- रेलिंग, गमले और बाहर का फ़र्नीचर।
- पर्गोला, बाहर की लाइटिंग और गमले।
- फ़र्श
- दीवारें
- दीवार
- एक्सेंट वॉल
- छत
- दरवाज़ा
- दरवाज़े का हार्डवेयर
- चौखट
- दरवाज़े का ताला
- खिड़की
- खिड़की की फ़्रेम
- शीशा
- पर्दे और ब्लाइंड्स
- मुख्य लाइट
- सजावटी लाइट
- बाहर की लाइट
- ग्रिल
- सोफ़ा
- छत का पंखा
- एग्ज़ॉस्ट फ़ैन
- स्टैंड और टावर पंखे
- कैबिनेट
- TV यूनिट
- सेंटर टेबल
- कंसोल / साइड टेबल
- शेल्फ़ / स्टोरेज यूनिट
- दीवार की सजावट / आर्ट
- घर के पौधे
- कालीन / दरी
- अलमारी
- अलमारी का हार्डवेयर
- बेड
- ड्रेसिंग टेबल
- पढ़ाई / काम की टेबल
- वॉटरप्रूफ़िंग
- सीढ़ियाँ
- वैनिटी यूनिट
- क्रॉकरी / डिस्प्ले यूनिट
- काउंटरटॉप पर वॉश बेसिन
- वॉश बेसिन
- वॉश बेसिन का काउंटरटॉप
- डाइनिंग टेबल
- टॉयलेट सीट (WC)
- शावर सिस्टम
- बाथटब
- यूरिनल
- वेंटिलेशन डक्ट की फ़्रेम
- काउंटरटॉप
- किचन सिंक
- सर्विंग काउंटर
- किचन का नल
- चिमनी
- चूल्हा / कुकटॉप
- पूजा / मंदिर यूनिट
- रेलिंग
- गमले
- बाहर का फ़र्नीचर
- पर्गोला / छाया का ढाँचा

## `git diff --stat origin/main`

```
 README.md                       |  21 +-
 docs/SEO_PLAN.md                |  54 +++
 scripts/build.mjs               | 201 +++++++-
 site.config.json                |  25 +-
 src/hi/home.hi.txt              | 991 ++++++++++++++++++++++++++++++++++++++++
 src/index.html                  |  25 +-
 src/layout.html                 |   3 +
 src/pages/about.html            |   4 +-
 src/pages/buy.html              |   6 +-
 src/pages/contact.html          |   2 +-
 src/pages/delete-account.html   |   2 +-
 src/pages/download.html         |   2 +-
 src/pages/help.html             |   8 +-
 src/partials/footer.html        |   4 +-
 src/partials/pricing-plans.html |   8 +-
 src/pricing.html                |  23 +-
 16 files changed, 1329 insertions(+), 50 deletions(-)
```
(+ ye digest)

## Founder ke kadam (isi kram me)

1. Play Console me chaaron daam (Entry ₹999 / 60 Bricks, Serious ₹2,499 / 180, Power ₹4,999 / 400, Pro ₹2,600 / 365 din + 10 Bricks)
   aur Bricks ki ginti website jaise hain, ye dekho. **Farak = merge mat karo.**
2. Vercel preview: home, `/hi`, `/pricing`, `/buy` kholo. Hindi padho, sudhaar ho to batao (har line `src/hi/home.hi.txt` me hai).
3. Merge.
4. Search Console me `https://nirmand.com/sitemap.xml` dobara submit + home aur `/hi` ke liye "Request indexing".

Phir RUKO.
