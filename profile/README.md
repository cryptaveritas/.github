<div align="center">

<img src="https://cryptaveritas.github.io/cryptaveritas-verify/logo.png" width="80" alt="CryptaVeritas" />

# CryptaVeritas

**Cryptographic verification protocol for trading signals.**
Every signal is hash-committed before reveal — verify it yourself.

[![Telegram](https://img.shields.io/badge/Telegram-t.me%2Fcryptaveritas-blue?logo=telegram)](https://t.me/cryptaveritas)
[![Verifier](https://img.shields.io/badge/Live-Verifier-cyan)](https://cryptaveritas.github.io/cryptaveritas-verify)
[![License](https://img.shields.io/badge/License-GPL%20v3-blue)](https://www.gnu.org/licenses/gpl-3.0)
[![Tests](https://img.shields.io/badge/Tests-14%2F14-brightgreen)]()

> *"Every signal. Cryptographically proven."*

</div>

---

## What we build

Signal providers in crypto can manipulate their track records — delete losing signals, change entry points retroactively, show different signals to different groups.

**CryptaVeritas makes this mathematically impossible.**

Before a signal is published, its SHA-256 hash is committed on-chain. After reveal, anyone can verify the hash independently — in browser or CLI, no server trust required.

---

## Project phases

```
Phase 1 — CryptaSignals MVP          ████████████████████  COMPLETE
Phase 2 — Growth and monetization    ░░░░░░░░░░░░░░░░░░░░  IN PROGRESS
Phase 3 — Infrastructure migration   ░░░░░░░░░░░░░░░░░░░░  PLANNED
Phase 4 — Full CryptaVeritas protocol ░░░░░░░░░░░░░░░░░░░░  PLANNED
```

### ✅ Phase 1 — CryptaSignals MVP (May 2026)

| Component | Status |
|-----------|--------|
| Commit-Reveal crypto core | ✅ Complete |
| AES-256-GCM encryption | ✅ Complete |
| SQLite WAL database | ✅ Complete |
| Telegram bot (primary + backup) | ✅ Complete |
| HTTP API (/health, /verify/:hash) | ✅ Complete |
| Public browser verifier | ✅ Complete |
| CLI verifier | ✅ Complete |
| Test suite (14/14 passing) | ✅ Complete |
| GitHub Pages deployment | ✅ Complete |
| Telegram channel | ✅ Live |

### 🔄 Phase 2 — Growth and Monetization (Weeks 3-8)

| Component | Status |
|-----------|--------|
| Token-gated access ($CRYSIG) | 🔄 In progress |
| B2B Lite API (hold 10,000 $CRYSIG) | 🔜 Planned |
| B2B Pro API (hold 50,000 $CRYSIG) | 🔜 Planned |
| Enterprise contracts | 🔜 Planned |
| Drip Reveal | 🔜 Planned |
| Multi-oracle (Birdeye + Pyth) | 🔜 Planned |
| OTC pre-launch sales (Squads v4) | 🔜 Planned |
| Legal entity registration (trigger) | 🔜 On trigger |

### 📋 Phase 3 — Infrastructure Migration (Months 3-6)

| Component | Status |
|-----------|--------|
| Onchain pre-commit hashes (Solana) | 📋 Planned |
| Agent reputation ERC-8004 (Base) | 📋 Planned |
| Staking contract for B2B Lite | 📋 Planned |
| Verified signal source marketplace | 📋 Planned |
| Soulbound NFTs | 📋 Planned |
| TradingView Pine Script plugin | 📋 Planned |
| KMS/HSM for key management | 📋 Planned |

### 🔮 Phase 4 — Full CryptaVeritas Protocol (Months 6-12+)

| Component | Status |
|-----------|--------|
| ZK proofs (Noir + zkVerify) | 🔮 Future |
| Decentralized validators + slashing | 🔮 Future |
| Onchain credit scoring for AI agents | 🔮 Future |
| DeFAI protocol partnerships | 🔮 Future |
| International trademark | 🔮 Future |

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

No fiat payments. No KYC. No contracts for B2C and B2B tiers.
Access is gated purely by token holdings, verified offchain via Helius RPC.

---

## Repositories

| Repository | Description | Access |
|------------|-------------|--------|
| [cryptaveritas-verify](https://github.com/cryptaveritas/cryptaveritas-verify) | Public hash verifier | Public — GPL v3.0 |
| cryptasignals-phase1 | Full protocol core | Private |

---

## Resources

| Resource | Link |
|----------|------|
| Live verifier | [cryptaveritas.github.io/cryptaveritas-verify](https://cryptaveritas.github.io/cryptaveritas-verify) |
| Partner booklet | [cryptaveritas.github.io/cryptaveritas-verify/booklet.html](https://cryptaveritas.github.io/cryptaveritas-verify/booklet.html) |
| Telegram channel | [t.me/cryptaveritas](https://t.me/cryptaveritas) |

---

## Security

10 attack vectors closed in Phase 1: replay attacks, timing attacks, IV reuse, prompt injection, Time-Jacking, SQLITE_BUSY, WAL data loss, key memory leak, overlapping worker runs, DoS via nesting.

---

## License

Core protocol: **GPL v3.0**
Public verifier: **GPL v3.0**
Enterprise SDK (future): Commercial license

---

<div align="center">

**CryptaVeritas** — *Don't trust the signal source. Verify the hash.*

[Verify a signal](https://cryptaveritas.github.io/cryptaveritas-verify) · [Partner booklet](https://cryptaveritas.github.io/cryptaveritas-verify/booklet.html) · [t.me/cryptaveritas](https://t.me/cryptaveritas)

*May 2026*

</div>
