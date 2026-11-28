<div align="center">

<img src="https://img.shields.io/github/v/release/xiaoyu-hue/Nymir?style=for-the-badge" alt="release">
<img src="https://img.shields.io/github/last-commit/xiaoyu-hue/Nymir?style=for-the-badge" alt="last commit">
<img src="https://img.shields.io/badge/license-AGPL--3.0-22c55e?style=for-the-badge" alt="license">
<img src="https://img.shields.io/badge/tests-319_passing-2ea44f?style=for-the-badge" alt="tests">
<img src="https://github.com/xiaoyu-hue/Nymir/actions/workflows/test-gate.yml/badge.svg" alt="CI">
<img src="https://github.com/xiaoyu-hue/Nymir/actions/workflows/deploy.yml/badge.svg" alt="Deploy">

**English · [中文](./README.md)**

# ✦ Nymir

> ⚠️ **Important Notice**: This project is developed with AI assistance, by an individual author with zero programming background. The code has NOT undergone a professional security audit. **It is NOT recommended for real sensitive scenarios** (such as high-risk communication, important data storage, etc.). If you need to use it for such scenarios, please conduct a professional security assessment first.

**P2P anonymous chat · Read-and-burn · Local-first**

> *Your data stays on your device. Privacy first, local storage.*

<br>

