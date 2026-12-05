# Secret Santa 2027

## Firebase setup
1. Create a project; enable **Realtime Database**, **Firestore**, and **Authentication → Email/Password**.
2. Auth → Users → add your admin email/password (this is your dashboard login).
3. Install the **Trigger Email from Firestore** extension (collection: `mail`) and connect your SMTP provider.
4. Realtime Database rules:
```json
{ "rules": {
  "settings": { ".read": true, ".write": "auth != null" },
  "submissions": { ".read": "auth != null",
    "$id": { ".write": "auth != null || (!data.exists() && root.child('settings/closed').val() != true)",
             ".validate": "newData.hasChildren(['name','phone','email','wishlist','food'])" } },
  "matches": { ".read": "auth != null", ".write": "auth != null" } } }
```
5. Firestore rules: `match /mail/{id} { allow create: if request.auth != null; }`

## Run & deploy
```
npm install && cp .env.example .env   # fill in Firebase web config
npm run dev
```
Vercel: import the repo (Framework: Vite), add the 5 `VITE_FB_*` env vars, deploy.
Admin dashboard: `https://your-site.vercel.app/#/admin`
