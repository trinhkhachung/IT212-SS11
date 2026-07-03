# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

---

## 1. GIẢI THÍCH TẠI SAO PROMPT CŨ THẤT BẠI

Prompt cũ: _"Tìm lỗi và sửa code giúp tôi"_

### 1.1. Thiếu ngữ cảnh nghiệp vụ

- AI không biết đây là logic freeship
- Không biết ngưỡng freeship là bao nhiêu
- Không biết điều kiện chính xác là >= hay >
- AI chỉ nhìn vào cú pháp, thấy code chạy được nên không thấy lỗi

### 1.2. AI tập trung vào cấu trúc code thay vì logic

- Không có business rule để đối chiếu
- AI sẽ ưu tiên tối ưu hóa form (if-else thành ternary)
- Bỏ qua lỗi logic vì không có căn cứ để phát hiện

### 1.3. Thiếu yêu cầu kiểm tra toán tử so sánh

- AI không được chỉ dẫn cụ thể cần kiểm tra gì
- Nếu không có context, AI giả định code đúng về mặt logic
- Chỉ detect được lỗi cú pháp, không detect được lỗi nghiệp vụ

### 1.4. Hậu quả

- Lỗi freeship không được phát hiện
- Khách hàng tiếp tục bị tính phí sai
- AI trả về code "đẹp hơn" nhưng vẫn sai logic

## 2. PROMPT NÂNG CAO ĐÃ THIẾT KẾ

````markdown
Vai trò:
Bạn là một Senior Java Developer và System Analyst với kinh nghiệm 7 năm trong lĩnh vực thương mại điện tử. Bạn am hiểu về các quy tắc nghiệp vụ (Business Rules) trong vận chuyển và thanh toán. Bạn có khả năng phát hiện lỗi logic tinh vi và tái cấu trúc code theo tiêu chuẩn Clean Code.

Mục tiêu:
Phân tích đoạn code xác định điều kiện freeship cho đơn hàng dưới đây. Yêu cầu:

1. So sánh code với Business Rule để phát hiện lỗi logic
2. Sửa lỗi toán tử so sánh nếu có
3. Refactor toàn bộ method để code sạch hơn, dễ đọc và dễ bảo trì
4. Giữ nguyên mọi logic khác, không làm thay đổi hành vi nghiệp vụ ngoài việc sửa lỗi

Ngữ cảnh:
Hệ thống TechShop đang áp dụng chính sách vận chuyển:

- Business Rule: "Đơn hàng từ 500,000 VNĐ trở lên (>= 500,000) mới được miễn phí vận chuyển (freeship)"
- Phí vận chuyển mặc định là 30,000 VNĐ cho đơn hàng dưới ngưỡng

Đoạn code cần kiểm tra và refactor:

```java
public double calculateShippingFee(Order order) {
    double shippingFee = 30000;
    if (order.getTotalAmount() > 500000) {
        shippingFee = 0;
    }
    if (order.getTotalAmount() < 500000) {
        shippingFee = 30000;
    }
    return shippingFee;
}
```
````

Ràng buộc:

1. Phát hiện và chỉ ra cụ thể lỗi logic trong code hiện tại
2. Sửa lỗi so với Business Rule: freeship khi totalAmount >= 500,000
3. Loại bỏ các if-else thừa, chỉ giữ lại logic cần thiết
4. Đặt tên biến và method có nghĩa
5. Thêm Javadoc cho method
6. Code sau refactor phải dễ đọc, dễ hiểu cho người mới

Định dạng đầu ra:
Phần 1: Phân tích lỗi (ngắn gọn)
Phần 2: Code đã refactor (trong code block Java)
Phần 3: Giải thích các thay đổi (nếu có)

````


## 3. KẾT QUẢ TỪ AI (ĐÃ CHẠY THỰC NGHIỆM)

### 3.1. Phân tích lỗi

**LỖI PHÁT HIỆN:**

1. **Sai toán tử so sánh** - Nghiêm trọng
   - Code dùng: `order.getTotalAmount() > 500000`
   - Business Rule yêu cầu: `order.getTotalAmount() >= 500000`
   - Tác động: Đơn hàng 500,000 VNĐ bị tính phí vận chuyển dù đúng ngưỡng freeship

2. **Logic thừa và không nhất quán**
   - Hai điều kiện if riêng biệt cho cùng một logic
   - `shippingFee` vẫn được set mặc định 30000, không cần if thứ hai
   - Gây khó đọc và dễ nhầm lẫn khi bảo trì

3. **Tên biến không rõ ràng**
   - `shippingFee` dễ nhầm với phí ship thực tế
   - Có thể đặt là `standardShippingFee` và tính toán trên đó

### 3.2. Code đã refactor

```java
/**
 * Tính phí vận chuyển cho đơn hàng dựa trên tổng giá trị đơn hàng.
 *
 * <p>Quy tắc freeship:
 * <ul>
 *   <li>Đơn hàng >= 500,000 VNĐ: Miễn phí vận chuyển (0 VNĐ)</li>
 *   <li>Đơn hàng < 500,000 VNĐ: Phí vận chuyển cố định 30,000 VNĐ</li>
 * </ul>
 * </p>
 *
 * @param order Đối tượng đơn hàng cần tính phí vận chuyển
 * @return Phí vận chuyển áp dụng (VNĐ)
 * @throws IllegalArgumentException nếu order là null
 */
public double calculateShippingFee(Order order) {
    // Xác thực đầu vào
    if (order == null) {
        throw new IllegalArgumentException("Order cannot be null");
    }

    final double STANDARD_SHIPPING_FEE = 30000.0;
    final double MINIMUM_ORDER_AMOUNT_FOR_FREE_SHIPPING = 500000.0;

    double totalAmount = order.getTotalAmount();

    // Áp dụng freeship cho đơn hàng đạt ngưỡng yêu cầu (>= 500,000 VNĐ)
    if (totalAmount >= MINIMUM_ORDER_AMOUNT_FOR_FREE_SHIPPING) {
        return 0.0;
    }

    // Đơn hàng dưới ngưỡng: tính phí vận chuyển chuẩn
    return STANDARD_SHIPPING_FEE;
}
````

### 3.3. Giải thích các thay đổi

| Thay đổi             | Lý do                                      |
| -------------------- | ------------------------------------------ |
| Sửa `>` thành `>=`   | Đúng Business Rule: từ 500,000 VNĐ trở lên |
| Loại bỏ if thứ hai   | Rút gọn logic, dễ đọc hơn                  |
| Thêm Javadoc         | Mô tả rõ quy tắc nghiệp vụ                 |
| Thêm constants       | Dễ cấu hình khi Business Rule thay đổi     |
| Thêm validation      | Xử lý edge case order null                 |
| Đặt tên biến rõ ràng | Code tự giải thích                         |

## 4. TÓM TẮT

### 4.1. Lý do AI không phát hiện lỗi nếu không có context

- AI chỉ nhìn cú pháp, thấy code đúng
- Không có Business Rule để đối chiếu
- Ưu tiên refactor hình thức thay vì logic
- Cần cung cấp rõ "đúng là gì" thì AI mới tìm được "sai ở đâu"

### 4.2. Bài học rút ra

- Prompt phải có **Business Rule cụ thể**
- Yêu cầu AI **so sánh code với rule**
- Context là yếu tố quan trọng nhất khi phát hiện lỗi logic
- Clean code kết hợp với đúng Business Rule mới là kết quả tốt
