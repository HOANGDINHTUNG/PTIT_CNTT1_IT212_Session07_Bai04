# MÔN HỌC: AI APPLICATION IN ACTION

# BÀI TẬP VỀ NHÀ SESSION 07 - HW 04

# HỌC VIÊN: HOÀNG ĐÌNH TÙNG - PTIT212

---

# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm test case, kiểm thử logic)

## 1. Đáp án lựa chọn

**Phương án tối ưu nhất là: Phương án B.**

## 2. Phân tích sự tối ưu của Phương án B (Kỹ năng kiểm thử Logic)

Phương án B hoàn toàn vượt trội nhờ áp dụng triệt để bộ kỹ năng thiết kế prompt dành cho kỹ thuật kiểm thử phần mềm (Testing & QA Prompts):

- **Phân định rõ vai trò chức năng:** Việc gán vị trí (Role) là `Senior QA Engineer` khiến bản thân mô hình LLM thay đổi hành vi và tư duy như một nhà kiểm thử cốt cán, bao quát các tiêu chuẩn khắt khe, không bỏ sót trường hợp.
- **Ràng buộc công nghệ rõ ràng sắc bén:** Thay vì để AI tùy tiện viết các dòng `assertEquals` thủ công dài dòng nhàm chán, prompt chỉ định thẳng thư viện JUnit 5 với Annotation tân tiến nhất `@ParameterizedTest` và `@ValueSource`. Nó buộc AI viết Code rất DRY (Don't Repeat Yourself), Data-Driven và cực kì dễ bảo trì (Maintenance).
- **Phủ kín Ma trận Edge Cases (Test Case Phân vùng Tương đương):** Yêu cầu của người lập trình đã rất tỉ mỉ ở việc liệt kê mọi biên khẩn cấp (nhập null, khoảng trắng, thiếu 1 ký tự bắt buộc, ngắn 7 ký tự/dài 21 ký tự). Bằng việc mớm rõ danh sách biên, AI không thể "bỏ quên" các test case tàng hình này, từ đó đẩy độ phủ Coverage của đoạn code kiểm thử lên kịch trần (100%).

## 3. Phân tích lý do loại trừ A và C

- **Phương án A (Zero-shot thụ động):** Quá nghèo nàn bối cảnh. Lệnh cho AI "test mật khẩu hợp lệ và không" thường sẽ làm AI sinh ra một vài File cơ bản (ngắn hơn 8, đúng 10, v.v.) và bỏ quên rất nhiều trường hợp chết chóc (Edge Cases) như NullPointer, hay thiếu số kết hợp.
- **Phương án C (Phá hoại nghiệp vụ):** Mặc dù đổi sang regex có thể ngắn hơn, nhưng tư duy cấu trúc "viết regex để trốn tránh viết Unit Test" là tư duy độc hại trầm trọng trong giới phần mềm. RegEx cực kì khó dò lỗi và rất hay dẫn kẹt ReDos Attack. Hệ thống vẫn bắt buộc phải có Unit test chạy giám sát CI/CD dù bạn có dùng Regex hay không.

## 4. Minh chứng chạy thực tế (Mã nguồn JUnit 5 Parameterized Test do AI sinh ra)

> **PHẢN HỒI TỪ AI (DỰA TRÊN PROMPT B - QA ENGINEER):**
>
> Chào bạn, đóng vai trò là một Senior QA Engineer, tôi đã lên biểu đồ các miền tương đương (Equivalence Partitioning) và ranh giới (Boundary Value Analysis) chuyên nghiệp nhất.
> Dưới đây là lớp Unit Test được áp dụng sức mạnh vòng lặp kiểm thử ParameterizedTest của JUnit 5.
>
> ```java
> import org.junit.jupiter.api.DisplayName;
> import org.junit.jupiter.api.Test;
> import org.junit.jupiter.params.ParameterizedTest;
> import org.junit.jupiter.params.provider.NullAndEmptySource;
> import org.junit.jupiter.params.provider.ValueSource;
>
> import static org.junit.jupiter.api.Assertions.*;
>
> /**
>  * Unit Test Toàn diện lớp PasswordValidator
>  */
> public class PasswordValidatorTest {
>
>     private final PasswordValidator validator = new PasswordValidator();
>
>     // 1. NGHIỆP VỤ VALID - Đường thẳng thành công
>     @ParameterizedTest(name = "Mật khẩu [{0}] được coi là đạt chuẩn độ mạnh")
>     @ValueSource(strings = {
>             "Abcdef1@",      // Đúng form, độ dài chuẩn 8 (Cận dưới)
>             "Testing#2024",  // Typical
>             "Complex%Pwd78912345@" // Độ dài bằng cận trên 20
>     })
>     @DisplayName("Test các mật khẩu hợp lệ thỏa mãn 100% rào cản")
>     void validate_StrongPassword_ReturnsTrue(String validPassword) {
>         assertTrue(validator.isValid(validPassword));
>     }
>
>     // 2. NGHIỆP VỤ BIÊN CHIỀU DÀI - Độ dài (7 vs 21)
>     @ParameterizedTest(name = "Mật khẩu [{0}] lỗi vì vi phạm ranh giới độ dài")
>     @ValueSource(strings = {
>             "Abc1@xy",             // Dài 7 (Quá ngắn)
>             "Abcd123456789012345@%" // Dài 21 (Quá vạch biên 20 ký tự)
>     })
>     @DisplayName("Test từ chối mật khẩu không thuộc khoảng 8-20 ký tự")
>     void validate_InvalidLength_ReturnsFalse(String lengthViolatedPwd) {
>         assertFalse(validator.isValid(lengthViolatedPwd));
>     }
>
>     // 3. NGHIỆP VỤ LINH KIỆN - Thiếu nguyên liệu phần tử con (Hoa, Thường, Số, Kí tự đặc biệt)
>     @ParameterizedTest(name = "Mật khẩu [{0}] lỗi thiếu điều kiện thành phần")
>     @ValueSource(strings = {
>             "abcdef1@", // Thiếu chữ hoa (Uppercase)
>             "ABCDEF1@", // Thiếu chữ thường (Lowercase)
>             "Abcdefgh@",// Thiếu số hóa (Digit)
>             "Abcdef12"  // Thiếu kí tự đặc biệt (Special character)
>     })
>     @DisplayName("Test mật khẩu nằm trong khoảng 8-20 nhưng thiếu ít nhất 1 quy chuẩn nội dung")
>     void validate_MissingRequirement_ReturnsFalse(String missingReqPwd) {
>         assertFalse(validator.isValid(missingReqPwd));
>     }
>
>     // 4. NGHIỆP VỤ NGÁP DỮ LIỆU - Xử lý Null / Trống (Biên chết chóc)
>     @ParameterizedTest(name = "Lỗi NPE/Empty với dữ kiện vô hồn")
>     @NullAndEmptySource         // Sẽ tự sinh tự động trường hợp chuỗi NULL và chuỗi Rỗng ""
>     @ValueSource(strings = {"   ", "      "}) // Chuỗi toàn dấu cách (Whitespace)
>     @DisplayName("Test không sập Null Pointer khi tham số đầu vào bị bỏ trống hoàn toàn")
>     void validate_NullOrEmptyOrBlank_ReturnsFalse(String invalidWhitespace) {
>         // Xử lý Null ở đây yêu cầu đoạn code Validate trong hàm gốc nếu ko cẩn thận sẽ exception.
>         // QA kì vọng hàm trả về false thay vì để lọt exception ném vào vỡ app luồng User.
>         assertFalse(validator.isValid(invalidWhitespace));
>     }
> }
> ```
