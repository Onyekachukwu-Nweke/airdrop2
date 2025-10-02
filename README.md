# Turbin3 Q4 Rust Pre-Req Test

This project contains a set of Rust tests and utilities for working with Solana devnet wallets, airdrops, and transactions. The tests serve as both requirements and examples for interacting with Solana using Rust. Below is a comprehensive guide based on the test suite in `src/lib.rs`.

---

## Table of Contents
- [Turbin3 Q4 Rust Pre-Req Test](#turbin3-q4-rust-pre-req-test)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Prerequisites](#prerequisites)
  - [Setup](#setup)
  - [Test Descriptions](#test-descriptions)
    - [1. Keypair Generation (`keygen`)](#1-keypair-generation-keygen)
    - [2. Claim Airdrop (`claim_airdrop`)](#2-claim-airdrop-claim_airdrop)
    - [3. Transfer SOL (`transfer_sol`)](#3-transfer-sol-transfer_sol)
    - [4. Transfer All SOL (`transfer_all_sol`)](#4-transfer-all-sol-transfer_all_sol)
    - [5. Enroll (`enroll`)](#5-enroll-enroll)
    - [6. Base58 to Wallet (`base58_to_wallet`)](#6-base58-to-wallet-base58_to_wallet)
    - [7. Wallet to Base58 (`wallet_to_base58`)](#7-wallet-to-base58-wallet_to_base58)
  - [References](#references)

---

## Overview
This suite demonstrates how to:
- Generate and manage Solana keypairs
- Request devnet airdrops
- Transfer SOL between wallets
- Interact with custom Solana programs
- Convert wallet formats between Base58 and JSON

## Prerequisites
- Rust toolchain (https://rustup.rs/)
- Solana CLI tools (https://docs.solana.com/cli/install-solana-cli-tools)
- Internet connection (for devnet interaction)

## Setup
1. Clone the repository and navigate to the project directory.
2. Ensure you have the following files ready:
   - `dev-wallet.json`: Your Solana devnet keypair (can be generated via the `keygen` test).
   - `turbin3-dev-wallet.json`: Used for the `enroll` test.
3. Run a specific test:
   ```bash
   cargo test <test_name> -- --show-output
   ```

## Test Descriptions

### 1. Keypair Generation (`keygen`)
- **Purpose:** Generates a new Solana keypair and prints the public key and private key bytes.
- **How to Use:**
  - Run the test or copy the logic to generate a new wallet.
  - Save the private key bytes to a JSON file (e.g., `dev-wallet.json`).

### 2. Claim Airdrop (`claim_airdrop`)
- **Purpose:** Requests 2 SOL from the Solana devnet faucet for the wallet in `dev-wallet.json`.
- **How to Use:**
  - Ensure `dev-wallet.json` exists.
  - Run the test to receive 2 SOL.
  - Success/failure and transaction link will be printed.

### 3. Transfer SOL (`transfer_sol`)
- **Purpose:** Signs and sends a transaction transferring 0.001 SOL to a specified public key.
- **How to Use:**
  - Ensure `dev-wallet.json` has sufficient balance.
  - Edit the recipient public key if needed.
  - Run the test to transfer SOL and print the transaction link.

### 4. Transfer All SOL (`transfer_all_sol`)
- **Purpose:** Transfers all SOL (minus transaction fee) from your wallet to another address.
- **How to Use:**
  - Ensure `dev-wallet.json` has a balance.
  - Edit the recipient public key if needed.
  - Run the test to transfer all funds and print the transaction link.

### 5. Enroll (`enroll`)
- **Purpose:** Calls a custom Solana program (Turbin3 Pre-Req) to enroll your wallet, minting a token/NFT as proof.
- **How to Use:**
  - Ensure `turbin3-dev-wallet.json` exists.
  - Run the test to enroll and print the transaction link.
  - Requires specific program IDs and collection addresses (already set in the test).

### 6. Base58 to Wallet (`base58_to_wallet`)
- **Purpose:** Converts a Base58-encoded private key string to a JSON byte array wallet format.
- **How to Use:**
  - Input your Base58 string when prompted.
  - The JSON byte array is printed (save as a `.json` file for use as a Solana wallet).

### 7. Wallet to Base58 (`wallet_to_base58`)
- **Purpose:** Converts a JSON byte array wallet (private key) to a Base58-encoded string.
- **How to Use:**
  - Input your wallet's JSON byte array when prompted.
  - The Base58 string is printed.

## References
- [Solana Devnet Explorer](https://explorer.solana.com?cluster=devnet)
- [Solana Docs](https://docs.solana.com/)
- [bs58 Rust crate](https://docs.rs/bs58/)
- [Solana Rust SDK](https://docs.rs/solana-sdk/)

---

**Note:**
- All transaction links printed in the tests are for Devnet.
- Always keep your private keys secure and never share them publicly.
- For any issues, check the error messages printed by the tests for troubleshooting.
