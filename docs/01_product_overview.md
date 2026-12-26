# 01. Product Overview — Tạp Hóa AI

## 1. Background
Mẹ tôi có một cửa hàng tạp hóa có nhiều đồ còn tôi thì không biết vị trí và giá của chúng. Thi thoảng tôi phải trông hàng cho mẹ nhưng mà tôi lại gặp hai vấn đề trên khi đó tôi phải gọi mẹ để hỏi về sản phẩm. Điều đó gây khó khăn cho tôi cũng như là gây mất thời gian cho khách hàng khi phải đợi. Nên tôi muốn phát triển một sản phẩm giúp tôi giải quyết vấn đề đó.

## 2. Target Users
- Người dùng chính: tôi
- Người dùng phụ: mẹ tôi

## 3. Problem Statement
Khi đứng bán thay mẹ, tôi không xác định được giá bán và vị trí của nhiều mặt hàng (do cửa hàng có nhiều đồ, sắp xếp lộn xộn và đa số không có mã vạch), dẫn tới phải thường xuyên gọi điện hỏi mẹ. Việc này gây mất thời gian cho khách, ngắt quãng công việc của mẹ và tiềm ẩn rủi ro báo sai giá nếu tôi cố nhớ hoặc đoán mò. Mục tiêu của bản MVP là tự tra cứu được phần lớn nhóm sản phẩm hay bán nhưng khó nhớ trong vài giây và giảm đáng kể số lần phải gọi mẹ mỗi ca.

## 4. Current Workflow
Thi thoảng tôi phải trông hàng cho mẹ nhưng mà tôi lại gặp hai vấn đề trên khi đó tôi phải gọi mẹ để hỏi về sản phẩm. Điều đó gây khó khăn cho tôi cũng như là gây mất thời gian cho khách hàng khi phải đợi.

## 5. Pain Points
- Vấn đề 1: không biết giá
- Vấn đề 2: không biết vị trí
- Vấn đề 3: 

## 6. Proposed Solution
Xây dựng ứng dụng trợ lý Tạp Hóa AI gồm hai luồng tra cứu tách biệt và dữ liệu tách rời khỏi code:

- Luồng Ảnh → Giá (Computer Vision): Chụp ảnh món đồ đặt trên một mặt phẳng/nền gọn cố định tại quầy → dùng Image Embedding + Similarity Search so khớp với kho ảnh mẫu (không phải gán nhãn hàng trăm ảnh hay train lại mỗi khi có món mới) → trả về Top-3 sản phẩm gần nhất kèm ảnh mẫu + tên + quy cách (gói/chai/ml/g) + giá bán để tôi nhìn xác nhận bằng mắt rồi mới báo giá. Nếu độ tương đồng dưới ngưỡng an toàn (threshold), hệ thống báo chưa nhận diện được thay vì đoán bừa.

- Luồng Chữ → Vị trí (Text Search): Gõ tên sản phẩm hoặc cách gọi quen thuộc → truy xuất mô tả vị trí bằng chữ kèm ảnh chụp góc kệ để tự ra lấy hàng.

- Dữ liệu dễ cập nhật: Lưu giá, đơn vị tính, mô tả vị trí và đường dẫn ảnh kệ trong bảng dữ liệu riêng (products.csv hoặc Google Sheets). Đổi giá hoặc dời kệ chỉ cần sửa 1 dòng bảng; thêm món mới chỉ cần thêm 1 dòng và chụp 3–5 ảnh mẫu để cập nhật vector.

