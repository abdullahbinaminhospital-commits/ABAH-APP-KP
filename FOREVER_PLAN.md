# Sasta/free aur lambay arsay ka plan

Sach ye hai ke koi bhi company 1000 saal ka wada nahi kar sakti. Jo aap ke haath mein hai wo ye hai:

## 1. Paise kabhi na maange - 3 usool
1. **Firebase par sirf Spark (free) plan rakhein.** Blaze plan (jis mein card lagta hai) kabhi upgrade na karein. Spark mein card hota hi nahi, is liye bill nahi aa sakta; hadd paar ho to database kuch der ke liye ruk sakta hai.
2. **App ki files GitHub Pages par** (public repo, free).
3. **Data limit ke andar:** selfies 60 din baad khud delete, staff phone sirf apna data download karta hai (app mein pehle se laga hai).

## 2. Saal mein ek dafa (10 minute) - sab se zaroori
Admin login -> Settings -> **Full backup - all years from cloud** -> file Google Drive aur USB dono mein rakhein.
App 60 din se purana backup ho to dashboard par reminder dikhati hai.

## 3. Agar koi service band ho jaye
- GitHub band/mehnga ho: wohi files Cloudflare Pages ya Netlify par upload kar dein (free).
- Firebase band/mehnga ho: naya Firebase project (ya koi aur) bana kar `firebase-config.js` mein naya `databaseURL` likhein, phir **Restore backup** se full backup load karein (app poochti hai: "cloud mein bhi upload karein?" - Yes).
Is tarah data aur app dono aap ke paas rehte hain, kisi ek company ke mohtaj nahi.
