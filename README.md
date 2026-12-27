# 🛡️ RedlineOps 2026

Công cụ hỗ trợ thi đấu **WannaGame A/D · REDLINE 2026** theo thể thức **Supply Chain Recovery & Attack-Defense (A-D)**.

> **Nguyên tắc cốt lõi:** 100% offline · Chỉ dùng Python Standard Library · Không sử dụng AI/LLM/chatbot · Có cơ chế chống DoS/flood.

---

## 📌 Giới thiệu

**RedlineOps 2026** là một dashboard web chạy cục bộ (local), tự động hóa các công việc quan trọng trong cuộc thi WannaGame Redline 2026:

- Theo dõi mốc thời gian và ước tính điểm **Recovery**.
- Kiểm tra cụm 4 node local (`/health`, `/e2e`) và chạy **Recovery Checker**.
- Quét trạng thái **SLA/Recon** của 7 đội × 4 node.
- Quản lý, chạy script **exploit** và tự động **nộp flag** qua TCP.
- Hỗ trợ **Fuzzer Lab** an toàn (rate-limit) cho SSRF/IMDS, Parser Differential.
- Soạn và xuất **Báo cáo ứng cứu sự cố** theo đúng rubric chấm điểm.

---

## ✨ Chức năng chính (6 Tab giao diện)

| Tab | Chức năng chi tiết |
|---|---|
| **1. Tổng quan & Tuân thủ** | Đồng hồ thi đấu, cảnh báo quy chế, ước tính điểm Recovery theo mốc thời gian (`10.000 → giảm dần → 0`), bộ đếm ATK `/288`, trạng thái 4 service đội mình, tải scoreboard (GET read-only), cấu hình nhanh (Team ID, VPN IP, delay nộp flag, lệnh checker). |
| **2. Recovery** | Kiểm tra cụm local `127.0.0.1:8090/health` và `/e2e` (yêu cầu `overall: OK`), chạy checker để bắt `RECOGNIZED=YES`, nhập Recovery Flag `W1{...}`, xuất minh chứng JSON vào thư mục `evidence/`, copy nhanh log checker. |
| **3. SLA & Recon** | Quét song song 7 đội × 4 node (`Gateway:9200`, `Ember:7070`, `Depot:9003`, `Vault:61551`) với giới hạn worker, hiển thị ma trận trạng thái `up/down/faulty`, tự động tính điểm SLA (`√7 ≈ 2.6458`). |
| **4. Tấn công & Nộp Flag** | Liệt kê script trong `exploits/`, chạy exploit tự động vào 6 đội đối thủ × 3 node tấn công (`Ember`, `Depot`, `Vault` — bỏ qua `Gateway`), trích xuất flag `W1{...}`, gom vào Flag Pool, nộp qua TCP `10.201.0.1:6666` có throttle (`0.6s`), xử lý phản hồi `OK / DUP / OWN / 0LD / INV / ERR`. |
| **5. Fuzzer Lab** | HTTP Fuzzer (`GET`/`POST`, tối đa 30 payload/lần, delay `0.3s`), kiểm tra Parser Differential (`Content-Length`, `Transfer-Encoding: chunked`, URL encoding), ghi chú kỹ thuật theo hint (SSRF/IMDS, Double-Free). |
| **6. Báo cáo ứng cứu** | Form nhập báo cáo theo đúng rubric 2 điểm học phần: Timeline (0.5đ), Root-cause từng node (0.5đ), Hành động + bằng chứng (0.5đ), Bài học (0.5đ). Xuất file Markdown vào `evidence/`. |

---

## 📂 Cấu trúc dự án

```text
RedlineOps/
├── redline_ops.py          # Toàn bộ tool (backend Flask-like + HTML/CSS/JS nhúng)
├── config.json             # Cấu hình hệ thống (tự sinh nếu chưa có)
├── exploits/               # Thư mục chứa script exploit (.py / .sh)
│   └── example_ssrf.py     # Script mẫu
└── evidence/               # Lưu minh chứng Recovery (JSON) & báo cáo (Markdown)
