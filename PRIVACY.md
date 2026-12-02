# Magentical Privacy Policy

_Last updated: December 1, 2026_

This is the same policy published at [https://magentical.app/privacy](https://magentical.app/privacy).

## 1. Overview & Core Philosophy

Magentical is built with a **privacy-first, local-first architecture**. Your source code, project files, terminal output, and AI agent runs remain on your own computer. Magentical provides an encrypted bridge between your mobile app and your Mac, Windows, or Linux computer running `magentical-server` — we do not sell, rent, advertise against, or harvest your personal data or codebase.

## 2. Local Execution & End-to-End Encryption (E2EE)

Magentical executes AI coding agents locally on your paired computer. Application payloads transmitted between your mobile device and `magentical-server` are protected using **X25519 key exchange + HKDF-SHA256 + AES-256-GCM field-level encryption**:

- Prompts, agent responses, project names, file paths, listings, and code diffs are encrypted end-to-end between your devices.
- The Cloudflare Worker and Durable Object relay routes encrypted messages and cannot inspect encrypted content.
- Routing metadata required to deliver traffic (account identifiers, server IDs, connection presence, protocol version, and transport headers) is visible to the relay infrastructure.

## 3. Zero-Knowledge Media & Image Transit

When you upload image attachments or receive screenshots/images from your computer, files are encrypted locally on-device with a unique per-image AES-256-GCM Data Encryption Key (DEK) before uploading ciphertext to Cloudflare R2 (`/media/:id`). Encrypted media blobs are deleted upon download acknowledgment (ACK) or expire automatically after a brief retention window.

## 4. Information We Collect

We store only the minimal server-side records needed to authenticate users, pair devices, and protect the service:

- **Account Data (Google Sign-In & Allowlist):** Email address, Google subject identifier (`google_sub`), optional display name, allowlist/active status, and account creation timestamp stored in Cloudflare D1.
- **Paired Servers & Session Tokens:** Paired server identifiers, user-chosen server display names, credential versions, timestamps, and cryptographically hashed per-device refresh tokens with expiration and last-used timestamps.
- **Demo Mode & Abuse Prevention:** Signing in with demo reviewer credentials enters an isolated offline session backed by local sample data. To prevent brute-force login attempts on `POST /auth/demo`, the relay temporarily stores a salted/SHA-256 hash of the request IP address along with attempt counts and timestamps for 15-minute rate-limiting windows.
- **Relay Diagnostics & Runtime Logs:** Connection status, protocol versions, error/diagnostic events, and Cloudflare Worker observability metadata used solely to keep the relay reliable and secure.

## 5. Device Permissions

The mobile app requests device permissions only for user-initiated features:

- **Camera:** Scan the QR pairing code shown by your computer, or capture an image you choose to attach to a chat.
- **Photo Library:** Select images you choose to attach to a chat (encrypted locally before upload).
- **Local Network:** Pair with your own computer over Wi-Fi using its local address and 6-character PIN.

## 6. Third-Party Infrastructure & AI Providers

- **Infrastructure & Auth:** Cloudflare (Workers, Durable Objects, D1, and R2) hosts the encrypted relay and account metadata; Google Sign-In handles OAuth identity verification.
- **Local AI CLIs & Model Providers:** Magentical launches local coding CLIs (`kiro-cli`, `codex`, `agy`) on your computer. Prompts sent to those tools go directly from your machine to the third-party AI provider you configured under your own account/API keys. Magentical does not intercept or resell LLM traffic.

## 7. Security, Retention & Your Deletion Rights

Pairing and encryption keys are generated locally and stored in `FlutterSecureStorage` (iOS Keychain / Android KeyStore) and your computer's credential/config storage. Chat history and project caches are stored locally on your device (`sqflite`), while Demo Mode sessions use isolated in-memory storage cleared when you exit Demo Mode or close the app.

- **Retention:** Account and paired-server records remain active while your account is enabled; demo rate-limit IP hashes are automatically pruned after 24 hours; encrypted R2 media blobs are deleted on ACK or short TTL expiry.
- **Account & Data Deletion:** You can clear local chat history, sign out, or disconnect paired machines in App Settings at any time. To request permanent deletion of your server-side account, paired-server records, and session tokens, email **privacy@magentical.app** from your registered address.

## 8. Children's Privacy

Magentical is a developer tool and is not directed at children under 13 (or the applicable age of digital consent in your jurisdiction). We do not knowingly collect personal data from children.

## 9. Changes to This Policy & Contact

We may update this Privacy Policy as Magentical evolves and will reflect updates by revising the "Last updated" date above. For privacy questions or data deletion requests, contact **privacy@magentical.app**.
