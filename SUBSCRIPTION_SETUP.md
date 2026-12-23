# Subscription setup (licence key, bina apne server ke)

User Polar ke checkout par pay karta hai, licence key milti hai, app mein paste karta hai, aur app Polar se pooch kar Pro on karti hai. Subscription khatam hone par key khud revoke ho jati hai. Koi server aap ko nahi chalana.

**Lemon Squeezy mat use karein:** wo 31 March 2027 ko payment processing band kar raha hai.

## Qadam
1. polar.sh par account banayein. **Pehle unki supported-countries list mein apna mulk aur payout ka tareeqa check karein.**
2. Organization ID copy karein. Subscription product banayein (monthly, chahein to yearly) aur usme **License Keys** benefit lagayein (activation limit mat lagayein).
3. Product ka Checkout link aur Customer Portal link copy karein.
4. Subscription on karne ke do tareeqe:
   - **config.json se (behtar):** `"subscription": {"enabled": true, "orgId": "...", "checkoutUrl": "...", "portalUrl": "...", "priceText": "$2.99 / month"}`. Bina nayi build ke on/off ho sakta hai. Tafseel UPDATING_AND_GROWING.md mein hai.
   - **settings.js se:** `SUB` mein wahi cheezein bharein. Isse subscription hamesha on rehti hai jab tak config.json mein `"enabled": false` na likha ho.
5. Pehle Polar ke **sandbox** mein test karein.

## Free vs Pro
- Free: 5 habits tak, Tiles graph, blue/green rang.
- Pro: unlimited habits, Orbs/Rings, saare rang.

## Jaanne wali baatein
- App browser se Polar ki public licence API call karti hai. Agar CORS ki wajah se "Failed to fetch" aaye to ek chhota free Cloudflare Worker proxy lagana padega. Hosting ke baad pehle test karein.
- Licence check phone ke andar hota hai, tech-savvy user isko bypass kar sakta hai. Chhoti app ke liye aam baat hai.
- Internet na ho to 14 din tak Pro chalta rehta hai.
- Polar ki fees sirf har sale par kat-ti hain.
