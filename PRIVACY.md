# Magentical Privacy Policy

_Last updated: November 14, 2026_

This is the same policy published at magentical.app/privacy.

## 1. Overview & Core Philosophy

Magentical is designed with a privacy-first, local-first architecture. Your code, command outputs, project files, and AI agent executions remain on your own machine. Magentical acts as a bridge between your mobile device and your laptop or server—we do not sell, monetize, or harvest your personal data or codebase.

## 2. Local Execution & End-to-End Encryption (E2EE)

Magentical executes AI agents locally on your computer via the Go daemon (`magentical-server`). Data transmitted between your mobile app and daemon is protected using X25519 key exchange + HKDF-SHA256 + AES-256-GCM field-level encryption:

- Prompts, agent outputs, project paths, and file listings are encrypted end-to-end between your devices.
- The Cloudflare Worker relay acts purely as a message router and cannot inspect encrypted payloads.
- Relay infrastructure receives only minimal diagnostic telemetry (such as connection state and transport headers).

## 3. Zero-Knowledge Media & Image Transit

When you upload screenshot attachments or receive assistant images, files are encrypted locally with a unique per-image AES-256-GCM Data Encryption Key (DEK) before uploading ciphertext to Cloudflare R2 (`/media/:id`). Remote encrypted blobs are automatically deleted upon download acknowledgment (ACK) or expire after a brief retention window.

## 4. Information We Collect

We collect minimal information required to operate the relay and account service:

- **Account Data:** Your Google Sign-In email address and authentication token for authorization.
- **Relay Telemetry:** Anonymized connection status, protocol versions, and transport metadata for health monitoring.

## 5. Third-Party Services & AI Providers

Magentical interacts with local CLI tools (`kiro-cli`, `claude`, `codex`, `agy`) running on your laptop. Third-party AI model providers (such as Anthropic, OpenAI, or Google) receive prompts directly from your local machine according to your configured API keys or CLI authentication. Magentical does not intercept or resell third-party LLM traffic.

## 6. Security & Data Retention

Encryption keys are generated locally on your devices and stored securely in `FlutterSecureStorage` (iOS Keychain / Android KeyStore) and system credential stores. Session history is persisted locally on your device (`sqflite`). You can wipe your local session database or disconnect paired machines at any time in App Settings.

## 7. Contact Us

If you have questions regarding this Privacy Policy or your data rights, contact us at **privacy@magentical.app**.
