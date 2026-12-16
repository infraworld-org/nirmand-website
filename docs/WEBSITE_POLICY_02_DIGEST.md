# WEBSITE-POLICY-02 — digest (16 Dec 2026)

Policies ab Google Play ke aaj ke sach par. **Supersedes PR #8** (PAY-POLICY-01, 10-Dec) — #8 band karna founder ka kaam.
Shart poori: PR #11 (WEBSITE-SEO-01) `origin/main` me merge (16-Dec 10:37 UTC, `9d15228`). Naya kaam usi se.
#8 ko merge / rebase nahi kiya; uska Google Play wala text aadhaar liya aur aaj ke sach par dobara likha.
Merge / deploy founder ka.

Saboot ka srot: `infraworld-org/infraworld-app` @ `0b96e9c` (16-Dec), sirf padha.

## Kya badla

| File | Badlaav |
|---|---|
| `src/pages/privacy.html` | Scope: "app for Android + nirmand.com" (iPhone aur "checkout pages" hataye). "Payments" hissa Google Play par dobara likha (har line ka saboot neeche). Founder ki Razorpay-itihaas line. Voice search se "Apple on iPhone" hataya. Website par checkout / Razorpay cookies wali line ki jagah "You cannot buy anything on the website." "Why we use it" me refunds + fraud + purchase security log. Processors: nayi Google Play row; Razorpay row ka kaam "Payments for earlier purchases on our website". Account delete par jo rakha jaata hai usme Google Play purchase records + security log. |
| `src/pages/terms.html` | Summary, Pro ka daam "shown on Google Play", gift ki line hatayi, "Prices and payments" = sirf Google Play + Razorpay-itihaas line, refund paragraph (Google Play niyam, Bricks / Pro wapas, balance zero se neeche), "Other services" me Google Play (Razorpay sirf purani kharid ke liye), definition se "checkout pages" hataya. |
| `src/pages/refund-policy.html` | Poora Google Play par: at-a-glance, "Refunds through Google Play" (Google Play ka refund help link), "When Google Play refunds a purchase" (Bricks / Pro / balance zero se neeche), "What has no refund", "Purchases made earlier on our website" (founder ki line + Razorpay payment ID ke saath likhein). Purani Razorpay table ("When you get your money back"), "How to ask for a refund" (Razorpay se paisa) aur "Chargebacks" hataye. Description / intro badle. |
| `src/pages/delivery-policy.html` | Gift hataya; "As soon as Google Play confirms the payment"; nayi "How you pay"; GPA order ID; pending (UPI) kharid Google Play se jaanch kar judti hai; na jud paaye to Google Play apne aap refund; "Where we serve" me Razorpay hataya; "Purchases made earlier on our website" (founder ki line). Description me Google Play. |
| `src/pages/help.html` | **Sirf** "Can I get a refund?" ka jawab (policy se juda). Baaki #11 ka text jyon-ka-tyon. |
| `site.config.json` | `site.policies_updated` 2026-12-03 → 2026-12-16 (har policy ka "Last updated"; README ka niyam: badlaav bada ho to date badlo). Daam / Bricks nahi chhue. |
| Marketing pages, `proxy.ts`, `src/hi`, partials | **Anchhue** (diff 0). |

