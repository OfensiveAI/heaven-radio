# Heaven Radio

Nonstop Christian & gospel music videos in a swipe feed. 467 official music videos, endless play.

## Live site
Hosted on GitHub Pages from this repo (Settings → Pages → Deploy from branch `main`, folder `/`).

## Publish to Google Play & the App Store
The site is an installable web app (PWA), so you can package it for both stores with PWABuilder:

1. Open https://www.pwabuilder.com and paste the live site URL.
2. **Android / Google Play:** choose *Package for stores → Android*. Download the package (`.aab` + signing key — keep the key safe). Upload the `.aab` in Google Play Console (developer account: one-time $25). Add the `assetlinks.json` file PWABuilder gives you to `.well-known/` in this repo so the app opens full-screen.
3. **iOS / App Store:** choose *Package for stores → iOS*. You get an Xcode project; open it on a Mac, set your Apple Developer team (Apple Developer Program: $99/year), archive and upload through Xcode.
4. Store listings need: app icon (`icon-512.png`), screenshots, a description, and a privacy policy URL (`/privacy.html` in this repo).

Note: Apple reviews apps that mainly wrap a website or stream YouTube videos strictly and may reject them under its "minimum functionality" rule. Google Play is usually easier to get approved first.
