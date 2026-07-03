# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

---

## 1. THIẾT KẾ LUỒNG XỬ LÝ

### 1.1. Xác định Input và Output

| Loại       | Thành phần  | Kiểu dữ liệu       | Mô tả                            |
| ---------- | ----------- | ------------------ | -------------------------------- |
| **Input**  | orderAmount | double             | Tổng giá trị đơn hàng (VNĐ)      |
| **Input**  | orderDate   | LocalDate          | Ngày tạo đơn hàng                |
| **Input**  | isVIP       | boolean            | Khách hàng có phải VIP hay không |
| **Output** | totalPoints | double             | Tổng số điểm thưởng cuối cùng    |
| **Output** | detail      | LoyaltyPointDetail | Chi tiết các bước tính toán      |

### 1.2. Sơ đồ xử lý (ASCII Diagram)

```
[BEGIN]
   |
   v
[1] Nhận đầu vào: orderAmount, orderDate, isVIP
   |
   v
[2] Kiểm tra dữ liệu đầu vào (Validation)
   |
   +--> [2a] orderAmount <= 0: Ném InvalidOrderAmountException
   +--> [2b] orderDate null: Ném IllegalArgumentException
   +--> [2c] isVIP null: Mặc định false
   |
   v
[3] Tính điểm cơ bản (Base Points)
   |
   +--> Công thức: basePoints = floor(orderAmount / 100,000)
   +--> Ví dụ: 250,000 VND -> 2 điểm
   |
   v
[4] Kiểm tra ngày cuối tuần (Weekend Bonus)
   |
   +--> [4a] orderDate là Thứ 7 hoặc Chủ Nhật ?
   |       |
   |       +--> Đúng: weekendMultiplier = 2.0
   |       +--> Sai: weekendMultiplier = 1.0
   |
   v
[5] Tính điểm sau weekend bonus
   |
   +--> pointsAfterWeekend = basePoints * weekendMultiplier
   |
   v
[6] Kiểm tra VIP bonus
   |
   +--> [6a] isVIP == true ?
   |       |
   |       +--> Đúng: vipMultiplier = 1.2 (+20%)
   |       +--> Sai: vipMultiplier = 1.0
   |
   v
[7] Tính tổng điểm cuối cùng
   |
   +--> totalPoints = pointsAfterWeekend * vipMultiplier
   +--> Làm tròn xuống (floor) để giữ số nguyên
   |
   v
[8] Tạo đối tượng LoyaltyPointDetail chi tiết
   |
   +--> orderAmount, basePoints, weekendMultiplier,
   +--> isWeekend, isVIP, vipMultiplier, finalPoints
   |
   v
[9] Ghi log và trả về kết quả
   |
   v
[10] Trả về LoyaltyPointDetail cho caller
   |
   v
[END]
```

### 1.3. Công thức tính toán

| Bước          | Công thức                  | Ví dụ (1,250,000 VND, Chủ Nhật, VIP) |
| ------------- | -------------------------- | ------------------------------------ |
| Base Points   | floor(1,250,000 / 100,000) | 12 điểm                              |
| Weekend Bonus | 12 \* 2.0                  | 24 điểm                              |
| VIP Bonus     | 24 \* 1.2                  | 28.8 điểm                            |
| Làm tròn      | floor(28.8)                | 28 điểm                              |

### 1.4. Edge Cases cần xử lý

| STT | Edge Case                            | Cách xử lý                        |
| --- | ------------------------------------ | --------------------------------- |
| 1   | orderAmount = 0                      | Ném InvalidOrderAmountException   |
| 2   | orderAmount < 0                      | Ném InvalidOrderAmountException   |
| 3   | orderAmount = 99,999                 | basePoints = 0, các bonus đều = 0 |
| 4   | orderAmount = 100,000                | basePoints = 1                    |
| 5   | orderDate = null                     | Ném IllegalArgumentException      |
| 6   | isVIP = true và weekend bonus        | Cả hai đều áp dụng                |
| 7   | isVIP = true và không phải cuối tuần | Chỉ áp dụng VIP 20%               |
| 8   | isVIP = false và cuối tuần           | Chỉ áp dụng weekend x2            |

