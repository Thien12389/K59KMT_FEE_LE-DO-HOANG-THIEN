# BÁO CÁO THỰC HÀNH: BÀI TẬP 1 HQTCSDL

**Họ và tên:** LÊ ĐỖ HOÀNG THIỆN
**Mã sinh viên:** K235480106068
**Lớp:** 59KMT - Học phần TEE560

---

### Bước 1:  SQL Server Enterprise Developer
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d8f2e019-17a2-4fe0-a409-5902806b4a0c" />


### Bước 2: Chọn chế độ cài đặt Custom
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a3d4b0c6-4775-4c8f-b171-9260e27a6fbe" />


### Bước 3: Bắt đầu cài đặt mới
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-04-12 065126" src="https://github.com/user-attachments/assets/b9fe9cf1-6c9b-4f63-aab1-5f5b4b1290b6" />

### Bước 4: Chọn tính năng (Feature Selection)
Thực hiện bỏ chọn tính năng Azure Extension (do nặng và không dùng đến). Ở phần Feature Selection, chọn tất cả các tính năng mở rộng (Select All) theo đúng yêu cầu.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c3767714-c653-44d7-a867-c776b27a0455" />

### Bước 5: Cấu hình Database Engine
Thực hiện cài đặt 2 kiểu login (Mixed Mode) và đặt mật khẩu cho tài khoản sa là 123. Đồng thời đã Add Current User thành công.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4e3aedf7-07a1-4abb-8f9a-e68cec06dcbc" />

### Bước 6: Hoàn tất cài đặt SQL Server
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-04-12 073933" src="https://github.com/user-attachments/assets/8988b8b2-0e9b-4e31-b5c9-dbae06a451e5" />

## Bước 7: Cài đặt thành công SSMS
Cái thứ nhất trên visual studio
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-04-12 075839" src="https://github.com/user-attachments/assets/e6cbdd6b-8969-4113-b5a0-7032bbf6b540" />

### II.Chi tiết các bước để làm
## 1. Cấu hình chi tiết cho TCP/IP:
Listen ALL = YES
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-04-12 082821" src="https://github.com/user-attachments/assets/026ea933-7770-413d-9585-30b239be7ed2" />

## 2.(IP Address + Dynamic Port)
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cf9d73a6-928f-4a9e-b1ee-6feafccaf47a" />

## 3.Kiểm tra cổng mạng có đang mở (Bằng cmd)
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-04-12 084543" src="https://github.com/user-attachments/assets/ab84811b-ffcf-4802-b932-5d506ea3fa89" />
*Ghi chú: Kết quả cho thấy cổng 1433 đang ở trạng thái LISTENING, xác nhận SQL Server đã sẵn sàng kết nối qua mạng.*

**Kiểm tra lại bằng tool CurrPorts:**
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-04-12 090051" src="https://github.com/user-attachments/assets/fba9b18c-e493-4b7d-becf-454ef78f01c8" />

### 4. Kết nối tới SQL Server bằng SSMS
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8b86d633-f482-4c37-b3aa-cbe86226ce9d" />

### 5. Cấu hình và kích hoạt tài khoản sa
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/25f45d92-bc67-4e08-82cf-0e1d5be966a8" />
*Ghi chú: Thiết lập mật khẩu cho tài khoản sa và đảm bảo tài khoản đã được kích hoạt (Enabled) trong phần Status để có thể dùng cho việc đăng nhập từ xa hoặc qua port 1433.*

### 6.Xác nhận kích hoạt và cấp quyền cho tài khoản sa
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-04-12 093511" src="https://github.com/user-attachments/assets/b9e2e72e-107d-4185-a191-d30a9621de40" />

## 7.Kiểm tra đăng nhập
Khi đăng nhập thành công bằng dùng lệnh SELECT @@VERSION;
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9fcf5d43-bde7-4020-b7e0-e61ca95e1ad8" />

### III.Tạo cơ sở dữ liệu

## 1.Cấu hình
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f0ed0804-16b4-464c-97cc-79ca4b4e9396" />

## 2.Import dữ liệu từ file mẫu vào hệ thống
Kết quả Import dữ liệu thành công
<img width="1920" height="1080" alt="Ảnh chụp màn hình 2026-04-12 112134" src="https://github.com/user-attachments/assets/b698ca6d-d723-4933-9043-de30fd85789e" />
*Ghi chú: Giao diện thông báo quá trình Import dữ liệu từ file svtnut.csv vào bảng SinhVienTnut đã hoàn tất thành công.*

## 3.











