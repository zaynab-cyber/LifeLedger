# LifeLedger
### A Blockchain-Based Organ Allocation and Transparency System

> Capstone — Blockchain Empowerment Project
> Zainab (22i-1557) · Sara (22i-2764)

LifeLedger is a decentralised application (DApp) that brings cryptographic
transparency to one of medicine's most consequential decisions: who receives
the next available organ. Every registration, every match, and every final
allocation is **signed**, **hashed**, and **committed to a custom blockchain**
that no single entity can rewrite.

---

## Table of contents

1. [Highlights](#highlights)
2. [Architecture](#architecture)
3. [Project structure](#project-structure)
4. [Quick start](#quick-start)
5. [Running the demo flow](#running-the-demo-flow)
6. [Testing](#testing)
7. [API reference](#api-reference)
8. [How the smart contract scores](#how-the-smart-contract-scores)
9. [How tamper-resistance works](#how-tamper-resistance-works)
10. [Decentralisation model](#decentralisation-model)
11. [Workload distribution](#workload-distribution)
12. [Technology stack](#technology-stack)

---

## Highlights

- **Custom blockchain from scratch** — SHA-256 hashing, Proof-of-Work mining,
  Merkle-tree transaction integrity, persistent JSON storage.
- **ECDSA signatures (SECP256k1)** — every hospital, regulator, and auditor
  has a keypair; every transaction is signed and verifiable offline.
- **Deterministic smart contract** — UNOS-inspired allocation scoring across
  HLA compatibility, medical urgency, waiting time, and age.
- **End-to-end transparency** — every allocation decision is anchored to a
  block; the full ranked candidate list is preserved on-chain.
- **Live tamper-detection** — re-derives every transaction ID from its body,
  recomputes every Merkle root, and verifies every block link.
- **100+ seed entries** — 50 donors, 60 patients, 18 allocations across 15
  mined blocks shipped with the project for instant demo.
- **27/27 passing tests** — pytest coverage of blockchain core, Merkle tree,
  wallet, smart contract, and end-to-end signed flows.
- **Editorial medical UI** — Fraunces serif + Inter + JetBrains Mono on a
  bone/teal palette; no generic AI-medical look.

---

## Architecture

```
┌─────────────────────────┐         ┌──────────────────────────┐
│   React + Vite Frontend │ ──────▶ │  Flask REST API (Python) │
│   (Vite dev or build)   │  /api   │   (backend/api/server)    │
└─────────────────────────┘         └──────────────┬───────────┘
                                                   │
                                ┌──────────────────┼──────────────────┐
                                │                  │                  │
                       ┌────────▼─────────┐ ┌──────▼───────┐ ┌────────▼────────┐
                       │  Blockchain Core │ │ Smart        │ │  Wallet Store   │
                       │  (SHA-256, PoW,  │ │ Contract     │ │  (ECDSA keys)   │
                       │   Merkle tree)   │ │ (allocator)  │ │                 │
                       └────────┬─────────┘ └──────────────┘ └─────────────────┘
                                │
                       ┌────────▼─────────┐
                       │  chain.json      │ (persistent storage)
                       │  state.json      │
                       │  wallets.json    │
                       └──────────────────┘
```

A more detailed SVG architecture diagram is available at `docs/architecture.svg`.

---

## Project structure

```
lifeledger/
├── backend/
│   ├── api/server.py            # Flask REST API
│   ├── blockchain/
│   │   ├── blockchain.py        # Block, Transaction, chain, validation
│   │   ├── smart_contract.py    # Allocation scoring + matching
│   │   └── wallet.py            # ECDSA keypair + signing
│   ├── data/                    # chain.json, state.json, wallets.json
│   ├── config.py                # paths, ports, difficulty
│   ├── seed.py                  # populates the chain with 100+ entries
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── pages/               # Home, Dashboard, Donors, Patients,
│   │   │                        # Allocations, Chain, Audit
│   │   ├── styles/global.css    # design system
│   │   ├── api.js               # REST client
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/favicon.svg
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── tests/
│   └── test_lifeledger.py       # 27 passing tests
├── docs/
│   ├── architecture.svg
│   └── LifeLedger_Report.docx   # 8000+ word academic report
└── README.md
```

---

## Quick start

### Prerequisites

- **Python 3.10+**
- **Node.js 18+**

### 1. Backend setup

```bash
cd lifeledger
pip install -r backend/requirements.txt
python -m backend.seed              # populates 100+ sample entries
python -m backend.api.server        # starts Flask on http://localhost:5000
```

You should see something like:

```
Donors registered:     50
Patients registered:   60
Allocations performed: 18
Blocks mined:          15
Total transactions:    146
Chain valid:           {'valid': True, 'blocks': 15}
```

### 2. Frontend setup (in a separate terminal)

```bash
cd lifeledger/frontend
npm install
npm run dev                         # starts Vite on http://localhost:5173
```

Open **http://localhost:5173** in your browser — the frontend proxies
`/api/*` to the backend automatically.

### 3. Production preview (optional)

```bash
cd lifeledger/frontend
npm run build
npm run preview -- --port 4173      # serves the production bundle
```

---

## Running the demo flow

1. **Open the dashboard** at `/dashboard` — see live KPIs (donors, patients,
   allocations, blocks).
2. **Register a new donor** at `/donors` → click "Register new donor".
   The transaction is signed by the hospital's wallet and committed.
3. **Allocate** the new donor → click "Allocate" beside any AVAILABLE donor.
   The smart contract scores all compatible patients; the regulator's wallet
   signs the MATCH and ALLOCATE transactions; a new block is mined immediately.
4. **Inspect the chain** at `/chain` → expand any block to see signed
   transactions, the Merkle root, the previous-block link, and the nonce.
5. **Run the audit** at `/audit` → click "Re-validate now" to walk every
   block. Then click "Tamper this block" with index `2` and watch the chain
   flip to `INVALID`.
6. **Restore the chain** → in the backend terminal, run
   `python -m backend.seed` again to reset.

---

## Testing

Run the full test suite from the project root:

```bash
python -m pytest tests/ -v
```

Expected output:

```
27 passed in 0.17s
```

Tests cover:

- **Blockchain core** (8 tests) — genesis block, mining, persistence,
  validation, link integrity, tamper detection.
- **Merkle tree** (4 tests) — empty/single roots, determinism, sensitivity.
- **Wallet** (5 tests) — keypair uniqueness, sign/verify, key/message
  rejection, persistence.
- **Smart contract** (8 tests) — blood compatibility (universal donor and
  recipient), HLA scoring, organ/blood mismatches, ranking, explanation.
- **End-to-end** (1 test) — signed transaction → mined → verified
  round-trip.
- **Wallet store persistence** (1 test).

---

## API reference

| Method | Path                          | Description                                          |
|--------|-------------------------------|------------------------------------------------------|
| GET    | `/api/health`                 | Liveness probe                                       |
| GET    | `/api/stats`                  | Chain stats + counts                                 |
| GET    | `/api/chain`                  | Full chain (all blocks)                              |
| GET    | `/api/transactions?type=…`    | Filterable transaction list                          |
| GET    | `/api/donors`                 | All donors                                           |
| GET    | `/api/patients`               | All patients                                         |
| GET    | `/api/allocations`            | Allocation log (joined with donor + patient)         |
| GET    | `/api/entities`               | All authorised entities + public keys                |
| GET    | `/api/validate`               | Walk the chain and verify integrity                  |
| GET    | `/api/peers`                  | List registered peer nodes                           |
| POST   | `/api/donors`                 | Register a donor (hospital signs)                    |
| POST   | `/api/patients`               | Register a patient (hospital signs)                  |
| POST   | `/api/allocate/<donor_id>`    | Run smart contract → MATCH + ALLOCATE → mine        |
| POST   | `/api/mine`                   | Mine pending transactions                            |
| POST   | `/api/explain`                | Per-component score breakdown for a donor↔patient pair |
| POST   | `/api/peers`                  | Register a peer node URL                             |
| POST   | `/api/tamper/<i>`             | **Demo:** mutate block `i` to prove tamper-detection |

---

## How the smart contract scores

The allocation score is deterministic and bounded between 0 and 100:

| Component        | Range  | Notes                                            |
|------------------|--------|--------------------------------------------------|
| HLA compatibility | 0–40   | Jaccard-style overlap, scaled                     |
| Medical urgency   | 0–30   | Clinician 1–10 input × 3                          |
| Waiting time      | 0–20   | Days waiting, capped at 1000, scaled              |
| Age compatibility | 0–10   | Tiered by absolute donor↔patient age delta        |

**Hard filters applied first:**

1. Organ type must match.
2. ABO blood type must be donor → patient compatible.

If either filter fails, the candidate is excluded entirely. Among the
remaining candidates, the highest score wins. Ties are broken by **earlier
listing time** (longer-waiting patient wins).

The full ranked candidate list (top 5) is committed to the `MATCH`
transaction so the rationale is permanently auditable.

---

## How tamper-resistance works

Validation walks the chain and, for each block, checks **four** invariants:

1. **Link integrity** — `block.previous_hash == prev_block.hash`.
2. **Proof-of-Work** — `block.hash` starts with `difficulty` zeros.
3. **Self-consistency** — recomputing `block.hash` from its body yields the
   stored hash.
4. **Transaction integrity** — for every transaction, re-derive its
   `tx_id` from `(tx_type, sender, payload, timestamp)`. If anyone has
   edited the payload after the fact, the recomputed ID will not match the
   stored one and validation fails immediately.

The Merkle root is also recomputed from the re-derived IDs and compared
against the stored root, providing a second line of defence.

---

## Decentralisation model

LifeLedger uses a **permissioned-but-distributed** model appropriate to a
healthcare context:

- **Hospitals** (6 in the seed): each holds an ECDSA keypair and signs
  donor and patient registrations originating at their facility.
- **Regulator** (Pakistan Transplantation Society in the seed): the only
  entity authorised to sign `MATCH` and `ALLOCATE` transactions. Acts as a
  trusted but not omnipotent coordinator — the regulator cannot rewrite
  history, only append to it.
- **Auditor**: a read-only verifier that any third party (media, court,
  patient advocacy) can run independently against the same chain.

A peer registry (`/api/peers`) lets independent nodes mirror the chain.
Future work: a gossip protocol and longest-chain consensus across
peer nodes.

---

## Workload distribution

| Member               | Responsibilities                                              |
|----------------------|---------------------------------------------------------------|
| **Zainab — 22i-1557** | Blockchain core (Block, Transaction, Merkle tree, PoW mining), wallet/ECDSA module, validation logic, test suite (blockchain + wallet sections), backend persistence layer, technical report sections 4–6. |
| **Sara — 22i-2764**  | Smart contract (allocator scoring, blood-compatibility matrix, ranking), Flask REST API, frontend UI (all 7 React routes + design system), seed data generator, tamper-test demo, technical report sections 1–3 and 7–8. |
| **Joint**            | System architecture, threat model, end-to-end testing, demo preparation, final report integration. |

---

## Technology stack

**Backend**

- Python 3.10+
- Flask 3 + Flask-CORS — REST API
- ecdsa (SECP256k1) — digital signatures
- pytest — testing
- hashlib (stdlib) — SHA-256

**Frontend**

- React 18 + React Router 6
- Vite 5 — build tooling and dev server
- Pure CSS — no Tailwind, no UI library, no runtime CSS-in-JS
- Google Fonts: Fraunces, Inter, JetBrains Mono

**Storage**

- JSON-on-disk (`chain.json`, `state.json`, `wallets.json`) — keeps the
  project completely free, dependency-free, and inspectable.

---

## Resetting the project

```bash
rm -rf backend/data/
python -m backend.seed
```

That regenerates the entire seed chain deterministically (the seed is
fixed at `1557` for reproducibility).

---

## License

Academic capstone project. All code is original.
