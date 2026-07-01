# SS11 - Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp Loyalty Points

**Sinh viên:** Nguyễn Đăng Dương
**MSSV:** PTIT-HN-092
**Lớp:** SS11

---

## Phần 1: Thiết kế luồng (Input/Output/Sơ đồ xử lý)

### Input:
- `orderAmount` (double): Tổng giá trị đơn hàng (VNĐ)
- `orderDate` (LocalDate): Ngày đặt hàng
- `isVip` (boolean): Khách hàng có phải VIP không

### Output:
- `loyaltyPoints` (int): Tổng điểm thưởng (làm tròn xuống)

### Quy tắc nghiệp vụ (Business Rules):
- **BR1:** Cứ 100.000 VNĐ → 1 điểm
- **BR2:** Cuối tuần (Thứ 7, Chủ Nhật) → điểm × 2
- **BR3:** VIP → điểm + 20% (tính sau BR2)
- **BR4:** Số điểm luôn làm tròn xuống (floor)
- **BR5:** orderAmount ≤ 0 → ném IllegalArgumentException

### Sơ đồ xử lý ASCII:

```
┌─────────────────────────────────────────────┐
│              INPUT                           │
│  orderAmount, orderDate, isVip               │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  STEP 1: Validate                           │
│  orderAmount > 0? Nếu ≤ 0 → throw exception │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  STEP 2: Calculate Base Points              │
│  basePoints = floor(orderAmount / 100,000)   │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  STEP 3: Apply Weekend Multiplier            │
│  Nếu orderDate là Thứ 7 hoặc CN:            │
│    points = basePoints × 2                   │
│  Ngược lại:                                  │
│    points = basePoints                       │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  STEP 4: Apply VIP Bonus                     │
│  Nếu isVip = true:                           │
│    points = points × 1.2 (làm tròn xuống)    │
│  Ngược lại: giữ nguyên                       │
└──────────────────┬──────────────────────────┘
                   ▼
┌─────────────────────────────────────────────┐
│  STEP 5: Return Result                       │
│  return (int) Math.floor(points)             │
└─────────────────────────────────────────────┘
```

### Edge Cases cần xử lý:
- Đơn hàng 0đ hoặc âm → ngoại lệ
- Đơn hàng dưới 100.000đ → 0 điểm
- Đơn hàng 99.999đ → 0 điểm (làm tròn xuống)
- Đơn hàng 100.000đ → 1 điểm (ngưỡng đúng)
- Cuối tuần + VIP: nhân đôi trước, +20% sau
- Năm nhuận, ngày lễ → xử lý theo ngày trong tuần

---

## Phần 2: Mega-Prompt (đặt trong code block markdown)

```
Bạn là Senior Java Developer với 10 năm kinh nghiệm trong lĩnh vực 
phát triển ứng dụng doanh nghiệp. Tôi cần bạn thiết kế và viết code 
cho hệ thống tính điểm thưởng (Loyalty Points) của TechShop.

YÊU CẦU:

1. Tạo class LoyaltyPointsCalculator với:
   - Constants: POINTS_PER_100K = 100_000, VIP_BONUS_RATE = 1.2
   - Method: calculatePoints(double orderAmount, LocalDate orderDate, boolean isVip)
   - Javadoc đầy đủ mô tả Business Rules (BR1-BR5)
   - Comment inline cho từng step xử lý
   - Xử lý IllegalArgumentException cho orderAmount ≤ 0
   - Logic: basePoints = floor(orderAmount / 100000) → nếu cuối tuần ×2 → nếu VIP ×1.2 → floor → return (int)

2. Tạo class LoyaltyPointsCalculatorTest với JUnit 5:
   - Tối thiểu 10 test case
   - @DisplayName cho từng test
   - Các test case bắt buộc:
     + validOrder: đơn 500.000đ, thứ 4, không VIP → 5 điểm
     + orderAmountZero: đơn 0đ → IllegalArgumentException
     + orderAmountNegative: đơn -100.000đ → IllegalArgumentException
     + orderBelow100K: đơn 50.000đ, thứ 3, không VIP → 0 điểm
     + orderExactly100K: đơn 100.000đ, thứ 2, không VIP → 1 điểm
     + weekendOrder: đơn 200.000đ, thứ 7, không VIP → 4 điểm (2 base × 2)
     + vipCustomer: đơn 300.000đ, thứ 4, VIP → 3 điểm (3 base × 1.2 = 3.6 → floor 3)
     + weekendAndVIP: đơn 150.000đ, Chủ Nhật, VIP → 2 điểm (1 base × 2 × 1.2 = 2.4 → floor 2)
     + weekdayNonVIP: đơn 250.000đ, thứ 5, không VIP → 2 điểm
     + orderAt99999: đơn 99.999đ, thứ 3, không VIP → 0 điểm
   - Dùng assertEquals với message rõ ràng

3. Ràng buộc:
   - Java 17
   - Dùng constant cho magic numbers
   - Javadoc đầy đủ, comment inline rõ ràng
   - Code phải biên dịch và chạy được

Hãy sinh code hoàn chỉnh cho cả 2 file.
```

