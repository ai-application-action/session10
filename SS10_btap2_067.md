# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

## 1. Prompt tối ưu

```text
[VAI TRÒ]
Bạn là một Senior Business Analyst (15+ năm kinh nghiệm) đồng thời là Solution Architect chuyên phân tích hệ thống Authentication & Authorization cho các hệ thống thương mại điện tử. Bạn có kinh nghiệm xây dựng tài liệu Software Requirements Specification (SRS) theo chuẩn IEEE 830/29148.

[MỤC TIÊU]
Phân tích module Authentication của dự án Shop AI và tạo tài liệu Functional Requirements (FR) đầy đủ, rõ ràng, có thể sử dụng trực tiếp cho đội phát triển Backend, Frontend, QA và BA.

[NGỮ CẢNH]
Hệ thống Shop AI sử dụng:
- Spring Boot REST API.
- JWT (JSON Web Token) để xác thực người dùng.
- RBAC (Role-Based Access Control) để phân quyền.
- Người dùng đăng nhập bằng Email và Password.
- Sau khi đăng nhập thành công hệ thống sinh Access Token.
- Các API được bảo vệ yêu cầu JWT hợp lệ.
- Người dùng có thể thuộc các vai trò: ADMIN, STAFF và CUSTOMER.

Ngoài luồng đăng nhập thành công, hãy phân tích đầy đủ các luồng nghiệp vụ và các điều kiện kiểm tra bảo mật.

Bắt buộc đặc tả chi tiết cách hệ thống xử lý các trường hợp sau:

1. Người dùng nhập sai mật khẩu quá 5 lần.
   - Điều kiện kích hoạt.
   - Hệ thống phản hồi gì.
   - Có khóa tài khoản hay không.
   - Thời gian khóa (nếu có).
   - Nhật ký (Audit Log) cần ghi nhận.

2. Token JWT hết hạn trong lúc phiên làm việc đang diễn ra.
   - API trả về mã lỗi nào.
   - Người dùng phải thực hiện thao tác gì.
   - Có hỗ trợ Refresh Token hay không.
   - Hệ thống xử lý Security Context như thế nào.

3. Tài khoản ở trạng thái Inactive nhưng vẫn cố gắng đăng nhập.
   - Điều kiện kiểm tra.
   - Phản hồi của hệ thống.
   - Có sinh JWT hay không.
   - Có ghi Audit Log hay không.

Ngoài ra hãy mô tả:
- Business Rules
- Validation Rules
- Security Requirements
- Exception Handling
- Error Codes
- Preconditions
- Postconditions

[RÀNG BUỘC]
- Không suy diễn ngoài thông tin đã cho.
- Sử dụng thuật ngữ nghiệp vụ rõ ràng.
- Mỗi Functional Requirement phải có:
  - ID
  - Requirement Name
  - Description
  - Priority
  - Preconditions
  - Main Flow
  - Alternative Flow
  - Exception Flow
  - Expected Result
- Liệt kê đầy đủ các HTTP Status Code liên quan.
- Mô tả rõ JWT và RBAC ảnh hưởng như thế nào tới từng chức năng.
- Tài liệu phải đủ chi tiết để QA viết Test Case.

[ĐỊNH DẠNG]
Xuất kết quả dưới dạng Markdown với các mục:

1. Module Overview
2. Actors
3. Functional Requirements
4. Business Rules
5. Validation Rules
6. Security Requirements
7. Exception Handling
8. Error Codes
9. Assumptions
10. Conclusion
```

---

## 2. Functional Requirements do AI sinh ra