## 7. Core Features
| ID | Chức năng | Input | Output | Giá trị mang lại |
|---|---|---|---|---|
| F01 | Nhận diện sản phẩm & tra giá | 1 ảnh chụp sản phẩm trên nền gọn tại quầy | Top-3 ứng viên (ảnh mẫu, tên, quy cách, đơn vị, giá bán, điểm tương đồng) | |
| F02 | Tra cứu vị trí bằng chữ | Tên món hàng, từ khóa hoặc cách gọi dân dã | Mô tả vị trí bằng chữ + ảnh chụp khu vực/góc kệ (+ giá bán kèm theo) | |
|F03| Cảnh báo khi không đủ chắc chắn |Ảnh món lạ chưa có trong kho, ảnh mờ/lệch sáng (điểm < ngưỡng)|Thông báo "Chưa tìm thấy sản phẩm khớp" + ghi chú lại để hỏi mẹ bổ sung|Tránh AI đoán bừa gây báo sai giá cho khách|
|F04| Cập nhật dữ liệu & thêm món mới|1 dòng thông tin trong bảng dữ liệu + 3–5 ảnh mẫu / 1 ảnh kệ|Cập nhật kho vector và dữ liệu hiển thị mà không phải huấn luyện lại mô hình|Dễ duy trì lâu dài khi quán đổi giá, đổi chỗ, nhập thêm hàng|
## 8. MVP Scope

### In Scope
- Tập trung trước vào 20–30 mặt hàng hay bán nhưng khó nhớ giá/vị trí nhất (có chủ đích chọn vài cặp sản phẩm bao bì na ná nhau để kiểm thử độ khó thật).

- Mỗi sản phẩm có 3–5 ảnh mẫu (chính diện, hơi nghiêng, ánh sáng thực tế) và 1 ảnh chụp vị trí kệ.

- Giao diện web đơn giản (Streamlit) chạy cục bộ trên laptop hoặc mở qua điện thoại khi đứng quầy.

- Dữ liệu giá, quy cách, mô tả vị trí lưu ở file tách biệt (products.csv hoặc Google Sheets).

- Cơ chế Human-in-the-loop: luôn trả Top-3 gợi ý để người bán tự bấm xác nhận + có ngưỡng từ chối (threshold) khi món lạ.

- Ghi log đơn giản những món chưa tìm thấy để cuối ca hỏi lại mẹ và bổ sung vào kho.

### Out of Scope
- Chưa nhận diện cùng lúc nhiều sản phẩm trong 1 ảnh hoặc quét cả một kệ đầy hàng.

- Chưa tự động phát hiện khi mẹ lỡ tay dời chỗ món đồ mà chưa cập nhật lại bảng dữ liệu.

- Chưa tích hợp giỏ hàng, tính tổng hóa đơn, thanh toán, quản lý tồn kho, doanh thu hay công nợ.

- Chưa số hóa toàn bộ hàng trăm/nghìn mặt hàng của cửa hàng ngay trong 6 tuần đầu.

- Chưa tự huấn luyện (train/fine-tune) một mô hình Deep Learning từ đầu.

## 9. Success Metrics
| Chỉ số | Hiện tại | Mục tiêu (MVP) | Cách đo |
|---|---|---|---|
| **Top-3 Accuracy (luồng Ảnh → Giá)** | Chưa đo | ≥ 90% món đúng nằm trong 3 gợi ý đầu | Chụp thử 30–50 ảnh test mới (khác ảnh mẫu, nhiều góc & ánh sáng quầy thật) rồi kiểm tra tỷ lệ |
| **Hit@3 (luồng Chữ → Vị trí)** | Chưa đo | ≥ 90% tìm đúng vị trí trong 3 kết quả đầu | Thử 20–30 câu tìm kiếm thực tế (tên đầy đủ, viết tắt, gọi dân dã) |
| **Tỷ lệ đoán bừa món lạ (False Accept)** | Chưa đo | ≤ 10% | Chụp thử 10–15 món **chưa có trong kho**, xem tỷ lệ hệ thống vẫn báo khớp sai thay vì từ chối |
| **Thời gian tra cứu / món** | Chưa đo *(cần bấm giờ 1 ca)* | ≤ 10 giây (từ lúc mở app đến lúc biết giá/vị trí) | Bấm giờ thực tế trên 10–15 lượt tra cứu trong buổi đứng bán thử |
| **Số lần phải gọi mẹ / ca bán** | Chưa đo *(cần ghi nhật ký 1–2 buổi)* | Giảm ≥ 50% (trong nhóm 20–30 món thuộc MVP) | Ghi lại số lần tự tra cứu thành công so với số lần vẫn phải gọi điện hỏi mẹ trong cùng độ dài ca |