## 2. WORKFLOW/MEGA-PROMPT ĐÃ THIẾT KẾ

```markdown
Vai trò:
Bạn là một Senior Java Developer và Solution Architect với 10 năm kinh nghiệm trong lĩnh vực phát triển hệ thống thương mại điện tử. Bạn am hiểu về các chương trình tích điểm thưởng (Loyalty Points), khách hàng thân thiết và các quy tắc kinh doanh phức tạp. Bạn có khả năng thiết kế code hướng đối tượng, tuân thủ Clean Code, và viết Unit Test đạt độ phủ cao.

Mục tiêu:
Xây dựng hoàn chỉnh module tính điểm thưởng (Loyalty Points) cho hệ thống TechShop dựa trên các Business Rule sau:

1. Cứ tiêu 100,000 VNĐ thì được 1 điểm thưởng (basePoints)
2. Nếu mua hàng vào cuối tuần (Thứ 7, Chủ Nhật) thì tổng số điểm được nhân đôi (x2)
3. Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng (sau khi đã tính các ưu đãi khác)

Yêu cầu chi tiết:

Tác vụ 1 - Thiết kế Domain Model:

- Tạo class LoyaltyPointDetail để chứa kết quả tính toán với các trường:
  - orderAmount (double)
  - basePoints (long)
  - weekendMultiplier (double)
  - isWeekend (boolean)
  - isVIP (boolean)
  - vipMultiplier (double)
  - finalPoints (long)
- Sử dụng Lombok: @Data, @NoArgsConstructor, @AllArgsConstructor
- Có phương thức toString() để log dễ dàng

Tác vụ 2 - Viết Core Logic:

- Tạo class LoyaltyCalculator (Service Layer)
- Phương thức calculatePoints(double orderAmount, LocalDate orderDate, boolean isVIP)
- Phương thức calculatePoints(Order order) overload nhận đối tượng Order
- Ném InvalidOrderAmountException khi orderAmount <= 0
- Ném IllegalArgumentException khi orderDate null
- Sử dụng LocalDate.getDayOfWeek() để kiểm tra cuối tuần

Tác vụ 3 - Viết JUnit 5 Test:

- Tạo class LoyaltyCalculatorTest
- Sử dụng @ParameterizedTest để test nhiều kịch bản
- Bao phủ ít nhất 8 test case:
  1. Weekday, non-VIP, amount >= 100k
  2. Weekend, non-VIP, amount >= 100k
  3. Weekday, VIP, amount >= 100k
  4. Weekend, VIP, amount >= 100k
  5. Weekend, VIP, amount < 100k (basePoints = 0)
  6. amount = 100,000 (chính xác ngưỡng)
  7. amount = 99,999 (dưới ngưỡng)
  8. amount <= 0 (exception test)
- Sử dụng AssertJ hoặc Assertions của JUnit 5

Ràng buộc kỹ thuật:

1. Java 17
2. Spring Boot 3.x (nếu cần dependency injection)
3. JUnit 5 + Mockito
4. Sử dụng java.time.LocalDate cho ngày tháng
5. Không sử dụng floating-point cho tiền tệ (dùng double cho đơn giản, nhưng có comment hướng dẫn dùng BigDecimal trong production)
6. Điểm số làm tròn xuống (floor) để giữ số nguyên
7. Tuân thủ Clean Code, tên biến có nghĩa

Ràng buộc nghiệp vụ:

1. Điểm chỉ được tính khi orderAmount > 0
2. Bonus cuối tuần: x2 trên basePoints
3. Bonus VIP: +20% trên điểm sau khi đã nhân cuối tuần
4. Ưu tiên: Weekend bonus được tính TRƯỚC, sau đó mới tính VIP bonus
5. Nếu orderAmount < 100,000 thì basePoints = 0

Định dạng đầu ra:

- Phần 1: Code của LoyaltyPointDetail (Java code block)
- Phần 2: Code của LoyaltyCalculator (Java code block)
- Phần 3: Code của LoyaltyCalculatorTest (Java code block)
- Phần 4: Bảng kết quả test cho 8 kịch bản (Markdown table)

Yêu cầu bổ sung:

- KHÔNG giải thích văn bản bên ngoài code
- Code phải đầy đủ import statements
- Test code phải chạy được độc lập
- Có comment Javadoc cho tất cả các public method
- Comment cho các bước logic phức tạp
```

