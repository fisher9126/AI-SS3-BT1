# BÀI 1: Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt để giải quyết nghiệp vụ)

---

## Đáp án: Phương án B

---

## 1. Phân tích Phương án B — Phương án tối ưu nhất

**Prompt của Phương án B:**

> "Hãy đóng vai trò là một Java Developer chuyên nghiệp. Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser). Dự án sử dụng Spring Boot 3.x và Java 17. Ràng buộc nghiệp vụ: Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder. Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."

### Phân tích 5 thành phần cốt lõi:

| Thành phần | Nội dung trong Prompt B | Vai trò |
|---|---|---|
| **Role** (Vai trò) | *"Hãy đóng vai trò là một Java Developer chuyên nghiệp"* | Định hướng AI vào tư duy của một lập trình viên Java có kinh nghiệm, giúp mã nguồn sinh ra tuân thủ coding convention và best practice trong hệ sinh thái Java/Spring Boot. |
| **Goal** (Mục tiêu) | *"Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)"* | Xác định rõ ràng đầu ra mong muốn: một class cụ thể (UserService) với một method cụ thể (registerUser). AI biết chính xác cần sinh cái gì, không đoán mò. |
| **Context** (Bối cảnh) | *"Dự án sử dụng Spring Boot 3.x và Java 17"* | Cung cấp thông tin kỹ thuật nền tảng, giúp AI chọn đúng phiên bản API, annotation, và cú pháp phù hợp (ví dụ: dùng `jakarta.*` thay vì `javax.*` trong Spring Boot 3.x). |
| **Constraint** (Ràng buộc) | *"Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder"* | Đặt ra các quy tắc nghiệp vụ bắt buộc mà AI không được bỏ qua. Đảm bảo logic kiểm tra trùng email và mã hóa mật khẩu xuất hiện trong mã nguồn, đúng tên method và exception được yêu cầu. |
| **Format** (Định dạng) | *"Trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước"* | Quy định cách trình bày đầu ra: code block Java + comment tiếng Việt. Giúp người đọc dễ hiểu từng bước logic mà không cần dịch lại. |

**Kết luận:** Phương án B có đầy đủ cả 5 thành phần, mỗi thành phần được diễn đạt rõ ràng, cụ thể và có mục đích riêng biệt. AI sẽ sinh ra mã nguồn chuẩn xác ngay từ lần đầu tiên mà không cần chỉnh sửa thủ công.

---

## 2. Phân tích Phương án A — Chưa đạt chuẩn

**Prompt của Phương án A:**

> "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

### Các thành phần bị thiếu:

| Thành phần | Có/Thiếu | Hệ quả |
|---|---|---|
| **Role** | Thiếu | AI không biết nên đóng vai trò gì, có thể sinh code ở mức beginner hoặc không theo chuẩn chuyên nghiệp. |
| **Goal** | Có một phần (*"viết code xử lý đăng ký"*) nhưng mơ hồ | Không chỉ rõ tên class (UserService) hay tên method (registerUser). AI có thể sinh code dưới dạng Controller, hoặc một đoạn code rời rạc không theo cấu trúc OOP. |
| **Context** | Thiếu | Không nêu phiên bản Java hay Spring Boot. AI có thể sinh code dùng Java 8, Spring Boot 2.x với `javax.*` — không tương thích với dự án thực tế dùng Java 17 + Spring Boot 3.x. |
| **Constraint** | Có một phần nhưng thiếu chi tiết | Chỉ nói "kiểm tra email đã tồn tại" và "mã hóa mật khẩu" nhưng không chỉ rõ dùng method nào (`existsByEmail`), exception nào (`DuplicateEmailException`), hay công cụ mã hóa nào (`PasswordEncoder`). AI sẽ tự chọn cách triển khai và có thể sai so với yêu cầu. |
| **Format** | Thiếu | Không yêu cầu chú thích tiếng Việt. AI sẽ trả về code không có comment hoặc comment bằng tiếng Anh, không đáp ứng yêu cầu đề bài. |

**Tổng kết:** Phương án A chỉ là một câu yêu cầu chung chung, thiếu 3/5 thành phần hoàn toàn (Role, Context, Format) và 2 thành phần còn lại (Goal, Constraint) chỉ ở mức sơ sài. Kết quả AI trả về sẽ cần nhiều lần chỉnh sửa thủ công.

---

## 3. Phân tích Phương án C — Chưa đạt chuẩn

**Prompt của Phương án C:**

> "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

### Các thành phần bị thiếu:

| Thành phần | Có/Thiếu | Hệ quả |
|---|---|---|
| **Role** | Thiếu | AI không được định hướng về trình độ và phong cách lập trình, có thể sinh code không chuyên nghiệp. |
| **Goal** | Có một phần (*"tạo hàm đăng ký tài khoản"*) nhưng thiếu chi tiết | Chỉ nói "hàm" chứ không nói tên class (UserService) hay tên method (registerUser). AI có thể sinh một hàm đơn lẻ không nằm trong class nào. |
| **Context** | Có nhưng thiếu | Chỉ nêu "dự án Spring Boot" mà không ghi rõ phiên bản Spring Boot 3.x hay Java 17. AI có thể sinh code cho phiên bản cũ không tương thích. |
| **Constraint** | Có một phần nhưng thiếu | Có đề cập check trùng email và DuplicateEmailException, nhưng thiếu hoàn toàn yêu cầu mã hóa mật khẩu bằng PasswordEncoder, và không chỉ rõ method `existsByEmail()`. Kết quả sẽ thiếu bước mã hóa mật khẩu — một lỗ hổng bảo mật nghiêm trọng. |
| **Format** | Có nhưng sơ sài | Chỉ nói "code Java" mà không yêu cầu chú thích tiếng Việt. Đầu ra sẽ thiếu comment giải thích, không đáp ứng yêu cầu đề bài. |

**Tổng kết:** Phương án C tốt hơn A một chút vì có đề cập Context và Format, nhưng cả hai đều ở mức sơ sài. Thiếu hoàn toàn Role, thiếu ràng buộc mã hóa mật khẩu, và Format không đủ chi tiết. AI sẽ cho ra kết quả thiếu sót và cần bổ sung nhiều.

---

## Bảng so sánh tổng hợp

| Thành phần | Phương án A | Phương án B | Phương án C |
|---|---|---|---|
| **Role** | Thiếu | Có (Java Developer chuyên nghiệp) | Thiếu |
| **Goal** | Mơ hồ | Rõ ràng (class UserService, method registerUser) | Mơ hồ |
| **Context** | Thiếu | Có (Spring Boot 3.x, Java 17) | Có nhưng thiếu phiên bản |
| **Constraint** | Sơ sài | Đầy đủ (existsByEmail, DuplicateEmailException, PasswordEncoder) | Thiếu mã hóa mật khẩu |
| **Format** | Thiếu | Có (code Java + chú thích tiếng Việt) | Sơ sài (chỉ nói "code Java") |
| **Đánh giá** | 1/5 thành phần | **5/5 thành phần** | 2/5 thành phần |
