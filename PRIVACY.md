---
title: Magentical Privacy Policy
lastUpdated: December 13, 2026
---

## How Magentical handles your work

Your paired computer runs your coding tools and applies changes to your files. Magentical sends prompts, replies, project details, file changes, and images between your devices using end-to-end encryption when your devices are securely paired. The Magentical relay can route these messages without reading their encrypted contents. It can see the account and device identifiers, connection status, and other information needed to deliver traffic and keep the connection working.

Your coding tool may send prompts, attachments, or project context to the AI provider you choose. Tools such as Kiro (`kiro-cli`, AWS), Antigravity (`agy`, Google), Codex (`codex`, OpenAI), GitHub Copilot (`copilot`, GitHub), Claude Code (`claude`, Anthropic), and Grok Build (`grok`, xAI) connect to the provider from your computer under your own account or credentials. The provider's privacy policy and your settings with that provider govern what it receives and keeps.

We do not sell or rent your personal data or use it for advertising.

## What we collect and why

| Information | How we use it |
| --- | --- |
| **Account and sign-in** | When you sign in with Google, we receive your email address, an account identifier, and your display name if available. We use these details and your account status to sign you in and manage access. |
| **Paired computers and sessions** | When you pair a computer or sign in on a device, we keep pairing identifiers, computer names you choose, and sign-in records. During active pairing, we store short-lived (5-minute) pairing session records in Cloudflare D1 containing hashed pairing codes, hashed PINs, hashed poll secrets, computer hostname, OS, and public encryption keys—never raw pairing secrets or plaintext credentials—and delete them once claimed or expired. These let us connect your devices, keep you signed in, and revoke access when needed. We store hashed copies of refresh tokens. |
| **Push notification tokens** | If you enable push notifications, we store your device push token and platform (Android or iOS) to deliver status alerts when agent runs or workflows finish, fail, or need attention. Notification payloads contain only opaque routing identifiers and generic status text—never your prompts, code, or replies. |
| **Download access** | When you verify an invitation on the website, we use the email you enter to check whether you can download an installer. The site remembers the verified email and access in that browser session. Choose **Lock Downloads** to clear this information from the browser. |
| **Beta waitlist** | When you request beta access, we collect your email and preferred platform if you provide one. We use this information to review requests, manage the waitlist, and contact you about an invitation. |
| **Abuse prevention** | We use a hashed version of the requesting IP address (and account identifier for pairing checks), attempt counts, and timestamps to limit repeated attempts to pair a computer, access demo sign-in, verify a download invitation, or join the beta waitlist. |
| **Connection diagnostics** | We use connection status, app and service versions, and error and diagnostic events to operate and protect the relay and troubleshoot connection problems. |
| **Support and feedback** | If you contact us or send feedback, we use the information you share to respond and investigate. This can include diagnostic reports you choose to send. The app's feedback form uses Google Forms and can include your app and service versions. |

## Photos, screenshots, and device permissions

Images you share through Magentical are encrypted before they leave the sending device. We temporarily store the encrypted files for delivery. The service deletes them after it receives confirmation of download, or they expire if delivery is incomplete. Copies saved on your devices are separate from the temporary transfer.

- **Camera.** Scan a pairing code or take a photo you choose to attach.
- **Photo library.** Choose images to attach to a message.
- **Local network.** Optional fallback when pairing with an older Magentical Service on your local Wi-Fi.
- **Notifications.** Deliver status alerts when agent runs or workflows finish, fail, or need attention.

You can change these permissions in your device settings.

## Services that process data

- **Cloudflare.** Cloudflare Workers and Cloudflare Durable Objects run the relay and handle encrypted HTTPS pairing handshakes. Cloudflare D1 stores account, ephemeral 5-minute pairing session, paired-computer, session, push notification token, waitlist, and abuse-prevention records. Cloudflare R2 holds encrypted images temporarily for delivery. Cloudflare Workers Observability handles service diagnostics, and Cloudflare Email Routing forwards support and privacy email.
- **Google.** Google Sign-In (Google OAuth) verifies your identity. If your account is not yet approved, we keep your name and email address in our account records so we can approve you, and the app opens a demo with sample data meanwhile. Google Forms processes feedback you submit through the app's feedback form.
- **Apple.** Sign in with Apple verifies your identity on iPhone and iPad. Apple gives us a stable account identifier and, only if you choose to share them, your name and email address (or Apple's private relay address if you hide your email). If your Apple account is not yet approved, we keep those details in our account records so we can approve you, and the app opens a demo with sample data meanwhile.
- **Push notifications.** Google Firebase Cloud Messaging and Apple Push Notification service (APNs) deliver status alerts to Android and iOS devices using your device push token. Only generic alert text and opaque routing identifiers transit these push services—never your prompts, code, replies, or other message content.
- **App distribution.** GitHub hosts the downloadable installers. Apple TestFlight distributes iPhone and iPad beta builds.
- **Your chosen AI provider.** The coding tool on your computer communicates with the provider you configure, as described above.

## Storage, retention, and your choices

- **On your devices.** Chat history and project caches are stored locally in SQLite (sqflite). The mobile app uses FlutterSecureStorage with Apple iOS Keychain or Google Android KeyStore for credentials and encryption keys. Pairing and encryption keys are generated locally, and your computer uses its own local storage for credentials and configuration. Demo Mode uses sample data in a separate local session that is cleared when you leave Demo Mode or close the app.
- **With Magentical.** We keep account, pairing, and session records to provide and manage access. We keep device push notification tokens while notifications are enabled on your signed-in device; push tokens are removed when you sign out, turn off notifications in Settings, or delete your account (and when a push service reports that a token is no longer valid). We keep waitlist records to manage requests and invitations. Older abuse-prevention records are removed during routine cleanup. We keep connection diagnostics for service operation, troubleshooting, and security.
- **Deleting your data.** You can delete local chat sessions, turn off notifications in Settings, sign out, or disconnect paired computers from the app. To request deletion of your Magentical account, pairing records, sign-in records, push notification tokens, or beta waitlist entry, email [privacy@magentical.app](mailto:privacy@magentical.app) from the address you used. You can manage files on your paired computer and data held by your AI provider separately.

## Children's privacy

Magentical is intended for people who meet the applicable age of digital consent in their jurisdiction and is not directed to children under 13. We do not knowingly collect personal data from children.

## Changes and contact

We revise the date at the top of this policy when it changes. For questions about this policy or your data, email [privacy@magentical.app](mailto:privacy@magentical.app).