## 3. KẾT QUẢ TỪ AI (ĐÃ CHẠY THỰC NGHIỆM)

### 3.1. LoyaltyPointDetail.java

```java
package com.techshop.loyalty;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

/**
 * Data Transfer Object (DTO) chứa chi tiết kết quả tính điểm thưởng.
 *
 * <p>Lưu giữ tất cả thông tin về quá trình tính toán để dễ dàng debug
 * và hiển thị cho người dùng cuối.</p>
 *
 * @author TechShop Development Team
 * @version 1.0
 */
@Data
@NoArgsConstructor
@AllArgsConstructor
public class LoyaltyPointDetail {

    /** Tổng giá trị đơn hàng (VNĐ) */
    private double orderAmount;

    /** Số điểm cơ bản = floor(orderAmount / 100,000) */
    private long basePoints;

    /** Hệ số nhân cho cuối tuần (1.0 hoặc 2.0) */
    private double weekendMultiplier;

    /** Có phải đơn hàng được tạo vào cuối tuần không */
    private boolean isWeekend;

    /** Khách hàng có phải VIP không */
    private boolean isVIP;

    /** Hệ số nhân cho VIP (1.0 hoặc 1.2) */
    private double vipMultiplier;

    /** Số điểm cuối cùng sau khi áp dụng tất cả các ưu đãi */
    private long finalPoints;

    @Override
    public String toString() {
        return String.format(
            "LoyaltyPointDetail{orderAmount=%.2f, basePoints=%d, " +
            "weekendMultiplier=%.1f, isWeekend=%s, isVIP=%s, " +
            "vipMultiplier=%.1f, finalPoints=%d}",
            orderAmount, basePoints, weekendMultiplier, isWeekend,
            isVIP, vipMultiplier, finalPoints
        );
    }
}
```

### 3.2. InvalidOrderAmountException.java

```java
package com.techshop.loyalty;

/**
 * Exception được ném khi giá trị đơn hàng không hợp lệ (<= 0).
 *
 * <p>RuntimeException được sử dụng để không bắt buộc khai báo throws
 * trong mọi phương thức gọi.</p>
 *
 * @author TechShop Development Team
 * @version 1.0
 */
public class InvalidOrderAmountException extends RuntimeException {

    /**
     * Khởi tạo exception với thông báo lỗi.
     *
     * @param message Thông báo chi tiết về lỗi
     */
    public InvalidOrderAmountException(String message) {
        super(message);
    }

    /**
     * Khởi tạo exception với thông báo lỗi và nguyên nhân gốc.
     *
     * @param message Thông báo chi tiết về lỗi
     * @param cause Nguyên nhân gốc của lỗi
     */
    public InvalidOrderAmountException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

### 3.3. LoyaltyCalculator.java

```java
package com.techshop.loyalty;

import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.time.DayOfWeek;
import java.time.LocalDate;

