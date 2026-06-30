# BÀI 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn (Lesson 01)

### 1. Đáp án lựa chọn
**Phương án B** là phương án tối ưu nhất.

---

### 2. Phân tích chi tiết tại sao Phương án B tối ưu nhất
Phương án B phát huy hiệu quả cao nhất nhờ việc tuân thủ cấu trúc 5 thành phần của một Prompt chuẩn mực:

*   **Vai trò (Role):** *"Đóng vai Senior Java Developer"* giúp AI thiết lập ngữ cảnh tư duy về tiêu chuẩn code, tính chuyên nghiệp và tính an toàn của mã nguồn.
*   **Mục tiêu (Goal):** *"Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng"* được xác định rõ ràng, không gây hiểu lầm.
*   **Bối cảnh (Context):** *"Hệ thống E-commerce, cần validate trước khi gửi API thanh toán"* giúp AI hiểu được tầm quan trọng của tính chính xác và hiệu năng trong giao dịch tài chính.
*   **Ràng buộc (Constraints):** Việc chỉ định *"Java 17"*, *"triển khai thuật toán Luhn"*, *"ném ra ngoại lệ IllegalArgumentException"* và xử lý dữ liệu đầu vào (rỗng/chứa chữ cái) giúp AI tạo ra mã nguồn có tính ứng dụng cao, không cần chỉnh sửa nhiều.
*   **Định dạng (Format):** *"Chỉ trả về mã nguồn trong một code block, không giải thích"* giúp giảm thiểu nhiễu thông tin, tiết kiệm thời gian cho lập trình viên.

---

### 3. Phân tích lý do loại trừ các phương án còn lại

*   **Lý do loại trừ Phương án A:**
    *   **Thiếu ràng buộc (Lack of Constraints):** Prompt quá mơ hồ về ngôn ngữ (`Java` mà không chỉ định phiên bản), không rõ thư viện hay cách xử lý lỗi.
    *   **Rủi ro AI suy diễn (Hallucination):** AI có thể tự ý lựa chọn các thư viện không nằm trong chuẩn của dự án hoặc viết code theo phong cách lỗi thời, không đảm bảo các trường hợp biên (`null`, `empty`, `non-numeric`).
    *   **Không chuyên nghiệp:** Kết quả sinh ra có thể không kèm theo xử lý ngoại lệ cần thiết cho một hệ thống thanh toán thực tế.

*   **Lý do loại trừ Phương án C:**
    *   **Vi phạm nguyên tắc "One Prompt - One Task" (Đa mục tiêu):** Việc gộp yêu cầu viết code Java với yêu cầu tạo Database SQL và hướng dẫn kết nối JDBC tạo ra một yêu cầu quá rộng.
    *   **Rủi ro bảo mật nghiêm trọng:** Việc yêu cầu AI sinh code lưu thông tin thẻ tín dụng trực tiếp vào Database là một lỗ hổng bảo mật cực kỳ nguy hiểm (vi phạm tiêu chuẩn PCI DSS). Một Prompt tốt phải là một Prompt đảm bảo tính an toàn cho hệ thống.
    *   **Thiếu tập trung (Context loss):** Việc yêu cầu quá nhiều công việc cùng lúc khiến AI bị phân tán ngữ cảnh, khó có thể đi sâu vào tính chính xác của thuật toán Luhn – phần quan trọng nhất của bài toán.

---

### 4. Kết quả sinh mã nguồn Java dựa trên Phương án B

```java
import java.util.Objects;

/**
 * Lớp kiểm tra tính hợp lệ của số thẻ tín dụng sử dụng thuật toán Luhn.
 */
public class PaymentValidator {

    /**
     * Kiểm tra số thẻ tín dụng.
     * @param cardNumber chuỗi số thẻ cần kiểm tra
     * @return true nếu thẻ hợp lệ, false nếu không
     * @throws IllegalArgumentException nếu thẻ null, trống hoặc chứa ký tự không phải số
     */
    public boolean validate(String cardNumber) {
        if (cardNumber == null || cardNumber.isBlank()) {
            throw new IllegalArgumentException("Số thẻ không được để trống.");
        }

        // Kiểm tra xem chuỗi có phải toàn số không
        if (!cardNumber.matches("\\d+")) {
            throw new IllegalArgumentException("Số thẻ chỉ được chứa ký tự số.");
        }

        int nDigits = cardNumber.length();
        int nSum = 0;
        boolean isSecond = false;

        // Thuật toán Luhn
        for (int i = nDigits - 1; i >= 0; i--) {
            int d = cardNumber.charAt(i) - '0';

            if (isSecond) {
                d = d * 2;
            }

            // Cộng hai chữ số của kết quả (nếu có 2 chữ số)
            nSum += d / 10;
            nSum += d % 10;

            isSecond = !isSecond;
        }

        return (nSum % 10 == 0);
    }
}
```