PR #8 se kya liya / kya chhoda: Google Play ke data wali lines, void par Bricks / Pro wapas, balance zero se neeche, Google Play refund
help link — liya (saboot ke baad). Razorpay ko aaj ka raasta batane wali har line ("On our checkout pages… Razorpay, UPI, card…",
"There are two ways", "Razorpay sections are for payments made through Razorpay") — chhodi. Gift (#8 me reh gaya tha) — hataya.

## Saboot: privacy ke har "hum ye rakhte hain" daave ka code

Sab paths `infraworld-app` me, @ `0b96e9c`. M = `supabase/migrations/20261209090000_play_billing.sql`,
S5 = `supabase/migrations/20261022090000_secure_pay_s5.sql`.

| Privacy / policy me daava | Saboot (file:line) |
|---|---|
| Kya khareeda, kis project ke liye | M:395 `play_purchases.product_id`, M:398 `project_id` |
| Rakam aur taarikh | M:402 `amount_paise`, M:404 `purchased_at` (Google ka purchaseTime) |
| Google Play order ID ("GPA." se shuru) | M:394 `order_id`; "GPA." roop: `src/lib/sentry-scrub.ts:67` `PLAY_ORDER_RE = /\bGPA\.\d{4}-…/` |
| Purchase token (Google app ko deta hai) | M:391 `purchase_token text not null unique` (poora token rakha jaata hai) |
| Halat: pending / completed / cancelled / refunded | M:400 `state in ('pending','granted','voided','canceled')` |
| Refund / reversal ka waqt, kisne shuru kiya, kyon, kis kism ka refund (Google ke code) | M:438 `play_voids`: M:442 `voided_at`, M:443 `voided_source`, M:444 `voided_reason`, M:445 `refund_type` |
| "One-way code" jo app Google Play ko deta hai (account se bana) | `supabase/functions/_shared/play-billing.ts:57` `accountHashFor` = HMAC-SHA-256(user id, pepper); `supabase/functions/play-intent/index.ts:10` ("user ka asli id Google ko kabhi nahi"); app: `src/features/money/play-billing/play-iap.ts:123` `obfuscatedAccountId: args.accountHash` |
| Us kharid ki random ID | M:364 `store_purchase_intents.id … gen_random_uuid()`; `play-iap.ts:124` `obfuscatedProfileId: args.intentId` |
| Code ke saath project aur product rakhte hain | M:369 `account_hash`, M:366 `project_id`, M:367 `product_id` (`store_purchase_intents`) |
| Card / UPI / bank ki jaankari nahi rakhte | Play tables (M:364–448) me aisa koi column nahi; migration me "card/upi/bank" ke 9 hit sab "Pro card" (UI) ya `cardinality` hain |
| Purchase security log | M:245 `play_security_events` (kind, user_id, project_id, detail; append-only) |
| …alag account se report hui kharid | M:780 `play_log_security_event('account_switch', …)` (M:778 "doosre user ke session se aaya") |
| …kam samay me bahut koshishein | `supabase/functions/play-intent/index.ts:115` `p_kind: 'velocity'` |
| …baar-baar refund | M:984 `play_log_security_event('void_abuse_freeze', …)` |
| …jin accounts ko test kharid ki ijazat nahi, unki test kharid | M:752 `if v_code in ('TEST_NOT_ALLOWED', 'TEST_CAP')` → M:753 log |
| Log me token / email / phone kabhi nahi | M:286 `if r.key !~* '(token|secret|email|phone|signature|authorization)'` (aisi key gira di jaati hai) |
| Account delete par ye records rehte hain | M:1351 `store_purchase_intents` / `play_purchases` / `play_voids` / M:1357 `play_security_events` = `'RAHE'` (DELETE-TRUTH registry) |

Refund / delivery ke daave (privacy nahi, par saboot):

| Daava | Saboot (file:line) |
|---|---|
| Google Play refund / reversal par Bricks / Pro wapas | M:912 `apply_play_void` → M:964 `apply_refund('gplay_void_…')` |
| Bricks balance se ghatte hain, zero se neeche ja sakta hai | S5:1437 `set balance = balance - r.amount`; S5:1441 naya row `-r.amount` |
| Pro ke din hat-te hain; kuch na bache to lapse, data delete nahi | S5:1497 `status = 'lapsed'`; S5 isi function ki tippani "LAPSE (caps wapas, data kabhi nahi)" |
| Balance minus me = naya AI preview nahi | M:911 "negative ho to naya generation band" |
| Pro ke bonus Bricks bhi wapas | S5 `apply_refund` tippani "har grant jo IS payment se bana (… unlock → promo, payer ko)" |
| Pending (UPI) kharid Google se jaanch kar baad me judti hai | `supabase/functions/play-sweep/index.ts:11` "(c) pending kharid Google se dobara poocho → PURCHASED ho to grant" |
| Na jud paaye to Google Play apne aap paisa lautata hai | `supabase/functions/_shared/play-process.ts:14` "grant HUA tabhi consume; … (Google 3 din me refund)"; `supabase/functions/play-verify/index.ts:13` "consume SIRF grant ke baad". (3 din me auto-refund Google ka niyam hai; hamara code isi par tika hai.) |

Google ke apne tathya (hamare code se nahi): GPA order ID Google Play ki receipt email me aata hai; refund Google Play apne niyam se
aur usi payment method par karta hai; refund help page `support.google.com/googleplay/answer/2479637`. Founder ek baar dekh lein.

## Jaanch

```
$ node scripts/build.mjs
Built 29 pages into public/ (172 files).
In-app copies (?app=1): 11 pages. Shown there as plain text, not links: none.
exit 0
Duplicate title / description (indexable pages): 0 — build-jaanch (#11) chalti hai; ek bhi hota to exit 1.
$ git diff --stat origin/main -- proxy.ts
(kuch nahi = diff 0)

$ grep, built policy pages + unki in-app copies (public/)
privacy                  gift=0 checkout=0 iphone=0 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=4
terms                    gift=0 checkout=0 iphone=0 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=4
refund-policy            gift=0 checkout=0 iphone=0 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=4
delivery-policy          gift=0 checkout=0 iphone=0 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=3
help                     gift=0 checkout=0 iphone=2 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=0
in-app/privacy           gift=0 checkout=0 iphone=0 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=4
in-app/terms             gift=0 checkout=0 iphone=0 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=4
in-app/refund-policy     gift=0 checkout=0 iphone=0 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=4
in-app/delivery-policy   gift=0 checkout=0 iphone=0 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=3
in-app/help              gift=0 checkout=0 iphone=0 app-store=0 'pay with razorpay'=0 'UPI, card'=0 net-banking=0 wallet=0 razorpay=0

Har Razorpay zikr, sandarbh ke saath (normal pages; in-app copies me bhi yahi):
  privacy: Purchases made earlier on our website were paid through Razorpay
  privacy: For those we keep the Razorpay order and payment IDs, and any refund for them goes back th
  privacy: rough Razorpay
  privacy: Razorpay
  terms: Purchases made earlier on our website were paid through Razorpay
  terms: For those we keep the Razorpay order and payment IDs, and any refund for them goes back th
  terms: rough Razorpay
  terms: with services run by other companies, such as Google sign-in, Google Play, WhatsApp, and Razorpay for purchases made earlier on our website
  refund-policy: Purchases made earlier on our website were paid through Razorpay
  refund-policy: For those we keep the Razorpay order and payment IDs, and any refund for them goes back th
  refund-policy: rough Razorpay
  refund-policy: with the Razorpay payment ID
  delivery-policy: Purchases made earlier on our website were paid through Razorpay
  delivery-policy: For those we keep the Razorpay order and payment IDs, and any refund for them goes back th
  delivery-policy: rough Razorpay
```

Razorpay ki ginti ka matlab: privacy 4 = founder ki line (3) + processors row (1) · terms 4 = founder ki line (3) + "Other services"
me "Razorpay for purchases made earlier on our website" (1) · refund 4 = founder ki line (3) + usi "earlier purchases" hisse me
"write to us … with the Razorpay payment ID" (1) · delivery 3 = founder ki line. Aaj-ki-kharid wali koi Razorpay line 0.
`help` me `iphone=2` = "When can I download the app?" ka #11 / PR #10 wala marketing jawab (page text + FAQ schema); ye policy se
juda nahi, isliye #11 se takraav na ho — nahi chhua. In-app help me ye FAQ hai hi nahi (`iphone=0`). Har page par `apple-touch-icon`
(`<head>` ka icon) hai, wo content nahi.

## Har badli line (page · purani line · nayi line)

Line number `origin/main` ki file ke. HTML tags hata kar; `{{…}}` config se bharte hain. (terms · 23 me "office_full … based in"
dono dikhe kyunki `<!--if-->` hata diye; page par sirf ek aata hai.)

| Page | Purani line | Nayi line |
|---|---|---|
| privacy · 24 | This policy covers the Nirmand app on Android and iPhone, the website nirmand.com and our checkout pages. Our pages on social networks such as Instagram are also governed by those networks' own policies. | This policy covers the Nirmand app for Android and the website nirmand.com. Our pages on social networks such as Instagram are also governed by those networks' own policies. |
| privacy · 49 | — (nayi) | Bricks and Pro are bought in the Nirmand app for Android, through Google Play. |
| privacy · 50 | What you bought, for which project, the amount, the date, and the Razorpay order and payment IDs. / Razorpay collects your payment details (card, UPI, net banking or wallet) directly. We never see your card number, CVV, UPI PIN or banking password. | For every purchase: what you bought, for which project, the amount and the date. / The Google Play order ID (it starts with “GPA.”), and the purchase token that Google Play gives the app for that purchase. / Whether the purchase is pending, completed, cancelled or refunded. If Google Play refunds or reverses a purchase, we also keep when that happened and Google Play's codes for who started it, why, and what kind of refund it was. / To match a Google Play purchase to your account and project, the app gives Google Play a one-way code made from your Nirmand account, and a random ID for that purchase. Neither is your name, phone number or email. We keep that code, with which project and product the purchase was for. / Google Play collects your payment details directly, and Google handles them under the Google Privacy Policy . We never see your card number, UPI PIN or banking password, and we keep no card, UPI or bank details. / A security log of unusual purchase activity: a Google Play purchase reported from a different Nirmand account than the one that started it, many purchase attempts in a short time, repeated refunds, and test purchases from accounts that are not allowed to make them. It records the type of event, the account and project, and a few details such as the product. It never includes purchase tokens, email addresses or phone numbers. / Purchases made earlier on our website were paid through Razorpay. For those we keep the Razorpay order and payment IDs, and any refund for them goes back through Razorpay. |
| privacy · 55 | If you use voice search, your phone's own speech service (from Google on Android, from Apple on iPhone) turns your voice into text. Nirmand receives only the text. | If you use voice search, your phone's own speech service (from Google on Android) turns your voice into text. Nirmand receives only the text. |
| privacy · 71 | The website does not use advertising or tracking cookies and does not run analytics. Our hosting provider keeps short-lived technical logs, such as IP addresses, to keep the site secure. The homepage stores a small marker in your browser for the session so that the opening animation plays only once. Our checkout pages use your browser's storage to keep you signed in, and Razorpay's payment window may set its own cookies. | The website does not use advertising or tracking cookies and does not run analytics. Our hosting provider keeps short-lived technical logs, such as IP addresses, to keep the site secure. The homepage stores a small marker in your browser for the session so that the opening animation plays only once. You cannot buy anything on the website. |
| privacy · 82 | Take payments, add Bricks or Pro to the right project, fix failed payments, and keep accounts as the law requires Payment records | Take payments, add Bricks or Pro to the right project, fix failed payments, handle refunds, stop payment fraud, and keep accounts as the law requires Payment records, the purchase security log |
| privacy · 109 | Razorpay Payments Order and payment details | Google Play Payments for Bricks and Pro bought in the Nirmand app for Android Order and payment details, the one-way code for your account / Razorpay Payments for earlier purchases on our website Order and payment details |
| privacy · 154 | When you delete your account, it is deleted 7 days after you ask, and you can cancel by signing in during those 7 days. We then delete your profile, your sign-in, your personal My Home records and your notifications. Projects you own are closed and everything inside them is deleted — the address, room photos, AI previews, documents, rates, shortlists, site records and messages, including what other people added there. In other people's projects, we delete the AI previews, shortlist entries and custom items that only you could see; what you shared with others there stays, shown as “Deleted user”, so their records stay correct. Photos and files are deleted from our servers within a few days. We keep: payment records, receipts and credit notes, for as long as the law requires; an empty record of each closed project and AI preview, without its name, address or image, alongside those payment records; a one-way code made from your email and phone, to stop misuse of free Bricks; the security log of your past sign-ins; the record that you accepted our Terms and Privacy Policy; records of sign-in codes sent by text (last 4 digits only) for up to 90 days; reports about content, as a safety record; and records of which products and promotions were viewed or tapped, and in which city, without your name, for up to 365 days. | When you delete your account, it is deleted 7 days after you ask, and you can cancel by signing in during those 7 days. We then delete your profile, your sign-in, your personal My Home records and your notifications. Projects you own are closed and everything inside them is deleted — the address, room photos, AI previews, documents, rates, shortlists, site records and messages, including what other people added there. In other people's projects, we delete the AI previews, shortlist entries and custom items that only you could see; what you shared with others there stays, shown as “Deleted user”, so their records stay correct. Photos and files are deleted from our servers within a few days. We keep: payment records, receipts and credit notes, for as long as the law requires, including the Google Play purchase records and the purchase security log described above; an empty record of each closed project and AI preview, without its name, address or image, alongside those payment records; a one-way code made from your email and phone, to stop misuse of free Bricks; the security log of your past sign-ins; the record that you accepted our Terms and Privacy Policy; records of sign-in codes sent by text (last 4 digits only) for up to 90 days; reports about content, as a safety record; and records of which products and promotions were viewed or tapped, and in which city, without your name, for up to 365 days. |
| terms · 18 | Purchases are final, except when a payment fails or is charged twice: see the refund policy . | Bricks and Pro are bought in the Nirmand app for Android, through Google Play. Purchases are final; Google Play's refund policies apply: see the refund policy . |
| terms · 23 | “Nirmand”, “we” and “us” mean Nirmand India Private Limited (CIN {{company.cin}}), with its registered office at {{company.office_full}}based in {{company.location}}. “You” means the person using Nirmand. “Nirmand” also means our app, our website nirmand.com and our checkout pages. | “Nirmand”, “we” and “us” mean Nirmand India Private Limited (CIN {{company.cin}}), with its registered office at {{company.office_full}}based in {{company.location}}. “You” means the person using Nirmand. “Nirmand” also means our app for Android and our website nirmand.com. |
| terms · 59 | Pro lifts these limits for one project for {{pricing.pro.days}} days from the moment of payment, for the price shown at checkout. With Pro, the project can have up to {{pricing.pro.family}} family members and unlimited entries, and downloads and sharing are unlocked. While you have an active Pro on any of your projects, you can also create more projects; each new project starts on Free. | Pro lifts these limits for one project for {{pricing.pro.days}} days from the moment of payment, for the price shown on Google Play. With Pro, the project can have up to {{pricing.pro.family}} family members and unlimited entries, and downloads and sharing are unlocked. While you have an active Pro on any of your projects, you can also create more projects; each new project starts on Free. |
| terms · 69 | You buy Bricks for a specific project, and they can be used only in that project. You can also buy a pack as a gift for another member of that project; it is added to their balance in that project. | You buy Bricks for a specific project, and they can be used only in that project. |
| terms · 79 | Prices are shown in Indian rupees at checkout and are the final amount you pay. Nothing more is added at checkout. / Payments are processed by Razorpay. You can pay with UPI, cards, net banking or wallets that Razorpay supports. Razorpay's own terms also apply to your payment. | Bricks and Pro are bought only in the Nirmand app for Android, through Google Play's billing system. Google Play processes the payment, and Google Play's own terms also apply to it. You cannot buy them on our website. / Prices are shown in Indian rupees, and the price shown on Google Play is the final amount you pay. / Purchases made earlier on our website were paid through Razorpay. For those we keep the Razorpay order and payment IDs, and any refund for them goes back through Razorpay. |
| terms · 86 | Bricks and Pro are digital and are delivered as soon as you pay, so purchases cannot be cancelled and are not refunded, except when a payment fails, is charged twice, or what you bought is not added to your project. The full rules are in our cancellation and refund policy . | Bricks and Pro are digital and are delivered as soon as you pay, so purchases cannot be cancelled. Google Play's own refund policies apply to them, and any refund is made by Google Play. If Google Play refunds a purchase, or reverses its payment, the Bricks or Pro from it are taken back, even if this takes your Bricks balance below zero. The full rules are in our cancellation and refund policy . |
| terms · 123 | Nirmand works with services run by other companies, such as Google sign-in, Razorpay, WhatsApp and your phone's app store. Their own terms and policies apply when you use them, and we are not responsible for them. | Nirmand works with services run by other companies, such as Google sign-in, Google Play, WhatsApp, and Razorpay for purchases made earlier on our website. Their own terms and policies apply when you use them, and we are not responsible for them. |
| refund-policy · 8 | "description": "Nirmand's cancellation and refund policy for Bricks and Pro: when you get your money back, how to ask, and how long it takes.", / "intro": "Bricks and Pro are digital and are added to your project the moment you pay, so purchases are final. If something goes wrong with a payment, you get your money back in full." | "description": "Nirmand's cancellation and refund policy for Bricks and Pro bought through Google Play: who makes refunds, what happens to your Bricks and Pro, and how to ask.", / "intro": "Bricks and Pro are bought in the Nirmand app for Android, through Google Play. They are digital and are added to your project as soon as you pay, so purchases are final. Refunds follow Google Play's refund policies, and Google Play makes them." |
| refund-policy · 15 | Purchases of Bricks and Pro cannot be cancelled and are not refunded once they are added to your project. / You get a full refund if your payment failed but money was taken, if you were charged twice, or if what you bought was not added to your project. | Bricks and Pro are bought in the Nirmand app for Android, through Google Play. Google Play's refund policies apply, and any refund is made by Google Play. / Purchases cannot be cancelled once they are added to your project. / If Google Play refunds or reverses a purchase, the Bricks or Pro from it are taken back, even if this takes your Bricks balance below zero. |
| refund-policy · 28 | Both are delivered instantly after payment (see the delivery policy ). Because they can be used right away, we do not offer refunds for a change of mind, for Bricks you have not used, or for Pro time you have not used. | Both are bought in the Nirmand app for Android, through Google Play, and are delivered as soon as Google Play confirms the payment (see the delivery policy ). You cannot buy them on our website. |
| refund-policy · 30 | When you get your money back / What happened What we do / Your payment failed, but money was taken from your account The bank or Razorpay usually reverses it by itself within 5 to 7 working days. If it has not come back after that, write to us and we will make sure it does. / You were charged twice for the same purchase We refund the extra charge in full. / You paid, but the Bricks or Pro were not added to your project within 24 hours We add them, or if we cannot, we refund the full amount. / You were charged a different amount from the price shown at checkout We refund the difference. | Refunds through Google Play / Google Play takes the payment, so refunds follow Google Play's own refund policies: Google Play decides on a refund and makes it, to the payment method you used on Google Play. To ask for one, follow the steps on Google Play's refund help page . / If you paid but what you bought could not be added to your project, Google Play refunds the payment automatically. If you think a purchase is missing, write to us with the Google Play order ID (it starts with “GPA.” and is in the receipt Google Play sends you). |
| refund-policy · 41 | When a refund is not given | When Google Play refunds a purchase / When Google Play tells us that it has refunded a purchase, or reversed its payment (for example after a chargeback), what that purchase added is taken back: |
| refund-policy · 43 | Bricks or Pro that were added to your project, whether or not you used them. | Bricks: the Bricks from that pack are removed from your Bricks balance in that project. / Pro: the Pro time that purchase added is removed from the project, and its {{pricing.pro.bonus_bricks}} bonus Bricks are removed from your balance. If no Pro time is left, the project goes back to the Free limits. Nothing in the project is deleted. / If you have already used those Bricks, your Bricks balance in that project can go below zero. While it is below zero, you cannot use Bricks in that project, so you cannot create new AI previews or Final Look images there. Bricks added later, for example from a new pack, first bring the balance back up. Previews and images you have already created stay. / What has no refund |
| refund-policy · 55 | How to ask for a refund / Write to us at {{company.email}} or on WhatsApp within 30 days of the payment. / Include the mobile number or email on your Nirmand account, the date and amount of the payment, and the Razorpay payment ID or the UPI or bank reference number. / We reply within 2 working days and tell you what we found. / If a refund is due , we start it within 2 working days of confirming. Razorpay sends it to the same card, UPI or bank account you paid from. Your bank usually credits it in 5 to 7 working days. / Chargebacks / If you have a problem with a payment, please write to us first; we can usually fix it faster than a bank dispute. If you file a chargeback for a purchase that was delivered, we may share proof of delivery with your bank, and the Bricks or Pro from that purchase may be removed while the dispute is open. | Purchases made earlier on our website / Purchases made earlier on our website were paid through Razorpay. For those we keep the Razorpay order and payment IDs, and any refund for them goes back through Razorpay. If you have a question about one of those purchases, write to {{company.email}} with the Razorpay payment ID. We reply within 2 working days. |
| delivery-policy · 8 | "description": "Nirmand sells only digital services. Bricks and Pro are delivered to your project in the app as soon as your payment is confirmed. No physical shipping.", | "description": "Nirmand sells only digital services. Bricks and Pro, bought through Google Play, are delivered to your project in the app as soon as the payment is confirmed. No shipping.", |
| delivery-policy · 16 | A Bricks pack The Bricks are added to your balance in the project you chose (or to the family member you gifted them to, in that project) As soon as the payment is confirmed, usually within a minute / Pro The project's Free-plan limits are lifted for {{pricing.pro.days}} days, and {{pricing.pro.bonus_bricks}} bonus Bricks are added As soon as the payment is confirmed, usually within a minute | A Bricks pack The Bricks are added to your balance in the project you chose As soon as Google Play confirms the payment, usually within a minute / Pro The project's Free-plan limits are lifted for {{pricing.pro.days}} days, and {{pricing.pro.bonus_bricks}} bonus Bricks are added As soon as Google Play confirms the payment, usually within a minute |
| delivery-policy · 24 | — (nayi) | How you pay / Bricks and Pro are bought in the Nirmand app for Android, through Google Play. Google Play shows the price and takes the payment. You cannot buy them on our website. |
| delivery-policy · 26 | After paying, you see a confirmation on screen, and you can return to the Nirmand app. | — (hatayi) |
| delivery-policy · 28 | Keep the Razorpay payment ID from the confirmation. You will need it if you ever contact us about the payment. | Keep the Google Play order ID (it starts with “GPA.” and is in the receipt Google Play sends you). You will need it if you ever contact us about the payment. |
| delivery-policy · 32 | Occasionally a bank confirms a payment late. Our system checks pending payments automatically and adds the purchase as soon as the payment is confirmed. If it has not appeared within 30 minutes, write to {{company.email}} or call {{company.phone}} with your mobile number and the Razorpay payment ID. If we cannot add it within 24 hours, you get a full refund, as described in our refund policy . | Sometimes a payment stays pending for a while, for example when your bank confirms a UPI payment late. Our system checks pending purchases with Google Play automatically and adds the purchase as soon as Google Play confirms the payment. If it has not appeared within 30 minutes, write to {{company.email}} or call {{company.phone}} with your mobile number and the Google Play order ID. If what you paid for cannot be added to your project, Google Play refunds the payment automatically, as described in our refund policy . |
| delivery-policy · 35 | Nirmand is available to users in India, and payments are accepted in Indian rupees through Razorpay. | Nirmand is available to users in India. Prices are in Indian rupees, and payments are taken by Google Play. |
| delivery-policy · 37 | — (nayi) | Purchases made earlier on our website / Purchases made earlier on our website were paid through Razorpay. For those we keep the Razorpay order and payment IDs, and any refund for them goes back through Razorpay. |
| help · 44 | Can I get a refund? Purchases are final once they are added to your project. You get a full refund if a payment failed but money was taken, if you were charged twice, or if what you bought was not added to your project. Read the refund policy . | Can I get a refund? Purchases are final once they are added to your project. Bricks and Pro are bought through Google Play, so Google Play's refund policies apply, and any refund is made by Google Play. If Google Play refunds a purchase, the Bricks or Pro from it are taken back. If what you paid for could not be added to your project, Google Play refunds you automatically. Read the refund policy . |

## CA / founder ke liye sawaal (sirf sawaal, jawab nahi gadha)

1. **GST invoice:** Google Play se hui kharid par GST invoice kaun deta hai — Google ya Nirmand India Private Limited? Policies me
   abhi invoice ka koi naya vaada nahi likha.
2. **Kitne saal rakhein:** privacy ki table kehti hai "Payment and invoice records: 8 years". App ka code Google Play records
   (`play_purchases`, `play_voids`, `store_purchase_intents`, `play_security_events`) ko kabhi delete nahi karta (append-only,
   account delete par bhi "RAHE"). Kya 8 saal baad mitana chahiye, ya policy me alag likhna chahiye?
3. **Purane 2 Razorpay kharidaar:** unke liye purane refund niyam (dohra charge, 24 ghante me na jude to poora refund) hata diye,
   sirf founder ki line + "Razorpay payment ID ke saath likhein, 2 working days me jawab" rakha. Kya un do kharid ke liye purane
   niyam likhit rehne chahiye?
4. **In-app copy me Razorpay:** app ke andar khulne wali policy copies me bhi Razorpay-itihaas line hai (privacy ke liye poora sach
   zaroori). Ye kisi bahar ke payment raaste ki taraf nahi bhejti; Play ki "steering" niti ke hisaab se ye theek hai ya nahi, ek baar dekh lein.
5. **"What has no refund":** ye Nirmand ke apne niyam hain (pasand na aaya preview, free / bonus Bricks, account delete par bache
   Bricks / Pro). Google Play apne niyam se refund kare to Bricks / Pro wapas jaate hain — dono saath theek baithte hain, CA dekhein.
6. **Google ke tathya:** GPA order ID receipt email me hona, Google Play ka refund help page, 3 din me apne aap refund — ye Google ke
   niyam hain, hamare code se saabit nahi; hamara code inhi par chalta hai.

## `git diff --stat origin/main`

```
 site.config.json               |  2 +-
 src/pages/delivery-policy.html | 19 ++++++++++-------
 src/pages/help.html            |  2 +-
 src/pages/privacy.html         | 23 ++++++++++++++-------
 src/pages/refund-policy.html   | 47 ++++++++++++++++++------------------------
 src/pages/terms.html           | 17 ++++++++-------
 6 files changed, 58 insertions(+), 52 deletions(-)
```
(+ ye digest)

## Founder ke kadam

1. Ye digest aur "Har badli line" table padhein; CA ke saath sawaal 1–6 dekhein.
2. Vercel preview par `/privacy`, `/terms`, `/refund-policy`, `/delivery-policy`, `/help` kholein (aur `?app=1` wali copies).
3. Theek ho to merge; PR #8 band karein.

Phir RUKO.
