# Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn

---

## 1. PHƯƠNG ÁN ĐƯỢC CHỌN

**Phương án B: Prompt có cấu trúc đầy đủ 5 thành phần (Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc, Định dạng)**

## 2. PHÂN TÍCH LÝ DO CHỌN PHƯƠNG ÁN B

### 2.1. Phát huy hiệu quả dựa trên cấu trúc 5 thành phần của Prompt

**Thành phần 1 - Vai trò (Role)**

- Prompt yêu cầu AI đóng vai "Senior Java Developer"
- Giúp AI tập trung vào các best practices, coding standards của Java
- Tăng chất lượng code đầu ra, tránh các cách viết nghiệp dư

**Thành phần 2 - Mục tiêu (Objective)**

- Xác định rõ: "Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng"
- Không mơ hồ, không yêu cầu thêm chức năng không cần thiết
- Giúp AI tập trung vào đúng nhiệm vụ được giao

**Thành phần 3 - Ngữ cảnh (Context)**

- Cung cấp thông tin: "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán"
- AI hiểu được vị trí và mục đích sử dụng của class trong hệ thống
- Giúp AI đưa ra các quyết định thiết kế phù hợp

**Thành phần 4 - Ràng buộc (Constraints)**

- Java 17: Đảm bảo code sử dụng đúng phiên bản và các tính năng mới
- Triển khai thuật toán Luhn: Yêu cầu kỹ thuật cụ thể, rõ ràng
- Ném IllegalArgumentException: Quy định rõ cách xử lý ngoại lệ
- Xử lý thẻ rỗng hoặc chứa chữ cái: Đề cập edge cases quan trọng

**Thành phần 5 - Định dạng (Format)**

- "Chỉ trả về mã nguồn Java trong code block, không giải thích"
- Đầu ra chuẩn, dễ dàng copy-paste vào dự án
- Tiết kiệm thời gian vì không cần đọc phần giải thích thừa

### 2.2. Ưu điểm nổi bật của Phương án B

- Yêu cầu cụ thể, rõ ràng, không mơ hồ
- Đề cập đến edge cases (thẻ rỗng, chứa chữ cái)
- Quy định rõ cách xử lý exception
- Định dạng đầu ra chuẩn, dễ sử dụng
- Đúng chủ đích: Chỉ tạo class validation, không thêm các yêu cầu ngoài lề

## 3. PHÂN TÍCH LỖ HỔNG CỦA PHƯƠNG ÁN A

### 3.1. Thiếu thành phần Vai trò (Role)

- Không định hướng AI theo phong cách coding nào
- Dễ sinh ra code không tuân thủ best practices của Java
- Code có thể viết theo phong cách cũ, không tối ưu

### 3.2. Ngữ cảnh không rõ ràng

- AI không biết class này dùng trong hệ thống gì
- Có thể sinh ra code quá đơn giản hoặc quá phức tạp
- Thiếu định hướng về kiến trúc dự án

### 3.3. Ràng buộc mơ hồ - "Code ngắn gọn thôi nhé"

- "Ngắn gọn" là khái niệm chủ quan, không đo lường được
- AI có thể cắt bỏ các kiểm tra quan trọng để làm code "ngắn"
- Có thể bỏ qua việc ném exception, xử lý edge cases

### 3.4. Rủi ro Hallucination

- AI tự thêm các tính năng không yêu cầu
- Có thể sử dụng các thư viện không phù hợp với dự án
- Không kiểm soát được chất lượng đầu ra

### 3.5. Định dạng không rõ ràng

- AI có thể trả về kèm giải thích dài dòng
- Code và giải thích lẫn lộn, khó trích xuất
- Mất thời gian để lọc ra phần code cần dùng

## 4. PHÂN TÍCH LỖ HỔNG CỦA PHƯƠNG ÁN C

### 4.1. Phạm vi yêu cầu quá rộng

- Yêu cầu cả code Java + database SQL + hướng dẫn JDBC
- Mỗi phần đều không được đặc tả chi tiết
- AI không thể tập trung làm tốt một nhiệm vụ cụ thể

### 4.2. Sai lệch ngữ cảnh

- "Tôi cần một đoạn code kiểm tra thẻ tín dụng" - không xác định được validate ở tầng nào
- Yêu cầu thêm SQL và JDBC không liên quan đến mục tiêu chính
- Gây nhiễu, làm AI phân tán vào các vấn đề không cần thiết

### 4.3. Rủi ro Hallucination

- Database schema có thể không phù hợp với dự án thực tế
- Hướng dẫn cài đặt database có thể không đúng với môi trường
- Kết nối JDBC có thể sai cú pháp hoặc không tương thích
- AI "bịa" ra các cấu hình không tồn tại

### 4.4. Thiếu ràng buộc kỹ thuật

- Không nói rõ phiên bản Java
- Không quy định cách xử lý exception
- Không đề cập đến edge cases cần kiểm tra
- Không xác định thuật toán cụ thể cần dùng (Luhn)

### 4.5. Định dạng không rõ ràng

- Không quy định đầu ra ở dạng code block
- AI trả về hỗn hợp code, giải thích, hướng dẫn
- Mất nhiều thời gian để phân tích và trích xuất phần cần dùng

### 4.6. Nguy cơ bảo mật

- Yêu cầu lưu thông tin thẻ vào database là không an toàn
- PCI-DSS (Payment Card Industry Data Security Standard) cấm lưu trữ thông tin thẻ
- Prompt thiếu hiểu biết về bảo mật, dễ dẫn đến vi phạm tiêu chuẩn

## 5. BẢNG TÓM TẮT SO SÁNH

| Tiêu chí                | Phương án A  | Phương án B                | Phương án C  |
| ----------------------- | ------------ | -------------------------- | ------------ |
| Vai trò (Role)          | Không có     | Có - Senior Java Developer | Không có     |
| Mục tiêu (Objective)    | Mơ hồ        | Rõ ràng                    | Quá rộng     |
| Ngữ cảnh (Context)      | Không có     | Có - E-commerce            | Không có     |
| Ràng buộc (Constraints) | Mơ hồ        | Rõ ràng, cụ thể            | Không có     |
| Định dạng (Format)      | Không có     | Rõ ràng                    | Không có     |
| Xử lý edge cases        | Không đề cập | Có                         | Không đề cập |
| Nguy cơ Hallucination   | Cao          | Thấp                       | Rất cao      |
| Nguy cơ bảo mật         | Thấp         | Thấp                       | Cao          |

## 6. KẾT LUẬN

Phương án B là tối ưu nhất vì:

- Tuân thủ đầy đủ cấu trúc 5 thành phần của một prompt hiệu quả
- Định nghĩa rõ vai trò, mục tiêu, ngữ cảnh, ràng buộc và định dạng đầu ra
- Đề cập đến edge cases và cách xử lý ngoại lệ
- Giảm thiểu nguy cơ hallucination
- Đầu ra có thể sử dụng ngay trong dự án mà không cần chỉnh sửa

Phương án A bị loại vì thiếu cấu trúc, ngữ cảnh và ràng buộc, dẫn đến code không đáp ứng yêu cầu nghiệp vụ.

Phương án C bị loại vì phạm vi quá rộng, gây phân tán, thiếu trọng tâm, và tiềm ẩn rủi ro bảo mật nghiêm trọng do yêu cầu lưu trữ thông tin thẻ không đúng chuẩn.