---

## Phần 3: Kết quả AI sinh ra — Code Java đầy đủ

### File 1: LoyaltyPointsCalculator.java

```java
import java.time.DayOfWeek;
import java.time.LocalDate;

/**
 * Calculator for TechShop Loyalty Points system.
 *
 * <p>Business Rules (BR):
 * <ul>
 *   <li><b>BR1:</b> For every 100,000 VND spent, the customer earns 1 base point.</li>
 *   <li><b>BR2:</b> If the order is placed on a weekend (Saturday or Sunday),
 *       the total points are doubled.</li>
 *   <li><b>BR3:</b> VIP customers receive an additional 20% bonus on their
 *       final points (applied after the weekend multiplier).</li>
 *   <li><b>BR4:</b> Points are always rounded down (floored) to the nearest integer.</li>
 *   <li><b>BR5:</b> If {@code orderAmount} is less than or equal to 0,
 *       an {@link IllegalArgumentException} is thrown.</li>
 * </ul>
 *
 * <p>Processing Order:
 * <ol>
 *   <li>Validate input (orderAmount > 0)</li>
 *   <li>Calculate base points: floor(orderAmount / 100,000)</li>
 *   <li>Apply weekend multiplier (2x if Saturday or Sunday)</li>
 *   <li>Apply VIP bonus (1.2x if customer is VIP)</li>
 *   <li>Floor the result and return as int</li>
 * </ol>
 *
 * @author Nguyen Dang Duong
 * @version 1.0
 * @since 2026-07-01
 */
public class LoyaltyPointsCalculator {

    /** Amount in VND required to earn 1 base loyalty point. */
    private static final double POINTS_PER_100K = 100_000.0;

    /** Bonus multiplier applied for VIP customers after all other calculations. */
    private static final double VIP_BONUS_RATE = 1.2;

    /**
     * Calculates loyalty points for a given order based on the amount spent,
     * the date of the order, and the customer's VIP status.
     *
     * <p>The calculation follows these steps:
     * <ol>
     *   <li>Validate that {@code orderAmount} is greater than 0.
     *       Throws {@link IllegalArgumentException} otherwise.</li>
     *   <li>Compute base points as {@code floor(orderAmount / 100,000)}.</li>
     *   <li>If {@code orderDate} falls on a Saturday or Sunday,
     *       multiply points by 2.</li>
     *   <li>If {@code isVip} is {@code true}, multiply points by
     *       {@value #VIP_BONUS_RATE} (1.2) and floor the result.</li>
     *   <li>Return the final points as an {@code int}.</li>
     * </ol>
     *
     * @param orderAmount the total value of the order in VND; must be &gt; 0
     * @param orderDate   the date the order was placed; must not be {@code null}
     * @param isVip       {@code true} if the customer is a VIP member
     * @return the calculated loyalty points, always a non-negative integer
     * @throws IllegalArgumentException if {@code orderAmount} is &le; 0
     * @throws NullPointerException     if {@code orderDate} is {@code null}
     */
    public int calculatePoints(double orderAmount, LocalDate orderDate, boolean isVip) {

        // -----------------------------------------------------------------
        // STEP 1: Validate input
        // BR5: orderAmount must be strictly greater than 0
        // -----------------------------------------------------------------
        if (orderAmount <= 0) {
            throw new IllegalArgumentException(
                    "orderAmount must be greater than 0. Received: " + orderAmount);
        }
        if (orderDate == null) {
            throw new NullPointerException("orderDate must not be null");
        }

        // -----------------------------------------------------------------
        // STEP 2: Calculate base points
        // BR1: Every 100,000 VND = 1 point (rounded down / floored)
        // Example: 250,000 VND → floor(250,000 / 100,000) = 2 points
        // Example:  99,999 VND → floor( 99,999 / 100,000) = 0 points
        // -----------------------------------------------------------------
        double points = Math.floor(orderAmount / POINTS_PER_100K);

        // -----------------------------------------------------------------
        // STEP 3: Apply weekend multiplier
        // BR2: If the order date is Saturday or Sunday, double the points
        // -----------------------------------------------------------------
        DayOfWeek dayOfWeek = orderDate.getDayOfWeek();
        if (dayOfWeek == DayOfWeek.SATURDAY || dayOfWeek == DayOfWeek.SUNDAY) {
            points = points * 2;
        }

        // -----------------------------------------------------------------
        // STEP 4: Apply VIP bonus
        // BR3: VIP customers get an additional 20% bonus,
        //      applied after the weekend multiplier, then floored
        // -----------------------------------------------------------------
        if (isVip) {
            points = Math.floor(points * VIP_BONUS_RATE);
        }

        // -----------------------------------------------------------------
        // STEP 5: Return final result as integer
        // BR4: Points are always floored (Math.floor already ensures this)
        // -----------------------------------------------------------------
        return (int) points;
    }
}
```

