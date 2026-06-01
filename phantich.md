Phần 1 - Phân tích logic

- `UserDetailsService` là cầu nối giữa Spring Security và database. Khi đăng nhập, nó nhận `username`, truy xuất user thật từ DB, rồi trả về `UserDetails` gồm username, mật khẩu đã hash và danh sách vai trò (`GrantedAuthority`). Nhờ vậy hệ thống không còn phụ thuộc tài khoản hard-code trong bộ nhớ.
- `PasswordEncoder` chịu trách nhiệm mã hóa và so khớp mật khẩu. Khi đăng ký/đổi mật khẩu, nó tạo hash an toàn; khi đăng nhập, nó so sánh mật khẩu người dùng nhập với hash lưu trong DB.
- Lưu plain text hoặc dùng `NoOpPasswordEncoder` rất nguy hiểm vì nếu DB bị lộ, log bị đọc trộm, hoặc nội bộ truy cập trái phép thì toàn bộ mật khẩu bị lộ ngay lập tức. Ngoài ra người dùng thường dùng lại mật khẩu ở nhiều hệ thống, nên một vụ lộ DB có thể kéo theo chiếm đoạt nhiều tài khoản khác. Không có cơ chế băm mạnh cũng khiến việc tấn công brute force/offline cracking dễ hơn nhiều.
- `BCryptPasswordEncoder` được khuyến nghị vì có salt riêng cho từng mật khẩu, tốc độ cố ý chậm để giảm hiệu quả brute force, và có thể tăng độ mạnh theo thời gian bằng cost factor. Đây là lựa chọn phù hợp, phổ biến và an toàn cho ứng dụng web hiện đại.

Phần 2 - Sơ đồ luồng xác thực

```mermaid
graph TD
    A[Người dùng nhập username/password] --> B[Login Request]
    B --> C[Spring Security Filter Chain]
    C --> D[AuthenticationManager]
    D --> E[DaoAuthenticationProvider]
    E --> F[CustomUserDetailsService]
    F --> G[(Database users)]
    G --> F
    F --> E
    E --> H[PasswordEncoder.verify]
    H --> I{Mật khẩu khớp?}
    I -- Có --> J[Authenticated User]
    J --> K[SecurityContext]
    K --> L[Phân quyền theo roles: USER/LIBRARIAN/ADMIN]
    I -- Không --> M[Login thất bại]
```

Thành phần chính:
- `CustomUserDetailsService`: lấy user từ DB và map roles thành quyền.
- `PasswordEncoder`: kiểm tra mật khẩu bằng BCrypt.
- `DaoAuthenticationProvider`: phối hợp giữa `UserDetailsService` và `PasswordEncoder`.
- `AuthenticationManager`: điều phối quá trình xác thực.
- `SecurityContext`: lưu trạng thái đăng nhập sau khi xác thực thành công.