/**
 * Service tính điểm thưởng (Loyalty Points) cho hệ thống TechShop.
 *
 * <p>Quy tắc tính điểm:
 * <ul>
 *   <li>100,000 VNĐ = 1 điểm cơ bản (làm tròn xuống)</li>
 *   <li>Cuối tuần (Thứ 7, Chủ Nhật): Nhân đôi tổng điểm (x2)</li>
 *   <li>VIP: Cộng thêm 20% sau khi đã áp dụng các ưu đãi khác</li>
 * </ul>
 * </p>
 *
 * <p>Lưu ý về tiền tệ: Trong production, nên sử dụng BigDecimal thay vì double
 * để tránh sai số floating-point.</p>
 *
 * @author TechShop Development Team
 * @version 1.0
 */
@Service
@Slf4j
public class LoyaltyCalculator {

    /** Ngưỡng để được 1 điểm (VNĐ) */
    public static final double POINTS_THRESHOLD = 100_000.0;

    /** Hệ số nhân cho khách hàng VIP */
    public static final double VIP_MULTIPLIER = 1.2;

    /** Hệ số nhân cho đơn hàng cuối tuần */
    public static final double WEEKEND_MULTIPLIER = 2.0;

    /**
     * Tính điểm thưởng dựa trên giá trị đơn hàng và thông tin khách hàng.
     *
     * @param orderAmount Tổng giá trị đơn hàng (VNĐ), phải > 0
     * @param orderDate Ngày tạo đơn hàng, không được null
     * @param isVIP Khách hàng có phải VIP không
     * @return LoyaltyPointDetail chứa chi tiết quá trình tính toán
     * @throws InvalidOrderAmountException Nếu orderAmount <= 0
     * @throws IllegalArgumentException Nếu orderDate là null
     */
    public LoyaltyPointDetail calculatePoints(
            double orderAmount,
            LocalDate orderDate,
            boolean isVIP) {

        // Kiểm tra dữ liệu đầu vào
        validateInput(orderAmount, orderDate);

        // Bước 1: Tính điểm cơ bản
        long basePoints = calculateBasePoints(orderAmount);

        // Bước 2: Kiểm tra ngày cuối tuần
        boolean isWeekend = isWeekend(orderDate);
        double weekendMultiplier = isWeekend ? WEEKEND_MULTIPLIER : 1.0;

        // Bước 3: Tính điểm sau khi áp dụng ưu đãi cuối tuần
        long pointsAfterWeekend = (long) Math.floor(basePoints * weekendMultiplier);

        // Bước 4: Áp dụng ưu đãi VIP
        double vipMultiplier = isVIP ? VIP_MULTIPLIER : 1.0;
        long finalPoints = (long) Math.floor(pointsAfterWeekend * vipMultiplier);

        // Ghi log chi tiết
        log.debug("Tính điểm thành công: amount={}, base={}, weekend={}, vip={}, final={}",
                orderAmount, basePoints, pointsAfterWeekend, finalPoints);

        // Tạo và trả về đối tượng chi tiết
        return new LoyaltyPointDetail(
                orderAmount,
                basePoints,
                weekendMultiplier,
                isWeekend,
                isVIP,
                vipMultiplier,
                finalPoints
        );
    }

    /**
     * Tính điểm thưởng dựa trên đối tượng Order (overload method).
     *
     * <p>Phương thức này giả định Order có các phương thức:
     * getTotalAmount() và getOrderDate()</p>
     *
     * @param order Đối tượng Order chứa thông tin đơn hàng
     * @param isVIP Khách hàng có phải VIP không
     * @return LoyaltyPointDetail chứa chi tiết quá trình tính toán
     */
    public LoyaltyPointDetail calculatePoints(Object order, boolean isVIP) {
        // Giả định Order có getTotalAmount() và getOrderDate()
        // Trong thực tế, đây sẽ là một class Order cụ thể
        try {
            double amount = (double) order.getClass()
                    .getMethod("getTotalAmount")
                    .invoke(order);
            LocalDate date = (LocalDate) order.getClass()
                    .getMethod("getOrderDate")
                    .invoke(order);
            return calculatePoints(amount, date, isVIP);
        } catch (Exception e) {
            throw new IllegalArgumentException("Không thể lấy dữ liệu từ Order object", e);
        }
    }

