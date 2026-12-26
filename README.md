# GOLDENNOVA — Home + Explore + Create (AI Image Creator) + Wallet + Profile + Admin Control Center

## Tsarin fayiloli
    golden-nova/
      worker.js
      wrangler.toml
      package.json
      README.md
      public/
        index.html      <- dole ya kasance cikin folder "public"

## Deploy
1. Ƙirƙiri bot a @BotFather, ka ajiye token.
2. `npm install` sannan `npx wrangler login`
3. `npx wrangler d1 create goldennova` → saka database_id a wrangler.toml (sabon database mara komai)
4. `npx wrangler r2 bucket create goldennova-media`
5. `npx wrangler secret put BOT_TOKEN`
6. `npx wrangler secret put SUPER_ADMIN_IDS` (Telegram ID naka)
7. `npm run deploy`
8. @BotFather → Bot Settings → Mini App / Menu Button → saka URL ɗin Worker.

Ba a bukatar migration: tebura suna kirkirar kansu a buqata ta farko.

## Workers Free plan (babu buƙatar Paid)
- Bayan deploy, buɗe app sau ɗaya: database yana shirya kansa kashi-kashi (daƙiƙu kaɗan). Yi haka **kafin** ka gudanar da umarnin `d1 execute`.
- Cron yana yin aiki ɗaya kawai a kowane minti 5 (bi-da-bi), don haka kowane aiki yana zuwa duk minti 15.
- PIN: ana kare shi da HMAC da sirri. Zaɓi ne ka saka `npx wrangler secret put PIN_PEPPER` (dogon rubutu) **kafin** kowa ya ƙirƙiri PIN; kar ka canza shi daga baya. Idan ba ka saka ba, ana amfani da BOT_TOKEN.
- Iyakokin yau da kullum na free plan (requests, D1 rows) suna nan; ka duba dashboard idan masu amfani sun yawaita.

## Kunna AI Image Creator (bayan ka buɗe app sau ɗaya)
Ba a saka farashi ko model a kunne ba. Ka canza lambobin yadda kake so:

    npx wrangler d1 execute goldennova --remote --command "UPDATE ai_models SET price_standard=10, price_premium=20, is_active=1 WHERE id=1"
    npx wrangler d1 execute goldennova --remote --command "INSERT OR IGNORE INTO credit_accounts(user_id,balance) VALUES(1,0); UPDATE credit_accounts SET balance=balance+200, premium=premium+50 WHERE user_id=1"

- id=1 FLUX.1 schnell (square kawai). id=2 Stable Diffusion XL (sauran girma, negative prompt, reference); Cloudflare sun yi alamar cewa za a daina shi nan gaba.
- user_id=1 shi ne mutum na farko da ya buɗe app.
- Workers AI yana da caji a kan Cloudflare account ɗinka.
- Standard quality yana cin Standard credits; Premium yana cin Premium credits. Gara a ba da credits ta /api/admin/credits domin ya fito a tarihi.

## Telegram Stars (sayen AI Credits da Premium)
1. Deploy, sannan buɗe app sau ɗaya.
2. Admin Control Center → **Telegram Stars** → **Connect bot for Stars** (sau ɗaya). Wannan yana canza webhook ɗin bot ɗinka: kar ka yi amfani da bot da ke aiki da wani shiri.
3. Ƙara packages: sunan package, adadin credits (ko kwanakin Premium) da farashi a Stars. Ba a saka farashi tun farko ba.
4. Gwada da ƙaramin farashi (1 ⭐), sannan yi Refund daga shafin.

- Ana ba da credits ne kawai idan Telegram ya tabbatar da biyan ta webhook.
- `/start`, `/paysupport`, `/terms` suna aiki a bot. Rubuta Terms a General Settings.
- Refund yana mayar da Stars kuma yana cire abin da aka saya (abin da aka riga aka kashe ba a iya cirewa ba).
- Cire Stars: ta Fragment zuwa Toncoin, bisa dokokin Telegram. Babu cire su daga cikin app.
- Sayen credits da kuɗin wallet an cire shi. Flutterwave (deposit/withdraw/transfer) yana nan amma a kashe yake tun farko.

