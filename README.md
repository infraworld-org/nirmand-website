# nirmand.com

The public website of Nirmand India Private Limited: the homepage film, pricing, and every
company and policy page that Razorpay, Google Play, the App Store and Indian law ask for.

Hosted on Vercel. Every push to `main` builds and deploys automatically.

## How it is built

```
site.config.json      company facts and prices: CIN, address, email, phone, packs, Pro
src/index.html        the homepage film (hand-built, uses the shared footer and pricing)
src/hi/home.hi.txt    the Hindi home page /hi: every English line of the homepage, then its Hindi
src/pricing.html      the pricing page
src/layout.html       the shell for every content page (header, title band, footer)
src/pages/*.html      one file per content page: about, contact, privacy, terms, …
src/partials/         pieces shared by several pages: footer, pricing plans
assets/               images, fonts, css, video
static/               files served from the site root (favicon.ico, .well-known/assetlinks.json)
scripts/build.mjs     turns all of the above into public/ (no dependencies, Node 18+)
vercel.json           build settings, clean URLs, redirects, security headers
proxy.ts              the /buy redirect, run at the edge (Vercel Routing Middleware)
```

`public/` is generated on every deploy and is not committed.

## Everyday changes

**A company fact (CIN, address, email, phone, WhatsApp number):** change the value in
`site.config.json` and push. Every page uses the one email address in `company.email`. Lines
with an empty value stay hidden, so the site never shows "to be added". The build prints which
required facts are still missing. A WhatsApp number is optional: when it is filled, the help,
contact and refund pages also offer WhatsApp.

**The Grievance Officer:** `grievance_officer.name` and `grievance_officer.designation` in
`site.config.json`. The grievance and privacy pages show them with the company email and phone.
Unlike other facts, these two are never hidden: while either is empty the build fails, so the site
cannot deploy without them (IT Rules 2021, SPDI Rules 2011 rule 5(9), E-Commerce Rules 2020).

**A price or pack:** change `pricing` in `site.config.json`. The homepage, the pricing page,
help and the policies all read from there. Keep it the same as the app's `app_config`.

**Buying:** Bricks and Pro are bought only inside the app, on Google Play. The site says so with one line,
`pricing.buy_line` in `scripts/build.mjs` (with `pricing.price_note`, the tax line); every plan button goes to the
Play listing. The website checkout stays off (`buy.checkout_url` empty).

**Search engines:** `seo.home` in `site.config.json` is the home page title and description (also og / twitter),
`seo.hi` the same for `/hi`. Every indexable page must have its own title and description: a copy fails the build,
and so does an `<img>` without `alt` (use `alt=""` for decoration). `seo.google_site_verification` and
`seo.bing_site_verification` add the verification tag to the home page when filled. Company profiles go in
`social` (instagram, linkedin, youtube, x, facebook, google_business): the footer links them and the schema lists
them in `sameAs`. `news_instagram_indore` is linked in the footer only. The plan for later rounds is
`docs/SEO_PLAN.md`.

**The Hindi home page (`/hi`):** built from `src/index.html` and `src/hi/home.hi.txt` (an English line, then
`= ` and the Hindi). Change a line on the English homepage and the build names the Hindi line to update; English
left on `/hi` also fails the build. Values from the config that show in Hindi have their own field
(`company.hours_hi`, `pricing.packs[].name_hi` / `tag_hi`). `/` and `/hi` point to each other (`hreflang`).

**Policy text:** edit the page in `src/pages/`. If the change is material, also change
`site.policies_updated` in `site.config.json` (it sets the "Last updated" date on every policy).

**A new page:** copy any file in `src/pages/`, change the `<!--page {…} -->` header at the top
(slug, title, description), write the body, and link it from `src/partials/footer.html`.