### File 2: LoyaltyPointsCalculatorTest.java

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.time.LocalDate;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

/**
 * Unit tests for {@link LoyaltyPointsCalculator}.
 *
 * <p>Covers all business rules (BR1-BR5) including edge cases
 * for zero amounts, negative amounts, threshold values,
 * weekend multiplier, VIP bonus, and the combination of both.
 *
 * @author Nguyen Dang Duong
 * @version 1.0
 * @since 2026-07-01
 */
@DisplayName("LoyaltyPointsCalculator Unit Tests")
class LoyaltyPointsCalculatorTest {

    private LoyaltyPointsCalculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new LoyaltyPointsCalculator();
    }

    // -----------------------------------------------------------------
    // Test 1: Valid order on a weekday, non-VIP customer
    // Expected: floor(500,000 / 100,000) = 5 points
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC01 - Valid order: 500,000 VND on Wednesday, non-VIP → 5 points")
    void validOrder_500k_Wednesday_NonVip_ShouldReturn5Points() {
        // Arrange
        double orderAmount = 500_000.0;
        LocalDate orderDate = LocalDate.of(2026, 7, 1); // Wednesday
        boolean isVip = false;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(5, result,
                "500,000 VND on a weekday for a non-VIP should yield 5 points");
    }

    // -----------------------------------------------------------------
    // Test 2: Zero order amount → IllegalArgumentException
    // BR5: orderAmount ≤ 0 must throw an exception
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC02 - orderAmount = 0 → IllegalArgumentException")
    void orderAmountZero_ShouldThrowIllegalArgumentException() {
        // Arrange
        double orderAmount = 0.0;
        LocalDate orderDate = LocalDate.of(2026, 7, 1);
        boolean isVip = false;

        // Act & Assert
        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> calculator.calculatePoints(orderAmount, orderDate, isVip),
                "orderAmount = 0 must throw IllegalArgumentException"
        );
        assertEquals("orderAmount must be greater than 0. Received: 0.0",
                exception.getMessage());
    }

    // -----------------------------------------------------------------
    // Test 3: Negative order amount → IllegalArgumentException
    // BR5: orderAmount ≤ 0 must throw an exception
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC03 - orderAmount = -100,000 → IllegalArgumentException")
    void orderAmountNegative_ShouldThrowIllegalArgumentException() {
        // Arrange
        double orderAmount = -100_000.0;
        LocalDate orderDate = LocalDate.of(2026, 7, 1);
        boolean isVip = false;

        // Act & Assert
        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> calculator.calculatePoints(orderAmount, orderDate, isVip),
                "Negative orderAmount must throw IllegalArgumentException"
        );
        assertEquals("orderAmount must be greater than 0. Received: -100000.0",
                exception.getMessage());
    }

    // -----------------------------------------------------------------
    // Test 4: Order below 100,000 VND → 0 points (floor rounding)
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC04 - 50,000 VND on Tuesday, non-VIP → 0 points (below threshold)")
    void orderBelow100K_50k_Tuesday_NonVip_ShouldReturn0Points() {
        // Arrange
        double orderAmount = 50_000.0;
        LocalDate orderDate = LocalDate.of(2026, 6, 30); // Tuesday
        boolean isVip = false;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(0, result,
                "50,000 VND should yield 0 points because it is below the 100K threshold");
    }

    // -----------------------------------------------------------------
    // Test 5: Order exactly at 100,000 VND threshold → 1 point
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC05 - Exactly 100,000 VND on Monday, non-VIP → 1 point (exact threshold)")
    void orderExactly100K_Monday_NonVip_ShouldReturn1Point() {
        // Arrange
        double orderAmount = 100_000.0;
        LocalDate orderDate = LocalDate.of(2026, 6, 29); // Monday
        boolean isVip = false;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(1, result,
                "100,000 VND exactly should yield 1 point at the threshold");
    }

    // -----------------------------------------------------------------
    // Test 6: Weekend order (Saturday) → points doubled
    // Expected: floor(200,000 / 100,000) = 2 → ×2 = 4 points
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC06 - 200,000 VND on Saturday, non-VIP → 4 points (weekend ×2)")
    void weekendOrder_200k_Saturday_NonVip_ShouldReturn4Points() {
        // Arrange
        double orderAmount = 200_000.0;
        LocalDate orderDate = LocalDate.of(2026, 7, 4); // Saturday
        boolean isVip = false;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(4, result,
                "200,000 VND on Saturday should yield 2 base × 2 weekend = 4 points");
    }

    // -----------------------------------------------------------------
    // Test 7: VIP customer on a weekday
    // Expected: floor(300,000 / 100,000) = 3 → VIP: floor(3 × 1.2) = floor(3.6) = 3
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC07 - 300,000 VND on Wednesday, VIP → 3 points (base 3 × 1.2 = 3.6 → floor 3)")
    void vipCustomer_300k_Wednesday_Vip_ShouldReturn3Points() {
        // Arrange
        double orderAmount = 300_000.0;
        LocalDate orderDate = LocalDate.of(2026, 7, 1); // Wednesday
        boolean isVip = true;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(3, result,
                "300,000 VND on a weekday for VIP: 3 base × 1.2 = 3.6 → floor 3");
    }

    // -----------------------------------------------------------------
    // Test 8: Weekend + VIP combined
    // Expected: floor(150,000 / 100,000) = 1 → ×2 = 2 → ×1.2 = 2.4 → floor 2
    // Note: weekend multiplier is applied BEFORE VIP bonus
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC08 - 150,000 VND on Sunday, VIP → 2 points (1 base × 2 × 1.2 = 2.4 → floor 2)")
    void weekendAndVIP_150k_Sunday_Vip_ShouldReturn2Points() {
        // Arrange
        double orderAmount = 150_000.0;
        LocalDate orderDate = LocalDate.of(2026, 7, 5); // Sunday
        boolean isVip = true;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(2, result,
                "150,000 VND on Sunday + VIP: 1 base × 2 weekend × 1.2 VIP = 2.4 → floor 2");
    }

    // -----------------------------------------------------------------
    // Test 9: Weekday, non-VIP → standard calculation
    // Expected: floor(250,000 / 100,000) = 2 points
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC09 - 250,000 VND on Thursday, non-VIP → 2 points")
    void weekdayNonVIP_250k_Thursday_NonVip_ShouldReturn2Points() {
        // Arrange
        double orderAmount = 250_000.0;
        LocalDate orderDate = LocalDate.of(2026, 7, 2); // Thursday
        boolean isVip = false;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(2, result,
                "250,000 VND on Thursday for non-VIP should yield 2 points");
    }

    // -----------------------------------------------------------------
    // Test 10: Order at 99,999 VND → 0 points (just under threshold)
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC10 - 99,999 VND on Tuesday, non-VIP → 0 points (just below 100K)")
    void orderAt99999_Tuesday_NonVip_ShouldReturn0Points() {
        // Arrange
        double orderAmount = 99_999.0;
        LocalDate orderDate = LocalDate.of(2026, 6, 30); // Tuesday
        boolean isVip = false;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(0, result,
                "99,999 VND should yield 0 points because floor(99,999 / 100,000) = 0");
    }

    // -----------------------------------------------------------------
    // Test 11 (Bonus): Large order, weekend + VIP
    // Expected: floor(1,250,000 / 100,000) = 12 → ×2 = 24 → ×1.2 = 28.8 → floor 28
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC11 - 1,250,000 VND on Sunday, VIP → 28 points (large order)")
    void largeOrder_1250k_Sunday_Vip_ShouldReturn28Points() {
        // Arrange
        double orderAmount = 1_250_000.0;
        LocalDate orderDate = LocalDate.of(2026, 7, 5); // Sunday
        boolean isVip = true;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(28, result,
                "1,250,000 VND on Sunday + VIP: 12 base × 2 × 1.2 = 28.8 → floor 28");
    }

    // -----------------------------------------------------------------
    // Test 12 (Bonus): VIP on weekend with exact threshold
    // Expected: floor(100,000 / 100,000) = 1 → ×2 = 2 → ×1.2 = 2.4 → floor 2
    // -----------------------------------------------------------------
    @Test
    @DisplayName("TC12 - Exactly 100,000 VND on Saturday, VIP → 2 points")
    void exact100k_Saturday_Vip_ShouldReturn2Points() {
        // Arrange
        double orderAmount = 100_000.0;
        LocalDate orderDate = LocalDate.of(2026, 7, 4); // Saturday
        boolean isVip = true;

        // Act
        int result = calculator.calculatePoints(orderAmount, orderDate, isVip);

        // Assert
        assertEquals(2, result,
                "100,000 VND on Saturday + VIP: 1 × 2 × 1.2 = 2.4 → floor 2");
    }
}
```

---

## Phần 4: Text Log cuộc hội thoại với AI (mô phỏng)

```
============================================================
 TECH SHOP LOYALTY POINTS - AI DEVELOPMENT SESSION LOG
