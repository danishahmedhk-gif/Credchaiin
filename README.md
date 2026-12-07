# CredChain — Decentralized Student Document Issuance & Verification System

CredChain is a production-quality, full-stack Web3 application that issues and verifies tamper-proof academic credentials (Transfer Certificates, Migration Certificates, Provisional Degrees, Official Transcripts, Bonafide Certificates, Conduct Certificates, and Anti-Ragging Affidavits). 

Each document is stamped with a unique Document UUID and dynamic verification QR code, stored on **IPFS (Pinata)**, and anchored on the **Ethereum Sepolia** testnet blockchain.

> **Zero Web3 Friction:** Students and verifiers never manage wallets, seed phrases, gas, or private keys. The university institutional key is held server-side.

---

## 1. System Architecture

```
                                    +------------------------------+
                                    |       Browser Client         |
                                    | React + Vite + TailwindCSS   |
                                    | Local Web Crypto (SHA-256)   |
                                    +--------------+---------------+
                                                   |
                             REST API (JSON)       | Zero-Knowledge Local Hash
                                                   v
+--------------------------------------------------+--------------------------------------------------+
|                                    CredChain Backend (Node.js + Express)                            |
|                                                                                                     |
|  [Auth & RBAC]           [PDF Generation]         [Decentralized Storage]      [Web3 Live Engine]   |
|  JWT + bcrypt + TOTP     PDFKit + Dynamic QR      Pinata IPFS API Client       Ethers.js v6         |
+--------------------------+------------------------+----------------------------+--------------------+
                           |                                                     |
                           v                                                     v
                 [SQLite Off-Chain Index]                             [Ethereum Sepolia Testnet]
                 Users, Audit Logs, Links                             CredChainRegistry.sol
```

---

## 2. Directory Structure

```
credchain/
├── contracts/               # Hardhat Project & Smart Contracts
│   ├── contracts/
│   │   └── CredChainRegistry.sol  # Solidity ^0.8.20 Registry contract
│   ├── test/
│   │   └── CredChainRegistry.test.js # Comprehensive 13-test suite
│   ├── scripts/
│   │   └── deploy.js        # Hardhat deployment script to Sepolia
│   └── hardhat.config.js    # Sepolia & Amoy network configurations
│
├── server/                  # Backend REST API Server (Node.js + TypeScript)
│   ├── src/
│   │   ├── config.ts        # Typed configuration & credential validator
│   │   ├── index.ts         # Express server entry point
│   │   ├── db/
│   │   │   ├── index.ts     # SQLite schema & query methods
│   │   │   └── seed.ts      # Seed script for demo institutions & documents
│   │   ├── services/
│   │   │   ├── pdf.service.ts   # PDFKit generation with QR stamping
│   │   │   ├── web3.service.ts  # Ethers v6 contract interaction & verification
│   │   │   └── ipfs.service.ts  # Pinata IPFS pinning
│   │   ├── middleware/
│   │   │   └── auth.ts      # JWT session guards, rate limits, audit logs
│   │   └── routes/          # REST endpoints (auth, university, student, verify)
│   └── storage/pdfs/        # Authoritative stamped PDF files
│
├── client/                  # Frontend Web App (React + Vite + TailwindCSS)
│   ├── src/
│   │   ├── components/      # Navbar, Logo, Organic Waves, Demo Helper
│   │   ├── context/         # AuthContext
│   │   ├── lib/             # Axios client & Web Crypto SHA-256 hasher
│   │   └── pages/           # Portals: Login, Student Vault, University Console, Public Verify
│   └── tailwind.config.js   # Reference design tokens (Warm off-white, Forest Green, Sage)
│
├── scripts/
│   └── test-integrity.mjs   # Cryptographic forgery & integrity verification script
├── .env                     # Your environment configuration (git-ignored)
└── .env.example             # Template with placeholders
```

---

## 3. Seeded Demo Accounts & Credentials

The database comes pre-seeded with sample institutions, accounts, and authentic credentials:

| Role | Email / Identifier | Password | 2FA TOTP | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Super Admin** | `super@credchain.demo` | `Demo@1234` | — | Platform administrator |
| **University Admin** | `admin@dit.demo` | `Demo@1234` | `000000` | Demo Institute of Technology |
| **Registrar** | `registrar@dit.demo` | `Demo@1234` | `000000` | Authorized Document Issuer |
| **Student 1** | `student1@dit.demo` *(Roll: `21BCSE42`)* | `Demo@1234` | — | Rahul Sharma (Active TC) |
| **Student 2** | `student2@dit.demo` *(Roll: `21BCSE43`)* | `Demo@1234` | — | Priya Patel (Revoked Migration) |
| **Student 3** | `student3@dit.demo` *(Roll: `21BCSE44`)* | `Demo@1234` | — | Ananya Iyer (Provisional Degree) |
| **Verifier** | `hr@acme.demo` | `Demo@1234` | — | Acme Global HR Services |

*A dismissible **"Demo Credentials"** helper on the `/login` page lets you auto-fill any of these accounts in 1 click.*

---

## 4. Setup & Running Locally

### Step 1: Configure Environment Variables
Open the root `.env` file and populate your Sepolia and Pinata credentials:

