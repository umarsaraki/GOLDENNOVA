# GOLDENNOVA 1.5.0: yadda za a saita

## 1. Saka fayiloli (a GitHub repo da Cloudflare yake karanta)
```
wrangler.toml
worker.js
package.json
README.md
public/
  index.html     <-- DOLE ya kasance cikin folder "public"
```
Idan index.html ya shiga waje (ba cikin public ba), app din zai ci gaba da nuna tsoho.
Akan GitHub: bude folder `public`, Add file > Upload files, sannan Commit. Cloudflare zai yi deploy da kansa.

## 2. Tabbatar sabon ya hau
Bude a browser: https://goldennova.umarsaraki96.workers.dev/api/version
Dole ya nuna "ok": true da 1.5.0 a duka biyun.
- index_html = "old": index.html bai shiga public/ ba.
- not_found ko auth_required: worker.js bai hau ba (duba Deployments a Cloudflare).
Sai ka rufe Mini App gaba daya, ka sake budewa. A kasan gaisuwa a Home za ka ga v1.5.0.

## 3. Saita (sau daya)
1. Cloudflare > Variables and Secrets: SUPER_ADMIN_IDS, BOT_TOKEN.
2. Tura /start wa bot dinka.
3. Admin (Home > Admin) > API Keys: GEMINI_API_KEY, REPLICATE_API_TOKEN.
4. Admin > AI Services: kunna kayan da kake so, ka gwada kowanne.
5. Admin > Stars packages: saka farashin credits.
6. Admin > Jobs & Shop: saka aiki ko kaya, sannan package.
7. Admin > Games & Rewards: kyaututtuka da tambayoyi.
8. Admin > Ads: Create campaign > format popup > hoto > Save > bude shi > Publish now.
   Mutum yana ganin popup sau 3 a rana, da tazarar minti 30. Canza "min gap" idan kana gwaji.

## Sabo a 1.5.0: Templates da gyaran posting

**Templates** (Admin > ☰ > 🧩 Templates > ＋ Add template):
1. Zaɓi service (misali Flyer Designer), ka saka suna.
2. Ɗora hoto. Ka zaɓi "Use my picture as the design" (babu kuɗin AI), ko "AI creates it" (ka rubuta umarni).
3. Rubuta abin da customer zai cika, layi ɗaya kowanne (Business name, Phone number).
4. Saka farashi, ka bar ON, ka danna Add.
- Dole service ɗin ya kasance ON a AI Services. Template na hoton da ka ɗora baya bukatar API key.
- Idan hoton design ne, ka bar wuri a ƙasa (ko sama) babu komai, app zai rubuta a wurin.
- Free trial (idan yana ON) yana aiki a kan templates ma.

**Gyara:**
- Job link "www..." yanzu ana gyara shi zuwa https.
- Community > Post: kai (Main Admin) yanzu za ka iya rubuta post da hoto ko MP4.
- Customer yana wallafa abin da ya kirkira ne kawai, sai ka kunna "Members may also post typed text".
- Job: admin ne kadai yake wallafawa (Global Jobs > + Add post).

Flyer da Logo: idan akwai FAL key, ana fara gwada Muse Image (kimanin $0.01), sannan Replicate. Ba a gwada shi da fal na gaskiya ba.

/api/version ya nuna 1.5.0. wrangler.toml bai canza ba.

## Sabo a 1.4.1: bidiyo mai sauti (HeyGen da Grok)

- AI Video Creator yanzu yana amfani da HeyGen Video (daƙiƙa 5, 480p, mai sauti). Idan ya gaza, Grok Imagine Video Lite ne madadinsa. Duka biyun ta fal.ai.
- Me za ka yi: ka saka kudi a fal.ai, ka saka FAL key a Admin > API Keys, ka kunna AI Video Creator a Admin > AI Services, ka gwada da kanka.
- Kudin provider: kimanin $0.10 ga kowane bidiyo (duba shafin fal.ai don tabbatarwa). Ka saita farashi yadda za ka samu akalla Stars 15.
- Iyakar kudin AI ta rana tana farawa a $3 (bidiyo kusan 30 a rana).
- Kalmomin da kake so a fada ko a rubuta, ka saka su cikin alamar "..." Ba a gwada muryar Hausa ba.
- wrangler.toml bai canza ba. /api/version ya nuna 1.4.1.

## Sabo a 1.4.0: balance, giveaway da discount

