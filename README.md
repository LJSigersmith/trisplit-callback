
# TriSplit Strava Callback (GitHub Pages)

This is a minimal static site that forwards Strava's OAuth `code` to the TriSplit iOS app's custom scheme (`trisplit://oauth`).

## 1) Create a public repo

Name suggestion: `trisplit-callback`. Push these files to it.

Structure:
```
/strava-callback/index.html
README.md
```

## 2) Enable GitHub Pages (Project Pages)

- Go to **Settings → Pages** for the repo
- **Source**: `Deploy from a branch`
- **Branch**: `main` (or `master`), folder `/root`
- Save — you'll get a URL like:
  `https://<your-username>.github.io/trisplit-callback/strava-callback/`

> The **domain** for Strava's Authorization Callback Domain is the host part:
> `your-username.github.io`

## 3) Configure Strava App

- In **Strava → Settings → API**:
  - **Authorization Callback Domain**: `your-username.github.io`
- Your **redirect_uri** (used in the app) must be the full HTTPS URL to this page, e.g.:
  `https://your-username.github.io/trisplit-callback/strava-callback/`

## 4) Update TriSplit iOS code

In `StravaAuth.swift`, set:
```swift
private let redirectURI = "https://your-username.github.io/trisplit-callback/strava-callback/"
```

The `ASWebAuthenticationSession` callback scheme remains `trisplit`.
Ensure your iOS app has a URL Type with scheme `trisplit` in **Info → URL Types**.

## 5) Test

Open on your device:
```
https://your-username.github.io/trisplit-callback/strava-callback/?code=test123
```
You should be forwarded to:
```
trisplit://oauth?code=test123
```

If that works, Strava OAuth will now bounce:
`Strava → GitHub Pages (this file) → your app`.

## Optional: Custom domain

If you later add a custom domain to GitHub Pages (CNAME), change:
- Strava **Authorization Callback Domain** to your custom domain (no path).
- `redirectURI` in the app to the matching `https://yourdomain.com/strava-callback/`.