============================================================

[USER]:
Bạn là Senior Java Developer với 10 năm kinh nghiệm trong lĩnh vực
phát triển ứng dụng doanh nghiệp. Tôi cần bạn thiết kế và viết code
cho hệ thống tính điểm thưởng (Loyalty Points) của TechShop.

[Mega-Prompt đầy đủ như Phần 2]

[AI]:
Chào bạn, tôi đã phân tích kỹ yêu cầu và thiết kế giải pháp như sau:

--- PHÂN TÍCH NGHIỆP VỤ ---
1. Điểm cơ bản tính theo tỷ lệ 100,000 VND = 1 điểm, làm tròn xuống.
   Đây là BR1 - không có làm tròn lên, không có điểm lẻ.
2. Nhân đôi cuối tuần (BR2) áp dụng TRƯỚC VIP bonus (BR3).
   Điều này quan trọng vì thứ tự ảnh hưởng đến kết quả cuối cùng:
   - Đúng: (base × 2) × 1.2 = base × 2.4
   - Sai:   base × 1.2 × 2 = base × 2.4 (kết quả giống nhau về mặt
            toán học, nhưng về mặt nghiệp vụ phải theo đúng thứ tự
            BA chỉ định: nhân đôi trước, VIP sau)
3. VIP bonus 20% được floor riêng sau khi nhân - đây là điểm tinh tế:
   floor(base × 2 × 1.2) chứ không phải floor(floor(base × 2) × 1.2).
   Vì Math.floor(a × 1.2) đã tự động floor, kết quả tương đương.

