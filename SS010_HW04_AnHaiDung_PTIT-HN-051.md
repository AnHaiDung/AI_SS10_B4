BÀI 4: XÂY DỰNG YÊU CẦU PHI CHỨC NĂNG - NFR 
1. Nội dung Prompt thiết kế cho Antigravity
```text
Vai trò: Hãy đóng vai một Chuyên viên Kiến trúc Phần mềm kiêm Phân tích Hệ thống (Software Architect / System Analyst).
Ngữ cảnh: Hệ thống Shop AI đang chuẩn bị hạ tầng cho các sự kiện có lưu lượng truy cập lớn (high traffic). Khách hàng yêu cầu chúng ta phải bổ sung Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) vào tài liệu hệ thống Guai-api để đảm bảo chất lượng vận hành thực tế.

Nhiệm vụ: Bạn hãy phân tích và thiết lập các tiêu chuẩn phi chức năng (NFR) đáp ứng các rào cản về kiến trúc thực tế cho hệ thống Guai-api. Yêu cầu đưa ra chỉ tiêu kỹ thuật rõ ràng cho 3 khía cạnh sau:
1. Thời gian phản hồi (Response Time) tối đa cho các endpoint tra cứu sản phẩm trong điều kiện tải cao.
2. Hiệu suất cơ sở dữ liệu MySQL (đề xuất cụ thể chiến lược tạo Chỉ mục - Indexing để tối ưu câu lệnh truy vấn).
3. Độ trễ và an toàn bảo mật của luồng cấp phát, kiểm tra, xác thực mã JWT.

Định dạng đầu ra: Trình bày hoàn toàn bằng Tiếng Việt. Định dạng kết quả dưới dạng một Bảng tài liệu NFR (Markdown Table) chuẩn chỉnh, phân tách rõ ràng các tiêu chí kỹ thuật để dễ dàng tích hợp vào tài liệu SRS.

2. Bảng tài liệu NFR do AI sinh ra (Dạng Ký tự / Plain Text)

+-----+---------------+---------------------------------+----------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+
| STT | Phân nhóm NFR | Tiêu chí / Khía cạnh kỹ thuật   | Chỉ tiêu kỹ thuật & Giải pháp cam kết (KPIs)       | Giải pháp Kiến trúc & Kỹ thuật chi tiết                                                                                 |
+-----+---------------+---------------------------------+----------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+
| 01  | Hiệu năng     | Thời gian phản hồi endpoints    | - Điều kiện thường: 95% số request (P95) <= 100ms.  | - Áp dụng cơ chế bộ nhớ đệm Redis Cache cho các API tra cứu danh mục, chi tiết sản phẩm với TTL = 5-10 phút.            |
|     |               | tra cứu sản phẩm                | - Tải cao (Peak Traffic): P99 <= 300ms với 5,000 CCU| - Thực hiện cơ chế Lazy Loading hình ảnh và nén dữ liệu JSON đầu ra (Gzip/Brotli).                                      |
+-----+---------------+---------------------------------+----------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+
| 02  | Hiệu năng DB  | Tối ưu hóa hiệu suất Cơ sở      | - 100% câu lệnh SELECT không quét toàn bộ bảng.     | - Tạo Composite Index trên các trường thường xuyên lọc/sắp xếp: (category_id, status, created_at).                      |
|     |               | dữ liệu (MySQL Indexing)        | - Thời gian thực thi câu lệnh SQL chậm <= 50ms.    | - Tạo Full-text Index trên trường tên sản phẩm (product_name). Thiết lập cơ chế Read/Write Splitting chia tải DB.      |
+-----+---------------+---------------------------------+----------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+
| 03  | Bảo mật       | Độ trễ luồng cấp phát và        | - Thời gian tạo JWT khi đăng nhập/refresh <= 50ms. | - Sử dụng thuật toán ký số đối xứng tốc độ cao HS256 hoặc bất đối xứng RS256 với độ dài khóa tối thiểu 2048-bit.        |
|     |               | xác thực mã bảo mật JWT         | - Thời gian giải mã và xác thực JWT <= 10ms.       | - Tích hợp Filter xác thực JWT ngay tại tầng API Gateway/Interceptor, kiểm tra trực tiếp trên RAM thay vì gọi vào DB.    |
+-----+---------------+---------------------------------+----------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+
| 04  | An toàn       | Bảo mật cơ chế lưu trữ và       | - Tỷ lệ rò rỉ mã phiên (Session Hijacking) = 0%.   | - Access Token có thời gian sống ngắn (15 phút).                                                                        |
|     | thông tin     | truyền tải JWT                  | - Chống hoàn toàn các cuộc tấn công lặp lại.       | - Refresh Token bắt buộc lưu ở HttpOnly Cookie + Secure + SameSite=Strict. Áp dụng Refresh Token Rotation để hủy mã cũ. |
+-----+---------------+---------------------------------+----------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------+