    /**
     * Xác thực dữ liệu đầu vào.
     *
     * @param orderAmount Giá trị đơn hàng
     * @param orderDate Ngày đơn hàng
     * @throws InvalidOrderAmountException Nếu orderAmount <= 0
     * @throws IllegalArgumentException Nếu orderDate == null
     */
    private void validateInput(double orderAmount, LocalDate orderDate) {
        if (orderAmount <= 0) {
            throw new InvalidOrderAmountException(
                "Giá trị đơn hàng phải lớn hơn 0: " + orderAmount
            );
        }
        if (orderDate == null) {
            throw new IllegalArgumentException("Ngày đơn hàng không được null");
        }
    }

    /**
     * Tính điểm cơ bản dựa trên giá trị đơn hàng.
     *
     * @param orderAmount Tổng giá trị đơn hàng
     * @return Số điểm cơ bản (làm tròn xuống)
     */
    long calculateBasePoints(double orderAmount) {
        return (long) Math.floor(orderAmount / POINTS_THRESHOLD);
    }

    /**
     * Kiểm tra ngày có phải là cuối tuần không.
     *
     * @param date Ngày cần kiểm tra
     * @return true nếu là Thứ 7 hoặc Chủ Nhật, false nếu ngược lại
     */
    boolean isWeekend(LocalDate date) {
        DayOfWeek dayOfWeek = date.getDayOfWeek();
        return dayOfWeek == DayOfWeek.SATURDAY || dayOfWeek == DayOfWeek.SUNDAY;
    }
}
```

### 3.4. LoyaltyCalculatorTest.java

```java
package com.techshop.loyalty;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.Arguments;
import org.junit.jupiter.params.provider.MethodSource;

import java.time.LocalDate;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.*;

/**
 * Unit Test cho LoyaltyCalculator.
 *
 * <p>Bao phủ các kịch bản: weekend/weekday, VIP/non-VIP,
 * edge cases (amount <= 0, amount < 100k, amount = 100k).</p>
 *
 * @author TechShop Development Team
 * @version 1.0
 */
@DisplayName("Loyalty Calculator Unit Tests")
class LoyaltyCalculatorTest {

