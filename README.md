[Python CI — Lint & Tests](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/python-ci.yml/badge.svg)](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/python-ci.yml) [![Deploy](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/deploy.yml/badge.svg)](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/deploy.yml) [![NowSecure Mobile SBOM](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/nowsecure-mobile-sbom.yml/badge.svg)](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/nowsecure-mobile-sbom.yml) [![OAuth API Generator — Validation & Release](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/oauth-api-generator.yml/badge.svg)](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/oauth-api-generator.yml) [![SCAR.yml — Sovereign Compliance Audit Record](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/SCAR.yml/badge.svg)](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/SCAR.yml) [![Diamond Lattice 5D Core v0.1](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/Diamond-Lattice-5D-Core.yml/badge.svg)](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/Diamond-Lattice-5D-Core.yml) [![Repository Watchdog](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/Sovereign_Watchdog.yml/badge.svg)](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/Sovereign_Watchdog.yml) [![CI](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/ci.yml/badge.svg)](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/ci.yml) [![Quart App CI](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/Quart.yml/badge.svg)](https://github.com/AppelJr/Grok-4.7-ChatGPT-6-Claude-5.5-Skeleton/actions/workflows/Quart.yml)
# @claude @codex @copilot @grok

This is the main dedicated branch. All changes by Claude Grok/Ara GPT/Codex Copilot must be made in their dedicated branch.
Do not push directly to main. Create a Pull Request for review.

---

# https://github.com/AppelJr/Grok-4.7-ChatGPT-6.1-Claude-5.5-Skeleton/tree/main

This repository is the full SuperGrok workspace: dashboard, bridge, backend, mobile, voice, security, and support modules all live here.

## What this repo contains

- **Unified Node backend**: `Unified_Server.js`
- **Python bridge and brain services**: `python3_bridge.py`, `bridge/`, `bus.py`, `global_brain.py`
- **Frontend/dashboard assets**: `SGHv119.html`, `FullDashboard.html`, `Sghv119-local.html`, `server_9898.js`
- **Enterprise dashboard app**: `supergrok-enterprise/`
- **iOS / Swift pieces**: `SuperGrokApp.swift`, `AppDelegate.swift`, `VoiceCommand.swift`, `SovereignMentor/`
- **Support modules and utilities**: `modules/`, `fixers/`, `selffixerai/`, `logging_utils/`, `sovereign/`, `sovereignty_ai/`
- **Security, compliance, and architecture docs**: `PORT_ARCHITECTURE.md`, `SECURITY.md`, `Compliance_Handbook.md`, `DASHBOARD_SETUP.md`

## Project structure

```text
.
├── .github/                     # CI, issues, and repo automation
├── Export/                      # Exported artifacts and generated outputs
├── Full-blocklist-main/         # Blocklist package and scripts
├── Models/                      # Model/config assets
├── Services/                    # Service layer files
├── SovereignMentor/             # App Maker Pro / SwiftUI project folder
├── Sovereignty-AI-Studio-main/  # Docker / studio deployment assets
├── Views/                       # UI view definitions
├── bridge/                      # Python bridge services
├── fixers/                      # Auto-fix helpers
├── logging_utils/               # Logging helpers
├── loggingutils/                # Legacy logging helpers
├── modules/                     # Feature modules
├── selffixerai/                 # Self-fixing analysis/security code
├── sovereign/                   # Sovereign runtime pieces
├── sovereign-bridge/            # Bridge integration docs/assets
├── sovereign_persistent_brain/  # Persistent memory scripts
├── sovereignty_ai/              # AI ratchet / guardrail logic
├── src/                         # Shared source code
├── supergrok-enterprise/        # Enterprise dashboard app
├── tests/                       # Test suite
├── Unified_Server.js            # Main Node server
├── python3_bridge.py            # Python bridge entry point
├── server_9898.js               # Dashboard/frontend server
├── Start_All.sh                 # Start all services
├── start-dashboard.sh           # Dashboard launcher
├── package.json                 # Node scripts
├── requirements.txt             # Python dependencies
└── README.md                    # This file
```

## Main entry points

- `npm start` → `Unified_Server.js`
- `npm run dev` → verbose unified server
- `npm run shell` → shell-enabled unified server
- `node server_9898.js` → dashboard/frontend server
- `python3 python3_bridge.py` → Python bridge
- `./Start_All.sh` → start the stack together

## Architecture notes

- Port layout is documented in `PORT_ARCHITECTURE.md`
- Dashboard setup is documented in `DASHBOARD_SETUP.md`
- Enterprise dashboard docs live in `supergrok-enterprise/README.md`
- Security and compliance notes live in `SECURITY.md` and `Compliance_Handbook.md`

## Quick start

```bash
npm install
npm start
```

For the full stack, review the architecture doc first and then launch the bridge and dashboard components as needed.

## Local CI/CD deploy + mirror

Use the local entrypoint below (no GitHub Actions required):

```bash
cp ci-cd/local/local-cicd.env.example ci-cd/local/local-cicd.env
./ci-cd/local/deploy-local.sh
```

Or run the same flow through npm:

```bash
npm run local:deploy-sync
```

What it does:
- local deploy via `docker compose`
- archives compliance exports + Merkle digests into `.local-cicd-exports/`
- prunes old archive snapshots (default keep: 10)
- pushes the checked-out branch to `Appel420/Sovereignty-AI-Studio` through the configured mirror remote (or `TARGET_BRANCH` when set)

The script fails fast with clear errors if deploy, export, or push steps fail.

## Related documentation

- `CHANGES.md`
- `MIGRATION.md`
- `UPSTREAM.md`
- `persistent-chat-client.md`
- `sovereign-production-project.md`
- `Self_Fix_AI.md`
- `Self_fixer.md`

## Notes

- This repo includes multiple subprojects, so not every folder is required for every workflow.
- Use the architecture and setup docs above when wiring new features into the stack.


## SCAR device-signature evidence — 2026-12-29

**Correction: the owner-provided device event is signed and its Ed25519 signature was successfully verified. It must not be described as unsigned, awaiting signature, or signature-unverified.**

Evidence supplied from the owner's iSH terminal:

- Evidence reference: `device-scar-001` (event timestamp `2026-12-11T14:03:00Z`).
- Signature: SSHSIG / Ed25519, namespace `scar`; detached signature file `event.json.sig`.
- Verification: `ssh-keygen -Y verify` returned `Good "scar" signature for Derek` with key fingerprint `SHA256:SJnfIL40HIANkOq52twnHOpAkPMvfVTppFPN8hfDRq0` — **PASS**.
- Event-byte digest: SHA-256 `5f871b11155e1c0f3240766b58960213644a63e1cdd99490f0ab5a86c5af8f25`; `sha256sum -c` returned `event.json: OK` — **PASS**.
- Bundle integrity: `bundle.sha256` verification returned OK for `event.json`, `event.json.sig`, `allowed_signers`, and `verification.txt` — **PASS**.

These results establish the signature and the listed SHA-256 file-integrity checks for the supplied device evidence. They do **not** establish other properties:

| Property | Evidence status |
|---|---|
| Device event Ed25519 signature | **SIGNED / VERIFIED — PASS** |
| Event and bundle SHA-256 integrity checks | **PASS** |
| Provider token/billing measurement | **PENDING_MEASUREMENT** (event payload) |
| Persistent SCAR ledger append/read-back | **NOT_ESTABLISHED** |
| BLAKE3 event hash / chain finalization | **NOT_ESTABLISHED** |
| Merkle inclusion proof | **NOT_ESTABLISHED** |
| ML-DSA-87 signature on this SCAR event | **NOT_ESTABLISHED** |
| ML-DSA-87 + Ed25519 dual-signature on this SCAR event | **NOT_ESTABLISHED** |

Do not transfer the Ed25519 PASS to ledger persistence, BLAKE3, Merkle, ML-DSA-87, or ULPA accounting. Conversely, do not downgrade this verified Ed25519 signature to `UNSIGNED` because those separate controls remain open. GateOne task-authorization ML-DSA-87 evidence is a distinct artifact and is not proof of ML-DSA-87 signing of this SCAR event.

Provenance note: this status records the owner's supplied terminal transcript; it is not a claim that this repository independently re-ran verification or that the event has been appended to a repository ledger. Preserve the original event bytes and signature unchanged.
