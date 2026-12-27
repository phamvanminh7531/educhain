<div align="center">

# ⛓️ EduChain — Blockchain Data Node

**Peer-to-Peer (P2P) Blockchain Network for Course Certificate Storage & Verification**

*Core Blockchain subsystem of the Graduation Thesis — Binh Duong University (06/2024)*

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-REST_Framework-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![Crypto](https://img.shields.io/badge/Crypto-SHA256_%7C_Merkle_%7C_RSA-4B5563?style=for-the-badge&logo=letsencrypt&logoColor=white)](https://pycryptodome.readthedocs.io/)
[![Consensus](https://img.shields.io/badge/Consensus-Proof_of_Work-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com/phamvanminh7531/educhain)
[![YouTube](https://img.shields.io/badge/Demo-YouTube_Playlist-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/playlist?list=PLUi2pKT-Pmgjt-DX94MTgwbrpVOYUtVYd)

<p>
  <strong>🌐 Language / Ngôn ngữ:</strong>
  <a href="./README.md">Tiếng Việt</a> | <strong>English</strong>
</p>

</div>

---

## 🔗 Project Ecosystem (3 Repositories)

| Repository | Role |
| --- | --- |
| **[`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system)** | Web portal for certificate management, RBAC, QR & Merkle Proof verification *(contains the thesis `Tl_DATN_PhamVanMinh_19050026.docx` & slides)* |
| **[`educhain`](https://github.com/phamvanminh7531/educhain)** *(this repo)* | P2P Blockchain Data Node storing the JSON ledger, validating transactions/blocks, computing Merkle Trees, and mining via Proof of Work (PoW) |
| **[`teacher-app`](https://github.com/phamvanminh7531/teacher-app)** | Mobile app for teachers to manage their RSA private key and scan QR codes to sign certificates |

---

## 🎬 Video Demos & Deployment Guides

> 📺 **Full Playlist:** [E-Certificate Verification System Based on Blockchain Technology](https://www.youtube.com/playlist?list=PLUi2pKT-Pmgjt-DX94MTgwbrpVOYUtVYd)

| Local Deployment (17:18) | Azure Cloud Deployment (55:40) | Full System Demo (8:54) |
| :---: | :---: | :---: |
| [![Local Deployment](https://img.youtube.com/vi/_leUcaSIrGs/hqdefault.jpg)](https://www.youtube.com/watch?v=_leUcaSIrGs) | [![Azure Deployment](https://img.youtube.com/vi/mwonSpaGzF8/hqdefault.jpg)](https://www.youtube.com/watch?v=mwonSpaGzF8) | [![System Demo](https://img.youtube.com/vi/EFrTvl-E9Jk/hqdefault.jpg)](https://www.youtube.com/watch?v=EFrTvl-E9Jk) |
| [Watch on YouTube →](https://www.youtube.com/watch?v=_leUcaSIrGs) | [Watch on YouTube →](https://www.youtube.com/watch?v=mwonSpaGzF8) | [Watch on YouTube →](https://www.youtube.com/watch?v=EFrTvl-E9Jk) |

---

## 📖 Overview & Data Node Architecture

**EduChain** is a custom Blockchain network implemented in Python to guarantee data integrity, transparency, and tamper resistance for course certificates managed by [`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system).

<div align="center">
  <img src="docs/images/system-architecture.png" alt="System architecture" width="85%" />
  <p><em>Detailed architecture of the Blockchain Data Node and how it connects to the certificate web system</em></p>
</div>

Each Data Node consists of 4 core components:
- **Memory Pool (`memory/`):** JSON files persisting the ledger (`blockchain.json`), known peer addresses (`know_nodes.json`), pending transactions (`mempool.json`), and mining difficulty config (`target_hash_config.json`).
- **Encrypt Module (`core/merkle_tree.py`, `core/utils.py`):** `SHA-256` hashing, `txid` generation, **Merkle Tree** construction (duplicates the last leaf when the leaf count is odd), and **Merkle Proof** computation.
- **Validation Module (`core/transaction_validation.py`, `core/block_validation.py`):** Two-step verification for both transactions and blocks before storing and broadcasting to peers.
- **Mining Module (`core/new_block_creation.py`, `miner.py`):** **Proof of Work (PoW)** block mining with automatic `target_hash` retargeting.

---

## 🧱 Data Structures

### 1. Transaction (Certificate Record)

| Field | Description |
| --- | --- |
| `txid` | `SHA-256` hash computed from `data` and `timestamp` |
| `timestamp` | Unix timestamp when the transaction was created |
| `data` | Certificate payload: `cert_id`, `cert_name`, `student_code`, `student_name`, `teacher_code`, `teacher_name`, `type`, `mark`, `signature` (RSA digital signature), `public_key` (teacher's public key) |

### 2. Block Structure

<div align="center">
  <img src="docs/images/block-structure.png" alt="Block structure and Merkle root" width="80%" />
</div>

| Section | Field | Description |
| --- | --- | --- |
| **Block Header** | `height` | Sequential block index in the ledger (Genesis block has `height = 0`) |
| | `previous_block_hash` | Hash linking to the preceding block |
| | `merkle_root` | Root hash of the Merkle Tree covering all `transactions` in the block |
| | `timestamp` | Block creation timestamp |
| | `noonce` | Integer incremented while searching for a valid PoW hash |
| | `difficulty` | Mining difficulty value |
| | `hash` | Valid block hash after PoW succeeds |
| **Block Body** | `transactions` | List of verified certificate transactions |

---

## ⚙️ Validation & Consensus Mechanism

| Transaction Validation (2 Steps) | Block Validation (2 Steps) | Proof of Work Mining |
| :---: | :---: | :---: |
| <img src="docs/images/tx-validation-flow.png" alt="Transaction validation flow" /> | <img src="docs/images/block-validation-flow.png" alt="Block validation flow" /> | <img src="docs/images/pow-mining-flow.png" alt="Proof of Work mining flow" /> |
| 1. Verify RSA digital signature<br/>2. Verify `txid` hash integrity | 1. Verify block `hash` meets PoW target<br/>2. Re-validate every included `transaction` | Increment `noonce` until `int(hash, 16) < target_hash` |

### Dynamic Target Hash Adjustment (`memory/target_hash_config.json`)
```json
{
  "len_of_block_recal": 5,
  "time": 3,
  "max_target": "0x382fc7d0000000000000000000000000000000000000000000000000000",
  "current_target": "0x382fc7d0000000000000000000000000000000000000000000000000000"
}
```
- `len_of_block_recal`: Recalculate `target_hash` every **5 blocks**.
- `time`: Target average mining time of **3 minutes/block**.
- `max_target`: Upper bound for the target hash value.

### Tamper-Detection Test Result
When an attacker alters a student's grade and submits the tampered transaction to `/node/transaction/`, the Data Node detects the invalid RSA signature and immediately rejects it (`406 Not Acceptable`):

<div align="center">
  <img src="docs/images/demo-reject-tampered-tx.png" alt="Tampered transaction rejected" width="80%" />
</div>

---

## 🔌 REST API Endpoints (`/node/`)

| Method | Endpoint | Description |
| :-: | --- | --- |
| `POST` | `/node/transaction/` | Receive, validate (2 steps), store in `mempool.json`, and broadcast a transaction to peer nodes |
| `POST` | `/node/block/` | Receive and validate a mined block, append to `blockchain.json`, clear mined txs from `mempool`, and broadcast |
| `POST` | `/node/new-node-advertisement/` | Register a new peer node's `hostname` in the network |
| `GET` | `/node/known-node-request/` | Return known peer node addresses for P2P discovery |
| `GET` | `/node/get-blockchain/` | Return the full Blockchain ledger |
| `GET` | `/node/get-pool/` | Inspect pending transactions in `mempool.json` |
| `GET` | `/node/get-user-txids/<user_code>/` | List certificate `txid`s belonging to a student |
| `GET` | `/node/get-transaction/<txid>/` | Retrieve transaction details and Merkle verification data |
| `GET` | `/node/reset/` | Reset ledger to the Genesis block *(testing only)* |

---

## ☁️ Azure Cloud Deployment

Three peer nodes (`node-0`, `node-1`, `node-2`) were deployed on Linux Azure Virtual Machines using **Apache2 + `mod_wsgi`** with the background mining loop `nohup python miner.py &` (see [`apache_eploy_note`](./apache_eploy_note) for deployment commands).

<div align="center">
  <img src="docs/images/azure-nodes-infra.png" alt="Three-node Azure infrastructure" width="75%" />
</div>

---

## 📁 Project Structure

```text
educhain/
├── core/
│   ├── block.py                  # Block & Blockchain models
│   ├── block_validation.py       # Block validation & broadcasting
│   ├── io_blockchain.py          # Read/write blockchain.json
│   ├── io_known_nodes.py         # Read/write peer node list
│   ├── io_mem_pool.py            # Read/write mempool.json
│   ├── io_target_hash.py         # Target hash management & retargeting
│   ├── merkle_tree.py            # Merkle Tree & Merkle Proof implementation
│   ├── network.py                # P2P join & synchronization logic
│   ├── new_block_creation.py     # Proof of Work block mining
│   ├── node.py                   # HTTP client for peer communication
│   ├── transaction.py            # Transaction model
│   ├── transaction_validation.py # RSA signature & TXID validation
│   └── utils.py                  # SHA-256 & crypto helpers
├── educhain/                     # Django project configuration (settings, urls, wsgi)
├── memory/                       # JSON storage & node hostname configuration
├── node/                         # Data Node REST API views & routes
├── docs/images/                  # Technical diagrams & test evidence from the thesis
├── miner.py                      # Background PoW mining worker
├── apache_eploy_note             # Apache2 + mod_wsgi setup notes for Azure VMs
├── requirements.txt
└── test_*.ipynb                  # Experiment notebooks (block, mining, network, RSA)
```

---

## 🚀 Local Setup

### 1. Install Dependencies

```bash
git clone https://github.com/phamvanminh7531/educhain.git
cd educhain

python -m venv venv
# Windows: venv\Scripts\activate
# macOS / Linux: source venv/bin/activate

pip install -r requirements.txt
```

### 2. Configure Node Addresses (`memory/memory_path.py`)

```python
E_CERT_SYS_HOSTNAME = '127.0.0.1:8000'
MY_HOSTNAME = '127.0.0.1:8001'              # Current node address
FIRST_KNOW_NODE_HOSTNAME = '127.0.0.1:8001' # Bootstrap node (node-0)
```

*(To test multi-node P2P locally, clone this folder into additional ports such as `8002` and `8003`, update each `MY_HOSTNAME`, and keep `FIRST_KNOW_NODE_HOSTNAME` pointing to `127.0.0.1:8001`.)*

### 3. Run the API Server & Miner

Open **2 separate terminals**:

```bash
# Terminal 1: Start the Data Node API server
python manage.py runserver 0.0.0.0:8001

# Terminal 2: Start the Proof of Work miner
python miner.py
```

---

<div align="center">
  Made with ❤️ by <strong>Pham Van Minh</strong> — Binh Duong University (2024)
</div>
