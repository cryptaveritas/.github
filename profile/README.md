<div align="center">

<img src="https://cryptaveritas.github.io/cryptaveritas-verify/logo.png" width="80" alt="CryptaVeritas" />

# CryptaVeritas

**Cryptographic verification protocol for trading signals.**
Every signal is hash-committed before reveal — verify it yourself.

[![Telegram](https://img.shields.io/badge/Telegram-t.me%2Fcryptaveritas-blue?logo=telegram)](https://t.me/cryptaveritas)
[![Verifier](https://img.shields.io/badge/Live-Verifier-cyan)](https://cryptaveritas.github.io/cryptaveritas-verify)
[![License](https://img.shields.io/badge/License-GPL%20v3-blue)](https://www.gnu.org/licenses/gpl-3.0)
[![Tests](https://img.shields.io/badge/Tests-14%2F14-brightgreen)]()
[![Release](https://img.shields.io/badge/Release-v0.1.0--pre-orange)](https://github.com/cryptaveritas/cryptasignals-phase1/releases)

> *"Every signal. Cryptographically proven."*

</div>

---

## What we build

Signal providers in crypto can manipulate their track records — delete losing signals, change entry points retroactively, show different signals to different groups.

**CryptaVeritas makes this mathematically impossible.**

Before a signal is published, its SHA-256 hash is committed. After reveal, anyone can verify the hash independently — in browser or CLI, no server trust required.

---

## Repositories

| Repository | Description | Access |
|------------|-------------|--------|
| [cryptaveritas-verify](https://github.com/cryptaveritas/cryptaveritas-verify) | Public hash verifier — browser + CLI | Public · GPL v3.0 |
| [roadmap](https://github.com/cryptaveritas/roadmap) | Public roadmap — all phases and progress | Public |
| [.github](https://github.com/cryptaveritas/.github) | Organization profile | Public |
| cryptasignals-phase1 | Full protocol core — TypeScript, SQLite, AES-256-GCM | Private |

---

## Project phases

| Phase | Name | Status |
|-------|------|--------|
| 1 | CryptaSignals MVP | ✅ Complete |
| 2 | Growth and monetization | 🔄 In progress |
| 3 | Infrastructure migration | 📋 Planned |
| 4 | Full CryptaVeritas protocol | 🔮 Future |

---

## Phase 1 highlights

- [x] Commit-Reveal crypto core (SHA-256 + domain prefix + salt)
- [x] AES-256-GCM encryption with random IV
- [x] SQLite WAL with graceful shutdown
- [x] Telegram bot — primary + backup
- [x] HTTP API: /health and /verify/:hash
- [x] Public browser verifier + CLI tool
- [x] 14/14 tests passing on Node.js 20 LTS
- [x] GitHub Pages deployment
- [x] Telegram channel: t.me/cryptaveritas
- [x] Release v0.1.0-pre published

---

## Open issues

| Issue | Repository |
|-------|-----------|
| [Improve public verification workflow](https://github.com/cryptaveritas/cryptasignals-phase1/issues/1) | cryptasignals-phase1 |
| [Public API documentation](https://github.com/cryptaveritas/cryptasignals-phase1/issues/2) | cryptasignals-phase1 |
| [Onchain verification audit trail](https://github.com/cryptaveritas/cryptasignals-phase1/issues/3) | cryptasignals-phase1 |

---

## How it works

```
1. COMMIT   Signal source publishes SHA-256 hash before signal is known
            cryptasignals:v1|signal|{data}|{salt}

2. REVEAL   After deadline: decrypt → verify hash → publish result
            Status: VERIFIED / INVALID_HASH / NO_SECRET

3. VERIFY   Anyone recomputes hash independently
            Browser: cryptaveritas.github.io/cryptaveritas-verify
            CLI:     node cli-verify.js <hash> <signal_json> <salt>
```

---

## Token — $CRYSIG (Solana)

| Tier | Access |
|------|--------|
| B2C — Private signals | Hold 1,000 $CRYSIG |
| B2B Lite — Basic API | Hold 10,000 $CRYSIG |
| B2B Pro — Extended API | Hold 50,000 $CRYSIG |
| Enterprise — White label | Official contract |

No fiat. No KYC. No contracts for B2C and B2B tiers.

---

## Resources

| Resource | Link |
|----------|------|
| Live verifier | [cryptaveritas.github.io/cryptaveritas-verify](https://cryptaveritas.github.io/cryptaveritas-verify) |
| Partner booklet | [cryptaveritas.github.io/cryptaveritas-verify/booklet.html](https://cryptaveritas.github.io/cryptaveritas-verify/booklet.html) |
| Public roadmap | [github.com/cryptaveritas/roadmap](https://github.com/cryptaveritas/roadmap) |
| Telegram channel | [t.me/cryptaveritas](https://t.me/cryptaveritas) |
| Release v0.1.0-pre | [github.com/cryptaveritas/cryptasignals-phase1/releases](https://github.com/cryptaveritas/cryptasignals-phase1/releases) |

---

## License

Core protocol: **GPL v3.0**
Public verifier: **GPL v3.0**
Enterprise SDK (future): Commercial license

---

<div align="center">

**CryptaVeritas** — *Don't trust the signal source. Verify the hash.*

[Verify](https://cryptaveritas.github.io/cryptaveritas-verify) · [Booklet](https://cryptaveritas.github.io/cryptaveritas-verify/booklet.html) · [Roadmap](https://github.com/cryptaveritas/roadmap) · [t.me/cryptaveritas](https://t.me/cryptaveritas)

*May 2026*

</div>