## Kiyaye dokokin Telegram
Abin da app yake yi:
- Mai amfani dole ya yarda da Rules & Privacy kafin ya ƙirƙiri hoto ko ya wallafa post.
- Kalmomin da aka hana: Admin → General Settings & Emergency → Blocked words (ƙara na Hausa). Tacewa ba cikakkiya ba ce.
- Maɓallin Report a kan posts, profile da sakamakon AI. Post yana ɓuya bayan mutane 3 sun kai ƙara.
- Admin → Complaints (Reports): Dismiss, Remove content, Suspend user.
- Bot: /report, /terms, /privacy, /paysupport, /support (bayan "Connect bot for Stars").
- Kayan dijital ana sayar da su da Stars kaɗai.

Aikinka:
- Danna /start a bot ɗinka da account ɗin admin, don saƙon ƙara ya iso gare ka.
- Duba Complaints kullum, ka amsa /paysupport da support.
- Karanta Terms da Privacy da aka rubuta maka, ka gyara su su dace da kai (General Settings → Legal). Ka saka Privacy Policy a @BotFather.
- Idan mai amfani ya nemi a goge bayanansa, ka goge su.
- Kar ka yi spam, kar ka saka "Telegram" ko tambarinsa a suna ko zanen bot, kuma kar ka sayar da kayan sata ko na haram.
- Babu wani tsari da ke ba da tabbacin Telegram ba zai kulle bot ba.

## Wallet da kuɗi na gaske (ZAƁI: ba a buƙatarsa don Stars)
**Kafin ka kunna kuɗi na gaske:** ka tuntuɓi lauya kan lasisi, KYC/AML da kariyar bayanai a kowace ƙasa. Ba a gina KYC ba tukuna.

1. A Flutterwave dashboard ka fara da **test keys**.
2. Admin → API Keys: FLW_SECRET_KEY
3. Admin → API Keys: FLW_SECRET_HASH (dogon rubutu na sirri)
4. Flutterwave → Settings → Webhooks: URL `https://<worker>/api/webhooks/flutterwave`, Secret Hash ɗaya da na sama.
5. Kunna Najeriya (lambobi a kobo ne; misali kawai, ka saka naka):

       npx wrangler d1 execute goldennova --remote --command "UPDATE wallet_countries SET deposits_on=1,min_deposit=10000,max_deposit=10000000,withdrawals_on=1,min_withdrawal=100000,max_withdrawal=5000000,daily_withdrawal=10000000,withdrawal_fee_flat=5000,transfers_on=1,max_transfer=5000000 WHERE code='NG'"

Finance admin: saka layi a admin_users da role 'finance_admin'. SUPER_ADMIN_IDS yana da duk izini. Admin ba zai iya amincewa da withdrawal nasa ba.

