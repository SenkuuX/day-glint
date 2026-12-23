# Baad mein update, subscription aur improvements (bina users ko pareshan kiye)

## Jo cheezein kabhi na badlein
- **Web link ka address** (username aur repo ka naam). Users ka data us address se bandha hai.
- **`appId`** (`com.dayglint.app`) aur **`debug.keystore`**. Inhi se nayi APK purani ke upar update hoti hai.
- Privacy ka wada ("koi data collect nahi"). Ads ya analytics aaye to privacy policy badlein aur users ko batayein.

## Teen jagah jahan se aap app ko control karte hain
1. **`config.json`** (hosting par). Bina nayi build ke badal jata hai, users ko agli baar app kholne par milta hai.
2. **`settings.js`**. Chhoti file: `CONFIG_URL`, `STORE_URL`, subscription ke links.
3. **`index.html`**. Asli app. Isme badlav ke baad `APP_VERSION` badhayein (maslan 1.0.0 se 1.1.0).

## config.json mein kya likhein
- **Announcement dikhana:** `"announcement": {"id": "dec-1", "text": "Naya feature aa gaya!", "linkText": "Dekhein", "url": "https://..."}`. Naya `id` rakhenge to sab ko dobara dikhega, purana id rakhenge to jis ne band kar diya use nahi dikhega.
- **APK update ka notice:** `"latestVersion": "1.1.0"` aur `"updateUrl": "https://github.com/AAPKA-NAAM/dayglint-android/releases/latest"`. Jin ki APK purani hai unko "New version available" ka card dikhega. `"minVersion"` se bhi purani APK ko "Please update" ka card aata hai (band nahi hota). Website (PWA) khud update hoti hai, usko yeh card nahi dikhta.
- **Subscription on karna:** `"subscription": {"enabled": true, "orgId": "...", "checkoutUrl": "https://...", "portalUrl": "https://...", "priceText": "$2.99 / month"}`.
- **Subscription band karna (emergency):** `"enabled": false`. Sab ke liye app phir se free ho jati hai.
- **Purane users ko Pro free dena:** `"grandfatherBefore": "2027-03-01"`. Jo user is tareekh se pehle app pehli baar khol chuka tha usko Pro hamesha free milta hai. Subscription on karne se pehle yeh zaroor sochein, taake purane users naraz na hon.
- Sirf `https://` wale link maane jate hain. Kharab ya khali config ho to app apni purani settings par chalti hai.

## Subscription on karne ki checklist
1. SUBSCRIPTION_SETUP.md ke qadam (Polar account, product, license key).
2. Pehle sandbox mein khud test karein.
3. `config.json` mein `grandfatherBefore` tay karein.
4. `enabled: true` karein. Pehle chhote group ko batayein.

## Naya version nikalne ka tareeqa
- **Website:** naya `index.html` hosting par upload karein. Users ko agli baar khulne par mil jata hai.
- **APK:** naya `index.html` GitHub par upload karein (Commit). Build khud chalti hai, naya `Dayglint.apk` Releases mein aata hai. Phir `config.json` mein `latestVersion` aur `updateUrl` bharein.
- Naya version banate waqt `APP_VERSION` ka number zaroor badhayein, warna update notice kaam nahi karega.

## Play Store par jaate waqt
- Play Store ki payment ke rules alag hain aur mulk ke hisab se badalte hain. Launch se pehle Play Console ki Payments policy check karein.
- Wahan ke liye RevenueCat ya Play Billing wala raasta code mein pehle se maujood hai, bas us build ke liye alag version banana hoga.
