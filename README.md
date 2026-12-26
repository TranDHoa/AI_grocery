# Tạp Hóa AI

## Introduction

**Tạp Hóa AI** là ứng dụng trợ lý AI nhỏ gọn hỗ trợ vận hành cửa hàng tạp hóa gia đình, được xây dựng theo hướng **AI Product Builder** kết hợp **Computer Vision** và **tìm kiếm văn bản**.

Ứng dụng giải quyết đúng hai nhu cầu thực tế khi đứng bán thay mẹ:
1. **Ảnh → Giá:** Chụp ảnh món đồ trên tay để nhận diện bằng **Image Embedding + Similarity Search**, trả về **Top-3 ứng viên** kèm ảnh mẫu, quy cách và giá bán để người bán tự xác nhận bằng mắt trước khi tính tiền.
2. **Chữ → Vị trí:** Nhập tên sản phẩm, từ viết tắt hoặc tên gọi quen miệng để tra cứu **mô tả vị trí bằng chữ** kèm **ảnh chụp góc kệ** và giá bán.

Hệ thống tách biệt hoàn toàn **dữ liệu (giá, quy cách, vị trí, ảnh)** khỏi **mã nguồn và kho vector**, giúp việc cập nhật giá, dời kệ hoặc thêm món mới trở nên đơn giản mà không cần huấn luyện lại mô hình.

---

## Problem

* **Đa số sản phẩm không có mã vạch**, cửa hàng có nhiều mặt hàng và sắp xếp chưa theo hệ thống cố định nên chỉ mẹ nắm rõ giá bán và vị trí.
* Khi đứng bán thay, người bán dễ không tìm thấy đồ, không nhớ giá hoặc nhầm lẫn giữa các sản phẩm có bao bì gần giống nhau (khác mùi vị, khối lượng, kích cỡ).
* Việc liên tục gọi điện hỏi mẹ làm gián đoạn công việc của mẹ, kéo dài thời gian chờ của khách (đặc biệt lúc đông người) và có nguy cơ báo sai giá nếu đoán mò.

---

## Objectives

Xây dựng phiên bản **MVP** áp dụng trước cho **20–30 mặt hàng hay bán nhưng khó nhớ giá/vị trí nhất** (bao gồm cả các cặp bao bì dễ nhầm để kiểm thử thực tế), hướng tới các mục tiêu sau:

* **An toàn & Chính xác:**
  * Đạt **Top-3 Accuracy ≥ 90%** cho luồng *Ảnh → Giá* trên 30–50 ảnh test mới (nhiều góc chụp và ánh sáng thực tế tại quầy).
  * Đạt **Hit@3 ≥ 90%** cho luồng *Chữ → Vị trí* trên 20–30 câu tìm kiếm thực tế (tên đầy đủ, viết tắt, gọi dân dã).
  * Giữ **tỷ lệ đoán bừa món lạ (False Accept) ≤ 10%** khi kiểm thử với 10–15 sản phẩm chưa có trong kho.
* **Tốc độ & Hiệu quả vận hành:**
  * Thời gian tra cứu **≤ 10 giây/món** (từ lúc mở app đến lúc biết giá hoặc vị trí).
  * Giảm **≥ 50%** số lần phải gọi điện hỏi mẹ trong cùng độ dài ca bán *(sẽ bấm giờ/ghi nhật ký thực tế để xác lập baseline trước khi so sánh)*.
* **Dễ duy trì:** Đổi giá hoặc dời kệ chỉ cần sửa 1 dòng dữ liệu; thêm món mới không cần gán nhãn hàng trăm ảnh hay train lại mô hình.

---

## Core Features

| ID | Chức năng | Input | Output | Giá trị mang lại |
|---|---|---|---|---|
| **F01** | Nhận diện sản phẩm & tra giá | 1 ảnh sản phẩm đặt trên mặt phẳng/nền gọn tại quầy | Top-3 ứng viên (ảnh mẫu, tên, quy cách, đơn vị, giá bán, điểm tương đồng) | Tra giá nhanh, giảm rủi ro nhầm giữa các sản phẩm bao bì na ná nhau |
| **F02** | Tra cứu vị trí bằng chữ | Tên món hàng, từ khóa hoặc cách gọi quen miệng | Mô tả vị trí bằng chữ + ảnh chụp khu vực/góc kệ (+ giá bán) | Tự tìm được hàng mà không cần gọi mẹ mô tả qua điện thoại |
| **F03** | Kiểm soát ảnh kém chất lượng, món lạ & thiếu giá | Ảnh mờ/thiếu sáng, sản phẩm chưa có trong kho hoặc dữ liệu thiếu giá | Nhắc chụp lại khi ảnh mờ/tối; báo *"Chưa tìm thấy sản phẩm khớp"* khi dưới ngưỡng `threshold`; ẩn giá và cảnh báo khi `price` trống/không hợp lệ; ghi log cuối ca hỏi mẹ | Hạn chế tối đa tình trạng AI đoán bừa hoặc báo sai giá cho khách |
| **F04** | Cập nhật dữ liệu & thêm món mới | 1 dòng thông tin trong `data/products.csv` + 3–5 ảnh mẫu / 1 ảnh kệ | Cập nhật hiển thị ngay khi đổi giá/vị trí; chạy script trích xuất bổ sung vector khi thêm món mới | Dễ vận hành lâu dài mà không phải sửa code hay huấn luyện lại mô hình |

