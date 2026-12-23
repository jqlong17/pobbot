# Security Policy

## Local-First Privacy Architecture

**PobBot** is built around a transparent, local-first security model:

- **Your Vault, Your Storage**: Notes, assistant definitions, and conversation histories are stored as plain Markdown files inside your local or iCloud Drive folder (`PobBotVault`). PobBot operates no central cloud database holding your conversations.
- **System Keychain Isolation**: Model API keys, GitHub tokens, SSH credentials, and remote host pairing tokens are stored strictly in Apple Keychain (`kSecAttrAccessibleAfterFirstUnlock`) and never written into plain Markdown files.
- **On-Device Offline Inference**: Optional local GGUF models (e.g., MNN-Pocket 0.3B) are downloaded on demand directly to the device and execute 100% locally via Metal GPU with zero network transmission.
- **Authenticated Remote ACP Hosts**: Connections between PobBot and your desktop host (`pob-hostd`) require paired tokens with constant-time validation, path-traversal sanitization for transferred attachments, and configurable tool-approval controls.
- **Signed & Notarized Releases**: Official macOS `.dmg` builds distributed via GitHub Releases or `pobbot.com` are signed with Apple Developer ID (`T626DDUR47`), notarized by Apple, and published with SHA-256 checksums.

## Reporting a Vulnerability

If you discover a security or privacy issue in PobBot, please report it privately instead of opening a public GitHub issue:

- **Email**: `support@pobbot.com` (subject prefix: `[SECURITY] PobBot`)
- **What to include**: Platform (iOS / macOS / `pob-hostd`), app version & build number, clear reproduction steps, and impact assessment.
- **Response SLA**: We acknowledge security reports within **48 hours** and coordinate remediation before public disclosure.