Admin (Home > Admin) > "Balance, Gifts & Discount". Main Admin kadai.
- Mutum daya: saka Telegram ID ko @username, zabi Stars ko Credits, saka adadi (alamar - tana ragewa) da dalili. Yana samun sanarwa.
- Giveaway ga kowa ko Premium kadai.
- Gift code: ka yi code, ka raba. User yana shigar da shi a shafin Star Balance.
- Discount: kashi (%) da ranar karshe, a Marketplace, AI Credit packages da Build Studio. 0 = babu discount. Ba ya shafar kayan Telegram Premium, hosting na wata, ko farashin AI tools (wadannan ka canza su a AI Services).
- Kowane canji yana zama sabon layi a tarihi, ba a goge na baya.

Kula: Stars na kyauta ba su shiga bot dinka ba, don haka abin da aka saya da su kudinka ne. Ba a iya sayen Telegram Premium da su. Ba a iya mayar da deposit zuwa Telegram idan zai hada da Stars na kyauta.
Bude /api/version: dole ya nuna 1.4.0. wrangler.toml bai canza ba.

## Sabo a 1.3.0: AI providers da yawa, Star balance a ko'ina

### Me za ka yi
1. Saka `public/index.html`, `worker.js`, `package.json`, `README.md`. `wrangler.toml` bai canza ba.
2. Bude `/api/version`: dole ya nuna "ok": true da 1.3.0.
3. Admin > API Keys: saka keys din da kake da su (ko daya ma ya isa farawa).
4. Admin > AI Providers: ka ga jerin, ka kunna ko kashe, ka danna Test.

### Inda ake samo keys
| Provider | Shafi | Kudi |
|---|---|---|
| Workers AI | ba a bukatar key | free kadan kowace rana |
| Groq | console.groq.com | free mai iyaka |
| OpenRouter | openrouter.ai | free models masu iyaka |
| Mistral | console.mistral.ai | free mai iyaka (zai iya horo da bayanai) |
| Gemini | aistudio.google.com | free mai iyaka ko biya |
| DeepSeek | platform.deepseek.com | biya, mai sauki |
| Together | api.together.ai | biya (hotuna) |
| fal.ai | fal.ai | biya (hoto, bidiyo, waka) |
| Replicate | replicate.com | biya |

### Yadda yake aiki
- Idan provider daya ya gaza ko ya kai iyaka, na gaba yake karba (har guda uku). Wanda ya gaza yana hutawa na dan lokaci.
- Free chat yana amfani da hanyoyin free kadai.
- Hanyoyin biya na hoto, bidiyo da waka suna KASHE har sai ka kunna su. Kudin da aka rubuta KIYASI ne: ka duba shafin provider ka gyara kafin ka kunna.
- Iyakar kudin AI na rana tana nan: idan ta kare ko 0 ce, ba a kiran hanyar biya.
- Free tier yana da iyaka. Idan users sun yi yawa, sai ka kunna akalla hanyar biya daya.

### Star balance
- Marketplace da AI Credits: idan balance ya isa, ana biya daga balance. Idan bai isa ba, ana biya kai tsaye da Telegram Stars.
- Refund na abin da aka biya daga balance yana komawa balance.
- Wallet na Naira (Flutterwave) an boye shi. Don dawo da shi: Admin > General Settings > Money wallet. Wanda yake da kudi a ciki har yanzu yana gani.

### Sauran
- Sanarwa tana zuwa ga customer ta sakon bot (sai ya taba danna /start). Kashewa: General Settings.
- Backup na database: Admin > Cloudflare & Backup (yana bukatar backup channel). Ba ya dauke da keys, PIN ko chats. Babu maballin restore a app: mayarwa ana yin ta da hannu, ko da D1 Time Travel (kwana 7 a free).
- Terms da Privacy suna da rubutun farko: ka karanta su ka gyara a General Settings.
- An rage nauyin app da rubutun database.

### Abin da BA a gwada da gaske ba
AI providers, bidiyo da waka na fal, biyan Star, sakon bot da backup an gwada su ne da kwaikwayo kadai. Ka gwada kowanne da kanka kafin ka bude wa jama'a.
Har yanzu babu: Hausa a cikin app, da AI mai gina project da kansa a Build Studio.

## Sabo a 1.2.0: Build Studio da Star balance

Home → **🏗 Build Studio**. Database yana sabunta kansa a buɗewar farko (jira kaɗan).

