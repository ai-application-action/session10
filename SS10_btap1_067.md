# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Đáp án

**Chọn: Phương án B**

> **Khởi tạo workspace trong Antigravity (version 1.23+), index toàn bộ thư mục Guai-api và yêu cầu AI phân tích toàn bộ luồng Checkout Flow.**

---

# Lý do lựa chọn Phương án B

### 1. AI có đầy đủ ngữ cảnh (Full Context)
- Antigravity index toàn bộ source code của dự án.
- AI có thể theo dõi luồng xử lý xuyên suốt từ:
  - Controller
  - Service
  - Repository
  - Security Filter
  - DTO
  - Entity
  - Configuration
- Không cần người dùng tự tìm từng file liên quan.

---

### 2. Phân tích được luồng nghiệp vụ End-to-End

Checkout Flow không nằm trong một file duy nhất mà trải dài qua nhiều tầng.

Ví dụ AI có thể tự hiểu:

```
Request
    ↓
JWT Filter xác thực người dùng
    ↓
CheckoutController
    ↓
CheckoutService
    ↓
InventoryService
    ↓
PaymentService
    ↓
OrderRepository
    ↓
Response
```

Điều này giúp AI mô tả đúng Use Case thay vì chỉ giải thích từng đoạn code.

---

### 3. Giảm Context Loss

Do toàn bộ project đã được index nên AI:

- biết class nào gọi class nào
- biết method nào được sử dụng
- biết dữ liệu truyền qua DTO
- biết Exception phát sinh ở đâu
- biết Security ảnh hưởng tới luồng nghiệp vụ như thế nào

Thông tin không bị mất giữa các bước.

---

### 4. Sinh tài liệu SRS sát với hệ thống

Prompt yêu cầu:

> Act as a System Analyst...

AI sẽ tổng hợp được:

- Preconditions
- Actors
- Main Flow
- Alternative Flow
- Exception Flow
- Business Rules

Đây đúng là đầu ra mong muốn của tài liệu SRS.

---

### 5. Tiết kiệm thời gian

Không cần:

- mở từng file
- copy code
- ghép thủ công

AI tự tìm dependency giữa các module.

Đặc biệt hiệu quả với project lớn có hàng trăm file Java.

---

### 6. Phát huy đúng sức mạnh của Session 10

Session 10 tập trung vào:

- Workspace AI
- Codebase Indexing
- Multi-file Reasoning
- Repository Awareness
- Phân tích toàn bộ hệ thống

Antigravity được thiết kế đúng cho các tác vụ này nên tận dụng được đầy đủ khả năng của công cụ.

---

# Phân tích nhược điểm của Phương án A

## Mô tả

Mở từng file trong VSCode và dùng GitHub Copilot Chat giải thích từng đoạn code.

## Nhược điểm

### 1. Chỉ hiểu từng file riêng lẻ

Copilot chủ yếu phân tích file đang mở.

Không nhìn được toàn bộ luồng nghiệp vụ.

---

### 2. Dễ mất ngữ cảnh

Ví dụ:

```
CheckoutController

↓

CheckoutService

↓

PaymentService

↓

InventoryService
```

Người dùng phải tự ghép các phần lại.

AI không tự suy luận toàn bộ workflow.

---

### 3. Dễ bỏ sót logic

Có thể bỏ quên:

- JWT Filter
- Exception Handler
- Validation
- Transaction
- Repository

=> Tài liệu SRS thiếu nghiệp vụ.

---

### 4. Tốn thời gian

Phải:

- mở từng file
- hỏi từng lần
- tổng hợp thủ công

Không phù hợp với dự án lớn.

---

# Phân tích nhược điểm của Phương án C

## Mô tả

Copy nội dung của nhiều file Java rồi dán vào ChatGPT/Gemini.

## Nhược điểm

### 1. Context Loss rất lớn

Người dùng chỉ copy một phần source code.

AI không biết còn:

- Entity
- Config
- Interface
- Bean
- Service khác
- Dependency khác

=> Dễ hiểu sai nghiệp vụ.

---

### 2. Giới hạn độ dài Context Window

Project lớn có thể:

- hàng nghìn dòng code
- hàng chục file

Không thể dán toàn bộ vào một cuộc hội thoại.

Buộc phải cắt nhỏ, dẫn đến mất liên kết giữa các phần.

---

### 3. Không theo được Call Graph

AI chỉ nhìn thấy các file được cung cấp.

Không biết:

- ai gọi ai
- method nào được invoke
- bean nào được inject
- filter chạy trước controller

Nên khó mô tả chính xác luồng Checkout.

---

### 4. Dễ sai tài liệu SRS

Nếu thiếu một file quan trọng (ví dụ JWT Security Filter hoặc PaymentService), tài liệu sinh ra có thể thiếu:

- bước xác thực
- điều kiện tiền xử lý
- xử lý ngoại lệ
- quy tắc nghiệp vụ

---

# Kết luận

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|-----------|-------------|-------------|-------------|
| Hiểu toàn bộ dự án | ❌ | ✅ | ❌ |
| Theo dõi luồng nhiều file | ❌ | ✅ | ⚠️ |
| Nguy cơ Context Loss | Cao | Thấp | Rất cao |
| Tạo tài liệu SRS đầy đủ | Trung bình | Rất tốt | Trung bình |
| Phù hợp dự án lớn | ❌ | ✅ | ❌ |
| Tiết kiệm thời gian | ❌ | ✅ | ❌ |

# Kết luận cuối cùng

**Phương án B là lựa chọn tối ưu nhất** vì Antigravity có khả năng index toàn bộ codebase, phân tích luồng xử lý xuyên suốt nhiều tầng của hệ thống và giảm thiểu tối đa hiện tượng **context loss**. Điều này giúp AI tạo ra tài liệu SRS đầy đủ, chính xác và phản ánh đúng logic nghiệp vụ của hệ thống, phát huy hiệu quả các kỹ thuật phân tích codebase và multi-file reasoning được học trong Session 10.