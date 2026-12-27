# Cipmail Network

Cipmail is a single-file, browser-based Proof-of-Work (PoW) blockchain, P2P token transfer system, and decentralized-style messaging app inspired by minimalist hardware computing.

- **Live App:** [https://cipmail.netlify.app/](https://cipmail.netlify.app/)
- **Creator Node:** `Admin`

## Key Features

- **Single-File Architecture:** Built entirely inside a standalone `index.html` file with zero external frontend frameworks or build steps.
- **Multi-Core Browser Mining:** Uses native HTML5 Web Workers and the Web Crypto API (`crypto.subtle` SHA-256) with three CPU profiles (*Eco*, *Balanced*, and *Max*) to mine blocks and earn **CIP**.
- **Adaptive Network Difficulty:** Difficulty starts at 4 leading zeros (`0000`) and increases by +1 zero every 15 blocks. Every mined block seals pending mempool transactions and messages into the global ledger.
- **Zero-Fee P2P Transfers & Daily Mail Quota:**
  - Every registered node gets 5 free messages per day (with automatic daily reset).
  - Nodes can transfer **CIP** to any other node with 0 fees.
  - Extra message capacity can be unlocked on-demand at **0.1 CIP** per message.
- **Real-Time Leaderboards:** Live Top Miners and Top Donors rankings refreshed every 5 seconds.

## Security Architecture (RPC Shield)

Cipmail uses a zero-trust client model backed by PostgreSQL / Supabase:

- **Client-Side Salted Hashing:** Passphrases are hashed with SHA-256 (`microcoin_salt_v1_`) in the browser before being sent over the network. The `password` column is blocked from the public REST API (`REVOKE SELECT (password)`).
- **No Direct Table Writes:** Public `INSERT`, `UPDATE`, and `DELETE` permissions are revoked from anonymous API keys.
- **Server-Side RPC Verification:** Every critical operation—node registration (`register_node`), P2P transfers (`transfer_mmc`), mail dispatch (`send_mail_rpc`), quota purchases (`buy_quota_rpc`), and block submissions (`submit_block_rpc`)—runs inside `SECURITY DEFINER` PostgreSQL functions that check credentials, lock rows against race conditions (`FOR UPDATE`), and recompute SHA-256 hashes server-side before minting rewards.

## Quick Start

1. Open [https://cipmail.netlify.app/](https://cipmail.netlify.app/)
2. Enter a **Username** and **Passphrase** to create or access your cloud node from any device.
3. Choose a CPU thread mode and click **Start Miner** to earn **CIP**.
4. Click any registered node tag to auto-fill the recipient field and send a message or transfer **CIP**.

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, JavaScript (ES6+), Web Workers API, Web Crypto API (SHA-256)
- **Backend & Database:** Supabase (PostgreSQL, PostgREST, PL/pgSQL `SECURITY DEFINER` RPCs, `pgcrypto`)
- **Hosting:** Netlify