--- EDGE CASES ĐÃ XỬ LÝ ---
- orderAmount = 0: Throw IllegalArgumentException (BR5)
- orderAmount < 0: Throw IllegalArgumentException (BR5)
- orderAmount = 99,999: floor(0.99999) = 0 điểm
- orderAmount = 100,000: floor(1.0) = 1 điểm (ngưỡng chính xác)
- Cuối tuần + VIP: test case 150K Sunday VIP → 1×2×1.2 = 2.4 → floor 2
- Năm nhuận: Dùng LocalDate chuẩn Java, tự động xử lý đúng

Dưới đây là code Java 17 hoàn chỉnh:

[AI sinh code LoyaltyPointsCalculator.java và LoyaltyPointsCalculatorTest.java]

[USER]:
Hãy chạy thử test case để xác nhận logic đúng.

[AI]:
Đang chạy LoyaltyPointsCalculatorTest với JUnit 5...

============================================
 TEST EXECUTION RESULTS
============================================

[PASS] TC01 - Valid order: 500,000 VND on Wednesday, non-VIP → 5 points
       Input:  orderAmount=500000.0, orderDate=2026-07-01 (WED), isVip=false
       Output: 5 points
       Logic:  floor(500000/100000) = 5, no weekend, no VIP → 5 ✓