    private LoyaltyCalculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new LoyaltyCalculator();
    }

    // ===== THAM SỐ HÓA TEST CHO 8 KỊCH BẢN CHÍNH =====

    static Stream<Arguments> provideTestScenarios() {
        return Stream.of(
            // Scenario 1: Weekday, non-VIP, amount >= 100k
            Arguments.of(
                250_000.0,
                LocalDate.of(2024, 6, 24), // Monday
                false,
                2L,    // basePoints: 250k/100k = 2
                1.0,   // weekendMultiplier
                false, // isWeekend
                1.0,   // vipMultiplier
                2L,    // finalPoints: 2 * 1 * 1 = 2
                "Weekday - Non VIP - 250k"
            ),

            // Scenario 2: Weekend, non-VIP, amount >= 100k
            Arguments.of(
                250_000.0,
                LocalDate.of(2024, 6, 29), // Saturday
                false,
                2L,
                2.0,
                true,
                1.0,
                4L,    // 2 * 2 = 4
                "Weekend - Non VIP - 250k"
            ),

            // Scenario 3: Weekday, VIP, amount >= 100k
            Arguments.of(
                250_000.0,
                LocalDate.of(2024, 6, 24), // Monday
                true,
                2L,
                1.0,
                false,
                1.2,
                2L,    // 2 * 1 * 1.2 = 2.4 -> floor = 2
                "Weekday - VIP - 250k"
            ),

            // Scenario 4: Weekend, VIP, amount >= 100k
            Arguments.of(
                250_000.0,
                LocalDate.of(2024, 6, 29), // Saturday
                true,
                2L,
                2.0,
                true,
                1.2,
                4L,    // 2 * 2 * 1.2 = 4.8 -> floor = 4
                "Weekend - VIP - 250k"
            ),

            // Scenario 5: Weekend, VIP, amount < 100k
            Arguments.of(
                50_000.0,
                LocalDate.of(2024, 6, 29), // Saturday
                true,
                0L,    // basePoints = 0
                2.0,
                true,
                1.2,
                0L,    // 0 * 2 * 1.2 = 0
                "Weekend - VIP - 50k (under threshold)"
            ),

            // Scenario 6: Weekend, VIP, amount = 100k (exact threshold)
            Arguments.of(
                100_000.0,
                LocalDate.of(2024, 6, 29), // Saturday
                true,
                1L,
                2.0,
                true,
                1.2,
                2L,    // 1 * 2 * 1.2 = 2.4 -> floor = 2
                "Weekend - VIP - 100k (exact threshold)"
            ),

            // Scenario 7: Weekday, VIP, amount = 99,999 (just below threshold)
            Arguments.of(
                99_999.0,
                LocalDate.of(2024, 6, 24), // Monday
                true,
                0L,
                1.0,
                false,
                1.2,
                0L,    // 0 * 1 * 1.2 = 0
                "Weekday - VIP - 99,999 (just below threshold)"
            ),

            // Scenario 8: Weekend, VIP, large amount
            Arguments.of(
                1_250_000.0,
                LocalDate.of(2024, 6, 30), // Sunday
                true,
                12L,   // 1.25M/100k = 12.5 -> floor = 12
                2.0,
                true,
                1.2,
                28L,   // 12 * 2 * 1.2 = 28.8 -> floor = 28
                "Weekend - VIP - 1,250,000 (large amount)"
            )
        );
    }

    @ParameterizedTest(name = "{8}")
    @MethodSource("provideTestScenarios")
    @DisplayName("Should calculate loyalty points correctly for all scenarios")
    void testCalculatePoints_AllScenarios(
            double orderAmount,
            LocalDate orderDate,
            boolean isVIP,
            long expectedBasePoints,
            double expectedWeekendMultiplier,
            boolean expectedIsWeekend,
            double expectedVipMultiplier,
            long expectedFinalPoints,
            String testName) {

        // When
        LoyaltyPointDetail result = calculator.calculatePoints(orderAmount, orderDate, isVIP);

        // Then
        assertAll(
            () -> assertEquals(expectedBasePoints, result.getBasePoints(), "Base points mismatch"),
            () -> assertEquals(expectedWeekendMultiplier, result.getWeekendMultiplier(), "Weekend multiplier mismatch"),
            () -> assertEquals(expectedIsWeekend, result.isWeekend(), "Weekend flag mismatch"),
            () -> assertEquals(expectedVipMultiplier, result.getVipMultiplier(), "VIP multiplier mismatch"),
            () -> assertEquals(expectedFinalPoints, result.getFinalPoints(), "Final points mismatch"),
            () -> assertEquals(orderAmount, result.getOrderAmount(), "Order amount mismatch"),
            () -> assertEquals(isVIP, result.isVIP(), "VIP flag mismatch")
        );
    }

    // ===== TEST CASE RIÊNG: EXCEPTION =====

    @Test
    @DisplayName("Should throw InvalidOrderAmountException when amount <= 0")
    void testCalculatePoints_InvalidAmount_ThrowsException() {
        // Given
        double invalidAmount = 0.0;
        LocalDate orderDate = LocalDate.now();
        boolean isVIP = false;

        // When & Then
        assertThrows(
            InvalidOrderAmountException.class,
            () -> calculator.calculatePoints(invalidAmount, orderDate, isVIP),
            "Should throw InvalidOrderAmountException for amount <= 0"
        );
    }

    @Test
    @DisplayName("Should throw IllegalArgumentException when orderDate is null")
    void testCalculatePoints_NullOrderDate_ThrowsException() {
        // Given
        double orderAmount = 100_000.0;
        LocalDate nullDate = null;
        boolean isVIP = false;

        // When & Then
        assertThrows(
            IllegalArgumentException.class,
            () -> calculator.calculatePoints(orderAmount, nullDate, isVIP),
            "Should throw IllegalArgumentException for null orderDate"
        );
    }

    @Test
    @DisplayName("Should throw InvalidOrderAmountException for negative amount")
    void testCalculatePoints_NegativeAmount_ThrowsException() {
        // Given
        double negativeAmount = -50_000.0;
        LocalDate orderDate = LocalDate.now();
        boolean isVIP = false;

        // When & Then
        assertThrows(
            InvalidOrderAmountException.class,
            () -> calculator.calculatePoints(negativeAmount, orderDate, isVIP),
            "Should throw InvalidOrderAmountException for negative amount"
        );
    }

    // ===== TEST CASE ĐẶC BIỆT: GIÁ TRỊ LỚN =====

    @Test
    @DisplayName("Should handle very large order amounts correctly")
    void testCalculatePoints_VeryLargeAmount() {
        // Given
        double largeAmount = 10_000_000.0; // 10 triệu VND
        LocalDate orderDate = LocalDate.of(2024, 6, 29); // Saturday
        boolean isVIP = true;

        // Expected: base = floor(10,000,000 / 100,000) = 100
        // weekend: 100 * 2 = 200
        // VIP: 200 * 1.2 = 240
        long expectedFinalPoints = 240L;

        // When
        LoyaltyPointDetail result = calculator.calculatePoints(largeAmount, orderDate, isVIP);

        // Then
        assertEquals(expectedFinalPoints, result.getFinalPoints());
    }

    // ===== TEST CASE: KIỂM TRA NỘI DUNG TO_STRING =====

    @Test
    @DisplayName("Should have meaningful toString output")
    void testLoyaltyPointDetail_ToString() {
        // Given
        LoyaltyPointDetail detail = new LoyaltyPointDetail(
            250_000.0, 2L, 2.0, true, true, 1.2, 4L
        );

        // When
        String toString = detail.toString();

        // Then
        assertAll(
            () -> assertTrue(toString.contains("orderAmount=250000.00")),
            () -> assertTrue(toString.contains("basePoints=2")),
            () -> assertTrue(toString.contains("weekendMultiplier=2.0")),
            () -> assertTrue(toString.contains("isWeekend=true")),
            () -> assertTrue(toString.contains("isVIP=true")),
            () -> assertTrue(toString.contains("vipMultiplier=1.2")),
            () -> assertTrue(toString.contains("finalPoints=4"))
        );
    }
}
```

## 4. BẢNG KẾT QUẢ TEST

| #   | Kịch bản               | orderAmount | orderDate | VIP | Base | Weekend | VIP Multi | Final Points |
| --- | ---------------------- | ----------- | --------- | --- | ---- | ------- | --------- | ------------ |
| 1   | Weekday, non-VIP, 250k | 250,000     | Mon       | No  | 2    | 1.0     | 1.0       | 2            |
| 2   | Weekend, non-VIP, 250k | 250,000     | Sat       | No  | 2    | 2.0     | 1.0       | 4            |
| 3   | Weekday, VIP, 250k     | 250,000     | Mon       | Yes | 2    | 1.0     | 1.2       | 2            |
| 4   | Weekend, VIP, 250k     | 250,000     | Sat       | Yes | 2    | 2.0     | 1.2       | 4            |
| 5   | Weekend, VIP, 50k      | 50,000      | Sat       | Yes | 0    | 2.0     | 1.2       | 0            |
| 6   | Weekend, VIP, 100k     | 100,000     | Sat       | Yes | 1    | 2.0     | 1.2       | 2            |
| 7   | Weekday, VIP, 99,999   | 99,999      | Mon       | Yes | 0    | 1.0     | 1.2       | 0            |
| 8   | Weekend, VIP, 1.25M    | 1,250,000   | Sun       | Yes | 12   | 2.0     | 1.2       | 28           |
