# BÀI 1: Phân tích & Lựa chọn (Kỹ thuật Prompt suy luận theo các bước - Chain-of-thought)

## 1. Đáp án lựa chọn
**Đáp án: B**

---

## 2. Phân tích chi tiết tại sao Phương án B tối ưu nhất
Phương án B hoàn hảo vì nó kết hợp chặt chẽ cấu trúc **5 thành phần của Prompt** và kỹ thuật **Chain-of-thought (CoT - Suy luận từng bước)**:
- **Vai trò:** *"Java Developer chuyên nghiệp kiêm chuyên gia tài chính."* -> Đảm bảo AI viết code chuẩn Java và hiểu đúng nghiệp vụ tính thuế phức tạp.
- **Ràng buộc rõ ràng:** Sử dụng Java 17, kiểu dữ liệu `BigDecimal` tránh sai số tiền tệ, và cung cấp bảng thuế lũy tiến giả định cụ thể.
- **Quy trình CoT (Chain-of-thought):** *"Đừng viết code ngay. Hãy phân tích và suy luận từng bước sau ra màn hình trước..."* -> Việc ép AI phân tích từng bước (giảm trừ gia cảnh, công thức từng bậc, và đặc biệt là chạy thử bằng tay - Dry-run với số liệu thực tế) giúp AI kiểm chứng logic toán học trước khi chuyển hóa thành mã nguồn, giảm thiểu tối đa các lỗi tính sai ranh giới bậc thuế hoặc lỗi làm tròn.
- **Định dạng:** Yêu cầu sinh mã nguồn Java hoàn chỉnh tuân thủ phân tích.

---

## 3. Phân tích lý do loại trừ các phương án còn lại
- **Phương án A:** *"Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."*
  - **Nhược điểm:** Prompt quá sơ sài. AI tự đoán biểu thuế hiện hành (vốn có thể thay đổi và dữ liệu của AI có thể cũ). Không có ràng buộc kiểu dữ liệu `BigDecimal` nên AI dễ dùng `double`/`float` gây sai số tiền tệ. Không dùng CoT khiến AI dễ viết sai logic phân bậc.
- **Phương án C:** *"Hãy đóng vai trò Senior Developer. Hãy viết một class Java tính thuế TNCN lũy tiến sử dụng Java Stream API song song để tính toán cực nhanh các bậc thuế lũy tiến nhằm tối ưu hiệu năng."*
  - **Nhược điểm:** Đưa ra giải pháp kỹ thuật sai lầm. Tính thuế lũy tiến là một chuỗi tính toán tuần tự phụ thuộc lẫn nhau theo từng bậc, việc áp dụng Java Stream API song song (Parallel Stream) không giúp tăng tốc mà còn làm phức tạp hóa mã nguồn vô ích, dễ gây lỗi đồng dịch và sai lệch kết quả.

---

