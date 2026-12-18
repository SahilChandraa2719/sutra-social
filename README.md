# Sutra (सूत्र) — Quick Deploy to Vercel & Google Play

## 1. Deploy to Vercel (60 seconds)
1. Unzip this folder.
2. Push it to a new GitHub repository, **or** run:
   ```bash
   npx vercel --prod
   ```
3. In Vercel Dashboard, import the repo with Framework Preset: **Other** and Output Directory: `.` (root).
4. Vercel will immediately give you a live HTTPS URL (`https://your-project.vercel.app`).

## 2. Connect Real Multi-User Backend
Run `supabase_schema.sql` in a Supabase project (Mumbai `ap-south-1`), and fill in `.env.example` keys to replace browser-only `localStorage` with live authentication, PostgreSQL, and S3/R2 uploads.

## 3. Package for Google Play (.aab)
```bash
npm install @capacitor/core @capacitor/cli @capacitor/android
npx cap add android
npx cap sync
npx cap open android
```
Then build a signed Android App Bundle (`.aab`) in Android Studio and upload it to Google Play Console.
