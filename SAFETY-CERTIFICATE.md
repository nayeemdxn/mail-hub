# Mail Hub — Safety Check (v20)

Checked: 22 Dec 2026
App: Mail Hub `com.nayeem.mailhub`, version 20.0, Android 8.0+
File: `mail-hub-v20.apk`, 2.8 MB
SHA-256: `350db515f7c91191741fc699d9d3a2717eddce17f3538e664af016726f41b04e`

This page lists what was checked in the v20 APK and app code, and what was not checked. It is not a guarantee.

## What was checked

- App permissions
- Signing certificate
- Bundled libraries
- Login flow
- Where account data is stored
- Network addresses used by the app
- Secret or token patterns inside the APK

## Findings

- **Gmail login:** uses Google's official OAuth login with PKCE. The app does not receive your Google password.
- **Yahoo / Outlook / iCloud / domain mail:** connects directly to the provider using IMAP over SSL and SMTP with STARTTLS, using an app password.
- **Stored data:** account details, app passwords and login tokens are stored encrypted (AES-GCM) on the phone, with the key in Android Keystore. App backup is disabled.
- **Ads and trackers:** no ad or analytics SDK was found in v20.
- **Permissions:** the app does not ask for SMS, contacts, location, camera, microphone, call log or accessibility.
- **Secrets in APK:** no private key or API secret was found.
- **Push notifications:** Firebase Cloud Messaging and a relay are used for new-mail alerts. In the checked code, the relay sends a "new mail" signal, not mail content.

## Permissions used

| Permission | Why |
|---|---|
| Internet, network state | Mail sync |
| Notifications, vibrate | New mail and OTP alerts |
| Foreground service, wake lock, boot completed, ignore battery optimization | Background mail checks |
| Install packages | In-app update install |
| Firebase messaging receive | Push alerts |

## Known limits and risks

1. **Debug signing:** v20 is signed with a debug certificate (`CN=Mail Hub Debug`). Android or Play Protect may show an unknown-developer warning. Download only from the official repository and check the SHA-256 above.
2. **Google verification:** if the Google OAuth app is not verified, Google may show an "unverified app" warning during sign-in.
3. **Firebase:** the Firebase Messaging library is included for push alerts, so a device token is exchanged with Google's servers. No Firebase Analytics library was found.
4. **IP check:** the proxy test in the app contacts `api.ipify.org` and `ip-api.com`, so those services see your IP address at that moment. Mail data is not sent there.
5. **Update install:** the install-packages permission is powerful. In the checked code, updates are limited to the official update address, and Android still asks you before installing.
6. **App passwords:** IMAP app passwords are stored encrypted on the phone. If someone gets your unlocked phone, they may access the app. Use a screen lock.

## Not checked

- Live server logs (push relay and update site)
- Security testing of third-party libraries
- Future versions — check the SHA-256 for each new version

## Summary

In v20, no ads, trackers, secret leaks or unnecessary sensitive permissions were found. Login uses official provider routes and account data is stored encrypted on the phone. The main limits are debug signing and Google verification status.