```bash
# Blockchain & Web3 (Sepolia Testnet)
RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_ALCHEMY_KEY
ISSUER_PRIVATE_KEY=0xYOUR_TESTNET_PRIVATE_KEY
CONTRACT_ADDRESS=0xDEPLOYED_CONTRACT_ADDRESS   # (Populated automatically upon deploy)
CHAIN_ID=11155111
BLOCK_EXPLORER_URL=https://sepolia.etherscan.io

# IPFS Pinata
PINATA_JWT=your_pinata_jwt_token_here
PINATA_GATEWAY=https://gateway.pinata.cloud/ipfs

# Application & Auth
PORT=5000
APP_URL=http://localhost:5173
DATABASE_URL=file:./credchain.db
ENABLE_DEV_BYPASS=true
```

### Step 2: Test the Smart Contract Locally
Run the Hardhat test suite (13 comprehensive tests):
```powershell
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH
npm run test:contracts
```
All tests verify issuance, duplicate rejection, owner/issuer authorizations, and revocation mechanics.

### Step 3: Deploy Smart Contract to Sepolia
Once your `RPC_URL` and `ISSUER_PRIVATE_KEY` (with Sepolia testnet ETH for gas) are populated in `.env`:
```powershell
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH
npm run deploy:sepolia
```
*The deployment script automatically prints your contract address and writes `CONTRACT_ADDRESS` into your `.env` file.*

### Step 4: Run the Backend Server
In terminal 1:
```powershell
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH
npm run dev:server
```
Backend runs at `http://localhost:5000`. Health check: `http://localhost:5000/api/health`.

### Step 5: Run the Frontend Client
In terminal 2:
```powershell
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH
npm run dev:client
```
Client runs at `http://localhost:5173`.

---

## 5. End-to-End Demo Script

### Flow A: Issue an Official Academic Document
1. Visit `http://localhost:5173/login?role=university`.
2. Click **Registrar (2FA)** on the demo helper (logs in as `registrar@dit.demo`).
3. Click **Issue Document** from the sidebar.
4. **Step 1 (Select Student):** Choose `Rahul Sharma (21BCSE42)`.
5. **Step 2 (Details):** Select `Transfer Certificate`, verify conduct and leaving details.
6. **Step 3 (Preview):** Review the server-generated live PDF draft layout.
7. **Step 4 (Mint):** Confirm the legal checkbox and click **Issue Document Now**.
8. Observe the animated progress checklist as the PDF is generated, stamped with a dynamic QR code, hashed via SHA-256, pinned to IPFS, and anchored to Ethereum Sepolia.
9. Download the finalized PDF or copy the verification link.

---

### Flow B: Verify Document Integrity (Zero-Knowledge)
1. Open an incognito window and go to `http://localhost:5173/verify`.
2. Notice: **No login or wallet is required**.
3. Drag and drop the downloaded PDF (or `server/storage/pdfs/550e8400-e29b-41d4-a716-446655440001.pdf`).
4. The browser immediately computes the SHA-256 digest locally via the Web Crypto API.
5. In under 2 seconds, the screen displays a green **Authentic & Valid** result banner, showing:
   - Student name (masked for privacy)
   - Issuing university
   - IPFS CID with gateway link
   - Sepolia transaction hash and block number

---

### Flow C: The Forgery Test (Tamper Detection)
Run the automated byte-level tampering script:
```powershell
$env:PATH = "C:\Program Files\nodejs;" + $env:PATH
node scripts/test-integrity.mjs
```
1. Open any PDF editor or hex editor and change even **1 character or pixel** in the PDF.
2. Drop the modified PDF into `http://localhost:5173/verify`.
3. The SHA-256 hash completely diverges from the stamped record.
4. The system immediately displays a red **TAMPERED / Not Found** banner, proving the file has been altered since issuance.

---

### Flow D: On-Chain Revocation
1. Log in to the Registrar Portal at `http://localhost:5173/login?role=university`.
2. Go to **Issued Records**.
3. Locate a valid document and click **Revoke**.
4. Enter the reason: *"Disciplinary misconduct - academic sanction rescinded by Council"*.
5. Enter your registrar password and 2FA code (`000000`).
6. Click **Execute On-Chain Revoke**. The contract calls `revokeDocument(docId, reason)`.
7. Re-verify the PDF at `http://localhost:5173/verify`.
8. The verifier now displays an amber/red **Revoked by Issuing Authority** banner displaying the exact revocation timestamp and council reason, while the audit record remains immutable on-chain.

---

## 6. Security & Cryptographic Guarantees

- **No PII On-Chain:** Roll numbers are salted and hashed with `keccak256` before writing to the smart contract. Zero student names or private data are placed on the public blockchain.
- **Authoritative Stamping:** The QR code (`{APP_URL}/v/{uuid}`) and Document ID are embedded *before* computing the SHA-256 digest. Modifying the QR code invalidates the PDF hash.
- **Server-Side Signing:** University private keys reside strictly in server secrets and are never sent to the browser.
- **Account Protection:** 5-attempt rate limiting with 15-minute lockouts, httpOnly cookies, and strict CORS.