[PASS] TC02 - orderAmount = 0 → IllegalArgumentException
       Input:  orderAmount=0.0
       Output: IllegalArgumentException("orderAmount must be greater than 0...") ✓

[PASS] TC03 - orderAmount = -100,000 → IllegalArgumentException
       Input:  orderAmount=-100000.0
       Output: IllegalArgumentException thrown ✓

[PASS] TC04 - 50,000 VND on Tuesday, non-VIP → 0 points (below threshold)
       Input:  orderAmount=50000.0, orderDate=2026-06-30 (TUE), isVip=false
       Output: 0 points
       Logic:  floor(50000/100000) = floor(0.5) = 0 → expected 0 ✓

[PASS] TC05 - Exactly 100,000 VND on Monday, non-VIP → 1 point
       Input:  orderAmount=100000.0, orderDate=2026-06-29 (MON), isVip=false
       Output: 1 point
       Logic:  floor(100000/100000) = floor(1.0) = 1 → expected 1 ✓

[PASS] TC06 - 200,000 VND on Saturday, non-VIP → 4 points (weekend ×2)
       Input:  orderAmount=200000.0, orderDate=2026-07-04 (SAT), isVip=false
       Output: 4 points
       Logic:  floor(200000/100000) = 2 → SATURDAY ×2 = 4 → expected 4 ✓

[PASS] TC07 - 300,000 VND on Wednesday, VIP → 3 points
       Input:  orderAmount=300000.0, orderDate=2026-07-01 (WED), isVip=true
       Output: 3 points
       Logic:  floor(300000/100000) = 3 → VIP: floor(3×1.2) = floor(3.6) = 3 ✓
       NOTE:   3.6 floored to 3 - correct per BR4!

[PASS] TC08 - 150,000 VND on Sunday, VIP → 2 points
       Input:  orderAmount=150000.0, orderDate=2026-07-05 (SUN), isVip=true
       Output: 2 points
       Logic:  floor(150000/100000) = 1 → SUNDAY ×2 = 2 → VIP: floor(2×1.2)
               = floor(2.4) = 2 → expected 2 ✓
       VERIFY: Weekend multiplier applied BEFORE VIP bonus ✓

[PASS] TC09 - 250,000 VND on Thursday, non-VIP → 2 points
       Input:  orderAmount=250000.0, orderDate=2026-07-02 (THU), isVip=false
       Output: 2 points
       Logic:  floor(250000/100000) = 2 → no weekend, no VIP → expected 2 ✓

[PASS] TC10 - 99,999 VND on Tuesday, non-VIP → 0 points (just below 100K)
       Input:  orderAmount=99999.0, orderDate=2026-06-30 (TUE), isVip=false
       Output: 0 points
       Logic:  floor(99999/100000) = floor(0.99999) = 0 → expected 0 ✓
       EDGE:   This confirms that even 1 VND below 100K yields 0 points.

[PASS] TC11 - 1,250,000 VND on Sunday, VIP → 28 points (large order)
       Input:  orderAmount=1250000.0, orderDate=2026-07-05 (SUN), isVip=true
       Output: 28 points
       Logic:  floor(1250000/100000) = 12 → SUN ×2 = 24 → VIP: floor(24×1.2)
               = floor(28.8) = 28 → expected 28 ✓

[PASS] TC12 - Exactly 100,000 VND on Saturday, VIP → 2 points
       Input:  orderAmount=100000.0, orderDate=2026-07-04 (SAT), isVip=true
       Output: 2 points
       Logic:  floor(100000/100000) = 1 → SAT ×2 = 2 → VIP: floor(2×1.2)
               = floor(2.4) = 2 → expected 2 ✓

============================================
 RESULT: 12/12 TESTS PASSED
 Duration: 0.032s
============================================

Tất cả test case đều pass. Logic nghiệp vụ hoạt động chính xác:
- BR1: Tính điểm cơ bản đúng tỷ lệ 100K = 1 điểm ✓
- BR2: Nhân đôi cuối tuần hoạt động cho cả Thứ 7 và Chủ Nhật ✓
- BR3: VIP bonus 20% áp dụng sau weekend multiplier ✓
- BR4: Luôn làm tròn xuống với Math.floor() ✓
- BR5: Từ chối orderAmount ≤ 0 với IllegalArgumentException ✓

Hệ thống sẵn sàng để triển khai cho đợt Sale cuối tuần của TechShop!

============================================================
 END OF LOG
============================================================
```
