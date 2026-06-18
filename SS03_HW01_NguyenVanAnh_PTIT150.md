# SS03_HW01 - Phân tích & Lựa chọn (Áp dụng 5 thành phần Prompt)


## Đáp án lựa chọn: B

### Lý do chọn phương án B (tổng quan)
Phương án B là lựa chọn tốt nhất vì nó rõ ràng đưa ra hầu hết hoặc toàn bộ 5 thành phần cốt lõi của một prompt hiệu quả:
- Role: "đóng vai trò là một Java Developer chuyên nghiệp" — chỉ định ngữ cảnh vai trò giúp AI giả lập phong cách và tiêu chuẩn kỹ thuật.
- Goal: "viết class UserService xử lý đăng ký tài khoản (registerUser)" — xác định mục tiêu đầu ra cụ thể (class, phương thức và chức năng).
- Context: "Dự án sử dụng Spring Boot 3.x và Java 17" — cung cấp bối cảnh công nghệ để AI chọn API, annotation và cú pháp tương thích.
- Constraint: "Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder." — điều kiện nghiệp vụ cụ thể, giúp AI tuân thủ chính xác cách gọi repository và xử lý lỗi.
- Format: "Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước." — chỉ dẫn định dạng đầu ra và ngôn ngữ chú thích.

Do có đầy đủ cả 5 thành phần, phương án B cho phép AI sinh ra mã nguồn Java chính xác, tuân theo quy ước Spring Boot 3.x và Java 17, và kèm chú thích tiếng Việt chi tiết — giảm tối đa khả năng cần chỉnh sửa thủ công.

---

### Phân tích chi tiết: hiện diện và vai trò của từng thành phần trong phương án B

1. Role (Vai trò): "Hãy đóng vai trò là một Java Developer chuyên nghiệp." 
   - Tác dụng: Định hướng phong cách viết mã (sạch, tuân thủ OOP, best practices), cách đặt tên, cách tổ chức lớp và chú thích.
2. Goal (Mục tiêu): "Viết class UserService xử lý đăng ký tài khoản (registerUser)."
   - Tác dụng: Rõ ràng yêu cầu tạo một lớp với phương thức cụ thể — AI sẽ không tạo giải pháp mơ hồ như chỉ đưa một hàm đơn lẻ hoặc nhiều lớp không cần thiết.
3. Context (Bối cảnh kỹ thuật): "Dự án sử dụng Spring Boot 3.x và Java 17." 
   - Tác dụng: AI sẽ dùng các annotation, API và kiểu ngôn ngữ tương thích (ví dụ: constructor injection, @Service, record/DTO nếu cần, không dùng deprecated APIs).
4. Constraint (Ràng buộc nghiệp vụ): "Phải kiểm tra trùng email qua userRepository.existsByEmail(), nếu trùng ném ra DuplicateEmailException; mật khẩu phải được mã hóa bằng PasswordEncoder." 
   - Tác dụng: Quy định chính xác tên phương thức repository, exception cần ném, và việc dùng PasswordEncoder — điều này giảm rủi ro AI chọn sai tên phương thức hoặc quên mã hóa mật khẩu.
5. Format (Định dạng đầu ra): "Trình bày dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước." 
   - Tác dụng: AI sẽ xuất mã nguồn đã format tốt và thêm chú thích tiếng Việt, đáp ứng yêu cầu bài toán.

Kết luận: vì B chứa rõ ràng và đầy đủ 5 thành phần, AI có thể sinh mã chuẩn, đầy đủ import, annotation, cấu trúc OOP, và chú thích bằng tiếng Việt ngay từ lần đầu.

---

## Phân tích vì sao các phương án A và C chưa đạt

### Phương án A: "Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

Thiếu / yếu điểm (so với 5 thành phần):
- Role: Không có. AI không được định hướng là "Java Developer chuyên nghiệp" nên có thể trả lời ở mức chung chung, thiếu best-practices.
- Goal: Mơ hồ. Yêu cầu nói "viết code xử lý đăng ký" nhưng không chỉ rõ cần một class cụ thể, tên phương thức, hay cấu trúc (service, controller, dto...). AI có thể tạo một hàm static, hay controller, hoặc đoạn mã rời.
- Context: Thiếu phiên bản Java/Spring Boot. AI có thể chọn cú pháp không tương thích (ví dụ dùng Java phiên bản cũ hoặc sử dụng API deprecated).
- Constraint: Chỉ nói "nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa" nhưng không chỉ rõ cách kiểm tra (ví dụ tên phương thức repository là gì), không nêu tên exception cần ném, không bắt buộc dùng PasswordEncoder cụ thể.
- Format: Không nêu rõ định dạng đầu ra (có cần chú thích hay không, ngôn ngữ chú thích...).

Hệ quả: AI có thể tạo mã thiếu cấu trúc (không có @Service, dependency injection), dùng tên method/repository khác, quên ném một exception cụ thể hoặc dùng kiểm tra bằng cách truy vấn toàn bộ danh sách thay vì existsByEmail, hoặc không kèm chú thích tiếng Việt.

### Phương án C: "Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

Thiếu / yếu điểm:
- Role: Không có chỉ dẫn về phong cách/cấp độ chuyên nghiệp.
- Goal: Chỉ nêu "tạo hàm đăng ký" — không rõ tên class, không yêu cầu cấu trúc OOP (Service class), không yêu cầu injection, không nêu DTO hay entity.
- Context: "một dự án Spring Boot" nhưng không nêu phiên bản Java hay Spring Boot — thiếu độ chính xác kỹ thuật.
- Constraint: Chỉ nêu check trùng email và ném DuplicateEmailException, nhưng không nêu cách check (existsByEmail) và không nêu mã hóa mật khẩu bằng PasswordEncoder (điều này rất quan trọng để bảo mật).
- Format: Quá sơ lược: "Định dạng là code Java" — không bắt buộc chú thích, không bắt buộc import/annotation, không yêu cầu ví dụ cụ thể.

Hệ quả: AI có thể chỉ trả về một hàm trần trụi (không phải trong một Service class), có thể quên mã hóa mật khẩu, hoặc dùng một cách kiểm tra trùng email khác, và thiếu chú thích tiếng Việt; kết quả cần nhiều chỉnh sửa thủ công.




