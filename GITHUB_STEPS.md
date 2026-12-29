# GitHub par live karne ke steps (git commands ki zaroorat nahi)

1. github.com par account banayen -> **New repository** -> naam: `attendance` -> **Public** -> Create.
2. **uploading an existing file** par click karein -> is folder ki **sari files** drag karein
   (index.html, sw.js, manifest.json, icon-192.png, icon-512.png, firebase-config.js, database.rules.json, README.md) -> **Commit changes**.
3. Repo ki **Settings -> Pages** -> Source: **Deploy from a branch** -> Branch: `main`, folder `/ (root)` -> Save.
4. 1-2 minute baad link aa jata hai: `https://<aapka-username>.github.io/attendance/`
   Phones par is link ko kholein aur "Add to Home Screen" karein.
5. **Firebase Console -> Realtime Database -> Rules** mein `database.rules.json` ka matn paste karke **Publish** karein (zaroori).

## Update karna ho to
Repo mein `index.html` par **Add file -> Upload files** se naya file dobara upload karein (same naam, replace ho jati hai).
Phones par naya version 1-2 dafa app kholne par aa jata hai.

## Dhyan dene wali baatein
- Free GitHub Pages ke liye repo **Public** hona zaroori hai, yani code sab ko nazar aata hai. Code mein default admin PIN (`Abah@2026`) likha hai.
  Is liye pehle login par foran apna PIN badal lein, aur URL staff ko us ke baad dein. Ya upload se pehle `index.html` mein `DEFPIN='Abah@2026'` apne marzi ke PIN se badal dein.
- GitHub Pages ki hadd: site ka size 1 GB, bandwidth 100 GB/mahina (soft limit), is app ka size 0.6 MB hai. Data GitHub par nahi, Firebase mein rehta hai.
- Koi bhi free service hamesha ke liye guarantee nahi hoti. Saal mein ek dafa Settings se Backup download kar ke rakh lein.
