# WEBSITE-APPLINKS-01 — digest (21 Dec 2026)

nirmand.com par Android App Link ki file: `https://nirmand.com/.well-known/assetlinks.json`. Iske baad
`nirmand.com/d/…` aur `nirmand.com/n/…` link, phone me Nirmand app ho to, seedha app kholte hain
(APP-NEWS-01, app PR #202 ka N2). Isi PR me (founder, 21-Dec): privacy policy me naya "News" section + "Last updated"
21 December 2026 (§6). Merge aur production deploy founder ka GO. **Merge ke baad wala saboot abhi NOT RUN** (neeche §4).

## 1. Kya badla (3 file, commit `270261e`)

| Jagah | Kya |
|---|---|
| `static/.well-known/assetlinks.json:1-14` | App repo `public/.well-known/assetlinks.json` ki hu-ba-hu copy. Fingerprints nahi chhue. |
| `scripts/build.mjs:654-668` | Build fail agar file gayab ho, parse na ho, ya `com.nirmand.app` ka statement na ho. |
| `README.md:19`, `README.md:75-82` | `static/` ki line + "Android App Links" paragraph: file kahan se aati hai, keys badlein to dobara copy, redirect = App Links tootenge. |

File site root tak kaise pahunchti hai: `scripts/build.mjs:356` `static/` ko `public/` me copy karta hai; `scripts/build.mjs:613-617`
`.well-known/` me sirf `security.txt` likhta hai, assetlinks ko nahi chhoota. `vercel.json` nahi badla (`git diff origin/main -- vercel.json` khaali).

## 2. Shartein — merge se pehle kya naapa

| Shart | Haal | Saboot |
|---|---|---|
| File hu-ba-hu | ✅ | sha256 `0c8c66c4…9766b8e` teeno jagah same: app ki file, `static/` copy, build ka `public/` output (`cmp` = identical). Git blob `4af0acc7` = app repo `origin/main` ka blob (Vercel git blob se banata hai, isliye LF hi jaayega). |
| Vercel par build | ✅ | Preview build `270261e` "Deployment has completed" (Vercel status, `nirmand1/nirmand-website/FCWPM2dMetsWTa9trEniPQ2FuTK4`). |
| Vercel file serve karta hai | ✅ (body) | Preview `…/.well-known/assetlinks.json` founder ke Chrome me khula: wahi package + wahi 3 fingerprint. Headers browser se nahi padh paaya (extension ne block kiya). Preview Vercel login ke peeche hai (curl = 302 → `vercel.com/sso-api`), isliye curl se nahi. |
| HTTP 200 + `application/json` | 🟡 ummeed, naapa nahi | Isi Vercel account ka `pay.nirmand.com` wahi file `200` + `Content-Type: application/json; charset=utf-8` (`Server: Vercel`) deta hai aur Google use maanta hai (3 statement). nirmand.com par asli naap §4 me. |
| Koi redirect nahi | ✅ (apex) | `https://nirmand.com/` = 200 (canonical). `www.nirmand.com` → 308 → `https://nirmand.com/`, `http://` → 308 → https. App sirf `nirmand.com` (apex) claim karta hai: app `app.json:63-71` (branch `claude/app-news-01`), `www` nahi. Isliye www ka redirect App Link nahi todta. **Kabhi app me `www.nirmand.com` joda to www ko apni file bina redirect deni hogi.** |
| Login / cookie banner ke peeche nahi | ✅ | Site par koi login / banner nahi; `/.well-known/security.txt` aaj bhi seedha 200 (`text/plain`). |
| `/d/<city>` waise hi | ✅ | `vercel.json:37` nahi chhua. Live aaj: `/d/indore` → 307 → `play.google.com/…id=com.nirmand.app&referrer=utm_source%3Dinstagram%26utm_medium%3Dnews_page%26utm_campaign%3Dindore`. App na ho to yahi chalta rahega. |
| `/n/` | ✅ 404 | Live aaj `/n/test` = 404. Is PR me `/n/` ka koi panna nahi. |

Build check ka mutant saboot (local, `node scripts/build.mjs`):

```
M1 file hataayi        → ERROR .well-known/assetlinks.json: missing (…)            exit=1
M2 aadha JSON          → ERROR .well-known/assetlinks.json: does not parse (…)     exit=1
M3 package badla       → ERROR .well-known/assetlinks.json: no statement for com.nirmand.app   exit=1
wapas asli file        → Built 29 pages into public/ (173 files).                  exit=0
```

## 3. Google checker — aaj (merge se pehle)

```
GET https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://nirmand.com&relation=delegate_permission/common.handle_all_urls
→ errorCode ERROR_CODE_FETCH_ERROR: "…https://nirmand.com/.well-known/assetlinks.json … 404 Not Found"
```

Tulna: `source.web.site=https://pay.nirmand.com` → 3 statement (`com.nirmand.app`, teeno fingerprint). Ye sahi hai.

## 4. Merge ke baad — 🔴 NOT RUN (founder merge kare, phir koi bhi session chalaye)

Production deploy ke baad (Vercel `main` → nirmand.com):

```
curl -sS -I https://nirmand.com/.well-known/assetlinks.json
  chahiye: HTTP/1.1 200 · Content-Type: application/json (charset=utf-8 theek hai) · koi Location header nahi
curl -sS https://nirmand.com/.well-known/assetlinks.json | sha256sum
  chahiye: 0c8c66c463a92192ae97b6e502106233f63f0a92c9392597fe6c40dad9766b8e
curl -sS "https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://nirmand.com&relation=delegate_permission/common.handle_all_urls"
  chahiye: 3 statement, site "https://nirmand.com.", packageName com.nirmand.app, teeno fingerprint
  (aaj ka 404 jawab Google ~10 min cache karta hai: deploy ke turant baad purana error dikhe to 10 min baad dobara)
curl -sS -I https://nirmand.com/d/indore      chahiye: 307 → Play, referrer wahi (§2)
curl -sS -I https://nirmand.com/n/test        chahiye: 404
```

Teeno ka output yahan chipkaana hai, tab ye lane band.

## 5. Kram aur phone

- **Website pehle, app 1.4.0 baad me.** Android app install / update ke waqt file dhoondhta hai. File na mile to us phone par link
  browser me khulega (Play redirect) jab tak Android dobara verify na kare.
- Android 11 aur neeche: app ke **saare** autoVerify host verify hone chahiye (`pay.nirmand.com` + `nirmand.com`). pay.nirmand.com aaj
  verified hai; is PR ke baad dono. Android 12+ har host alag naapta hai.
- Phone par naap (1.4.0 install hone ke baad): `adb shell pm get-app-links com.nirmand.app` → `nirmand.com: verified`.
  Atka ho to `adb shell pm verify-app-links --re-verify com.nirmand.app`.
- Signing key badle (naya upload key, naya EAS key): pehle app repo ki file badlo, phir yahi file dobara hu-ba-hu copy karo.

## 6. Privacy policy: "News" section (founder 21-Dec, isi PR me)

| Jagah | Kya |
|---|---|
| `src/pages/privacy.html:136-137` | Naya `<h2 id="news">News</h2>` + founder ka text shabd-ba-shabd ek `<p>` me. "AI previews and your photos" ke baad, "Where your data is stored" se pehle (dono feature-wale section saath). |
| `site.config.json:8` | `site.policies_updated` 2026-12-03 → 2026-12-21. Ye EK tareekh har policy panne par jaati hai (README "Policy text" niyam), isliye terms / refund / baaki par bhi "21 December 2026". |

Build ka saboot (`node scripts/build.mjs`, exit 0, 29 panne):
- `public/privacy.html` aur `public/in-app/privacy.html` (`?app=1` copy) dono me text hu-ba-hu (node `includes` check = true), kram
  `AI previews… (183) → News (191) → Where your data is stored (194)`, "On this page" suchi me bhi `#news`.
- 18 policy panne (normal + in-app) "Last updated: 21 December 2026".
- Short version, "How long we keep it" table, "When you delete your account" aur delete-account panna nahi chhue (sirf maanga gaya section).

### 🔴 Founder ka faisla: app ka `POLICY_VERSION`

- App `app_config.POLICY_VERSION` (live DB value) naye consent ke record me jaata hai aur niyam hai ki ye live panne ki
  "Last updated" ke barabar rahe (app `supabase/migrations/20261024090000_auth_session_consent.sql:12-16`). Merge ke baad panna
  "21 December 2026" dikhayega, isliye **`POLICY_VERSION` ko `2026-12-21` karna pad sakta hai**, aur usi din app red-team ki
  `EXPECTED_PAGE_DATE` (app `scripts/redteam-auth02.js:46-47`, aaj `'Last updated: 26 November 2026'`). **Faisla founder ka; maine app / DB me kuch nahi badla.**
- Dhyaan: app repo me aakhri likhi value 26 Nov hai, par website `main` pehle se 3 Dec dikhata hai (WEB-DELETE-TRUTH-01). Live
  value maine NAHI naapi (repo ≠ DB). Dekhne ki SQL: app `docs/handoff/run-sydney-13nov/07-policy-2-now.sql:3`.
- Privacy page khud vaada karta hai (`src/pages/privacy.html` "Changes to this policy"): "If a change is significant, we will tell you
  in the app or by email before it applies to you." News naya data-prakaar hai: ise "significant" maana jaaye ya nahi, ye bhi founder ka faisla.

### Doosre khule PR se takraav

PR #12 (WEBSITE-POLICY-02, DRAFT, head `a03887b`) bhi `site.config.json:8` badalta hai (→ `2026-12-16`) aur `privacy.html` ke kai hisse.
Trial merge (`git merge-tree --write-tree` is branch `5ee7ccb` × `a03887b`): **CONFLICT sirf `site.config.json`**; `privacy.html`
apne aap jud jaata hai. Jo PR baad me merge ho usme conflict par **baad wali tareekh** rakho (aur `POLICY_VERSION` usi tareekh par).