```text
# Functional Requirements - Authentication Module

## 1. Module Overview

Module Authentication chịu trách nhiệm xác thực người dùng, cấp phát JWT, kiểm soát truy cập theo RBAC và bảo vệ các API của hệ thống Shop AI.

---

## 2. Actors

- Customer
- Staff
- Admin

---

## 3. Functional Requirements

### FR-01 Đăng nhập thành công

Description:
Người dùng nhập Email và Password hợp lệ.

Preconditions:
- Tài khoản tồn tại.
- Tài khoản Active.
- Mật khẩu đúng.

Main Flow:
1. Người dùng gửi Email và Password.
2. Hệ thống xác thực thông tin.
3. Sinh JWT.
4. Trả Access Token.
5. Người dùng truy cập hệ thống.

Expected Result:
Đăng nhập thành công và nhận JWT.

HTTP Status:
200 OK

---

### FR-02 Sai mật khẩu quá 5 lần

Description:
Hệ thống giới hạn số lần đăng nhập thất bại nhằm chống Brute Force Attack.

Main Flow:
1. Người dùng nhập sai Password.
2. Hệ thống tăng bộ đếm số lần thất bại.
3. Sau lần thứ 5:
   - Khóa tài khoản tạm thời.
   - Ghi Audit Log.
   - Không cho phép đăng nhập.

Expected Result:
Tài khoản bị khóa tạm thời và trả về thông báo phù hợp.

HTTP Status:
423 Locked

Audit Log:
- User ID
- Email
- Thời gian
- Địa chỉ IP
- Số lần đăng nhập sai

---

### FR-03 JWT Expired

Description:
JWT hết hạn trong khi người dùng đang sử dụng hệ thống.

Main Flow:
1. Client gửi JWT.
2. JWT được kiểm tra.
3. Token hết hạn.
4. Security Context bị xóa.
5. API từ chối yêu cầu.
6. Nếu hỗ trợ Refresh Token thì yêu cầu làm mới token.
7. Nếu không có Refresh Token thì yêu cầu đăng nhập lại.

Expected Result:
Không cho phép truy cập API bằng token hết hạn.

HTTP Status:
401 Unauthorized

---

### FR-04 Đăng nhập bằng tài khoản Inactive

Description:
Người dùng cố đăng nhập khi tài khoản đang ở trạng thái Inactive.

Main Flow:
1. Kiểm tra Email.
2. Kiểm tra trạng thái tài khoản.
3. Nếu Inactive:
   - Từ chối đăng nhập.
   - Không sinh JWT.
   - Ghi Audit Log.

Expected Result:
Người dùng không thể đăng nhập.

HTTP Status:
403 Forbidden

---

## 4. Business Rules

- Email phải là duy nhất.
- Password được mã hóa.
- JWT chỉ được cấp khi xác thực thành công.
- RBAC quyết định quyền truy cập API.
- Chỉ tài khoản Active mới được đăng nhập.

---

## 5. Validation Rules

- Email đúng định dạng.
- Password không được để trống.
- JWT phải hợp lệ.
- Token chưa hết hạn.
- Người dùng phải có Role hợp lệ.

---

## 6. Security Requirements

- Password lưu bằng BCrypt.
- JWT được ký bằng Secret Key an toàn.
- RBAC kiểm tra quyền trên từng API.
- Ghi Audit Log cho các sự kiện bảo mật.
- Giới hạn số lần đăng nhập thất bại.

---

## 7. Exception Handling

- Sai Email hoặc Password.
- JWT hết hạn.
- JWT không hợp lệ.
- Tài khoản Inactive.
- Tài khoản bị khóa do vượt quá 5 lần đăng nhập sai.
- Không đủ quyền truy cập.

---

## 8. Error Codes

200 OK

400 Bad Request

401 Unauthorized

403 Forbidden

423 Locked

500 Internal Server Error

---

## 9. Assumptions

- JWT có thời gian sống xác định.
- Refresh Token được cấu hình nếu hệ thống hỗ trợ.
- Audit Log được lưu để phục vụ kiểm tra bảo mật.

---

## 10. Conclusion

Module Authentication phải đảm bảo xác thực chính xác, phân quyền theo RBAC, quản lý JWT an toàn và xử lý đầy đủ các trường hợp ngoại lệ như đăng nhập sai nhiều lần, token hết hạn và tài khoản Inactive nhằm bảo vệ hệ thống trước các rủi ro bảo mật.
```