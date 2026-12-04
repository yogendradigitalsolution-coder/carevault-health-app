# CareVault: Family Meds & Vitals Vault — GitHub & Play Store Setup Guide

## 1. Exact Folder & File Structure (GitHub.com Par Aa Rite Rakhvu)
```text
carevault-health-app/                <-- Tamari GitHub Repository nu naam
├── .github/
│   └── workflows/
│       └── build-android.yml        <-- Automatic .aab & .apk build workflow
├── www/
│   ├── assets/
│   │   └── icon-512.png             <-- 512x512 App Launcher Icon
│   ├── index.html                   <-- Main App (UI + Logic + Billing)
│   ├── manifest.json                <-- App Metadata
│   └── sw.js                        <-- Offline Cache Service Worker
├── .gitignore
├── capacitor.config.json            <-- App ID: com.carevault.medtracker
├── package.json                     <-- Capacitor 7 + Notifications + Billing
└── release-key.jks                  <-- Fixed Signing Keystore (Play Store mate)
```

## 2. Mobile Thi GitHub.com Par Upload Karva Na Steps
1. **GitHub.com** kholo ane **New Repository** banavo (Naam: `carevault-health-app`, Public/Private).
2. Aa ZIP ne phone ma Extract (Unzip) karo.
3. GitHub repo ma **Add file -> Upload files** par tap karo ane badhi files/folders upload kari **Commit changes** karo.
   - *(Note: Agar mobile par `.github` hidden folder upload na thay, to GitHub par **Create new file** dabavi file naam ma `.github/workflows/build-android.yml` lakhsho etle folder aapo-aap bani jase).*
4. **Actions** tab ma jao -> **Build CareVault Android AAB & APK** run thase.
5. Build green thay etle niche **Artifacts** mathi `carevault-android-builds` download karo:
   - `app-debug.apk` -> Phone ma install kari test karva mate.
   - `app-release.aab` -> Google Play Console par upload karva mate.

## 3. Google Play Console Billing IDs (In-App Products)
Play Console -> Monetize -> Products / Subscriptions ma aa exact IDs banavo:
- `carevault_pro_monthly` (Subscription)
- `carevault_pro_yearly` (Subscription)
- `carevault_pro_lifetime` (One-time In-App Product)
