# Interface Blockchain Network (IBN) - Codebase Documentation

## Overview
The Interface Blockchain Network (IBN) is a prototype middleware API built with Flask. It operates as an intermediary interface bridging client applications (such as a Flutter-based Android application) and the Matic Blockchain, communicating via the [Moibit API](https://www.moibit.io/). It facilitates creating temporary transaction records, submitting and accepting bids, encrypting confirmation handshakes using RSA cryptography, and finally appending verified completion hashes permanently onto a decentralized ledger on Matic.

---

## File By File Analysis

### 1. `server.py`
This is the core execution file of the project. It runs a Flask HTTP Web Server tracking volatile states across transactions.

**State Management (In-Memory Transit Storage):**
- `active_transactions`: Dictionary to track newly created, pending transactions.
- `accepted_transactions`: Dictionary to move transactions after a specific bid is accepted.
- `completed_transactions`: Dictionary for verified transactions meant to be pushed permanently to the blockchain.

**Main API Endpoints (`Base: shagun/api/v1`):**
- `GET /key_gen`: Generates and issues a random set of RSA Private and Public Keys encoded in `base58`.
- `POST /transaction`: Creates a new active transaction initialized by a customer.
- `POST /bid`: Adds a new bid placed by a bidder into an existing transaction tracking sequence.
- `POST /accept`: Accepts a specific bid on a transaction, removing everything else and appending to `accepted_transactions`.
- `GET /verify`: Generates verification handshakes by securely encrypting a common 128-char message string against both the customer’s and bidder’s public keys. It issues those encrypted hashes separately.
- `GET /verification`: Validates whether the decrypted handshake messages from both the customer and bidder match the original source hash. If verified, it signs it as a `completed_transaction` and invokes an interaction to push this to the Moibit file ledger.
- `GET /matic_chain`: Checks the size limits/stored data on the connected Moibit API.

---

### 2. `matic_blockchain_interface.py`
Handles external networking specifically routing HTTP requests connecting the API server to the Moibit API (`https://kfs2.moibit.io`), establishing decentralized file hosting.

**Key Functions:**
- `check_connection_status()`: Validates general networking.
- `get_used_storage()`: Returns details corresponding to consumed/allotted 2 GB storage decentralization limits mapped to Matic.
- `write_to_moibit(message, flush)`: Securely sends an authenticated HTTPS request appending a formatted message string inside the persistent `matic_transaction_ledger` document stored remotely.
- `read_data_moibit()`: Queries the entire remote document ledger and decodes the JSON response string.
- `matic_push(completed_transactions, transactionID)`: Formats a finalized transaction into a secure stringified structure integrating attributes like: `Customer ID`, `Transaction Checksum`, `Bidder ID`, and Unix Timestamps before utilizing `write_to_moibit()` to permanently commit it.

---

### 3. `vendor.py`
Contains modular utility helpers facilitating cryptographic hashings and decoding conversions used heavily by `server.py`.

**Key Utilities:**
- `create_transaction_id(size)`: Generates a pseudo-random alphanumeric string of variable sizes (default 64) acting as an internal unique ID.
- `public_key_decoder(x)`: Implements [PyTezos] `pe.base58.b58decode(...)` and parses `pem` layout decoding logic mapping to a native RSA key capable of encryption.
- `sha256_hash_string_encoding_based(x)`: Wraps standard `hashlib` to digest a UTF-8 text literal into a standard `hexdigest` signature.
- `pycrypto_rsa(size)`: Auxiliary debugging implementation of RSA generation using `pycryptodome`.

---

### 4. Requirements & `README.md`
- **`README.md`**: Contextually describes that this API belongs partially to the SHAGUN project ecosystem highlighting core contributors and simple structures.
- **`requirements.txt`**: Standard python package manifests listing fundamental dependencies including `Flask`, `cryptography`, `base58`, `pytezos` and variants spanning 27 modules.