### Abin da za ka saita (sau ɗaya)
1. Admin → **Telegram Stars** → haɗa bot (idan ba ka riga ka yi ba), in ba haka deposit ba zai shiga ba.
2. Admin → **🏗 Build Studio** → *Prices (USD)*: darajar Star ɗaya (farko $0.013), riba % (50), risk % (10), kuɗin deploy ($5), full hosting ($15), hosting na wata ($5), revisions (2), support (kwana 14).
3. *Work types, prices and questions*: kuɗin AI, kuɗin aiki, kwanaki da tambayoyin kowane aiki. **Farashin farko ƙiyasi ne, ka duba su kafin ka karɓi customer.**

### Yadda yake aiki
- Ka saita farashi da **dala**, app yana mayar da shi **Stars**. Customer Stars kaɗai yake gani.
- Customer yana **Add Stars**, abin da ya saka shi ne balance ɗinsa. Daga balance yake biya.
- Customer ya cika form → ka duba → ka aika farashi → ya biya → ka **Authorize** → Development → Testing → Quality review → **Deliver** (link ko fayil) → ya karɓa ko ya nemi gyara.
- **Refund / Reject**: Stars suna komawa balance ɗinsa, ba a buƙatar bayanan banki.
- Mayar da deposit zuwa Telegram: Admin → Telegram Stars, sai idan bai kashe Stars ɗin ba.
- **Managed hosting**: ana cire kuɗin wata daga balance. Idan babu, bayan kwana 7 za a sanar da kai ka dakatar da aikin (app ba ya kashe server na waje da kansa). Customer zai iya dakatar da biyan.

### Abin da BAI yi ba tukuna
AI **ba ya gina** aikin da kansa. *AI analysis* shawara ce kawai ga admin (yana amfani da model ɗin Admin AI). Ginawa kai ne ko ma'aikatanka. Injin ginawa na AI mataki ne na gaba.

## Sabo a 1.1.0: Marketplace, Games, Jobs, Community

Admin > **Marketplace & Modules** (ko maɓallin "Add post (admin)" a cikin kowane shafi). Kai ne kake saka komai, babu kayan da aka saka tun farko.

**Da farko: kunna channel backup** a Admin > Cloudflare & Backup (bot ya zama admin a private channel). Hotuna, bidiyo da waƙa suna zuwa channel. Rubutu da bayanan oda suna zama a D1.

**Digital Marketplace**
- *Channel Subscription*: saka post (tag channel), `chat_id` (bot ya zama admin a channel ɗin), farashin Stars, sannan danna "Create subscription link". Telegram ne yake karɓar kuɗin duk kwana 30. App ɗin ba ya ajiye jerin masu biyan.
- *Group Promotion*: saka post da package. Mai saye yana saka link ɗin group. Kai ke yin tallan da hannu, sannan ka danna Processing / Completed / Cancel & refund. Wannan ba Telegram Boost ba ne.
- *Telegram Premium*: saka post (tag premium) da packages na watanni 3, 6 ko 12, farashi aƙalla 1000 / 1500 / 2500 Stars. Bot yana tura Premium da kansa daga Stars ɗin da ke cikinsa, don haka dole bot ya zama yana da Stars.
- *Telegram Stars*: link zuwa hanyar Telegram ta hukuma. Ba a taɓa tambayar password ko OTP.
- *Other*: duk wani sabis na digital da kake yi, da packages.

**Biya:** kayan digital a cikin Mini App ana biyansu da **Stars** kawai (dokar Telegram). Mutum zai iya amfani da ATM card wajen sayen Stars daga Telegram, sannan ya biya.

**Global Jobs:** company, location, salary, HOT/NEW. Masu nema suna cike form (suna, waya, email, bayani). Kana ganin su a Marketplace & Modules.

**Entertainment:** ɗora MP4 ko MP3 (bai wuce 20MB ba), ko saka link.

**Learning Academy:** kowane darasi a layi ɗaya: `Sunan darasi | rubutu ko link`.

**Business Services:** post da packages.

**Games & Competition:** saka link ɗin wasa (https) a Games. A Admin > Games & Competitions: ƙirƙiri gasa (farawa, ƙarewa, dokoki), saka points ga 'yan wasa, sannan ka kunna "published" don leaderboard ya bayyana. Babu caca.

**Community:** mutum yana wallafa abin da ya ƙirƙira a app. Wasu za su iya react, comment, share ko Recreate, amma ba Save ba (screenshot ba za a iya hana shi ba). Home da stories suna nuna na awa 24. Idan kana son mutane su rubuta post da hannunsu: Marketplace & Modules > "Members may also post typed text".

**AI:** prompt na Hausa ana fassara shi zuwa Turanci kafin ƙirƙirar hoto ko bidiyo, don ya fi bin bayaninka. Ingancin ƙarshe ya dogara da model ɗin da ka zaɓa.