*Ngoài phạm vi MVP:* chưa nhận diện nhiều sản phẩm cùng lúc trên kệ, chưa tự phát hiện khi món đồ bị dời chỗ mà chưa cập nhật bảng dữ liệu, chưa tích hợp thanh toán/giỏ hàng/quản lý tồn kho và chưa huấn luyện mô hình Deep Learning từ đầu.

---

## Proposed Technologies

| Thành phần | Công nghệ (MVP) | Vai trò |
|---|---|---|
| **Nhận diện ảnh** | Image Embedding (`DINOv2` hoặc `CLIP`) + Cosine Similarity | Biến ảnh thành vector đặc trưng và so khớp ảnh mẫu — thêm món mới chỉ cần 3–5 ảnh mẫu, không cần train lại |
| **Kiểm tra ảnh đầu vào** | `OpenCV` | Lọc sớm ảnh mờ hoặc thiếu sáng trước khi trích xuất embedding |
| **Lưu trữ & tìm kiếm vector** | `NumPy` (`.npy`) | Lưu vector ảnh mẫu và tính độ tương đồng nhanh gọn trên CPU ở quy mô MVP *(có thể mở rộng lên `FAISS`)* |
| **Tìm kiếm văn bản** | Keyword + Alias + Fuzzy Search (`rapidfuzz`) | Chịu lỗi gõ sai, thiếu dấu tiếng Việt và khớp tên gọi quen miệng tại quán |
| **Dữ liệu có cấu trúc** | `CSV` (`data/products.csv`) | Lưu `product_id`, tên, quy cách, giá, alias, mô tả vị trí và đường dẫn ảnh *(có thể chuyển sang Google Sheets để mẹ tự sửa)* |
| **Lưu trữ hình ảnh** | Thư mục cục bộ (`data/images/shelves/` và ảnh mẫu) | Tách file ảnh khỏi bảng dữ liệu để file CSV nhẹ, dễ mở và dễ sao lưu |
| **Kiểm soát & hiển thị kết quả** | Exact Lookup + Rule-based (`threshold` & Template) + Human-in-the-loop | Không bịa giá/vị trí, chặn đoán bừa món lạ, luôn để người bán bấm xác nhận ở Top-3 |
| **Giao diện & Công cụ** | `Python`, `Streamlit`, `Git` / `GitHub` | Giao diện web đơn giản mở tại quầy và quản lý phiên bản mã nguồn/tài liệu |

---

## Project Status

**Giai đoạn hiện tại:** Đang hoàn tất thiết kế sản phẩm & hệ thống (chuẩn bị chuyển sang thu thập dữ liệu mẫu và dựng prototype).

* [x] Xây dựng tài liệu **01. Product Overview** (bài toán, mục tiêu, phạm vi MVP, chỉ số đo lường)
* [x] Xây dựng tài liệu **02. System Design** (phân vai công nghệ, luồng hệ thống)
* [x] Xây dựng tài liệu **03. Use Cases** (8 tình huống chính và xử lý ngoại lệ UC01–UC08)
* [ ] Đo baseline thực tế tại quầy (thời gian tra cứu và số lần gọi mẹ mỗi ca)
* [ ] Thiết kế cấu trúc `data/products.csv` và thu thập dữ liệu cho 20–30 món MVP (3–5 ảnh mẫu/món + 1 ảnh kệ)
* [ ] Thử nghiệm so sánh `DINOv2` vs `CLIP` cho luồng *Ảnh → Giá* và hiệu chỉnh ngưỡng `threshold`
* [ ] Xây dựng luồng *Chữ → Vị trí* (Keyword + Alias + Fuzzy Search)
* [ ] Tích hợp giao diện **Streamlit** và chức năng ghi log ca chưa nhận diện được
* [ ] Đánh giá trên bộ test thực tế và tổng kết báo cáo MVP