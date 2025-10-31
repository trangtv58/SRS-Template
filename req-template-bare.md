# 📘 Software Requirements Specification (SRS)

## 1. Giới thiệu
### 1.1 Mục tiêu tài liệu
Mô tả các yêu cầu chức năng và phi chức năng cho hệ thống [Tên dự án].
Mô tả các yêu cầu chức năng và phi chức năng cho hệ thống [Tên dự án].
Mô tả các yêu cầu chức năng và phi chức năng cho hệ thống [Tên dự án].
### 1.2 Phạm vi dự án
- Hệ thống cho phép ...
- Không bao gồm ...

### 1.3 Đối tượng sử dụng
| Vai trò | Mô tả |
|----------|--------|
| Khách hàng | Người đặt dịch vụ |
| Admin | Quản trị và xử lý đơn hàng |

---

## 2. Yêu cầu tổng quan
### 2.1 Quy trình nghiệp vụ
Mô tả luồng nghiệp vụ chính hoặc đính kèm sơ đồ (vd: ![Business Flow](docs/flow.png))

### 2.2 Danh sách Use Case
| Mã UC | Tên Use Case | Mô tả ngắn |
|--------|---------------|-------------|
| UC01 | Đăng nhập | Người dùng nhập thông tin để truy cập hệ thống |
| UC02 | Đặt hàng | Khách hàng chọn sản phẩm và xác nhận đơn hàng |

---

## 3. Yêu cầu chức năng chi tiết
### UC01 - Đăng nhập
**Mô tả:**  
Người dùng nhập tài khoản/mật khẩu để truy cập hệ thống.

**Luồng chính:**  
1. Người dùng mở trang đăng nhập  
2. Nhập email & mật khẩu  
3. Hệ thống kiểm tra thông tin  
4. Nếu hợp lệ → vào trang Dashboard  

**Luồng phụ:**  
- Nếu sai mật khẩu quá 5 lần → khóa tài khoản  

---

## 4. Yêu cầu phi chức năng
| Loại | Mô tả |
|------|-------|
| Hiệu năng | Thời gian phản hồi < 2s |
| Bảo mật | Dữ liệu được mã hóa |
| Khả năng mở rộng | Hỗ trợ 10.000 người dùng đồng thời |

---

## 5. Ràng buộc & giả định
- Hệ thống chỉ chạy trên môi trường web.
- Người dùng cần có kết nối internet.

---

## 6. Phụ lục
- Tài liệu tham khảo
- Định nghĩa thuật ngữ