**Ba a gwada da Telegram na gaske ba:** channel subscription, gift Premium da refund an gwada su a gwajin kwamfuta kawai. Gwada kowanne da ƙaramin kuɗi kafin ka tallata.

## AI Chat (sabo a 0.8.0, mataki na 1)
- **Free** (ON): Cloudflare Workers AI `@cf/openai/gpt-oss-20b`. Ba ya bukatar key. Sakonni 10 ga mutum, 150 ga kowa a rana. Kyautar Cloudflare (neurons 10,000 a rana) ana raba ta da AI Image.
- **Standard** (OFF): `gemini-3.1-flash-lite`, credit 1. **Premium** (OFF): `gemini-3.8-flash`, credits 3.
- Kunnawa: API Keys > GEMINI_API_KEY (na account da aka saka billing), sannan Admin > AI Chat & Usage > Test now > Settings > Turned ON.
- Duba farashin Google kafin ka kunna, ka gyara "USD per 1M tokens" idan ya canza.
- Iyakar kashe kudi a rana: Admin > AI Services ($3 duka, $0.50 na trial).
- Farashin sako yana nan kayyade (credits), ana nunawa kafin a tura. Idan AI ya kasa, ana dawo da kudin.
- Memory: sakonnin baya na kwanan nan ne kawai ake turawa. Babu "summary" tukuna.

Har yanzu ba a yi ba: iyaka ta wata, takaita dogon tarihin chat, da karanta PDF/Word.

## Admin AI (sabo a 0.9.0, mataki na 2)
Admin > Admin AI. Main Admin kadai. AI yana karanta abin da ka yi tick kawai, ba ya canza komai. Buttons na "Actions" kai ne kake dannawa.

GitHub (karatu kawai):
1. GitHub > Settings > Developer settings > Fine-grained tokens > Generate.
2. Repository access: repo din GOLDENNOVA kadai. Permissions: Contents = Read-only, Issues = Read-only.
3. Admin > API Keys > GitHub token. Admin > Admin AI > Settings: repo (owner/name).

Cloudflare (karatu kawai):
1. My Profile > API Tokens > Create Custom Token: Account > Account Analytics > Read.
2. Admin > API Keys > Cloudflare API token. Settings: Account ID, Worker name.

- Model na farko "free" (Cloudflare). Kada a yi amfani da Gemini free key a nan.
- Kada ka saka token mai ikon rubutu (write). Kada ka aika token a chat.
- Ba a gwada da GitHub ko Cloudflare na gaske ba. Idan "Show data only" ya nuna error, ka turo hoton sa (ba token ba).

## Connections (sabo a 1.0.0, mataki na 3)
User: Home > Connections. Admin: Admin > Connections. Na users a KASHE suke har sai ka kunna "ON for Users".

A wajen rijista za a tambaye ka waɗannan (ana nuna su a Admin > Connections):
- Redirect URI: https://goldennova.umarsaraki96.workers.dev/api/oauth/callback
- Privacy policy: https://goldennova.umarsaraki96.workers.dev/api/privacy (ka gyara rubutun a ƙasan shafin Admin > Connections)

### Google (Drive, Gmail, Calendar: client ɗaya)
1. console.cloud.google.com: ƙirƙiri project.
2. APIs & Services > Library: kunna Google Drive API, Gmail API, Google Calendar API.
3. OAuth consent screen / Google Auth Platform: External, sunan app, email, privacy policy.
4. Data access (scopes): drive.file, gmail.send, calendar.events.readonly.
5. Clients / Credentials > OAuth client ID > Web application, saka Redirect URI na sama.
6. Audience: "Publish app" (In production). A "Testing", haɗawa tana mutuwa bayan kwana 7.
7. Admin > API Keys: GOOGLE_CLIENT_ID da GOOGLE_CLIENT_SECRET.

Gargaɗi: gmail.send da calendar suna buƙatar Google verification. Kafin a yi, users suna ganin "unverified app" kuma iyakar mutum 100 ce. Verification na iya buƙatar domain naka maimakon workers.dev.

### Notion
1. notion.so/my-integrations (Developer portal): sabon PUBLIC connection, capability "Read content".
2. Saka sunan kamfani, website, privacy policy, terms, Redirect URI. Notion na iya buƙatar a tura don review.
3. Admin > API Keys: NOTION_CLIENT_ID da NOTION_CLIENT_SECRET.

