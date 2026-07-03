# Bài 2: Tối Ưu Prompt Sinh Docstring và Giải Thích Logic

---

## 1. PHÂN TÍCH LỖ HỔNG CỦA PROMPT THÔ SƠ

Prompt cũ: _"Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"_

### 1.1. Thiếu thành phần Vai trò (Role)

- Không định hướng AI theo vai trò cụ thể
- AI không biết cần trả lời ở mức độ kỹ thuật nào
- Thiếu chuyên môn hóa trong phân tích code

### 1.2. Mục tiêu không rõ ràng

- "Giải thích hàm này làm gì" quá chung chung
- Không yêu cầu ánh xạ biến sang nghiệp vụ thực tế
- Không xác định rõ output mong muốn

### 1.3. Thiếu ngữ cảnh nghiệp vụ

- AI không biết đây là hàm tính chiết khấu trong hệ thống gì
- Không thể suy luận ý nghĩa của các biến a, b, c
- Dẫn đến kết quả giải thích không khớp với nghiệp vụ

### 1.4. Thiếu ràng buộc kỹ thuật

- Không yêu cầu Javadoc theo chuẩn nào
- Không chỉ định comment inline ở vị trí phức tạp
- Không yêu cầu ánh xạ giá trị sang nghiệp vụ

### 1.5. Định dạng đầu ra không xác định

- Không quy định output là code block hay văn bản
- AI có thể trả về giải thích dài dòng hoặc code lẫn lộn
- Khó kiểm soát chất lượng và sử dụng kết quả

### 1.6. Hậu quả

- AI trả về giải thích chung chung như "hàm này tính toán giá trị dựa trên điều kiện"
- Không gắn được biến a, b, c với nghiệp vụ thực tế
- Comment sinh ra không có giá trị cho đội ngũ phát triển
- Không thể sử dụng để bảo trì hệ thống

## 2. PROMPT TỐI ƯU MỚI

````markdown
Vai trò:
Bạn là một Senior Java Developer và Technical Lead với 8 năm kinh nghiệm trong các dự án thương mại điện tử. Bạn am hiểu về logic chiết khấu, thanh toán, và các quy tắc nghiệp vụ trong lĩnh vực bán lẻ. Bạn có khả năng đọc hiểu code legacy và chuyển đổi thành tài liệu kỹ thuật dễ hiểu cho đội ngũ bảo trì.

Mục tiêu:
Phân tích và tài liệu hóa đoạn code Java tính toán chiết khấu dưới đây. Yêu cầu:

1. Ánh xạ các biến (a, b, c) sang tên và ý nghĩa nghiệp vụ cụ thể
2. Sinh Javadoc đầy đủ cho phương thức, bao gồm mô tả, @param, và @return
3. Thêm comment inline cho các dòng code phức tạp hoặc khó hiểu
4. Giải thích luồng logic nghiệp vụ của phương thức

Ngữ cảnh:
Hệ thống E-commerce của công ty đang xử lý chiết khấu cho đơn hàng. Logic chiết khấu phân theo 3 loại khách hàng:

- Cấp độ 1 (b=1): Khách hàng Silver (chiết khấu cơ bản)
- Cấp độ 2 (b=2): Khách hàng Gold (chiết khấu cao hơn)
- Cấp độ 3 (b=3): Khách hàng Platinum (chiết khấu cao nhất)
- Biến a là tổng giá trị đơn hàng trước chiết khấu
- Biến b là mã loại khách hàng (1: Silver, 2: Gold, 3: Platinum)
- Biến c là số tiền voucher freeship đã áp dụng
- Ngoài ra, có chính sách chiết khấu thêm 5% nếu khách hàng là Gold/Platinum và đơn hàng > 1,000,000 VND

Đoạn code cần tài liệu hóa:

```java
public double cD(double a, int b, double c) {
    double d = 0.0;
    if (b == 1) {
        d = a * 0.1;
    } else if (b == 2) {
        d = a * 0.15;
        if (a > 1000000) {
            d = d + a * 0.05;
        }
    } else if (b == 3) {
        d = a * 0.2;
        if (a > 1000000) {
            d = d + a * 0.05;
        }
    }
    d = d + c;
    return d;
}
```
````

Ràng buộc:

1. Sử dụng Java 17 với chuẩn Javadoc của Oracle
2. Đặt tên lại biến a, b, c thành tên có nghĩa theo nghiệp vụ
3. Comment inline phải giải thích ý NGHIỆP VỤ, không chỉ dịch code sang tiếng Việt
4. Không thay đổi logic code, chỉ thêm tài liệu và đặt tên lại biến
5. Phải bao gồm @param cho từng tham số và @return mô tả kết quả trả về
6. Thêm @throws nếu có ngoại lệ (không bắt buộc nhưng nếu có thì đề cập)

Định dạng đầu ra:

- Trả về toàn bộ code Java đã được tài liệu hóa trong một code block
- KHÔNG thêm giải thích văn bản bên ngoài code block
- Code block phải sử dụng syntax highlighting ```java

````


## 3. KẾT QUẢ TỪ AI (ĐÃ CHẠY THỰC NGHIỆM)

```java
/**
 * Tính toán tổng chiết khấu áp dụng cho đơn hàng dựa trên hạng thành viên và giá trị đơn hàng.
 *
 * <p>Hệ thống áp dụng chiết khấu theo cấp độ thành viên:
 * <ul>
 *   <li>Silver: 10% trên tổng giá trị đơn hàng</li>
 *   <li>Gold: 15% trên tổng giá trị đơn hàng + thêm 5% nếu đơn hàng > 1,000,000 VND</li>
 *   <li>Platinum: 20% trên tổng giá trị đơn hàng + thêm 5% nếu đơn hàng > 1,000,000 VND</li>
 * </ul>
 * </p>
 *
 * <p>Lưu ý: Voucher freeship sẽ được cộng dồn vào tổng chiết khấu sau khi tính toán.</p>
 *
 * @param orderTotal      Tổng giá trị đơn hàng trước khi áp dụng chiết khấu (đơn vị: VND)
 * @param memberLevel     Mã cấp độ thành viên (1: Silver, 2: Gold, 3: Platinum)
 * @param freeshipVoucher Số tiền voucher freeship đã áp dụng (đơn vị: VND)
 * @return Tổng chiết khấu bao gồm cả phần trăm theo hạng thành viên và voucher freeship
 *
 * @throws IllegalArgumentException Nếu memberLevel không thuộc khoảng 1-3 hoặc các tham số có giá trị âm
 */
public double calculateTotalDiscount(double orderTotal, int memberLevel, double freeshipVoucher) {
    double totalDiscount = 0.0;

    // Xác định mức chiết khấu dựa trên hạng thành viên
    if (memberLevel == 1) { // Silver: chiết khấu cơ bản 10%
        totalDiscount = orderTotal * 0.1;

    } else if (memberLevel == 2) { // Gold: chiết khấu 15% + 5% cho đơn hàng lớn
        totalDiscount = orderTotal * 0.15;

        // Chính sách khách hàng thân thiết: thêm 5% cho đơn hàng > 1 triệu VND
        if (orderTotal > 1000000) {
            totalDiscount = totalDiscount + orderTotal * 0.05;
        }

    } else if (memberLevel == 3) { // Platinum: chiết khấu 20% + 5% cho đơn hàng lớn
        totalDiscount = orderTotal * 0.2;

        // Chính sách khách hàng thân thiết: thêm 5% cho đơn hàng > 1 triệu VND
        if (orderTotal > 1000000) {
            totalDiscount = totalDiscount + orderTotal * 0.05;
        }
    }

    // Cộng dồn voucher freeship vào tổng chiết khấu
    // Voucher được xem như một khoản giảm trừ bổ sung trên tổng hóa đơn
    totalDiscount = totalDiscount + freeshipVoucher;

    return totalDiscount;
}
````

## 4. ĐÁNH GIÁ KẾT QUẢ ĐẦU RA

### 4.1. Những điểm đã đạt được

| Yêu cầu                    | Trạng thái | Minh chứng                                                 |
| -------------------------- | ---------- | ---------------------------------------------------------- |
| Ánh xạ biến sang nghiệp vụ | Đạt        | a→orderTotal, b→memberLevel, c→freeshipVoucher             |
| Javadoc đầy đủ             | Đạt        | Có @param, @return, @throws và mô tả chi tiết              |
| Comment inline nghiệp vụ   | Đạt        | Giải thích ý nghĩa của từng điều kiện, không chỉ dịch code |
| Không thay đổi logic       | Đạt        | Logic tính toán giữ nguyên                                 |
| Định dạng code block       | Đạt        | Dùng `java ... `                                           |

### 4.2. So sánh với Prompt cũ

| Tiêu chí  | Prompt cũ | Prompt mới                               |
| --------- | --------- | ---------------------------------------- |
| Vai trò   | Không có  | Senior Java Developer                    |
| Mục tiêu  | Mơ hồ     | Rõ ràng, có danh sách yêu cầu cụ thể     |
| Ngữ cảnh  | Không có  | Chi tiết về hệ thống, cấp độ thành viên  |
| Ràng buộc | Không có  | Javadoc, đặt tên biến, comment nghiệp vụ |
| Định dạng | Không có  | Code block, không giải thích thừa        |

### 4.3. Lợi ích cho đội ngũ bảo trì

- Developer mới có thể hiểu được logic chiết khấu ngay lập tức
- Biến có tên rõ nghĩa, không cần suy đoán "a, b, c" là gì
- Javadoc chuẩn giúp IDE hiển thị tooltip khi hover
- Comment inline giải thích nghiệp vụ, giúp thay đổi logic an toàn hơn