## Profile
- Admin UI: Profile → "Admin: Profile Management" (roles, verification, canza na'ura, reports, deletion, users, support). Super Admin yana cikin SUPER_ADMIN_IDS.
- Referral: a kashe yake har sai ka saita: POST /api/admin/profile/referral-rules `{"on":true,"credits":10,"condition":"verified_registration","bot_username":"SunanBotDinka"}` (ko `first_deposit`). Ko ta d1:
  `npx wrangler d1 execute <DB> --remote --command "INSERT OR REPLACE INTO app_settings(key,value) VALUES('bot_username','SunanBotDinka'),('referral_on','on'),('referral_credits','10')"`
  Link ɗin `?startapp=` yana buƙatar Main Mini App a BotFather. Ana biyan reward idan mai gayyata ya buɗe shafin Referral.
- Premium plans: ƙara ta /api/admin/plans (name, price_label, benefits, is_active). Babu biyan kuɗi ta atomatik; admin ne ke ba da membership.
- Support chat: ana duba sababbin saƙonni duk daƙiƙa 8 (ba WebSocket ba). Admin role: `support_agent`.
- Hotunan profile suna bin tsarin media: R2 na ɗan lokaci, sannan Telegram channel idan an saita.

## Admin Control Center
- Buɗe: Profile → "Admin Control Center" (ko `#/admin`). Main Admin = ID ɗin da ke cikin SUPER_ADMIN_IDS. Sauran admins: Admin Roles (Main Admin kaɗai).
- Theme: zaɓi preset ko launuka, duba preview, sannan Publish (ko saka lokaci). "Restore Original" yana dawo da asalin zane. Sunan bot da hotonsa a @BotFather ake canzawa.
- Ads: ƙirƙira → Submit → Approve. Popup/interstitial/video suna fitowa a Home. Ba sa fitowa a shafukan PIN ko biyan kuɗi. Biyan talla ana rubuta shi da hannu (babu karɓa ta atomatik).
- Multiple Accounts Protection: **OFF tun farko**. Ana kunnawa a General Settings & Emergency. Ba tabbacin 100% ba ne (ana dogara da ID da aka ajiye a na'ura).
- Required channel join: Off / Soft warning / Required / Strict. Bot ya zama admin a channel ɗin. Gwada da "Test bot & channels". Soft warning yana nuna shawara a Home ne kawai.
- Backup: Telegram channel yana adana media kaɗai. Database: `npx wrangler d1 export goldennova --remote --output=backup.sql` (ko D1 Time Travel). Fayil ɗin yana da bayanan masu amfani: ajiye shi a sirri.

## Admin API
Header: `Authorization: tma <initData>`, `x-device-id`.

- /api/admin/{banners|categories|services|tools|models|countries|providers|packages|trending|recommendations|announcements|search-index}[/id] : GET, POST, PATCH, DELETE
  - banner na Explore: "placement":"explore"
- /api/admin/credits : POST {"user_id":1,"amount":100,"kind":"standard","promo":true}
- /api/admin/wallet/{withdrawals|transactions|balances|events|tickets|suspicious}
- POST /api/admin/wallet/withdrawals/:id/{processing|paid|reject|fail}, /wallet/pin-reset/:user_id, /wallet/reverse/:deposit_id
- /api/admin/sections/:key : PATCH
- /api/admin/settings : GET, PATCH (explore_filters, new_days, popular_days, search_history)
- /api/admin/analytics : GET
- /api/admin/media : POST (multipart "file")
- /api/admin/backup : GET, PATCH {"chat_id":"-100...","enabled":true}; POST /test, /retry
- /api/admin/users[/id] : GET; POST /users/:id/reset-device; GET /api/admin/audit

## Abin da bai kammala ba
- Search yana nemo categories, services da abin da aka saka a search-index. Products, jobs, courses da sauransu za su shiga idan an gina modules ɗinsu.
- Workspace 7 (video, music, flyer, logo, photo, motion, text), Profile, Premium: "Coming soon".
- Image generation ba ta amfani da Queues; Cron yana mayar da credits idan aiki ya maƙale.
- "Add detail to my prompt" yana ƙara kalmomi ne kawai, ba AI ba.
- Media: idan ba a saita channel ba, fayilolin suna zama a R2. Idan an saita, R2 yana riƙe su na ɗan lokaci har Telegram ya karɓa; ana sake gwadawa ta Cron.
- Wallet: babu KYC, babu tabbatar da sunan account na banki, babu conversion, expiry na promo credits, cashback ko referral.
- Transfer yana amfani da username na Telegram kawai (babu phone/email).
- Chargeback/refund daga Flutterwave: admin ne zai yi reversal da hannu.
- Admin: babu shafin gudanar da Marketplace, Jobs, Academy, Entertainment, Games, Business (ba a gina su ba). AI provider ɗaya ne kawai (Workers AI); babu ƙara sabon provider daga panel. Babu Excel export (CSV yana buɗewa a Excel). Theme preview yana nuna Home kaɗai.

## AI Services (kayan AI guda 8)

**Admin → ☰ → AI Services (On/Off)**: a kunna ko a kashe kowane kayan, a saita farashi, gwajin kyauta da iyakar kashe kuɗi.

| Kayan | Provider | Secret | Farko | Kimanin kuɗinka a kowane amfani | Farashi (credits) | Gwajin kyauta |
|---|---|---|---|---|---|---|
| AI Image | Cloudflare Workers AI | (babu) | ON | kyautar Cloudflare | 1 / 2 | E |
| Text & Content | Google Gemini | GEMINI_API_KEY | ON | free tier | 1 | E |
| Logo | Replicate (Recraft) | REPLICATE_API_TOKEN | OFF | $0.01 | 3 | E |
| Photo Editor | Replicate (FLUX Kontext) | REPLICATE_API_TOKEN | OFF | $0.025 | 5 | E |
| Flyer | Replicate (Ideogram) | REPLICATE_API_TOKEN | OFF | $0.03 | 6 | E |
| Music | Replicate (Lyria) | REPLICATE_API_TOKEN | OFF | $0.04 | 10 | A'a |
| Video (480p) | Replicate (Wan 2.2) | REPLICATE_API_TOKEN | OFF | $0.05 | 12 | A'a |
| Motion Poster | Replicate (Wan 2.2) | REPLICATE_API_TOKEN | OFF | $0.05 | 12 | A'a |

Farashin provider suna canzawa: tabbatar da su a shafinsu, sannan ka gyara "Your cost per use".

### Saitawa
1. Gemini: ƙirƙiri key a Google AI Studio (kada ka haɗa billing idan kana son free tier).
2. Replicate: ƙirƙiri account, saka kuɗi kaɗan (prepaid), ƙirƙiri API token.
3. Admin → ☰ → API Keys: saka GEMINI_API_KEY da REPLICATE_API_TOKEN
4. `npx wrangler deploy`
5. A Admin, kunna kayan ɗaya bayan ɗaya, ka gwada kowanne da kanka kafin masu amfani.

### Kariyar kuɗinka
- Trial: credits 10 sau ɗaya ga kowane mutum, don kayan da aka yarda kawai.
- Iyaka a rana: trial $0.50, duka $3 (ana iya canzawa). Ana lissafa su daga "Your cost per use", ƙiyasi ne.
- Ka saita iyakar kuɗi a account na provider ma.
- Farashin credit ɗaya a Stars packages: kada ya gaza kusan 1⭐, in ba haka ba za ka iya yin asara.
- Idan aiki ya kasa, ana dawo da credits na mai amfani. Provider na iya cajinka duk da haka.
- Mutum mai accounts da yawa zai iya samun trial sau da yawa. Kunna "Multiple Accounts Protection" idan ka ga haka.

## Variables da API Keys
- Cloudflare → Worker → Settings → Variables and Secrets: `SUPER_ADMIN_IDS` (Text) da `BOT_TOKEN` (Secret). BOT_TOKEN dole ne a nan: da shi ake tabbatar da kai ne admin, kuma da shi ake boye sauran keys.
- Duk sauran keys: Admin → API Keys (Main Admin kaɗai). Ana boye su a D1, ba a sake nuna su.
- Idan ka canza BOT_TOKEN, sai ka sake saka keys a Admin.
- D1 database ID an riga an saka a wrangler.toml. Idan sunan database ɗinka ba `goldennova` ba ne, canza `database_name`. R2 bucket `goldennova-media` dole ya kasance (`npx wrangler r2 bucket create goldennova-media`).
