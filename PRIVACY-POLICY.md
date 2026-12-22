# Mail Hub — Privacy Policy

**Effective date:** 22 December 2026
**Developer:** Nayeem Uddin (Independent Design Studio), Hajiganj, Chandpur, Bangladesh
**Contact:** nayeemh5629@gmail.com
**App:** Mail Hub for Android (`com.nayeem.mailhub`) and Mail Hub for PC (web/PWA)

Mail Hub lets you read several email accounts (Gmail, Yahoo, Outlook, iCloud and domain mail) in one app and copy one-time codes (OTPs) when they arrive. This policy explains, in plain language, what data the app uses and what it does not do. It is based on the checks recorded in [SAFETY-CERTIFICATE.md](SAFETY-CERTIFICATE.md) for Android v20.

## 1. The short version

- Your mail stays in your own mail account. Mail Hub reads it on your device so you can see it.
- Mail Hub does not sell your data. There are no ads and no analytics trackers in the checked version.
- Gmail login happens on Google's official login page. Mail Hub never sees your Google password.
- Account data is stored encrypted on your device, not on a Mail Hub server.

## 2. Data the app uses

### Account sign-in data
- **Gmail:** you sign in through Google's official OAuth login (with PKCE). Google gives the app a login token. The app does not receive or store your Google password.
- **Yahoo / Outlook / iCloud / domain mail:** the app connects directly to your mail provider using IMAP over SSL and SMTP with STARTTLS. You provide an **app password** from your provider. That app password is stored encrypted on your device (see section 4).
- **PC version:** sign-in uses Google's official OAuth in your browser. The login token is kept in your browser storage on your computer and expires after about an hour, after which you sign in again.

### Mail data
To show your inbox and detect one-time codes, the app reads mail from your provider: sender, subject, snippet/preview and, when needed to find a code, message content. This happens on your device. Mail content is not uploaded to a Mail Hub server.

### Device and technical data
- A Firebase Cloud Messaging device token, used only to deliver "new mail" push alerts (Android).
- Your IP address is visible to the mail providers you connect to, as with any mail app. If you run the in-app proxy test, that test contacts `api.ipify.org` and `ip-api.com`, so those services see your IP address at that moment. No mail data is sent to them.

Mail Hub does **not** collect your contacts, SMS, location, camera, microphone or call log, and the Android app does not request those permissions.

## 3. How your data is used

Only to make the app work:

- Sign you in to the accounts you add
- Fetch and display your mail, newest first
- Detect one-time codes and offer a Copy button
- Send new-mail / OTP alerts on your device
- Check for and install app updates (Android)

Your data is not used for advertising, profiling or sale to third parties.

## 4. Where data is stored

- **Android:** account details, app passwords and login tokens are stored encrypted (AES-GCM) on your phone, with the encryption key in Android Keystore. App backup is disabled, so this data is not copied into cloud backups by the app.
- **PC:** account email and login token are stored in your browser's local storage on your computer.
- **Mail Hub servers:** Mail Hub does not run a server that stores your mail or passwords. A push relay is used for new-mail alerts; in the checked code it sends a "new mail" signal, not mail content.

If someone gets your unlocked phone or computer, they may be able to open the app. Use a screen lock.

## 5. Third-party services

| Service | Why it is involved | What it receives |
|---|---|---|
| Google (OAuth, Gmail API) | Gmail sign-in and reading Gmail | Your sign-in happens with Google; Google sees the app's requests to read your mail, under the permission you grant |
| Yahoo / Microsoft (Outlook) / Apple (iCloud) / your domain mail host | Reading and sending mail for those accounts | Direct IMAP/SMTP connection from your device, using your app password |
| Firebase Cloud Messaging (Google) | Push alerts on Android | A device token; alert delivery metadata |
| `api.ipify.org`, `ip-api.com` | Only if you run the in-app proxy test | Your IP address at that moment |

Each provider handles data under its own privacy policy. Mail Hub cannot control them.

## 6. Permissions (Android)

| Permission | Why |
|---|---|
| Internet, network state | Mail sync |
| Notifications, vibrate | New mail and OTP alerts |
| Foreground service, wake lock, boot completed, ignore battery optimization | Background mail checks |
| Install packages | In-app update install (Android still asks you before installing) |
| Firebase messaging receive | Push alerts |

## 7. Your choices and rights

- **Remove an account:** remove it inside the app; its stored token/app password is deleted from the device.
- **Revoke Google access:** you can remove Mail Hub's access any time in your Google Account under *Security → Third-party access*. After that, the app can no longer read that Gmail account.
- **Delete all app data:** uninstall the app (Android) or clear the site's browser storage (PC). Because data is stored on your device, this deletes Mail Hub's copy.
- **Your mail itself** lives with your mail provider; deleting Mail Hub does not delete mail from Gmail/Yahoo/Outlook/iCloud/your host.
- **Questions or requests:** email nayeemh5629@gmail.com.

## 8. Children

Mail Hub is a general-purpose mail app and is not directed at children. If you are under the age required to hold an email account in your country, use it only with a parent or guardian's permission.

## 9. Security notes and limits

- Android v20 is signed with a debug certificate, so Android or Play Protect may show an unknown-developer warning. Download only from the official repository and check the SHA-256 listed in the README.
- If the Google OAuth app is not verified, Google may show an "unverified app" warning during sign-in.
- No system is perfectly secure. This policy describes the checked version; see [SAFETY-CERTIFICATE.md](SAFETY-CERTIFICATE.md) for what was and was not checked.

## 10. Changes to this policy

If this policy changes, the new version will be published in this repository with a new effective date. Continued use of the app after a change means you accept the updated policy.

## 11. Contact

Nayeem Uddin — nayeemh5629@gmail.com — https://www.tlevion.com
