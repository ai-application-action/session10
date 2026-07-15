# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng (NFR)

## 1. Prompt thiết kế cho Antigravity

```text
[VAI TRÒ]
Bạn là một Senior Solution Architect kiêm System Architect với hơn 15 năm kinh nghiệm thiết kế hệ thống Java Spring Boot, MySQL và Security. Bạn có kinh nghiệm xây dựng Software Requirements Specification (SRS) theo chuẩn IEEE 29148 và tối ưu hệ thống cho các môi trường có lưu lượng truy cập lớn (High Traffic).

[MỤC TIÊU]
Phân tích hệ thống Guai-api và xây dựng phần Non-Functional Requirements (NFR) nhằm đáp ứng các yêu cầu về hiệu năng, khả năng mở rộng và bảo mật khi hệ thống vận hành trong môi trường thực tế.

[NGỮ CẢNH]
Hệ thống:
- Backend: Spring Boot REST API.
- Database: MySQL.
- Authentication: JWT.
- Authorization: RBAC.
- Các endpoint tra cứu sản phẩm được sử dụng với tần suất rất cao.
- Hệ thống cần chuẩn bị cho các chương trình Flash Sale và các đợt tăng tải lớn.

Hãy xây dựng tài liệu NFR và đặc biệt phân tích chi tiết các nội dung sau:

1. Response Time
- Đề xuất thời gian phản hồi tối đa cho các API tra cứu sản phẩm.
- Xác định mục tiêu ở điều kiện tải bình thường và tải cao.
- Đề xuất các giải pháp tối ưu như Cache, Pagination và Connection Pool.

2. Database Performance (MySQL)
- Phân tích các truy vấn thường xuyên.
- Đề xuất chiến lược Indexing cho các bảng chính (Product, Category, Order, User).
- Đề xuất Composite Index nếu phù hợp.
- Đưa ra khuyến nghị về Query Optimization và Connection Pool.

3. JWT Performance & Security
- Đề xuất thời gian tối đa cho việc tạo và xác thực JWT.
- Mô tả cơ chế kiểm tra Token ở mỗi request.
- Đề xuất thời gian sống của Access Token và Refresh Token.
- Đề xuất thuật toán ký Token an toàn.
- Đề xuất biện pháp chống Replay Attack, Token Theft và Brute Force Attack.

[RÀNG BUỘC]
- Không đưa ra nhận xét chung chung.
- Mỗi yêu cầu phải có chỉ tiêu kỹ thuật (Metric) cụ thể.
- Các giá trị phải có khả năng đo kiểm (Measurable).
- Kết quả phù hợp với hệ thống Java Spring Boot + MySQL + JWT.
- Trình bày theo chuẩn SRS.

[ĐỊNH DẠNG]
Xuất kết quả dưới dạng bảng Markdown với các cột:

| NFR ID | Category | Requirement | Technical Metric | Priority |
```

---

## 2. Bảng tài liệu NFR (AI sinh ra)

| NFR ID | Category | Requirement | Technical Metric | Priority |
|--------|----------|-------------|------------------|----------|
| NFR-001 | Response Time | API tra cứu sản phẩm phải phản hồi nhanh trong điều kiện tải bình thường. | 95% request có thời gian phản hồi ≤ **500 ms**. | High |
| NFR-002 | Response Time | Khi hệ thống chịu tải cao (Flash Sale), API tra cứu sản phẩm vẫn đảm bảo khả năng phục vụ. | 95% request ≤ **1.000 ms**, không quá 2.000 ms ở đỉnh tải. | Critical |
| NFR-003 | Response Time | Hỗ trợ phân trang để giảm lượng dữ liệu trả về. | Mặc định **20 sản phẩm/trang**, tối đa **100 sản phẩm/trang**. | High |
| NFR-004 | Response Time | Áp dụng cơ chế Cache cho dữ liệu ít thay đổi. | Cache Redis hoặc tương đương, thời gian sống (TTL) **5–10 phút**. | High |
| NFR-005 | Database Performance | Tạo Index cho các cột thường xuyên tìm kiếm của bảng **Product**. | Index các cột: `product_name`, `category_id`, `status`, `price`. | Critical |
| NFR-006 | Database Performance | Sử dụng Composite Index để tối ưu truy vấn kết hợp. | Ví dụ: `(category_id, status)` và `(category_id, price)`. | High |
| NFR-007 | Database Performance | Tối ưu truy vấn và tránh Full Table Scan. | Tất cả truy vấn chính sử dụng Index; thời gian truy vấn trung bình ≤ **100 ms**. | High |
| NFR-008 | Database Performance | Cấu hình Connection Pool cho MySQL. | Sử dụng HikariCP, tối đa **50** kết nối đồng thời (điều chỉnh theo hạ tầng). | Medium |
| NFR-009 | JWT Security | Thời gian tạo JWT phải nhanh và ổn định. | Sinh Access Token trong ≤ **100 ms**. | High |
| NFR-010 | JWT Security | Thời gian xác thực JWT trên mỗi request phải thấp. | Xác thực Token trong ≤ **50 ms**. | High |
| NFR-011 | JWT Security | Quy định thời gian sống của Token. | Access Token: **15 phút**; Refresh Token: **7 ngày**. | High |
| NFR-012 | JWT Security | JWT phải được ký bằng thuật toán an toàn. | Sử dụng **HS256** với Secret Key mạnh hoặc **RS256** trong môi trường Production. | Critical |
| NFR-013 | JWT Security | Ngăn chặn Replay Attack và Token Theft. | Áp dụng HTTPS, Refresh Token Rotation, kiểm tra thời gian hết hạn và ghi Audit Log. | Critical |
| NFR-014 | JWT Security | Bảo vệ hệ thống trước Brute Force Attack. | Giới hạn tối đa **5 lần** đăng nhập sai, khóa tài khoản tạm thời và ghi Audit Log. | Critical |

### Kết luận

Bảng NFR trên xác định các chỉ tiêu kỹ thuật rõ ràng, có thể đo lường và kiểm thử, tập trung vào ba khía cạnh trọng yếu của hệ thống **Guai-api**:

- **Hiệu năng phản hồi** của các endpoint tra cứu sản phẩm.
- **Hiệu suất cơ sở dữ liệu MySQL** thông qua chiến lược Indexing và tối ưu truy vấn.
- **Độ trễ và an toàn của cơ chế JWT**, bao gồm thời gian xử lý, vòng đời Token và các biện pháp bảo mật chống tấn công.

Các yêu cầu này giúp hệ thống đáp ứng tốt khi vận hành trong môi trường có lưu lượng truy cập lớn như các sự kiện Flash Sale.