## 4. Mã nguồn Java hoàn chỉnh do AI sinh ra dựa trên Prompt tối ưu

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    // Định nghĩa các ngưỡng thu nhập tính thuế (đơn vị: VND)
    private static final BigDecimal LIMIT_LV1 = new BigDecimal("5000000");
    private static final BigDecimal LIMIT_LV2 = new BigDecimal("10000000");
    private static final BigDecimal LIMIT_LV3 = new BigDecimal("18000000");
    private static final BigDecimal LIMIT_LV4 = new BigDecimal("32000000");
    private static final BigDecimal LIMIT_LV5 = new BigDecimal("52000000");
    private static final BigDecimal LIMIT_LV6 = new BigDecimal("80000000");

    // Định nghĩa thuế suất tương ứng
    private static final BigDecimal RATE_LV1 = new BigDecimal("0.05");
    private static final BigDecimal RATE_LV2 = new BigDecimal("0.10");
    private static final BigDecimal RATE_LV3 = new BigDecimal("0.15");
    private static final BigDecimal RATE_LV4 = new BigDecimal("0.20");
    private static final BigDecimal RATE_LV5 = new BigDecimal("0.25");
    private static final BigDecimal RATE_LV6 = new BigDecimal("0.30");
    private static final BigDecimal RATE_LV7 = new BigDecimal("0.35");

    // Các khoản giảm trừ gia cảnh cố định
    private static final BigDecimal PERSONAL_DEDUCTION = new BigDecimal("11000000"); // 11M
    private static final BigDecimal DEPENDENT_DEDUCTION = new BigDecimal("44000000"); // 4.4M/người

    public static BigDecimal calculateTax(BigDecimal grossIncome, int dependents, BigDecimal insuranceRate) {
        if (grossIncome == null || grossIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        // 1. Tính khoản giảm trừ bảo hiểm (ví dụ 10.5% tổng thu nhập)
        BigDecimal insuranceDeduction = grossIncome.multiply(insuranceRate).setScale(2, RoundingMode.HALF_UP);

        // 2. Tính giảm trừ người phụ thuộc
        BigDecimal totalDependentDeduction = DEPENDENT_DEDUCTION.multiply(new BigDecimal(dependents));

        // 3. Tổng các khoản giảm trừ
        BigDecimal totalDeductions = PERSONAL_DEDUCTION.add(totalDependentDeduction).add(insuranceDeduction);

        // 4. Tính thu nhập tính thuế
        BigDecimal taxableIncome = grossIncome.subtract(totalDeductions);
        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO.setScale(2, RoundingMode.HALF_UP);
        }

        // 5. Tính toán thuế lũy tiến từng phần
        BigDecimal tax = BigDecimal.ZERO;
        BigDecimal remainingIncome = taxableIncome;

        // Bậc 1: Đến 5 triệu
        BigDecimal slab1 = remainingIncome.min(LIMIT_LV1);
        tax = tax.add(slab1.multiply(RATE_LV1));
        remainingIncome = remainingIncome.subtract(slab1);

        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            // Bậc 2: Trên 5 triệu đến 10 triệu (khoảng cách 5 triệu)
            BigDecimal diff2 = LIMIT_LV2.subtract(LIMIT_LV1);
            BigDecimal slab2 = remainingIncome.min(diff2);
            tax = tax.add(slab2.multiply(RATE_LV2));
            remainingIncome = remainingIncome.subtract(slab2);
        }

        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            // Bậc 3: Trên 10 triệu đến 18 triệu (khoảng cách 8 triệu)
            BigDecimal diff3 = LIMIT_LV3.subtract(LIMIT_LV2);
            BigDecimal slab3 = remainingIncome.min(diff3);
            tax = tax.add(slab3.multiply(RATE_LV3));
            remainingIncome = remainingIncome.subtract(slab3);
        }

        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            // Bậc 4: Trên 18 triệu đến 32 triệu (khoảng cách 14 triệu)
            BigDecimal diff4 = LIMIT_LV4.subtract(LIMIT_LV3);
            BigDecimal slab4 = remainingIncome.min(diff4);
            tax = tax.add(slab4.multiply(RATE_LV4));
            remainingIncome = remainingIncome.subtract(slab4);
        }

        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            // Bậc 5: Trên 32 triệu đến 52 triệu (khoảng cách 20 triệu)
            BigDecimal diff5 = LIMIT_LV5.subtract(LIMIT_LV4);
            BigDecimal slab5 = remainingIncome.min(diff5);
            tax = tax.add(slab5.multiply(RATE_LV5));
            remainingIncome = remainingIncome.subtract(slab5);
        }

        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            // Bậc 6: Trên 52 triệu đến 80 triệu (khoảng cách 28 triệu)
            BigDecimal diff6 = LIMIT_LV6.subtract(LIMIT_LV5);
            BigDecimal slab6 = remainingIncome.min(diff6);
            tax = tax.add(slab6.multiply(RATE_LV6));
            remainingIncome = remainingIncome.subtract(slab6);
        }

        if (remainingIncome.compareTo(BigDecimal.ZERO) > 0) {
            // Bậc 7: Trên 80 triệu
            tax = tax.add(remainingIncome.multiply(RATE_LV7));
        }

        return tax.setScale(2, RoundingMode.HALF_UP);
    }
}
```