### Dropbox
1. dropbox.com/developers/apps > Create app > Scoped access > Full Dropbox.
2. Permissions: account_info.read, files.metadata.read, files.content.read (ka danna Submit).
3. Settings: saka Redirect URI.
4. Admin > API Keys: DROPBOX_CLIENT_ID (App key) da DROPBOX_CLIENT_SECRET (App secret).

App yana farawa a "Development": kafin mutum 50 su haɗa, ka nemi "Production".

### Slack (admin kaɗai)
1. api.slack.com/apps > Create New App.
2. OAuth & Permissions: Redirect URL, Bot scopes channels:read da channels:history.
3. Admin > API Keys: SLACK_CLIENT_ID da SLACK_CLIENT_SECRET.
4. A Slack, a channel ɗin: /invite @sunan-app.

### Haɗawa
Connect > ka amince a browser > ka kwafi code mai haruffa 8 > ka dawo Telegram > Finish connecting.
Kada ka karɓi code daga wani mutum, kuma kada ka tura naka.

### Abin da kowanne yake yi
- Drive: ajiye amsar AI ("Save to Drive"), da karanta fayilolin da app ɗin ya ajiye kawai.
- Gmail: aika email da ka rubuta kuma ka tabbatar. Ba ya karanta inbox.
- Calendar: karanta events masu zuwa.
- Notion / Dropbox / Slack: karanta abin da aka zaɓa. A AI Chat akwai maɓallin 📎, a Admin Connections kuma "Browse" sai Admin AI.

Babu cajin credits don haɗawa ko karantawa. Ana cajin saƙon AI kamar yadda aka saba. Iyakar kira a rana kana saita ta a Admin.
Idan ka canza BOT_TOKEN, sai an sake saka keys kuma a sake haɗa accounts.
Ba a gwada da asalin Google, Notion, Dropbox ko Slack ba (an gwada da kwaikwayo kawai).

## 4. Gwada
- [ ] AI Chat: tura sako a Free
- [ ] Profile > Edit: saka hoto, fita, dawo
- [ ] Community: rubuta, goge
- [ ] AI: kirkira, Publish to Community, goge post (aikin yana nan a My Creations)
- [ ] Save to Gallery
- [ ] Shop: saya package mai 1 Star, Mark delivered, Refund
- [ ] Games: spin da quiz

Ba a gina ba tukuna: subscriptions na Premium, da allon sarrafawa na musamman na Entertainment, Academy da Business (ana iya saka post a cikinsu daga Jobs & Shop).

---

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

## Babu Cron Trigger
Abubuwan baya (backup, bincike, sanarwar da aka tsara) suna gudana ne idan wani ya buɗe app, sau ɗaya a minti 5. Idan babu wanda ya buɗe, suna jira.

## Sabbi a 0.7.0
**Gyara:** hoton profile da popup ads ba sa fitowa. D1 yana karbar hadin SELECT 5 kacal, code din ya hada 8.

**Popup ad:** Admin > Ads: kirkira, bude shi, Submit, sannan Approve. Yana fitowa a Home sau daya idan an shiga.

**Community** (Home > Community): kowa yana ganin post. Mai post yana gogewa. Daga shafin sakamakon AI: "Publish to Community".

**Save to Gallery:** bot yana tura sakamako (ko receipt) zuwa chat din mutum, daga nan ya ajiye. Dole ya taba danna Start.

**Jobs & Shop:** Admin > Jobs & Shop (admin kadai).
1. Zabi inda zai fito (Global Jobs, Digital Marketplace, da sauransu), saka suna, hoto, bayani. Publish.
2. Domin sayarwa: "Add a price package", misali "100 coins", farashi a Stars.
3. Mai saya ya rubuta account ID, ya biya da Stars. Bot yana sanar da kai.
4. Bayan ka tura masa, danna "Mark delivered". Idan ba za ka iya ba, "Refund Stars".

Kayan digital kadai ake sayarwa da Stars. Kayan hannu: saka link. Coins na wasu apps: saya daga dillalin da aka ba izini, idan ba haka ba ana iya rufe account ko bot.

**Games** (Admin > Games & Rewards): Daily spin da Quiz, duka kyauta. Ladan shi ne bonus credits (ba kudi ba, ba a cirewa).
- Spin prizes: lambobi da waka, misali `0,1,0,1,0,2`. Ana zabar daya ba tare da sani ba.
- Quiz: kara tambayoyi, zabi amsar da ta dace, sannan ladanta da iyaka a rana.
- Credits na bonus suna aiki ne kawai a kayan AI da aka yarda da trial, kuma suna cikin iyakar trial ta rana.
- Kada a sa kudin shiga wasa: hakan caca ce.
