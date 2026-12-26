# 02. System Design — Tạp Hóa AI

## 1. Technology Responsibilities

# 02. System Design — Tạp Hóa AI

## 1. Technology Responsibilities

| STT | Nhiệm vụ | Công nghệ sử dụng | Lý do lựa chọn |
|---|---|---|---|
| 1 | Nhận diện sản phẩm qua ảnh | Image Embedding + Similarity Search (DINOv2 hoặc CLIP + Cosine Similarity) | Cửa hàng không có mã vạch, ít ảnh mẫu và nhập món mới liên tục; chỉ cần chụp 3–5 ảnh mẫu để tạo vector, không phải gán nhãn hàng trăm ảnh hay huấn luyện lại mô hình như YOLO/Classification. |
| 2 | Lưu giá bán | File `CSV` (`data/products.csv`) | Quy mô MVP nhỏ (20–30 món), tách riêng khỏi code để dễ quản lý bằng Git; dễ mở bằng Excel/Google Sheets, chưa cần cài đặt hệ quản trị CSDL nặng như PostgreSQL hay MySQL. |
| 3 | Cập nhật giá bán | Chỉnh sửa trực tiếp file `CSV` (hoặc qua form nhập đơn giản trên Streamlit) | Đổi giá chỉ cần sửa đúng 1 dòng theo `product_id`, không phải động vào code hay chạy lại mô hình AI; sau này có thể chuyển sang Google Sheets để mẹ tự sửa trên điện thoại. |
| 4 | Tìm sản phẩm bằng tên | Keyword Search + Fuzzy Search (ví dụ: thư viện `rapidfuzz`) | Xử lý tốt lỗi gõ sai hoặc thiếu dấu tiếng Việt (VD: *"hao hao"*, *"nam ngu"*), phản hồi nhanh, chạy hoàn toàn cục bộ và không tốn chi phí API. |
| 5 | Tìm sản phẩm bằng mô tả tự nhiên | Alias (cột tên gọi quen miệng) + Fuzzy Search | Rẻ, chính xác và bám sát cách gọi thực tế ở quán (VD: *"mì đỏ"*, *"dầu vàng"*). *Đánh đổi:* cần tự bổ sung dần alias; nếu gặp cách tả quá lạ chưa có trong danh sách thì chưa tự hiểu được (sẽ nâng cấp lên Text Embedding khi mở rộng). |
| 6 | Lưu vị trí sản phẩm | Cột mô tả vị trí (text) + cột đường dẫn ảnh kệ trong `products.csv` | Quản lý tập trung cùng nguồn dữ liệu với giá bán; khi mẹ dời chỗ để đồ chỉ cần sửa 1 dòng mô tả và thay đường dẫn ảnh mới mà không ảnh hưởng tới kho vector ảnh sản phẩm. |
| 7 | Hiển thị ảnh kệ hàng | Thư mục ảnh cục bộ (`data/images/shelves/`) + giao diện Streamlit | Tách file ảnh khỏi dữ liệu dạng bảng để `products.csv` nhẹ, dễ mở và dễ sao lưu; Streamlit đọc đường dẫn từ bảng để hiển thị ảnh góc kệ trực tiếp cho người bán. |
| 8 | Xử lý khi nhận diện không chắc chắn | Rule-based (ngưỡng `threshold`) + Human-in-the-loop (UI hiển thị Top-3) | Nhiều gói hàng có bao bì gần giống nhau; luôn hiển thị Top-3 ứng viên kèm ảnh mẫu, quy cách và giá để mắt người chốt lại trong 1 giây, tránh AI tự chọn 1 đáp án dẫn tới báo sai giá. |
| 9 | Kiểm tra sản phẩm có trong danh mục | Exact Lookup (`product_id`) trong `products.csv` + ngưỡng `threshold` cho ảnh lạ | Exact Lookup bảo đảm `product_id` thực sự tồn tại và lấy đúng giá; ngưỡng `threshold` khắc phục nhược điểm của Similarity Search là luôn trả về Top-3 gần nhất kể cả khi chụp món chưa từng có trong kho. |
| 10 | Giải thích kết quả cho người dùng | Rule-based Template (khung hiển thị cố định: Tên + Quy cách + Giá + Vị trí + Điểm tương đồng) | Khi đứng quầy đông khách cần tốc độ tức thì, bố cục nhất quán, không tốn phí API và tuyệt đối không bịa sai giá tiền hay vị trí như có thể xảy ra nếu dùng LLM. |
| 11 | Lưu trữ và tìm kiếm vector ảnh | NumPy (`.npy`) + phép nhân ma trận (Cosine Similarity) | Với quy mô MVP (khoảng 60–150 ảnh mẫu), NumPy chạy trong vài mili-giây trên CPU, cực gọn và dễ debug, chưa cần Vector DB; khi kho ảnh lên tới hàng nghìn món mới cần chuyển sang FAISS. |


## 2. System Flow

### 2.1. Luồng tra cứu khi đứng bán (Ảnh -> Giá & Chữ -> Vị trí)

```mermaid
flowchart TD
    A["Người bán mở Streamlit tại quầy"] --> B{"Chọn cách tra cứu?"}

    B -->|"Chụp ảnh -> Tìm giá"| C1["Đặt món đồ lên nền gọn và chụp ảnh"]
    C1 --> C2["Tạo Image Embedding<br/>(DINOv2 hoặc CLIP)"]
    C2 --> C3["Tính Cosine Similarity<br/>với kho vector NumPy (.npy)"]
    C3 --> C4{"Điểm cao nhất >= threshold?"}

    C4 -->|"Có"| C5["Lấy Top-3 product_id gần nhất<br/>(không trùng sản phẩm)"]
    C5 --> C6["Exact Lookup trong data/products.csv"]
    C6 --> C7["Hiển thị bằng Template cố định:<br/>Ảnh mẫu, Tên, Quy cách, Giá, Điểm"]
    C7 --> C8{"Người bán xác nhận<br/>đúng sản phẩm?"}
    C8 -->|"Có"| C9["Chốt giá bán & hiện thêm<br/>vị trí, ảnh kệ nếu cần"]
    C8 -->|"Không"| C10["Báo chưa khớp & ghi log<br/>để hỏi mẹ bổ sung ảnh mẫu"]
    C4 -->|"Không"| C10

    B -->|"Gõ chữ -> Tìm vị trí"| T1["Nhập tên, viết tắt<br/>hoặc tên gọi quen miệng"]
    T1 --> T2["Keyword + Alias + Fuzzy Search<br/>(rapidfuzz trên data/products.csv)"]
    T2 --> T3{"Có kết quả vượt<br/>ngưỡng khớp?"}
    T3 -->|"Có"| T4["Lấy Top-3 sản phẩm phù hợp"]
    T4 --> T5["Đọc đường dẫn ảnh kệ từ CSV<br/>và tải ảnh từ data/images/shelves/"]
    T5 --> T6["Hiển thị bằng Template cố định:<br/>Tên, Quy cách, Mô tả vị trí, Ảnh kệ, Giá"]
    T3 -->|"Không"| T7["Thông báo chưa tìm thấy,<br/>gợi ý thử từ khóa khác & ghi log hỏi mẹ"]