**Google Play links:** `app.android_url` in `site.config.json` is the one Play listing. The build
adds `&referrer=utm_source%3Dwebsite%26utm_medium%3D<place>` per place (`{{app.play.hero}}`,
`getapp`, `download`, `footer`, `nav`, `pricing`, `buy`) and draws the `/download` QR code
(`/assets/img/qr-google-play.svg`, via `scripts/vendor/qrcode-generator.mjs`; no outside service).
The badge is Google's official artwork, `assets/img/google-play-badge.png`, unchanged.
Short links in `vercel.json`: `/download/android` (WhatsApp, SMS, `utm_medium=short_link`) and `/d/<city>` (Nirmand News,
`utm_source=instagram`, `utm_medium=news_page`, `utm_campaign=<city>`). The build fails if either
stops pointing at `app.android_url`.

**Android App Links:** `static/.well-known/assetlinks.json` is served at
`https://nirmand.com/.well-known/assetlinks.json`. With it, a `nirmand.com/d/…` or `/n/…` link opens the Nirmand
app on a phone that has it; without the app, `/d/<city>` still goes to Google Play as above. The file is a copy of
the app repo's `public/.well-known/assetlinks.json` (pay.nirmand.com serves the same one): when the app's signing
keys change, copy it again unchanged, never edit the fingerprints here. The build fails if it is missing or does
not parse. Google's check:
`https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://nirmand.com&relation=delegate_permission/common.handle_all_urls`.
nirmand.com must answer this file itself: a redirect (to www or anywhere else) breaks App Links.

## Template syntax

```
{{company.cin}}                         a value from site.config.json (escaped)
{{{page.body}}}                         raw HTML
<!--if company.cin--> … <!--/if company.cin-->     only when the value is filled
<!--if !company.cin--> … <!--/if !company.cin-->   only when it is empty
<!--each pricing.packs as k--> {{k.name}} <!--/each k-->
<!--include footer-->                    src/partials/footer.html
```

## Check before you push

```
node scripts/build.mjs
npx serve public
```

The build fails on broken internal links, missing images, a page without a title,
description or canonical, two pages with the same title or description, an image without alt,
invalid structured data, English left on the Hindi page, or leftover text such as "TODO",
"to be added" or `{{`. `node scripts/build.mjs --strict` also fails while any company
fact is missing; use it before the Razorpay review.

## Checkout

The checkout is the Expo web build of the app (`infraworld-app`, route `/buy`) on its own
subdomain. The app opens it directly; `nirmand.com/buy` is for links from outside the app.

`/buy` never renders a page. `proxy.ts` answers it at the edge (wired in `vercel.json` under
`proxy`, matcher `/buy`), before any page, script or cache sees the request:

- `buy.checkout_url` empty (today): `/buy` goes to `/pricing` and every query value is dropped,
  so a one-time purchase link (`i`) never reaches a page.
- `buy.checkout_url` set (for example `https://pay.nirmand.com/buy`): `/buy` goes there with only
  `project` and `i`, exactly as they came in.

To switch it on: make sure the checkout host is live, set `buy.checkout_url`, run
`node scripts/build.mjs` (it checks the host answers, then writes the address into `proxy.ts`)
and commit both files. The build refuses an address that is not `https://<subdomain>.nirmand.com/buy`
or does not answer. On Vercel the build also fails when `proxy.ts` and the config disagree, so
the live site keeps its last good redirect. `src/pages/buy.html` is only a fallback that shows
if the edge redirect is not running.

## Pages opened from the app (`?app=1`)

The app opens policy and help pages with `?app=1`. The `?app=1` redirect at the top of
`vercel.json` sends `/<page>?app=1` to `/in-app/<page>?app=1`, a copy the build makes with no
header, no footer and no link to the home page, pricing, checkout or early access (those words
stay as plain text). Links between the listed pages stay links and keep `?app=1`. The list of
pages lives only in that redirect's `source`: add a page there and the build makes its copy. The
copies are `noindex` and their canonical points at the normal page.

The copies open inside the store builds of the app, so they never show a price or say how or
where to buy (App Store and Play rules on steering). In a page, wrap such a line or FAQ in
`<!--if !page.app--> … <!--/if !page.app-->`: the normal page keeps it, the copy drops it. The
build fails if a copy still shows `₹`, `Rs` or `INR`. The terms have one text for both copies,
so they name no amount.
