# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## 1. Prompt thiết kế cho Antigravity

```text
[VAI TRÒ]
Bạn là một Senior System Analyst kiêm Solution Architect với hơn 15 năm kinh nghiệm trong việc phân tích mã nguồn Java Spring Boot và xây dựng tài liệu Software Requirements Specification (SRS) theo chuẩn IEEE 29148.

[MỤC TIÊU]
Phân tích đoạn mã CartService.java đã được Antigravity index trong codebase của dự án Guai-api để:
1. Phát hiện các lỗ hổng logic hoặc thiếu sót trong xử lý nghiệp vụ.
2. Chuyển các phát hiện đó thành danh sách Business Rules theo chuẩn SRS để đội phát triển sử dụng làm căn cứ sửa lỗi.

[NGỮ CẢNH]
Đoạn mã thuộc chức năng "Add Product to Cart".

Hệ thống hiện đang:
- Tìm Product theo productId.
- Kiểm tra sản phẩm tồn tại.
- Nếu sản phẩm đã có trong giỏ thì cộng thêm số lượng.
- Nếu chưa có thì tạo CartItem mới.
- Sau đó lưu xuống CSDL.

Hãy kiểm tra toàn bộ logic nghiệp vụ và đặc biệt chú ý các trường hợp sau:

- quantity <= 0
- quantity là số âm
- quantity bằng 0
- quantity vượt quá số lượng tồn kho (Inventory)
- quantity sau khi cộng với số lượng hiện có vượt quá tồn kho
- Product hết hàng
- Product bị khóa hoặc ngừng kinh doanh
- userId không hợp lệ
- productId không tồn tại
- Race Condition khi hai request thêm cùng một sản phẩm đồng thời
- Khả năng phát sinh dữ liệu không nhất quán

[RÀNG BUỘC]
- Không sửa code Java.
- Chỉ phân tích nghiệp vụ.
- Chỉ ra rõ từng lỗ hổng logic.
- Sau khi phân tích, sinh danh sách Business Rules theo chuẩn SRS.
- Mỗi Business Rule phải có:
  - Rule ID
  - Rule Name
  - Description
  - Condition
  - Expected System Behavior
  - Priority

[ĐỊNH DẠNG]
Xuất kết quả theo Markdown gồm:

1. Logic Issues Found
2. Business Rules
3. Suggested Validation
4. Conclusion
```

---

# 2. Business Rules (AI sinh ra)

```text
# Business Rules

## BR-001: Product phải tồn tại

Description:
Hệ thống chỉ cho phép thêm sản phẩm còn tồn tại trong cơ sở dữ liệu.

Condition:
Product không tồn tại.

Expected System Behavior:
Trả lỗi "Product not found" và không tạo CartItem.

Priority:
High

---

## BR-002: Quantity phải lớn hơn 0

Description:
Số lượng thêm vào giỏ hàng phải là số nguyên dương.

Condition:
quantity <= 0

Expected System Behavior:
Từ chối yêu cầu và trả về lỗi "Quantity must be greater than zero."

Priority:
High

---

## BR-003: Không cho phép Quantity âm

Description:
Người dùng không được phép gửi giá trị âm nhằm tránh làm sai lệch dữ liệu giỏ hàng.

Condition:
quantity < 0

Expected System Behavior:
Từ chối yêu cầu và ghi log nếu phát hiện hành vi bất thường.

Priority:
High

---

## BR-004: Quantity không được vượt quá tồn kho

Description:
Số lượng sản phẩm thêm vào không được lớn hơn số lượng còn trong kho.

Condition:
quantity > inventoryQuantity

Expected System Behavior:
Không cập nhật giỏ hàng và trả về thông báo "Insufficient inventory."

Priority:
Critical

---

## BR-005: Tổng số lượng trong giỏ không được vượt tồn kho

Description:
Nếu sản phẩm đã tồn tại trong giỏ hàng thì tổng số lượng sau khi cộng thêm không được vượt quá tồn kho.

Condition:
currentQuantity + quantity > inventoryQuantity

Expected System Behavior:
Từ chối cập nhật giỏ hàng và thông báo số lượng vượt quá tồn kho.

Priority:
Critical

---

## BR-006: Không cho phép thêm sản phẩm hết hàng

Description:
Sản phẩm có tồn kho bằng 0 không được phép thêm vào giỏ hàng.

Condition:
inventoryQuantity = 0

Expected System Behavior:
Trả thông báo "Product is out of stock."

Priority:
Critical

---

## BR-007: Chỉ sản phẩm đang hoạt động mới được phép bán

Description:
Sản phẩm ở trạng thái Inactive, Disabled hoặc Deleted không được thêm vào giỏ hàng.

Condition:
product.status != ACTIVE

Expected System Behavior:
Từ chối yêu cầu và trả về lỗi phù hợp.

Priority:
High

---

## BR-008: User phải hợp lệ

Description:
Chỉ người dùng đã xác thực mới được phép thêm sản phẩm vào giỏ hàng.

Condition:
userId không tồn tại hoặc chưa đăng nhập.

Expected System Behavior:
Trả về lỗi Unauthorized hoặc User Not Found.

Priority:
High

---

## BR-009: Đảm bảo tính nhất quán dữ liệu

Description:
Thao tác thêm sản phẩm vào giỏ hàng phải được thực hiện trong Transaction để tránh mất đồng bộ dữ liệu khi có nhiều yêu cầu đồng thời.

Condition:
Nhiều request thêm cùng một sản phẩm trong cùng thời điểm.

Expected System Behavior:
Sử dụng Transaction và cơ chế Lock phù hợp để đảm bảo dữ liệu chính xác.

Priority:
Critical

---

## BR-010: Ghi nhận nhật ký hệ thống

Description:
Các thao tác thêm sản phẩm thất bại phải được ghi Audit Log phục vụ kiểm tra và truy vết.

Condition:
Thêm sản phẩm không thành công.

Expected System Behavior:
Lưu thông tin User ID, Product ID, thời gian, nguyên nhân thất bại và địa chỉ IP (nếu có).

Priority:
Medium
```

---

# Kết luận

Qua phân tích, đoạn mã `CartService.java` còn thiếu nhiều quy tắc nghiệp vụ quan trọng như kiểm tra **quantity âm hoặc bằng 0**, **vượt quá số lượng tồn kho**, **sản phẩm hết hàng hoặc không còn hoạt động**, cũng như chưa xử lý **đồng thời (race condition)** và **ghi nhận nhật ký hệ thống**. Việc bổ sung các **Business Rules** trên sẽ giúp đội phát triển có cơ sở cập nhật mã nguồn, đảm bảo tính đúng đắn của nghiệp vụ và nâng cao độ an toàn của hệ thống.