**[🔗 Live demo (GitHub Pages primary)](https://xiaoyu-hue.github.io/Nymir/) · [Backup mirror (Cloudflare Pages)](https://nymir.pages.dev/)**

</div>

---

## ✦ What is Nymir?

Nymir is a **P2P anonymous messenger**. Messages travel **end-to-end encrypted over WebRTC** between devices and live primarily in browser storage. No application cloud database, no accounts.

### Is it fully decentralized?

**No.** Storage and chat transport are local/P2P; **peer discovery depends on MQTT / Nostr / WebTorrent signaling** (three-strategy redundancy; some can be down and it still works). A set of public relays is used by default, and **you can swap in self-hosted or self-chosen relays in Signaling Settings** (see [ADR-009](./docs/adr/0009-self-hosted-signaling-and-oob-verification.md)).

More accurate: **serverless + local-first + P2P messaging**.

### A message's journey

On send: plaintext → AES-256-GCM encrypt → Ed25519 sign → send over P2P channel.
On receive: verify signature → decrypt → encrypt fields, then write to local IndexedDB.
Encryption and signing happen entirely in your browser. Intermediate nodes (including public signaling) only see ciphertext and signatures, never plaintext.

---

## ✦ Security & Privacy

### Security Features

- ✅ **Session message E2EE** — X25519 key agreement + AES-256-GCM (signaling/setup phase excluded, see Known Limitations)
- ✅ **Weak forward secrecy** — each session folds in a one-shot ephemeral X25519 key into the session root; ephemeral private keys are dropped from memory on disconnect, so leaked long-term static keys cannot decrypt ciphertext already sent under ephemeral keys (**not** strong forward secrecy; boundary in [ADR-008](./docs/adr/0008-ephemeral-forward-secrecy.md))
- ✅ **Per-message keys** — HKDF derived per message, different keys for different messages
- ✅ **Encrypt-then-sign** — Ed25519 over ciphertext; verification failure means no display
- ✅ **Visible signature failures** — shown on the bubble, never silent
- ✅ **Out-of-band security code verification** — shield icon in chat header shows a 15-digit number + 7 emoji derived from both parties' public keys; verify via another channel to detect MITM. After verification, keys are pinned; any future change triggers a red warning
- ✅ **Pre-connection offline verification** — new "Out-of-band verify" entry: export your identity string (`nymir1:…`, public keys only) and send it over any channel, or paste a peer's string to compute the security code immediately. **No peer online, no room joined** — verify identity before connecting
- ✅ **Configurable signaling** — relay URLs and redundancy for all three strategies are editable in Settings and persisted; self-hosting supported
- ✅ **P2P Direct** — no app-server message store
- ✅ **Encrypted local storage** — IndexedDB field-level encryption (AES-256-GCM, PBKDF2 600k iterations, v4 per-install random salt)
- ✅ **Persistent identity** — encryption identity survives page refresh; TOFU/security-code verification stays valid long-term (since v4)
- ✅ **Read-once / timed burn**
- ✅ **Encrypted Backup (V3)** — AES-256-GCM with self-contained random salt; restorable across devices

### Security Considerations

- **TOFU**: a MITM on **first** key exchange cannot be detected by the protocol alone. **Tap the shield to verify the security code** — verification is user-optional; skipping it means you're unprotected
- **Password must be at least 10 characters** — the lock-screen password derives the encryption key; short passwords can be brute-forced offline
- Read-and-burn does not stop screenshots or copy-paste
- **Forgot lock-screen password** may mean permanent loss of locally encrypted data (backup files also require the same password to restore)

### Known Limitations

- **Peer discovery depends on signaling** — metadata may be visible to signaling parties; mitigated with multi-relay redundancy (MQTT 5 brokers + Nostr 8 relays + WebTorrent 5 trackers, v1.5.0), and **relay addresses are now user-configurable / self-hostable** — switching to your own node removes reliance on public services
- **Signaling / setup is not an E2EE channel**
- **Nostr rendezvous metadata is plaintext** — under the Nostr strategy, Trystero sends rendezvous data to relays in the clear; a self-hosted relay mitigates this, but end-to-end encrypted rendezvous requires forking Trystero and is not implemented
- **No server-side offline inbox**
- **Automatic key rotation depends on a peer being online** — **verifiable key rotation** (signature-chaining protocol: the new public key is signed with the old signing private key, peers re-pin only after verification, see [ADR-007](./docs/adr/0007-verifiable-key-rotation.md)) is enabled: explicit API + UI entry (manual rotation, v1.3.0) and automatic strategy (every 100 messages, only when a peer is online, v1.4.0); automatic rotation is deferred until a peer comes online if all are offline
- **Pseudonyms are device-local**
- **Realtime depends on browser and NAT**
- **Traffic obfuscation is still limited** — noise intervals are now randomized (8–28s) and payload sizes randomized (24–512 bytes); fixed fingerprints are broken, but **total byte volume and statistical timing remain detectable by serious traffic analysis** and this **does not** resist capable adversaries (full obfuscation would need a remote proxy, infeasible in a pure browser)
- **Ping/pong monitoring messages are unencrypted** — connection-quality heartbeats (timestamps only) now use randomized intervals (3.5–7s) and go over the P2P channel in the clear; no content leak but online-status metadata is visible

### When Nymir is NOT a good fit

To be honest, Nymir is not a universal privacy tool. Please think twice or choose more specialized software in these scenarios:

- **High-risk communication** (journalists, activists, whistleblowers facing state-level adversaries) — weak traffic obfuscation, TOFU vulnerability, no offline inbox; not suitable against serious traffic analysis
- **Long-term retention of important records** — read-and-burn actively destroys messages; if you forget the lock-screen password, locally encrypted data is **permanently unrecoverable**
- **Real-time multi-device sync** — no real-time multi-device sync currently; messages only live in the current browser. Use backup export/import to migrate between devices (requires the same lock-screen password)
- **Public or shared devices** — local data lives in the browser profile; anyone using the same browser can access it (unless a lock-screen password is set)

---

## ✦ UI & Experience (v1.8.0 mobile "big-tech" overhaul)

In **v1.8.0**, Nymir completed a round of **mobile UI "big-tech" overhaul (M1–M7)**, bringing the on-phone experience closer to mainstream IM apps:

- **Bottom Tab navigation**: a persistent `BottomTabBar` with main sections "Chats / Settings" — lower learning curve, more natural gestures
- **Unified sub-page container**: backups, signaling, about, and identity verification now live in a `BottomSheet` half-screen drawer — swipe-down to dismiss, conversation context preserved, no more full-screen jump cuts
- **Icon system upgrade**: `lucide-react` replaces ad-hoc emoji icons — crisp vectors, themeable, consistent across platforms
- **Toned-down glassmorphism**: reduced blur radius — a step back from pure aesthetics toward long-session readability
- **First-run Welcome page**: shown only on first launch (no lock password set); three cards explain the core pitch "no backend / E2EE / read-and-burn" before password setup
- **Pre-connection identity verification (M7)**: a new "Identity & Security Code" entry in Settings lets you share your identity string / QR code **before connecting**, or paste a peer's string to compute the security code instantly — no peer online, no room joined, MITM blocked first (see [ADR-0010](./docs/adr/0010-mobile-ui-redesign.md))

> The overhaul only touches the front-end UI and a few dependencies — **the crypto / protocol layer is untouched**, so the security model is identical to previous versions.

---

## ✦ Roadmap

### Completed

- [x] P2P realtime, read-and-burn, local storage, encrypted backup
- [x] E2EE, encrypt-then-sign, per-message HKDF, visible verify failures
- [x] Persistent identity keys (survive refresh, TOFU stays valid) + v4 per-install random salt
- [x] Cross-device backup restore (V3 backup file embeds its own salt)
- [x] localStorage key removal (**`removeItem` only**; no overwrite; browsers do not guarantee physical erase)
- [x] Verifiable key rotation protocol (signature chaining, explicit API, ADR-007)
- [x] Key rotation UI entry (manual rotation + confirm interaction + result feedback, v1.3.0)
- [x] Automatic key rotation strategy (every 100 messages, only when a peer is online, v1.4.0)
- [x] CI test gate (typecheck + lint + test + 3-viewport E2E)
- [x] Traffic randomization (noise interval/size + ping interval; fixed fingerprints broken)
- [x] Weak forward secrecy (one-shot ephemeral X25519 keys dropped on disconnect, ADR-008)
- [x] Configurable / self-hostable signaling (3 strategies' URLs + redundancy editable in Settings, ADR-009)
- [x] Pre-connection offline identity verification (export/paste identity string to compute security code, ADR-009)
- [x] Mobile UI "big-tech" overhaul M1–M7 (bottom Tab nav / BottomSheet sub-pages / lucide icons / toned-down glassmorphism / first-run Welcome / pre-connection identity verification entry, v1.8.0)

### Planned

- [ ] Search, voice, multi-device sync
- [ ] Encrypted rendezvous (requires forking Trystero to change the Nostr coordination protocol)
- [ ] Persist out-of-band verification result as "verified" (requires redesigning the TOFU/rotation state machine)

---

## ✦ Quick start

```bash
git clone https://github.com/xiaoyu-hue/Nymir.git
cd Nymir && npm install && npm run dev
```

---

## ✦ License

[AGPL-3.0](./LICENSE)

**Third-party components**: All third-party open-source components used by Nymir **retain their original licenses and copyright notices**, unaffected by this project's own licensing. The complete inventory of components, their license types, and copyright information is available in [THIRD-PARTY-LICENSES.md](./THIRD-PARTY-LICENSES.md) (covering all runtime and development dependencies).

## ✦ Acknowledgments & Dependencies

Nymir stands on the shoulders of these open-source projects. Without them, a zero-programming-background author could not have built this.

### Runtime dependencies

| Project | License | Notes |
|---------|---------|-------|
| [React](https://react.dev) | MIT | UI framework |
| [React DOM](https://react.dev) | MIT | DOM rendering |
| [lucide-react](https://lucide.dev) | ISC | Vector icons (replaces emoji, themeable) |
| [@trystero-p2p/mqtt](https://www.npmjs.com/package/@trystero-p2p/mqtt) | MIT | P2P signaling (MQTT channel) |
| [@trystero-p2p/torrent](https://www.npmjs.com/package/@trystero-p2p/torrent) | MIT | P2P signaling (WebTorrent channel) |
| [@trystero-p2p/nostr](https://www.npmjs.com/package/@trystero-p2p/nostr) | MIT | P2P signaling (Nostr channel) |
| [idb](https://github.com/jakearchibald/idb) | ISC | IndexedDB wrapper |
| [qrcode](https://www.npmjs.com/package/qrcode) | MIT | QR code generation (SVG output) |
| [jsqr](https://github.com/cozmo/jsQR) | Apache-2.0 | QR code camera scanning |

### Development & tooling

| Project | License | Notes |
|---------|---------|-------|
| [TypeScript](https://www.typescriptlang.org) | Apache-2.0 | Type system |
| [Vite](https://vite.dev) | MIT | Build tool |
| [Vitest](https://vitest.dev) | MIT | Test framework (319 tests) |
| [Oxlint](https://oxc.rs) | MIT | Linter (CI gate) |
| [vite-plugin-pwa](https://vite-pwa-org.netlify.app) | MIT | PWA support (installable, offline-capable) |
| [jsdom](https://github.com/jsdom/jsdom) | MIT | DOM test environment |
| [@testing-library/react](https://testing-library.com) | MIT | React component testing |
| [husky](https://typicode.github.io/husky/) | MIT | Git hooks management (pre-commit gate) |
| [@types/qrcode](https://www.npmjs.com/package/@types/qrcode) | MIT | QR code type declarations |

### Special thanks

- **WebCrypto API** (W3C standard, built into browsers) — X25519 key agreement, AES-256-GCM encryption, HKDF key derivation, and Ed25519 signing all rely on it. Nymir does not implement any cryptographic primitives itself; it only calls the browser's audited built-in implementation.
- **Everyone who contributes code, documentation, and time to the open-source community.**

### Design inspiration for the security code

The "verify security code" feature did not appear out of thin air; it draws on proven ideas from mainstream end-to-end encrypted messengers:

- **Signal Safety Numbers / WhatsApp Security Codes** — deriving a human-comparable short code from both parties' identity keys and comparing it out-of-band. This core idea is carried over.
- **Matrix / Element SAS (Short Authentication String)** — the "15 decimal digits in three groups" format follows Matrix's decimal verification method.
- **Telegram call emoji keys, Matrix's 7-emoji verification** — inspiration for the emoji visual aid.

We also learned from their mistakes: the Matrix community has already proposed [deprecating emoji verification in MSC4405](https://github.com/matrix-org/matrix-spec-proposals/pull/4405) (inconsistent rendering across platforms). Nymir therefore treats **the 15-digit number as the sole primary verification means**, with emojis only as a quick visual cue. We did not copy code or emoji tables from any of the above; the derivation and the 64-emoji table are implemented independently.

## ✦ Contributing

See [Code of Conduct](./CODE_OF_CONDUCT.md) and [AGENTS.md](./AGENTS.md).

About the author: [AUTHOR.en.md](./docs/AUTHOR.en.md). All project docs: [docs/](./docs/README.md).

---

*Nymir — keep secrets yours*
