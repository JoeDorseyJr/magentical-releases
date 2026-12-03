# Magentical Privacy Policy

_Last updated: December 2, 2026_

This is the same policy published at [https://magentical.app/privacy](https://magentical.app/privacy).

## 1. Overview & Core Philosophy

Magentical is built with a **privacy-first, local-first architecture**. Your source code, project files, terminal output, and AI agent runs remain on your own computer. Magentical provides an encrypted bridge between your mobile app and your Mac, Windows, or Linux computer running `magentical-server` — we do not sell, rent, advertise against, or harvest your personal data or codebase.

## 2. Local Execution & End-to-End Encryption (E2EE)

Magentical executes AI coding agents locally on your paired computer. Application payloads transmitted between your mobile device and `magentical-server` are protected using **X25519 key exchange + HKDF-SHA256 + AES-256-GCM field-level encryption**:

- Prompts, agent responses, project names, file paths, listings, and code diffs are encrypted end-to-end between your devices.
- The **Cloudflare Workers** and **Cloudflare Durable Objects** relay routes encrypted messages and cannot inspect encrypted payloads.
- Routing metadata required to deliver traffic (account identifiers, server IDs, connection presence, protocol version, and transport headers) is visible to **Cloudflare Workers** and **Cloudflare Durable Objects**.

## 3. Zero-Knowledge Media & Image Transit

When you upload image attachments or receive screenshots/images from your computer, files are encrypted locally on-device with a unique per-image AES-256-GCM Data Encryption Key (DEK) before uploading ciphertext to **Cloudflare R2** (`/media/:id`). Encrypted media blobs stored temporarily in **Cloudflare R2** are deleted upon download acknowledgment (ACK) or expire automatically after a brief retention window.

## 4. Information We Collect

We store only the minimal server-side records needed to authenticate users, pair devices, and protect the service:

- **Account Data (Google Sign-In / Google OAuth):** Email address, Google subject identifier (`google_sub`), optional display name, allowlist/active status, and account creation timestamp stored in **Cloudflare D1**.
- **Paired Servers & Session Tokens:** Paired server identifiers, user-chosen server display names, credential versions, timestamps, and cryptographically hashed per-device refresh tokens with expiration and last-used timestamps stored in **Cloudflare D1**.
- **Demo Mode, Allowlist Checks & Abuse Prevention:** Signing in with demo reviewer credentials enters an isolated offline session backed by local sample data. To prevent brute-force attempts on `POST /auth/demo`, alpha download verification (`POST /downloads/unlock`), and beta waitlist signups (`POST /downloads/waitlist`), **Cloudflare Workers** temporarily writes a salted/SHA-256 hash of the request IP address along with attempt counts and timestamps to **Cloudflare D1** for 15-minute rate-limiting windows.
- **Beta Waitlist:** When you request beta access via `POST /downloads/waitlist`, we collect your email address, optional primary platform selection (`android`, `ios`, `macos`, `windows`, or `linux`), signup/update timestamps, and approval timestamp stored in **Cloudflare D1** solely to review and invite prospective testers.
- **Relay Diagnostics & Runtime Logs:** Connection status, protocol versions, error/diagnostic events, and **Cloudflare Workers Observability** transport metadata used solely to keep the relay reliable and secure.

## 5. Device Permissions

The mobile app requests device permissions only for user-initiated features:

- **Camera:** Scan the QR pairing code shown by your computer, or capture an image you choose to attach to a chat.
- **Photo Library:** Select images you choose to attach to a chat (encrypted locally before upload to **Cloudflare R2**).
- **Local Network:** Pair with your own computer over Wi-Fi using its local address and 6-character PIN.

## 6. Cloud Providers & Third-Party AI Services

- **Cloud Infrastructure (Cloudflare):** **Cloudflare Workers** (API & WebSocket relay compute), **Cloudflare Durable Objects** (session routing & state coordination), **Cloudflare D1** (account allowlist, server records, hashed refresh tokens, and demo rate-limit hashes), **Cloudflare R2** (temporary encrypted media transit), **Cloudflare Workers Observability** (runtime telemetry), and **Cloudflare Email Routing** (forwarding for `@magentical.app` support and privacy addresses).
- **Authentication (Google):** **Google Sign-In / Google OAuth** verifies user identity during phone sign-in.
- **Local AI CLIs & Model Providers:** Magentical launches local coding CLIs on your computer — `kiro-cli` (AWS / Kiro), `codex` (OpenAI), and `agy` (Google / Antigravity). Prompts sent to those tools go directly from your computer to the third-party AI provider you configured under your own account or API keys. Magentical does not intercept or resell LLM traffic.

## 7. Security, Retention & Your Deletion Rights

Pairing and encryption keys are generated locally and stored via `FlutterSecureStorage` in **Apple iOS Keychain** and **Google Android KeyStore**, and in your computer's local credential/config storage. Chat history and project caches are stored locally on your device in **SQLite (`sqflite`)**, while Demo Mode sessions use isolated in-memory storage cleared when you exit Demo Mode or close the app.

- **Retention:** Account, paired-server, beta waitlist, and active session records in **Cloudflare D1** remain active while your account or waitlist entry is enabled; rate-limit IP hashes in **Cloudflare D1** are automatically pruned after 24 hours; encrypted media blobs in **Cloudflare R2** are deleted on ACK or short TTL expiry.
- **Account & Data Deletion:** You can clear local chat history, sign out, or disconnect paired machines in App Settings at any time. To request permanent deletion of your server-side account, paired-server records, beta waitlist entry, and session tokens in **Cloudflare D1**, email **privacy@magentical.app** from your registered address.

## 8. Children's Privacy

Magentical is a developer tool and is not directed at children under 13 (or the applicable age of digital consent in your jurisdiction). We do not knowingly collect personal data from children.

## 9. Changes to This Policy & Contact

We may update this Privacy Policy as Magentical evolves and will reflect updates by revising the "Last updated" date above. For privacy questions or data deletion requests, contact **privacy@magentical.app**.
