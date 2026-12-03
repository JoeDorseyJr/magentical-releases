# Magentical Terms of Service

_Last updated: December 3, 2026_

This is the same agreement published at [https://magentical.app/terms](https://magentical.app/terms).

## 1. Acceptance of Terms

By downloading, installing, or using the Magentical mobile application, companion server daemon (`magentical-server`), `mgtl` CLI, website, or encrypted relay service (collectively, "Magentical"), you agree to be bound by these Terms of Service and our [Privacy Policy](https://magentical.app/privacy). If you do not agree to these terms, do not use Magentical.

## 2. Description of Service & Alpha/Beta Access

Magentical connects your mobile device to AI developer CLI tools running on your own Mac, Windows, or Linux computer or server over an encrypted relay hosted on **Cloudflare Workers**, **Cloudflare Durable Objects**, **Cloudflare D1**, and **Cloudflare R2**. Magentical acts as a coordination and encrypted relay interface; actual code execution, file modifications, and agent actions occur locally on your host machine.

Live relay access is currently offered as an invite-only alpha/beta service (allowlist-gated via **Google Sign-In / Google OAuth**). Features, supported protocols, and relay availability may change, be updated, or require upgrading app and server components together. Built-in Demo Mode uses offline scripted sample data (after credential verification via **Cloudflare Workers**) and does not connect to a live host computer or execute local commands.

## 3. User Responsibility, Local Execution & Third-Party Tools

Because AI coding agents can execute shell commands and modify files on your computer, you acknowledge and agree that:

- You are solely responsible for reviewing, testing, and approving commands, file edits, and environment configurations performed by local agents.
- You are responsible for maintaining backups, version control hygiene, and security controls on any paired computer.
- You are responsible for managing your own API keys, subscriptions, permissions, and compliance with the terms and acceptable-use policies of any third-party AI CLI or model provider you connect, including `kiro-cli` (AWS / Kiro), `codex` (OpenAI), and `agy` (Google / Antigravity).

## 4. Acceptable Use & Suspension

You agree not to use Magentical for unlawful activity, to access or control systems you are not authorized to manage, to disrupt or probe **Cloudflare Workers**, **Cloudflare Durable Objects**, or **Cloudflare D1** infrastructure, to evade authentication or rate limits, or to abuse encrypted media transit on **Cloudflare R2**.

We may suspend or revoke account access or paired-server credentials in **Cloudflare D1** at any time if we detect abuse, security risk, unauthorized access, or a violation of these Terms. You may stop using Magentical or request account deletion at any time.

## 5. Intellectual Property & Restrictions

Magentical and its licensors retain all rights, title, and interest in and to the Magentical applications, binaries, documentation, user interfaces, trademarks, and services. Except to the extent expressly permitted by applicable law, you may not copy, modify, distribute, sell, lease, sublicense, decompile, disassemble, or reverse-engineer any Magentical software or binary, nor redistribute or mirror invite-only alpha/beta installers or download links.

## 6. Alpha & Beta Confidentiality

While Magentical is offered on an invite-only alpha or beta basis, pre-release builds, unreleased features, private testing credentials, and non-public technical documentation are confidential. Unless expressly authorized by Magentical in writing, you agree not to share invite-only installers with unauthorized third parties, publish private benchmarks, or disclose non-public pre-release materials or test credentials.

## 7. Feedback

If you submit bug reports, diagnostic reports, suggestions, or feature ideas regarding Magentical, you grant Magentical a non-exclusive, worldwide, perpetual, irrevocable, royalty-free right to use, modify, and incorporate that feedback into Magentical products and services without obligation or compensation to you.

## 8. Disclaimer of Warranties

Magentical is provided "AS IS" and "AS AVAILABLE" without warranties of any kind, express or implied, including implied warranties of merchantability, fitness for a particular purpose, or non-infringement. We do not guarantee uninterrupted **Cloudflare Workers** / **Cloudflare Durable Objects** relay uptime or accurate, secure, or error-free output from third-party AI CLI tools.

## 9. Limitation of Liability & Indemnification

To the maximum extent permitted by law, Magentical and its contributors shall not be liable for any indirect, incidental, special, consequential, or punitive damages, or any loss of data, source code, profits, or business interruption resulting from your use of or inability to use Magentical.

You agree to indemnify and hold harmless Magentical from claims, damages, or expenses arising out of commands executed on your machines, your codebase or content, or your breach of these Terms or third-party AI provider terms.

## 10. Changes to Terms

We may update these Terms of Service from time to time and will update the "Last updated" date above when changes take effect. Continued use of Magentical after updated Terms are posted constitutes acceptance of the revised Terms.

## 11. Contact Information

For questions regarding these Terms of Service or support requests, contact **support@magentical.app**.
