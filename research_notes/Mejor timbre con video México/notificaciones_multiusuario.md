# Multi-user doorbell alerts and answering from the phone, by ecosystem (as of late 2026)

Research method note: Direct page fetches failed for ring.com, community.tp-link.com, tapo.com and support.google.com (network policy), so most findings come from search-engine summaries of those pages. Official help-center findings are labeled "official". Forum, retailer Q&A and third-party guide findings are labeled as such. Several third-party "how-to" sites in this space look like low-quality SEO aggregators; where only they support a claim, it is flagged.

Naming changes to keep in mind (flagged because older articles use old names):
- Ring Protect was replaced by **Ring Home** plans in late 2024 (Basic / Standard / Premium); some regional pages use other names (Solo / Multi / Pro) — [Ring UK blog](https://en-uk.ring.com/blogs/alwayshome/ring-launches-24-7-recording-and-four-more); [Ring Home plans (SA)](https://sa-en.ring.com/pages/plans); [About Amazon México](https://www.aboutamazon.mx/noticias/dispositivos-y-servicios/ring-lanza-grabacion-24-7-y-cuatro-nuevas-funciones-adicionales)
- Google's Nest Aware subscription is now **Google Home Premium** — [Google Home Premium help](https://support.google.com/googlehome/answer/9233159)
- The eufy Security app has been folded into a unified **eufy** app (Security, Clean, Baby, Life, Pet) — [App Store México listing](https://apps.apple.com/MX/app/id1424956516)
- Tapo sharing moved to "Device Sharing 2.0" — [Tapo FAQ, Device Sharing 2.0](https://www.tapo.com/en/faqs/share-tapo-and-kasa-devices-with-family-or-multiple-users-device-sharing-20)

---

## 1. Ring app: Shared Users, subscription requirements, simultaneous alerts and answering

### Takeaway
Ring is the strongest fit for "ring every family phone at once": Shared Users are effectively unlimited, they get doorbell-press alerts and can open Live View with two-way talk **without a subscription**, and each person controls alerts on their own phone. The full-screen "Doorbell Calls" ringing alert needs a paid Ring Home plan. A known weak point is that if two people answer at the same time they can't hear each other, only the visitor.

### Cited Findings
- **Number of Shared Users:** A Ring staff reply on the Ring Community says "There is not a limit to how many Shared Users you can add within the Ring App" — [Ring Community (staff answer)](https://community-ring.sprinklr.com/conversations/ring-app/is-there-a-limit-to-the-number-of-shared-users-you-can-have-on-the-app/658016a251f6e6fe78a50c4a). Ring's general FAQ says the Owner "can add as many shared users as they would like" — [Ring FAQ](https://ring.com/support/articles/03vq7/Ring-Video-Doorbell-and-Security-Camera-Frequently-Asked-Questions). Ring's official X account (2015, old): "You can easily add as many Shared Users you'd like to your Ring device - they'll receive call & motion alerts too!" — [Ring on X](https://twitter.com/ring/status/657285685989253120?lang=en)
- **Conflicting third-party claims on the limit:** Some how-to sites claim a cap ("keep it under 10" or "up to 20"). These are not Ring sources and conflict with Ring staff — [fixyoursmart.com](https://fixyoursmart.com/setup-guides/ring/ring-doorbell-share-access/); [doorbelltroubleshooting.com](https://doorbelltroubleshooting.com/how-to-make-ring-video-doorbell-multiple-phones/) (search summaries did not make clear which site gave which number). HomeCamCafe says there is no cap and extra Shared Users don't raise the subscription price — [HomeCamCafe](https://www.homecamcafe.com/how-to-share-ring-camera-access/)
- **Live View and Two-Way Talk for Shared Users without subscription (official):** Live View is "limited to up to 10 minutes at a time"; "Ring app users and Shared Users can use it without a subscription." A friend or family member you shared with "will be able to access Live View at any time" — [Ring: Live View for doorbells and cameras](https://ring.com/support/articles/sjo2f/live-view-for-doorbells-and-cameras); [Ring México version](https://mx.ring.com/support/articles/sjo2f/live-view-doorbells-cameras?hasLangChanged=true)
- **Extended Live View (30 min):** needs a paid plan; Shared Users can start it only if the account owner has an eligible plan and a compatible device — [Ring: Extended Live View](https://ring.com/support/articles/r5336/extended-live-view)
- **Shared Users can't buy the plan themselves:** Ring's plans page tells shared users to ask the device owner to subscribe on Ring.com — [Ring plans](https://ring.com/plans)
- **Per-person notification control:** Third-party guides say Shared Users get push alerts for motion and doorbell presses only if they enable alerts on their own phone, and that shared users "can't control settings" (device settings stay with the owner) — [dmbio.com](https://dmbio.com/blog/how-do-ring-shared-user-privileges-work); [Best Buy Q&A](https://www.bestbuy.com/site/questions/ring-indoor-1080p-security-camera-1st-gen-white/6375685/question/fc2c70de-f5b9-3bc2-83a7-171338958e66) (not official Ring documentation)
- **Two people answering at once:** A Ring staff member in the Ring Community said that "when others are using Live View and are speaking, you will not hear them. Only the person at the Camera will be audible." Users in the same thread and another thread report the problem persisted into 2025 and firmware updates didn't fix it — [Ring Community: multiple users cannot hear each other](https://community.ring.com/t/one-doorbell-answered-by-multiple-users-cannot-hear-each-other/186586); [Ring Community: can both users view and answer](https://community.ring.com/t/can-both-users-view-and-answer-ring/3521)
- **Several phones can open Live View at once** (third-party claim, not confirmed by Ring) — [HomeCamCafe](https://www.homecamcafe.com/how-to-share-ring-camera-access/)
- **"Doorbell Calls" (full-screen ringing alert, official):** Doorbell Calls "appear as full-screen alerts that vibrate and play your ringtone"; they are "not actual calls to your mobile phone"; from Live View you can answer and talk. "This feature requires a compatible Ring subscription." On Android 14+ full-screen alerts must be enabled for the Ring app. Toggle is under Alert Settings in the app — [Ring: Doorbell Calls](https://ring.com/support/articles/x7i4m/doorbell-calls)
- **Which plan includes Doorbell Calls:** At the Ring Home launch, Doorbell Calls was included in Ring Home Standard and Premium — [Ring UK blog](https://en-uk.ring.com/blogs/alwayshome/ring-launches-24-7-recording-and-four-more); [Amazon AU press release](https://amazonau.gcs-web.com/news-releases/news-release-details/ring-launches-five-new-features-including-247-recording-through/). Ring's Latin-America Spanish page lists Básico / Estándar / Premium at USD 4.99 / 9.99 / 19.99 per month — [Ring LATAM anuncios](https://latam-es.ring.com/pages/anuncios)

### Inferences
- Without a subscription, every Shared User's phone should still get a standard push notification for each press and can answer with Live View + two-way talk; the "phone-call-like" full-screen ring requires the owner's paid Ring Home plan (Standard or above, per launch materials).
- "Choose which phones get alerts" is done by each person turning alerts on/off in their own app (and by the owner adding/removing Shared Users), not by an owner-side per-user alert switch. I found no official page describing an owner-controlled per-user alert matrix.
- The "only one person can talk at a time / others can't hear" behavior means the household should agree that the first person to answer handles the visitor.

### Gaps
- Could not confirm from an official Ring source whether Shared Users receive full-screen Doorbell Calls under the owner's subscription (ring.com could not be fetched; the Doorbell Calls page summary doesn't say).
- No official Ring page found describing an "already being answered" indicator for the second answerer.
- Current Mexico peso pricing for Ring Home plans not found (only USD LATAM page and one app-store user comment of ~70 MXN/month, not official — [App Store MX](https://apps.apple.com/mx/app/ring-always-home/id926252661)).

---

## 2. Google Home / Nest Doorbell: household members, per-person settings, availability and language in Mexico

### Takeaway
Everyone invited to the same Google Home "home" (household member) can get doorbell alerts and answer with Live View and Talk & Listen from their own phone. Google says each person sets their own camera/doorbell notification preferences, but there are no permission tiers (every member has full access), and some users report settings changes affecting everyone. Alerts are standard rich push notifications with Quick Responses, not full-screen calls. The doorbell is sold in Mexico and Google Home has Spanish (es-419) help and supports Mexico for Gemini for Home.

### Cited Findings
- **Per-person notification settings (official):** Google's help page says each person in a shared Nest home sets their own notification preferences for Nest cameras and video doorbells, and changes one person makes don't affect others (search summary also notes the legacy Nest app behaves differently: a change there changes it for everyone) — [Google: Change Nest notification settings](https://support.google.com/googlehome/answer/9244826?hl=en)
- **Contradicting user reports:** Community threads report changing a doorbell setting for one member changed it for everyone, and say there is no non-manager permission level (everyone in the home has full access). Older posts — [Google Nest Community: notifications for different users](https://www.googlenestcommunity.com/t5/Cameras-and-Doorbells/Nest-doorbell-notifications-for-different-users/m-p/617601); [Google Nest Community: doorbell notifications to multiple people](https://www.googlenestcommunity.com/t5/Cameras-and-Doorbells/Doorbell-notifications-to-multiple-people/m-p/15231)
- **Common reason a family member gets no alerts:** the doorbell sits in a different home structure (the person must be invited to the same home); and per-member camera settings must have "Push Notifications" on and "Away-only notifications" off — [Google Nest Community: can't get notifications on family member's account](https://www.googlenestcommunity.com/t5/Cameras-and-Doorbells/Can-t-get-Nest-doorbell-notifications-on-family-members-account/m-p/406327); [Google Nest Community: added family members not getting notifications](https://www.googlenestcommunity.com/t5/Cameras-and-Doorbells/Added-family-members-on-Google-Home-app-and-they-re-not-getting/m-p/636681)
- **Answering:** "Talk and listen lets you talk to people through your camera even when you're away"; with a Nest doorbell you can also use Talk and Listen on a Google display like Nest Hub Max — [Google: Talk and listen](https://support.google.com/googlehome/answer/9219455)
- **Quick Responses (official):** pre-recorded messages the doorbell speaks to a visitor; you tap the Quick Responses icon in the notification and pick one; you can't record your own — [Google: Nest doorbell Quick Responses](https://support.google.com/googlehome/answer/9225663); Spanish (LatAm) version exists — [Respuestas rápidas de Nest Doorbell (es-419)](https://support.google.com/googlenest/answer/9225663?hl=es-419)
- **Subscription:** Google's comparison table puts Live view, Two-way talk & listen and Quick responses among foundational (no-subscription) features, while a Google Home Premium page also lists them among Standard/Advanced plan features — ambiguous. Premium extras for doorbells include person/animal/vehicle alerts, familiar face and package detection; availability varies by region — [Google Home Premium: what you get](https://support.google.com/googlehome/answer/9233159); [Get started with Google Home Premium](https://support.google.com/googlenest/answer/13315909)
- **Mexico availability:** Nest Doorbell launched in Mexico in 2021 at MXN 4,499 — [Digital Trends en Español](https://es.digitaltrends.com/inteligente/google-lanza-en-mexico-su-nueva-camara-termostato-y-timbre-nest/). A current Mercado Libre listing shows Nest Doorbell (battery) at MXN 3,371 and says it requires the Google Home app and a Google account — [Mercado Libre MX](https://articulo.mercadolibre.com.mx/MLM-2294160992-google-nest-doorbell-bateria-camara-inalambrica-con-timb-_JM). The doorbell is managed only in Google Home, not the legacy Nest app — [Mediadoma review](https://smartech.mediadoma.com/es/revision-de-nest-doorbell-el-centinela-del-porche-de-google-brilla/)
- **Mexico is in Google's Gemini for Home country list** (Spanish help page) — [Google: Empezar a usar Gemini para Home](https://support.google.com/googlehome/answer/16613534?hl=es)

### Inferences
- For "only selected phones ring," the Google model works by each member turning their own doorbell notifications on/off in their own Google Home app; the owner cannot restrict a member's access level (all members are full managers).
- Because Google Home is fully localized in Spanish for Latin America (es-419 help content, Mexico in the Gemini country list), language is not a barrier.

### Gaps
- No official Google statement found on what happens when two members answer at the same moment.
- No official data on notification latency; a 2025 aggregator roundup claimed a software update cut Nest battery notification delay to "under 3 seconds", but the source was a low-quality roundup and could not be verified.
- Whether Google Home Premium is sold in Mexico (and price in MXN) was not confirmed.

---

## 3. Eufy (eufy Security / unified eufy app): family sharing, notifications for shared members, permission levels, limits

### Takeaway
Eufy supports sharing to family members ("Family & Guests"), but the cap is small (Eufy staff: owner + 5; an E340 listing says up to 8 including owner), shared members' doorbell alerts have a history of being unreliable, and current doorbells (e.g., E340) send only push notifications, not a phone-call-style ring. Weaker than Ring/Nest for the multi-phone goal.

### Cited Findings
- **Sharing limit (conflicting):** An Eufy Team answer on Best Buy says the admin account can share with 5 other people (6 total) — [Best Buy Q&A (eufy Team)](https://www.bestbuy.com/site/questions/eufy-smart-wi-fi-2k-video-doorbell-black/6404967/question/d295bc3e-f811-3bbb-9d98-14c64bc4679f). A Newegg listing for the E340 says a device can be shared with up to 8 family members, including the owner — [Newegg E340 listing](https://www.newegg.com/p/35F-00W1-00004)
- **No call-style alert on E340:** In a May 2025 eufy Community thread, the accepted answer said the Video Doorbell E340 relies on app push notifications and does not "call" the phone (community reply, not official) — [eufy Community: E340 how to get a call when rung](https://community.eufy.com/t/video-doorbell-e340-how-to-get-a-call-when-rung/5592350)
- **Shared member not receiving doorbell alerts (old report, ~6 years):** A user's wife set as Admin under "Family & Guests" got no doorbell notifications and couldn't see the events tab — [eufy Community (archived)](https://community.eufy.com/t/eufy-security-app-family-guests-accessible-features/742528)
- **Permission levels (third-party, labels vary):** Guides describe roles like "Admin", "Viewer", or "No Access", with per-user choice of motion alerts, doorbell rings, or both; one guide says permissions apply to the whole home, not per device — [smarteufy.com: add family member](https://smarteufy.com/how-to-add-family-member-to-eufy/); [smarteufy.com: add user](https://smarteufy.com/how-to-add-user-to-eufy-security/) (not eufy documentation; treat with caution)
- **Missed alerts usually phone-side:** guides say the second phone must be invited with notification permission granted and app notifications allowed on that phone; Android notification categories may be silenced — [OneSDR: eufy doorbell not ringing on phone](https://www.onesdr.com/eufy-doorbell-not-ringing-on-phone/)
- **Spanish:** The unified eufy app's Mexico App Store listing is in Spanish — [App Store MX](https://apps.apple.com/MX/app/id1424956516); eufy has a Spanish-language (Spain) product site — [eufy ES: Video Doorbell E340](https://www.eufy.com/eu-es/video-doorbell-e340)

### Inferences
- Eufy can deliver push alerts to a handful of family phones, but with no ringing call screen and a 5–7 member cap, it's a secondary option for a household prioritizing "rings on everyone's phone."

### Gaps
- No official eufy help-center page (support.eufy.com) was retrievable confirming current shared-member permissions or whether shared members can do two-way talk.
- No independent latency test for eufy doorbells found.

---

## 4. TP-Link Tapo: device sharing, do shared users get "Ring Call", limits

### Takeaway
Tapo shared users do get doorbell-press notifications and Tapo offers a "Ring Call" (video-call style) alert, but sharing is capped at 5 accounts, the invitee's call style historically followed the owner's settings, and the full ringing call has been reported to work reliably only when the app is open/backgrounded; there are reports of only one of two phones ringing.

### Cited Findings
- **Shared users get doorbell alerts (official FAQ for D235/D225/TD25):** "Family members you have shared access to the Tapo D235/Tapo D225/TD25 doorbell can receive notifications when someone presses the doorbell," provided they have the Tapo app installed and are logged in with the shared account — [TP-Link FAQ 4194 (Nordic)](https://www.tp-link.com/nordic/support/faq/4194/); [TP-Link FAQ 4194 (SA)](https://www.tp-link.com/sa/support/faq/4194/)
- **Share limit (official):** Tapo cameras, doorbells and robot vacuums may be shared with up to five (5) TP-Link accounts — [Tapo FAQ: Device Sharing 1.0](https://www.tapo.com/en/faqs/share-tapo-and-kasa-devices-with-family-or-multiple-users-device-sharing-10); [Tapo FAQ: Device Sharing 2.0](https://www.tapo.com/en/faqs/share-tapo-and-kasa-devices-with-family-or-multiple-users-device-sharing-20). Users complain about this cap and limited permission control — [TP-Link Community: grant/deny permissions for a shared device](https://community.tp-link.com/en/smart-home/forum/topic/609632)
- **Call type for invitees:** Per TP-Link community staff, the invitee's notification setting followed the owner's (set under Device Settings > Doorbell Video Call). A later post says invitees can now choose for the shared doorbell between "Push notification" or "Ring call" — [TP-Link Community: Choose notification type for shared device](https://community.tp-link.com/en/smart-home/forum/topic/716038)
- **Ring Call depends on app state (D230):** A TP-Link answer says with Doorbell Video Call enabled, you get a call displayed as "Tapo Doorbell" when the app is open; if the app is closed you get a regular notification and must tap it to take the call — [TP-Link Community: D230S1 video call feature](https://community.tp-link.com/en/smart-home/forum/topic/621938?replyId=1273492); iPhone-specific problem report (~1,200 days old) — [TP-Link Community: D230S1 call alert not working on iPhone](https://community.tp-link.com/en/smart-home/forum/topic/617914)
- **Only one phone rang:** a user reported only one of two linked phones got the call; support asked whether both were logged into the owner account and suggested a Smart Action automation as workaround — [TP-Link Community: only one phone receives call](https://community.tp-link.com/en/smart-home/forum/topic/648290)
- **Missed-ring alert:** users report other phones get a "missed doorbell ring" alert when nobody answers, toggled by the owner — [TP-Link Community: Tapo doorbell notifications](https://community.tp-link.com/en/smart-home/forum/topic/667754)
- **Spanish / Mexico:** TP-Link Mexico has Spanish-language Tapo doorbell download/FAQ pages (D210, D230S1) — [TP-Link MX: Tapo D210](https://www.tp-link.com/mx/support/download/tapo-d210/); [TP-Link EC: Tapo D230S1](https://tp-link.com/ec/support/download/tapo-d230s1)

### Inferences
- Tapo is a reasonable budget choice for up to 6 phones total (owner + 5), and is one of the few that gives a call-style ring without a paid plan, but reliability of the ring on invitee phones is the main risk.

### Gaps
- No official TP-Link page spelling out how an invitee answers a Ring Call, or what happens if two people answer.
- D225/D235 availability in Mexico not confirmed.
- Whether Ring Call requires Tapo Care: not found (no source says it does).

---

## 5. EZVIZ app: sharing, call notifications for guests, limits

### Takeaway
EZVIZ shares devices via "Family & Guests" with editable per-device permissions; EZVIZ doorbells use an "incoming call" (answer/decline) model, but I found no official confirmation that guest accounts' phones ring for doorbell calls. EZVIZ's strength for this household is its HP7 video-intercom kit with an indoor 7" monitor, sold in Mexico.

### Cited Findings
- **How sharing works (official FAQ):** Owners add guests under "Family & Guests"; the guest account must be in the same region as the owner; selecting "Authorize encryption password" avoids the guest being prompted for it; "Sharing functionality is not supported on all EZVIZ devices" — [EZVIZ support FAQ (account)](https://support.ezviz.com/faq/category/account?page=2); [Scribd copy of EZVIZ sharing guide](https://www.scribd.com/document/469974672/EZVIZ-How-To-Share-EZVIZ-Devices-with-Friends-and-Family)
- **Permissions editable per shared device** (tap the shared device and edit permissions) — [EZVIZ support FAQ (account)](https://support.ezviz.com/en-au/faq/category/account?page=2)
- **Alternative used by many households:** log in with the same account on several phones (Amazon seller answer; not official) — [Amazon Q&A](https://www.amazon.com/ask/questions/Tx3LJ8NYBY3XZAH)
- **Share limit:** a third-party guide says there's no official limit; unverified — [cctvdesk](https://cctvdesk.com/ezviz-camera-sharing-to-other-account-or-mobile/)
- **Call setting:** the DB1 Pro manual has an "Answer Doorbell Call" option ("If disabled, a doorbell call will not be answered") — [ManualsLib: EZVIZ DB1 Pro](https://www.manualslib.com/manual/3124526/Ezviz-Db1-Pro.html)
- **Notification troubleshooting (official):** check phone notification permissions and run the app's "Push Self-Check" — [EZVIZ support FAQ](https://support.ezviz.com/product/iframe?id=37351)
- **HP7 video intercom kit:** 2-wire connection between outdoor unit and indoor 7" touchscreen monitor; dual-band Wi-Fi; microSD up to 512 GB; door opening from the monitor, app, or proximity tag; the app receives calls, live view and two-way talk — [Syscom MX: CS-HP7](https://www.syscom.mx/products/222694); [Hik-Store MX: CS-HP7](https://hik-store.com.mx/videoportero-ezviz-ip-conexion-a-2-hilos-monitor-wi-fi-para-interior-ip65-camara-3-megapixeles-llamada-a-la-app-apertura-remota-modelo-cs-hp7); [HP7 Pro manual (ES)](https://mfs.ezvizlife.com/20250624/HP7%20Pro%20User%20Manual_ES(V2.0.0).pdf?ver=83297); [Cyberpuerta HP7 brochure (ES)](https://cdn.cyberpuerta.mx/storage/articles/multimedia/65c/435/73a/65c43573a32670.13109503.pdf)
- **HP7 2-Family Kit:** sends notifications to both families' phones; each family has its own indoor monitor — [EZVIZ HP7 2-Family Kit](https://www.ezviz.com/product/hp7+2-family+kit/62423); [datasheet](https://mfs.ezvizlife.com/20250415/HP7%202-Family%20Kit_Datasheet.pdf?ver=33363)
- **App usability:** a retailer review notes the EZVIZ app navigation is convoluted at first — [PcComponentes: EZVIZ HP7](https://www.pccomponentes.com/ezviz-hp7-videoportero-2-hilos-wifi-2k)

### Inferences
- The HP7 is the most suitable option found for older family members who don't use phones much: the indoor monitor rings in the house and can be answered/door opened there, while the app also alerts phones.

### Gaps
- No official statement that EZVIZ guest (shared) accounts get the incoming-call ring rather than just a push; behavior varies by model.
- One aggregator review reported EZVIZ EP3x Pro notifications arriving up to five minutes late; source page could not be verified, so treat as anecdotal.

---

## 6. Imou Life: sharing, call notifications, limits

### Takeaway
Imou advertises sharing with up to 20 people (with Imou Protect) and an incoming-video-call experience answerable from the lock screen; third-party sources suggest fewer shares on the free tier. Official confirmation that shared users get the same call is missing.

### Cited Findings
- **Sharing limit (official product pages):** "with Imou Protect, you can share your device with up to 20 people" — [Imou Chime page](https://www.imou.com/na/product/detail/Chime); [Imou Doorbell 2S kit](https://new.imoulife.com/product/detail/doorbell2s-kit)
- **Free vs paid limits (third-party, ~2.5 years old):** 6 accounts free, 10 on Imou Protect Basic, 20 on Protect Plus; each Imou account can log in on up to 5 phones — [cctvapp.net](https://cctvapp.net/en/2023/02/15/number-of-accounts-shared-on-camera-imou/)
- **Incoming video call:** app descriptions (relayed via APK sites) say when an Imou doorbell or door station is pressed "your phone rings with an incoming video call" that can be answered/declined from the lock screen — [APKPure: Imou Life](https://apkpure.net/imou-life/com.mm.android.smartlifeiot); [Google Play: Imou Life](https://play.google.com/store/apps/details?id=com.mm.android.smartlifeiot&hl=en_US)
- **All users receive calls (generic doorbell manual, not Imou-official):** "all users can receive doorbell calls and alarm notifications"; many users can access simultaneously — [manuals.plus generic manual](https://manuals.plus/m/383775afc043d541e39da0358ba3e406a8cf947e548a43f1a6655ab91647cf2c_optim.pdf)

### Inferences
- Imou is potentially strong for "ring like a phone call on many phones," but evidence is weaker than for Ring/Nest.

### Gaps
- No Imou video-intercom kit with indoor monitor found for Mexico.
- Imou Life Spanish UI and Mexico availability not confirmed by search.

---

## 7. Xiaomi Home / Mi Home: sharing and call notifications

### Takeaway
Xiaomi Smart Doorbell 3/3S can be shared from Xiaomi Home with other Xiaomi accounts; the doorbell sends a notification that lets the phone take a video call with the visitor. Official FAQs cover sharing steps but not limits or simultaneous answering.

### Cited Findings
- **Sharing (official FAQ):** open the doorbell settings > device sharing > enter the other person's Xiaomi account or phone; the recipient accepts in Message Center — [Xiaomi Smart Doorbell 3 FAQ](https://www.mi.com/global/support/faq/details/KA-11484/); [Xiaomi Smart Doorbell 3S FAQ](https://www.mi.com/global/support/faq/details/KA-113795/); [How to share devices in Xiaomi Home](https://www.mi.com/global/support/article/KA-07429/)
- **Video call:** user manual: the paired phone receives a notification and can have a video call with the visitor; the shared person must install the app and sign in — [Xiaomi Smart Doorbell 3 manual](https://manuals.plus/m/e5b6e3a322ff8425bd91de09ac4863f2d9287a93ba009a5b2484f6edcd4d9d95)
- **Per-person notification settings:** third-party review says each person shared with gets independent notification settings — [China Real Reviews](https://www.chinarealreviews.com/blog/xiaomi-smart-doorbell-3-review)
- **Troubleshooting (official):** check Profile > Settings > Message settings and phone push permissions; you can share the device to another phone to test — [Xiaomi Smart Doorbell 3 FAQ](https://www.mi.com/global/support/faq/details/KA-11484/)

### Gaps
- No official limit on number of shared accounts for the doorbell; no latency data; Mexico availability of the Doorbell 3/3S not checked.

---

## 8. Aqara Home: G4 / G400 / G410 multi-user calls

### Takeaway
Aqara has added a "Ring to Call" style alert on newer models (G400), but forum reports show it is immature (audio-only answer on iPhone; G410 push-only), and I found no confirmation that multiple household members get answerable calls. Not recommended for this use case.

### Cited Findings
- **G400 "Ring to Call":** call-like pop-up that opens the live feed when answered — [HomeKit News: Aqara G400 review (Apr 2026)](https://homekitnews.com/2026/04/27/aqara-video-doorbell-g400-review/)
- **G400 issue:** forum report that the call-style alert appears on iPhone but answering gives audio only, no video — [Aqara Forum: G400 phone-call style notification](https://forum.aqara.com/t/g400-doorbell-phone-call-style-notification/293884)
- **G410:** a doorbell press only sends an app notification; answering requires opening the app; a future call-style update was mentioned second-hand — [Aqara Forum: G410 answer doorbell](https://forum.aqara.com/t/g410-answer-doorbell/264263)
- **G4:** no-subscription doorbell with HomeKit support — [Aqara G4 product page](https://www.aqara.com/us/product/smart-video-doorbell-g4/)

### Gaps
- No Aqara documentation on sharing call alerts to family members. One aggregator claimed G4 notification time regressed from 3.3 s to 29 s after an app update; source page not verified.

---

## 9. Arlo Secure: shared access and doorbell calls

### Takeaway
Arlo lets the owner add "friends" via Shared Access and explicitly toggle a doorbell-call permission per friend, which directly supports "only selected phones ring." Shared Access doesn't need a subscription. User reports show setup mistakes leave only the owner's phone ringing.

### Cited Findings
- **Per-friend doorbell-call toggle (official, Arlo Secure 4.0):** Settings > Shared Access > pick the friend's Location > switch on the doorbell-call option; when adding a friend you choose which devices they can access and toggle access rights and doorbell call — [Arlo KB: friend privileges](https://kb.arlo.com/000062945/What-privileges-do-my-friends-have-when-I-grant-them-access-rights-in-my-Arlo-account-Arlo-Secure-4-0); [Arlo KB: add friends](https://kb.arlo.com/000062933/How-do-I-add-friends-on-my-Arlo-Secure-App); older wording under "People" — [Arlo UK FAQ](https://www.arlo.com/en_gb/support/faq/1103229/What-privileges-do-my-friends-have-when-I-grant-them-access-rights-in-my-Arlo-account)
- **No subscription needed for Shared Access (official)** — [Arlo KB: multiple people access](https://kb.arlo.com/000039106/How-can-multiple-people-access-the-same-Arlo-account)
- **Known problem:** a community post reports only the owner's phone received doorbell calls; the reply says friends must be added through Grant Access with separate accounts on each phone (user workaround) — [Arlo Community](https://community.arlo.com/t5/Arlo-Video-Doorbell/How-to-enable-many-users-to-receive-ARLO-wired-doorbell-calls/td-p/1873143)

### Gaps
- Maximum number of Arlo friends not found. Arlo availability/support in Mexico not checked.

---

## 10. Full-screen incoming "call" vs plain push notification

### Takeaway
Ring (Doorbell Calls, paid plan), Tapo (Ring Call, app-state dependent), Imou (incoming video call), Xiaomi (video call), Arlo (doorbell call) and Aqara G400 (Ring to Call) offer a call-like screen; Google Nest and eufy E340 use rich push notifications (Nest adds Quick Responses). For older users, a ringing full-screen call or an indoor monitor is easiest.

### Cited Findings
- Ring Doorbell Calls: full-screen, vibrates and plays ringtone; requires subscription; Android 14+ needs full-screen alerts permission — [Ring: Doorbell Calls](https://ring.com/support/articles/x7i4m/doorbell-calls)
- Tapo: Doorbell Video Call shows a call labeled "Tapo Doorbell" when the app is open; otherwise a normal notification — [TP-Link Community](https://community.tp-link.com/en/smart-home/forum/topic/621938?replyId=1273492)
- Imou: "your phone rings with an incoming video call", answer/decline from lock screen (app description via APK site) — [APKPure: Imou Life](https://apkpure.net/imou-life/com.mm.android.smartlifeiot)
- Xiaomi: notification + video call with visitor — [Xiaomi Doorbell 3 manual](https://manuals.plus/m/e5b6e3a322ff8425bd91de09ac4863f2d9287a93ba009a5b2484f6edcd4d9d95)
- Aqara G400 Ring to Call — [HomeKit News](https://homekitnews.com/2026/04/27/aqara-video-doorbell-g400-review/)
- Reolink: visitor alerts can be set as a call-like alert — [Reolink support](https://support.reolink.com/articles/16938270669593-How-to-Set-up-Visitor-Alerts-for-Reolink-Video-Doorbell-Cameras/)
- eufy E340: push only (community answer, May 2025) — [eufy Community](https://community.eufy.com/t/video-doorbell-e340-how-to-get-a-call-when-rung/5592350)
- Nest: notification with Quick Responses icon — [Google: Quick Responses](https://support.google.com/googlehome/answer/9225663)
- Home Assistant "Doorbell Companion" beta app gives full-screen calls on Android and CallKit on iOS for HA-integrated doorbells (DIY option) — [Home Assistant Community](https://community.home-assistant.io/t/doorbell-companion-native-full-screen-video-calls-for-home-assistant-doorbells-android-ios-beta/1036897)

### Inferences
- On Android 14+, any brand's full-screen call depends on the user granting the "full-screen notifications" permission to the app (stated explicitly by Ring); this is a setup step to do on each older relative's phone.

### Gaps
- None of the sources describe true iOS CallKit integration for Ring, Tapo or Imou; behavior on locked iPhones vs Android may differ.

---

## 11. Latency: button press to notification and to live video

### Takeaway
The only hands-on timing data found (LinkdHome) puts Ring fastest (~1 s doorbell alert), a Reolink battery doorbell at ~4 s, and Blink much slower (8.7–15 s to respond). Battery models tend to be slower because they wake from sleep. Data for Nest, eufy, Tapo, EZVIZ, Imou is anecdotal or missing.

### Cited Findings
- Ring Video Doorbell (2nd Gen): doorbell notifications averaged 1.06 s from button press to phone; 2.6 s average across all notification types — [LinkdHome: Ring Video Doorbell 2nd Gen test](https://linkdhome.com/reviews/ring-doorbell-2-review)
- Reolink WiFi (battery) doorbell: text-only alerts ~3.5 s, with thumbnail ~7.9 s; doorbell ring alerts ~4.2 s ("more than double the delay of the best performing models") — [LinkdHome: Reolink WiFi Doorbell](https://linkdhome.com/reviews/reolink-wifi-doorbell-review)
- Blink Video Doorbell (2nd Gen): responding to a doorbell notification took 8.7 s up to 15 s — [LinkdHome: Blink Doorbell 2nd Gen](https://linkdhome.com/reviews/blink-doorbell2-review)

### Inferences
- For "answer before the visitor leaves," a wired/hardwired Ring or Nest is preferable to battery-only models; the Ring 1 s figure is from one reviewer and may not hold across firmware/network conditions.

### Gaps
- No lab-style, same-method comparison across brands (RTINGS/Wirecutter/PCMag timing data not surfaced). Claims of Nest battery <3 s after a 2025 update, EZVIZ EP3x Pro up to 5-minute delays, and Aqara G4 regression to 29 s came from unverifiable aggregator pages.

---

## 12. Ringing inside the house: Echo Show / Nest Hub, and indoor-monitor kits for older people

### Takeaway
Ring + Echo Show is the most turnkey indoor setup (announcement + automatic Live View for ~15 s after a press). Nest Doorbell + Nest Hub/Hub Max gives visitor announcements and, on Hub Max, talk-and-listen, but announcements have had outages. For relatives who rarely use phones, a Wi-Fi video-intercom kit with a wall monitor (EZVIZ HP7, sold in Mexico) is the best fit.

### Cited Findings
- Ring + Alexa: compatible Echo devices with a screen show Live View from the doorbell for 15 s after a press; announcements managed in the Alexa app — [Ring: Managing Alexa announcements](https://ring.com/support/articles/2mgbt/managing-alexa-announcements-for-ring-devices)
- Blink + Alexa (same Amazon behavior): enabling doorbell press notifications on a screened Echo also enables automatic live view and Alexa says "Someone is at your Doorbell" — [Blink support](https://support.blinkforhome.com/blink-alexa/alexa-doorbell-press-notifications)
- Nest visitor announcements: only from speakers/displays in the same home; Do Not Disturb blocks them; names announced only for familiar faces in view — [Google: How visitor announcements work](https://support.google.com/googlenest/answer/10479296?hl=en-AU)
- Talk and Listen on Nest Hub Max with Nest doorbell — [Google: Talk and listen](https://support.google.com/googlehome/answer/9219455); Pixel Tablet visitor announcements — [Google: Pixel Tablet](https://support.google.com/googlepixeltablet/answer/13680453?hl=en)
- Reliability issue: Nest Doorbell (battery) visitor announcements broken for ~2 months for some users — [Google Home community thread](https://support.google.com/googlehome/thread/477059420/nest-doorbell-battery-visitor-announcements-on-google-nest-speakers-completely-broken-for-2-months?hl=en)
- Workaround: a Google Home automation "Doorbell is pressed" → broadcast announcement to chosen speakers (how-to guidance) — [The Ambient](https://www.the-ambient.com/how-to/how-to-turn-visitor-announcements-on-or-off-nest-google-home/) (search summary; exact attribution of the automation steps not verified)
- Conflict: one site says a Nest Hub lets you talk to visitors — [superhomepursuits](https://superhomepursuits.com/does-google-nest-hub-work-with-nest-doorbell/); another says you can't talk via a Google Home speaker — [doorbelltroubleshooting](https://doorbelltroubleshooting.com/how-to-connect-google-home-to-nest-doorbell/). Google officially names Nest Hub Max for Talk and Listen.
- EZVIZ HP7 kit (indoor 7" monitor + app) sold by Mexican distributors — [Syscom MX](https://www.syscom.mx/products/222694); [Hik-Store MX](https://hik-store.com.mx/videoportero-ezviz-ip-conexion-a-2-hilos-monitor-wi-fi-para-interior-ip65-camara-3-megapixeles-llamada-a-la-app-apertura-remota-modelo-cs-hp7)

### Gaps
- eufy/Tapo/Imou integration with Echo Show / Nest Hub not covered by search results. No Imou monitor kit found for Mexico.

---

## 13. Spanish app availability and Mexico presence

### Takeaway
Ring (mx.ring.com, Spanish App Store listing), Google Home (es-419 help, Mexico listed for Gemini for Home), eufy (Spanish App Store MX listing), Tapo (TP-Link MX Spanish pages) and EZVIZ (Spanish manuals, Mexican distributors) all have Spanish presence. Imou and Xiaomi Spanish/Mexico status not confirmed in this search.

### Cited Findings
- Ring: Mexico support site — [mx.ring.com Live View](https://mx.ring.com/support/articles/sjo2f/live-view-doorbells-cameras?hasLangChanged=true); App Store MX (Spanish listing) — [Ring - Always Home MX](https://apps.apple.com/mx/app/ring-always-home/id926252661); Ring Battery Doorbell seen at MXN 1,099 on Mercado Libre (price varies) — [Xataka México](https://www.xataka.com.mx/seleccion/amazon-este-timbre-inteligente-ring-cuesta-2-399-pesos-mercado-libre-tiene-solo-1-099-pesos)
- Google: Spanish LatAm help for Nest doorbell — [es-419 Quick Responses](https://support.google.com/googlenest/answer/9225663?hl=es-419); Gemini for Home Mexico — [Google help (es)](https://support.google.com/googlehome/answer/16613534?hl=es)
- eufy: [App Store MX](https://apps.apple.com/MX/app/id1424956516)
- Tapo: [TP-Link MX Tapo D210](https://www.tp-link.com/mx/support/download/tapo-d210/)
- EZVIZ: [HP7 Pro manual in Spanish](https://mfs.ezvizlife.com/20250624/HP7%20Pro%20User%20Manual_ES(V2.0.0).pdf?ver=83297)

### Gaps
- In-app UI language for each app on a Mexican phone was not verified directly (listings only).

---

## 14. Recommendation for a household needing simultaneous (or selective) ringing on several family phones, answerable from any

### Takeaway
**First choice: Ring video doorbell (preferably wired / plug-in power) with a Ring Home Standard-tier plan**, optionally plus an Echo Show for relatives who don't use phones. It has the clearest evidence of unlimited Shared Users, free Live View + two-way talk for every Shared User, each person controlling their own alerts, the fastest measured alert time (~1 s), a full-screen "Doorbell Calls" ring (with plan), Spanish Mexico support and local availability. **Runner-up: Google Nest Doorbell** (per-person notification settings, all household members can answer, Nest Hub integration, Spanish), but no call-style ring and no permission tiers. **For older relatives who rarely use phones: EZVIZ HP7 video-intercom kit** (indoor monitor plus app alerts). **Budget: Tapo** (call-style ring free, but max 5 shared accounts and inconsistent invitee ringing).

### Cited Findings
- Ring: unlimited Shared Users — [Ring Community staff](https://community-ring.sprinklr.com/conversations/ring-app/is-there-a-limit-to-the-number-of-shared-users-you-can-have-on-the-app/658016a251f6e6fe78a50c4a); Shared Users can use Live View without subscription — [Ring: Live View](https://ring.com/support/articles/sjo2f/live-view-for-doorbells-and-cameras); full-screen Doorbell Calls with subscription — [Ring: Doorbell Calls](https://ring.com/support/articles/x7i4m/doorbell-calls); ~1.06 s alert — [LinkdHome](https://linkdhome.com/reviews/ring-doorbell-2-review); Echo Show 15 s auto Live View — [Ring: Alexa announcements](https://ring.com/support/articles/2mgbt/managing-alexa-announcements-for-ring-devices); simultaneous answerers can't hear each other — [Ring Community](https://community.ring.com/t/one-doorbell-answered-by-multiple-users-cannot-hear-each-other/186586)
- Nest: per-person notification preferences — [Google help](https://support.google.com/googlehome/answer/9244826?hl=en); Talk and listen / Nest Hub Max — [Google help](https://support.google.com/googlehome/answer/9219455)
- Tapo: 5-account sharing cap — [Tapo FAQ](https://www.tapo.com/en/faqs/share-tapo-and-kasa-devices-with-family-or-multiple-users-device-sharing-20); only one phone ringing report — [TP-Link Community](https://community.tp-link.com/en/smart-home/forum/topic/648290)
- Arlo: per-friend doorbell-call toggle (best "only selected phones" control) — [Arlo KB](https://kb.arlo.com/000062933/How-do-I-add-friends-on-my-Arlo-Secure-App)
- EZVIZ HP7 indoor monitor + app — [Syscom MX](https://www.syscom.mx/products/222694)

### Inferences
- "Only selected phones ring": with Ring and Nest this is done per person (each family member mutes/unmutes alerts in their own app); Arlo is the only one found with an explicit owner-side per-friend doorbell-call switch; Tapo now lets invitees choose push vs ring call.
- Practical setup advice for the writer: give each family member their own account (not a shared login), invite as Shared User / household member, and on Android 14+ grant the app full-screen notification permission; disable battery optimization for the doorbell app (inference, not sourced).
- Prefer wired power over battery for faster wake-up and alerts (inferred from the battery-model timing gaps above).

### Gaps
- No single independent test compares multi-phone simultaneous ring delivery across brands; recommendation relies on official feature docs plus forum reports.
- Whether Ring Shared Users get the full-screen Doorbell Calls (vs plain push) under the owner's plan is not confirmed.
