# SEO plan: "Nirmand" ko Google par upar laana (agle rounds)

Ye sirf yojana hai, is round me kuch bana nahi. Har round alag prompt se chalega.
Lakshya: koi Google par "Nirmand", "Nirmand app" ya "निर्मांड" likhe to hamari website sabse upar aaye, aur
ghar banane wale parivaar hamein "home building app" / "घर बनाने का ऐप" dhoondh kar bhi paayein.

## Ab tak (WEBSITE-SEO-01 ke baad)
- Home ka title "Nirmand: Home Building App for Indian Families", Hindi home `/hi` ("Nirmand (निर्मांड): घर बनाने का ऐप").
- Har page ka title aur description alag (build me jaanch), har page par ek `h1`, har tasveer par `alt`.
- Google ke liye company + app ki pehchaan (schema): Organization, WebSite, MobileApplication (Play link), WebPage.
- `sitemap.xml` me `/` aur `/hi` dono, aapas me `hreflang` ke saath.

## 1. Catalog pages (sabse bada kaam)
- 55 category aur ~414 brand ke page, jaise "Laminates in India: brands and designs", "Kajaria tiles: designs on Nirmand".
- Data app ke catalog se aaye: asli tasveer, asli ginti (kitne products, kitne brands), asli category ka naam.
- Har page par kaam ki baat: ye category kahan lagti hai, kya dekh kar chunein, app me AI preview kaise karein.
- **Kabhi nahi:** khaali ya patla page (2 line + 0 product), ek hi text 400 baar naam badal kar. Jis category me
  products kam hain, uska page tab tak mat banao.
- Brand ke page par saaf likho: brand ka naam unka trademark hai, partnership nahi (jaise home page par likha hai).
- Har page sitemap me, `lastmod` asli data badalne ki date se.

## 2. Hindi guides (ghar banane ke kadam)
- Har guide ek asli sawaal ka poora jawab, 800+ shabd, saral Hindi: jaise "घर बनाने के कदम: नक्शे से गृह प्रवेश तक",
  "फ़र्श के लिए टाइल या मार्बल: कैसे चुनें", "ठेकेदार से हिसाब कैसे रखें", "बाथरूम की फ़िटिंग चुनने से पहले".
- Founder / team padh kar paas karein; machine-anuvaad nahi.
- Guide me jahan sach me kaam aaye, wahan app ka zikr (AI preview, family voice, kharch ka hisaab). Har line me nahi.
- Baad me inka English roop, jahan zaroorat ho.

## 3. Keyword suchi (in shabdon par nazar)
| Shabd | Kahan kaam aata hai |
|---|---|
| nirmand | home title, schema `name`, har page ka title "· Nirmand" |
| nirmand app | schema `alternateName`, Play listing |
| निर्मांड | `/hi` ka title, schema `alternateName` |
| home building app India | home title / kicker ("Home building app for Indian families") |
| ghar banane ka app / घर बनाने का ऐप | `/hi` ka title aur kicker |
| ghar nirman app | Hindi guides; `/hi` me naturally aaye to hi |

Search Console me har mahine dekho: kaunse shabd se log aaye, kis page ka click-rate kam hai. Wahi page sudhaaro.

## 4. Kya NAHI karna (white-hat hi)
- Khareede links, link-exchange, "100 backlinks ₹999" jaise package: kabhi nahi.
- Nakli review, nakli rating, nakli `aggregateRating` schema: kabhi nahi. Asli Play rating ka saaf srot aaye tab alag round.
- Doorway pages (sirf shahar ka naam badal kar 100 page: "Nirmand Indore", "Nirmand Bhopal"…): nahi.
- Chhupa text, safed-par-safed, `display:none` me keyword, keyword ki bharmaar: nahi.
- Doosri companies ya Wikipedia ke "Nirmand" gaon ke naam ka galat istemaal: nahi. Hum apni pehchaan saaf rakhenge.

## 5. Founder ke chhote kaam (website ke bahar)
- Search Console aur Bing Webmaster me site verify (DNS se, ya `site.config.json` → `seo.*_site_verification`).
- Google Business Profile (Indore office) banao; URL `social.google_business` me daalo.
- Instagram / LinkedIn / YouTube / X / Facebook ke company handle bano to URL `site.config.json` → `social` me daalo:
  website ka footer aur schema `sameAs` apne aap jud jaayenge.
- Play listing ka title / description bhi isi pehchaan se mile ("home building app").
- Google Ads abhi nahi (founder ka faisla, 16-Dec).
