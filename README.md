# Chiến Lược Chunking Tối Ưu Cho Tài Liệu CRM

## Mô tả
Bài tập thực hành thuộc môn **AI Integration (PTIT - K24 - Session 02)**.
Dự án cung cấp một chiến lược và thuật toán phân đoạn tài liệu (**Chunking Strategy**) được tối ưu riêng cho **Tài liệu CRM (Customer Relationship Management)** phục vụ cho các hệ thống RAG (Retrieval-Augmented Generation).

### Tợi sao cần chiến lược Chunking riêng cho CRM?
1. **Lớp dữ liệu đặc thù (Semi-structured)**: Tài liệu CRM kết hợp giữa dữ liệu có cấu trúc (Mã vé, ID khách hàng, Ngày tạo, Agent) và dữ liệu phi cấu trúc (Lịch sử hội thoại, Ghi chú cuộc gọi).
2. **Nguy cơ mất context**: Nếu sử dụng `CharacterTextSplitter` hoặc `RecursiveCharacterTextSplitter` thông thường, thông tin quan trọng như *Customer ID* hoặc *Ticket ID* nằm ở đầu trang sẽ bị cắt rời khỏi đoạn chat/ghi chú ở giữa hoặc cuối trang.
3. **Giải pháp áp dụng**:
   - **Structure-Aware Splitting**: Phân đoạn dựa trên tiêu đề và phần nội dung logic (Sections).
   - **Context/Metadata Injection**: Tự động trích xuất các thông tin định danh chính và nhúng trực tiếp vào từng Chunk.
   - **Dynamic Sliding Window**: Phân đoạn lại các phần quá dài bằng kỹ thuật cửa sổ trượt có overlap để duy trì liên kết ngữ cảnh.

---

## Cấu trúc File
- `solution.txt`: Mã nguồn Python hoàn chỉnh chứa lớp `CRMDocumentChunker`, mô hình dữ liệu `CRMChunk` và kịch bản Demo test.
- `README.md`: Tài liệu hướng dẫn sử dụng và giải thích kiến trúc.

---

## Cách chạy chương trình

### Yêu cầu môi trường
- Python 3.8+
- Sử dụng các thư viện chuẩn của Python (`re`, `json`, `dataclasses`, `typing`), không yêu cầu cài đặt thêm thư viện ngoài.

### Các bước thực hiện

1. **Chạy trực tiếp từ file `.txt`**:
   Bạn có thể dùng Python để chạy file `solution.txt` trực tiếp:
   ```bash
   python solution.txt
   ```

2. **Hoặc đổi tên thành file `.py` nếu muốn**:
   ```bash
   mv solution.txt solution.py
   python solution.py
   ```

---

## Giải thích chi tiết thuật toán & Kiến trúc

### 1. Extractor (Trích xuất Metadata)
Hàm `extract_crm_metadata` quét qua toàn bộ văn bản đầu vào để rút ra các thực thể quan trọng:
- `ticket_id`, `customer_id`, `agent`, `date`, `status`.

### 2. Structure-Aware Splitter (Phân đoạn theo cấu trúc)
Hàm `split_by_sections` phát hiện các mốc phân chia như:
- Nhãn viết hoa (`THÔNG TIN KHÁCH HÀNG:`, `MÔ TẢ SỰ CỐ:`, `LỊCH SỬ TRAO ĐỔI:`, `GIẢI PHÁP:`)
- Định dạng Markdown (`#`, `##`)

### 3. Context Injection (Nhúng ngữ cảnh)
Trước khi ghi lưu từng Chunk, hệ thống sẽ chèn thêm một **Header Ngữ Cảnh**:
```text
[Document ID: DOC_CRM_2024_001 | Section: LỊCH SỬ TRAO ĐỔI] [Customer ID: CUST-4412] [Ticket ID: TCK-89210]
```
Đoạn header này đảm bảo khi Vector Database truy vấn ra chunk này độc lập, LLM vẫn hiểu rõ đoạn chat này thuộc về khách hàng nào và Ticket nào mà không bị nhầm lẫn.

### 4. Overlap & Size Control
Nếu một Section quá dài, hàm `_recursive_word_split` sẽ tự động áp dụng thuật toán **Sliding Window** (Cửa sổ trượt với kích thước `max_chunk_size` và độ gối đầu `overlap_size`) để tránh tràn Token của Embedding Model.