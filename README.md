<div align="center">

# ⛓️ EduChain — Blockchain Data Node

**Mạng Blockchain ngang hàng (P2P) lưu trữ và xác thực chứng chỉ môn học**

*Thành phần lõi Blockchain của Đồ án tốt nghiệp — Trường Đại học Bình Dương (06/2024)*

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-REST_Framework-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![Crypto](https://img.shields.io/badge/Crypto-SHA256_%7C_Merkle_%7C_RSA-4B5563?style=for-the-badge&logo=letsencrypt&logoColor=white)](https://pycryptodome.readthedocs.io/)
[![Consensus](https://img.shields.io/badge/Consensus-Proof_of_Work-F7931A?style=for-the-badge&logo=bitcoin&logoColor=white)](https://github.com/phamvanminh7531/educhain)
[![YouTube](https://img.shields.io/badge/Demo-YouTube_Playlist-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/playlist?list=PLUi2pKT-Pmgjt-DX94MTgwbrpVOYUtVYd)

<p>
  <strong>🌐 Ngôn ngữ / Language:</strong>
  <strong>Tiếng Việt</strong> | <a href="./README.en.md">English</a>
</p>

</div>

---

## 🔗 Hệ sinh thái dự án (3 Repositories)

| Repository | Vai trò |
| --- | --- |
| **[`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system)** | Cổng Web quản lý chứng chỉ, phân quyền Admin/Giảng viên/Sinh viên, xác minh QR & Merkle Proof *(chứa tiểu luận `Tl_DATN_PhamVanMinh_19050026.docx` & slide)* |
| **[`educhain`](https://github.com/phamvanminh7531/educhain)** *(repo hiện tại)* | Blockchain Data Node chạy trong mạng ngang hàng (P2P), lưu trữ sổ cái JSON, xác thực giao dịch/block, băm Merkle Tree & khai thác Proof of Work (PoW) |
| **[`teacher-app`](https://github.com/phamvanminh7531/teacher-app)** | Ứng dụng di động dành cho giảng viên quản lý Private Key RSA và quét QR ký duyệt chứng chỉ |

---

## 🎬 Video Demo & Triển khai

> 📺 **Playlist tổng hợp:** [E-Certificate Verification System Based on Blockchain Technology](https://www.youtube.com/playlist?list=PLUi2pKT-Pmgjt-DX94MTgwbrpVOYUtVYd)

| Triển khai Local (17:18) | Triển khai Cloud Azure (55:40) | Demo hệ thống hoàn chỉnh (8:54) |
| :---: | :---: | :---: |
| [![Triển khai Local](https://img.youtube.com/vi/_leUcaSIrGs/hqdefault.jpg)](https://www.youtube.com/watch?v=_leUcaSIrGs) | [![Triển khai Azure](https://img.youtube.com/vi/mwonSpaGzF8/hqdefault.jpg)](https://www.youtube.com/watch?v=mwonSpaGzF8) | [![Demo hệ thống](https://img.youtube.com/vi/EFrTvl-E9Jk/hqdefault.jpg)](https://www.youtube.com/watch?v=EFrTvl-E9Jk) |
| [Xem trên YouTube →](https://www.youtube.com/watch?v=_leUcaSIrGs) | [Xem trên YouTube →](https://www.youtube.com/watch?v=mwonSpaGzF8) | [Xem trên YouTube →](https://www.youtube.com/watch?v=EFrTvl-E9Jk) |

---

## 📖 Giới thiệu & Kiến trúc Data Node

**EduChain** là mạng Blockchain tùy chỉnh được viết bằng Python nhằm bảo vệ tính toàn vẹn, minh bạch và chống làm giả dữ liệu chứng chỉ môn học cho hệ thống [`e-cert-management-system`](https://github.com/phamvanminh7531/e-cert-management-system).

<div align="center">
  <img src="docs/images/system-architecture.png" alt="Kiến trúc tổng quát hệ thống" width="85%" />
  <p><em>Kiến trúc chi tiết của khối Blockchain Data Node và cách giao tiếp với hệ thống quản lý chứng chỉ</em></p>
</div>

Mỗi Data Node bao gồm 4 thành phần cốt lõi:
- **Memory Pool (`memory/`):** Lưu trữ sổ cái (`blockchain.json`), danh sách các node trong mạng (`know_nodes.json`), hàng đợi giao dịch chưa đóng block (`mempool.json`) và cấu hình độ khó (`target_hash_config.json`).
- **Encrypt Module (`core/merkle_tree.py`, `core/utils.py`):** Băm dữ liệu bằng `SHA-256`, tạo `txid`, xây dựng cây **Merkle Tree** (tự nhân đôi nút lá cuối nếu số lá lẻ) và sinh **Merkle Proof**.
- **Validation Module (`core/transaction_validation.py`, `core/block_validation.py`):** Xác minh 2 bước cho cả giao dịch (`transaction`) và khối (`block`) trước khi chấp nhận lưu trữ & phát tán sang các node khác.
- **Mining Module (`core/new_block_creation.py`, `miner.py`):** Chạy cơ chế đồng thuận **Proof of Work (PoW)** và tự động điều chỉnh `target_hash`.

---

## 🧱 Cấu trúc dữ liệu

### 1. Transaction (Giao dịch chứng chỉ)

| Trường | Ý nghĩa |
| --- | --- |
| `txid` | Mã băm `SHA-256` tạo từ trường `data` và `timestamp` |
| `timestamp` | Dấu thời gian khởi tạo transaction |
| `data` | Thông tin chứng chỉ: `cert_id`, `cert_name`, `student_code`, `student_name`, `teacher_code`, `teacher_name`, `type`, `mark`, `signature` (chữ ký số RSA), `public_key` (khóa công khai giảng viên) |

### 2. Block (Khối trong sổ cái)

<div align="center">
  <img src="docs/images/block-structure.png" alt="Cấu trúc của block và Merkle Root" width="80%" />
</div>

| Phần | Trường dữ liệu | Ý nghĩa |
| --- | --- | --- |
| **Block Header** | `height` | Thứ tự của block trong sổ cái (Genesis block có `height = 0`) |
| | `previous_block_hash` | Mã băm của block liền trước |
| | `merkle_root` | Giá trị gốc của cây Merkle tổng hợp toàn bộ `transactions` trong block |
| | `timestamp` | Dấu thời gian khi block được tạo |
| | `noonce` | Số nguyên thay đổi trong quá trình dò mã băm hợp lệ |
| | `difficulty` | Độ khó khai thác của block |
| | `hash` | Mã băm hợp lệ sau khi khai thác PoW thành công |
| **Block Body** | `transactions` | Danh sách các transaction đã được xác minh |

---

## ⚙️ Quy trình xác thực & Cơ chế đồng thuận

| Kiểm tra Transaction (2 bước) | Kiểm tra Block (2 bước) | Khai thác Proof of Work (PoW) |
| :---: | :---: | :---: |
| <img src="docs/images/tx-validation-flow.png" alt="Luồng kiểm tra transaction" /> | <img src="docs/images/block-validation-flow.png" alt="Luồng kiểm tra block" /> | <img src="docs/images/pow-mining-flow.png" alt="Thuật toán Proof of Work" /> |
| 1. Kiểm tra chữ ký số RSA<br/>2. Kiểm tra mã băm `txid` | 1. Kiểm tra `hash` thỏa điều kiện PoW<br/>2. Kiểm tra lại toàn bộ `transactions` | Tăng dần `noonce` đến khi `int(hash, 16) < target_hash` |

### Tự động điều chỉnh Target Hash (`memory/target_hash_config.json`)
```json
{
  "len_of_block_recal": 5,
  "time": 3,
  "max_target": "0x382fc7d0000000000000000000000000000000000000000000000000000",
  "current_target": "0x382fc7d0000000000000000000000000000000000000000000000000000"
}
```
- `len_of_block_recal`: Tính toán lại `target_hash` sau mỗi **5 block**.
- `time`: Thời gian khai thác trung bình mục tiêu là **3 phút/block**.
- `max_target`: Ngưỡng giá trị mục tiêu lớn nhất được phép.

### Kết quả kiểm thử chống giả mạo
Khi kẻ tấn công chỉnh sửa điểm số và gửi lại transaction lên `/node/transaction/`, Data Node phát hiện sai chữ ký số RSA và lập tức từ chối lưu vào mempool (`406 Not Acceptable`):

<div align="center">
  <img src="docs/images/demo-reject-tampered-tx.png" alt="Từ chối giao dịch giả mạo" width="80%" />
</div>

---

## 🔌 REST API Endpoints (`/node/`)

| Phương thức | Endpoint | Mô tả |
| :-: | --- | --- |
| `POST` | `/node/transaction/` | Nhận, xác thực 2 bước, lưu `mempool.json` và phát tán transaction sang các node khác |
| `POST` | `/node/block/` | Nhận, xác thực block mới khai thác, thêm vào `blockchain.json`, xóa các tx tương ứng khỏi `mempool` và phát tán |
| `POST` | `/node/new-node-advertisement/` | Đăng ký địa chỉ (`hostname`) của một data node mới vào mạng P2P |
| `GET` | `/node/known-node-request/` | Trả về danh sách các node đã biết để node mới gia nhập mạng ngang hàng |
| `GET` | `/node/get-blockchain/` | Trả về toàn bộ sổ cái Blockchain hiện tại |
| `GET` | `/node/get-pool/` | Xem danh sách transaction đang chờ trong `mempool.json` |
| `GET` | `/node/get-user-txids/<user_code>/` | Lấy danh sách `txid` chứng chỉ của một sinh viên |
| `GET` | `/node/get-transaction/<txid>/` | Truy xuất chi tiết transaction kèm dữ liệu xác minh |
| `GET` | `/node/reset/` | Khởi tạo lại sổ cái về Genesis block *(chỉ dùng cho kiểm thử)* |

---

## ☁️ Hạ tầng triển khai trên Microsoft Azure

3 node (`node-0`, `node-1`, `node-2`) được triển khai trên máy ảo Linux (Azure VM), chạy qua **Apache2 + `mod_wsgi`** và tiến trình nền `nohup python miner.py &` (chi tiết cấu hình xem tại [`apache_eploy_note`](./apache_eploy_note)).

<div align="center">
  <img src="docs/images/azure-nodes-infra.png" alt="Hạ tầng 3 data node trên Azure" width="75%" />
</div>

---

## 📁 Cấu trúc thư mục

```text
educhain/
├── core/
│   ├── block.py                  # Cấu trúc Block & Blockchain
│   ├── block_validation.py       # Kiểm tra hợp lệ & phát tán Block
│   ├── io_blockchain.py          # Đọc/ghi sổ cái blockchain.json
│   ├── io_known_nodes.py         # Đọc/ghi danh sách node P2P
│   ├── io_mem_pool.py            # Đọc/ghi mempool.json
│   ├── io_target_hash.py         # Quản lý & điều chỉnh target_hash
│   ├── merkle_tree.py            # Xây dựng Merkle Tree & Merkle Proof
│   ├── network.py                # Gia nhập & đồng bộ mạng P2P
│   ├── new_block_creation.py     # Khai thác block theo Proof of Work
│   ├── node.py                   # Giao tiếp HTTP với node khác
│   ├── transaction.py            # Cấu trúc Transaction
│   ├── transaction_validation.py # Xác minh chữ ký RSA & TXID
│   └── utils.py                  # Hàm băm SHA-256 & tiện ích
├── educhain/                     # Cấu hình dự án Django (settings, urls, wsgi)
├── memory/                       # Dữ liệu JSON & cấu hình địa chỉ node
├── node/                         # API views & URLs cho Data Node
├── docs/images/                  # Sơ đồ kỹ thuật & ảnh thực nghiệm từ tiểu luận
├── miner.py                      # Tiến trình khai thác block (PoW)
├── apache_eploy_note             # Ghi chú triển khai Apache2 + WSGI trên Azure VM
├── requirements.txt
└── test_*.ipynb                  # Các notebook kiểm thử block, mining, network, RSA
```

---

## 🚀 Hướng dẫn cài đặt & chạy Local

### 1. Cài đặt môi trường

```bash
git clone https://github.com/phamvanminh7531/educhain.git
cd educhain

python -m venv venv
# Windows: venv\Scripts\activate
# macOS / Linux: source venv/bin/activate

pip install -r requirements.txt
```

### 2. Cấu hình địa chỉ node (`memory/memory_path.py`)

```python
E_CERT_SYS_HOSTNAME = '127.0.0.1:8000'
MY_HOSTNAME = '127.0.0.1:8001'              # Địa chỉ node hiện tại
FIRST_KNOW_NODE_HOSTNAME = '127.0.0.1:8001' # Node 0 (node khởi chạy đầu tiên)
```

*(Nếu chạy nhiều node local để test P2P, hãy nhân bản thư mục sang port `8002`, `8003`, đổi `MY_HOSTNAME` tương ứng và giữ `FIRST_KNOW_NODE_HOSTNAME` trỏ về node `8001`.)*

### 3. Khởi chạy API Server & Miner

Mở **2 terminal** riêng biệt:

```bash
# Terminal 1: Chạy Data Node API Server
python manage.py runserver 0.0.0.0:8001

# Terminal 2: Chạy tiến trình đào block (Proof of Work)
python miner.py
```

---

<div align="center">
  Made with ❤️ by <strong>Phạm Văn Minh</strong> — Trường Đại học Bình Dương (2024)
</div>
