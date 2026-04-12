# BÁO CÁO THỰC HÀNH: BÀI TẬP 1 HQTCSDL

**Họ và tên:** LÊ ĐỖ HOÀNG THIỆN
**Mã sinh viên:** K235480106068
**Lớp:** 59KMT - Học phần TEE560

---

## 1 Download và cài đặt SQL Server 2025, phiên bản Developer
<img width="1920" height="1080" alt="1" src="https://github.com/user-attachments/assets/a8e90d91-62a1-4906-9287-d8ceb377a162" />

## 2 Cấu hình cho SQL Server làm việc ở cổng động (Dynamic Port), TCP: enable+active yes cho 127.0.0.1, chọn cổng động là 3xxxx với xxxx là 4 số cuối của mã số sv, (nếu cổng này đã mở sẵn trước đó bởi 1 ứng dụng khác thì chọn cổng là 4xxxx hoặc 5xxxx)
<img width="1920" height="1080" alt="2" src="https://github.com/user-attachments/assets/c7ce1ff4-4b0f-465f-b8ce-47c38acb6766" />

## 3 Kiểm tra xem service SQL Server có đang running và mở đúng cổng đã chọn hay không?

Sử dụng lệnh trên cmd: netstat -ano | findstr LISTENING để liệt kê các cổng mà máy tính đang mở,

Nếu thấy dòng: TCP 0.0.0.0:xxxxx với xxxxx là cổng đã chọn ở bước 2 là OK.

<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/0d5df2f2-eced-4859-80d2-4989150f49a3" />

## 4 Cài đặt SQL Server Management Studio
<img width="1920" height="1080" alt="4 (2)" src="https://github.com/user-attachments/assets/c192792f-34d0-4231-94ea-35a753e74e3a" />

## 5 Chạy phần mềm ssms để Đăng nhập vào SQL Server bằng 2 cách: Windows Authentication và SQL Server Authentication.

Servername: localhost,xxxxx (với xxxxx là cổng đã chọn ở bước 2)
<img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/bfc9338b-5146-4a3f-a58c-56c55adc890a" />

## 6 Sử dụng giao diện đồ hoạ của ssms: Tạo cơ sở dữ liệu mới (create database) với tên tuỳ ý, chọn Path (nơi lưu trữ db) cho file lưu dữ liệu và file lưu log ở ổ đĩa khác với ổ C. mở path đã chọn xem 2 file đã tạo ra.
<img width="1920" height="1080" alt="6" src="https://github.com/user-attachments/assets/2a5cdebd-721a-4071-ae02-4f116da955e1" />

## 7 Sử dụng giao diện đồ hoạ của ssms: Tạo bảng dữ liệu (create and design table) với tên bảng tuỳ ý, có các trường dữ liệu phù hợp với dữ liệu của file data mẫu (CSV), với Khoá chính (Primary Key) là trường masv
<img width="1920" height="1080" alt="7" src="https://github.com/user-attachments/assets/6fb28c4e-79b3-4ede-818e-3aa929f07ed6" />

## 8 Sử dụng giao diện đồ hoạ của ssms: Tìm cách import dữ liệu từ file mẫu vào trong bảng vừa tạo.
<img width="1920" height="1080" alt="8" src="https://github.com/user-attachments/assets/a70953d9-e025-4892-a338-63dc7f85dbce" />

## 9 Mở cửa sổ mới để gõ lệnh trong ssms: GÕ lệnh để kiểm tra xem số dòng của bảng dữ liệu sau khi import, kết quả ok sẽ khoảng 12020 dòng.
<img width="1920" height="1080" alt="9" src="https://github.com/user-attachments/assets/b985c79e-2b7c-4a86-bf5d-bb8a6c7a0852" />

## 10 Trong cửa sổ mới để gõ lệnh: Gõ lệnh để thêm (insert) 1 row vào bảng, với dữ liệu là thông tin cá nhân của sv đang làm bài (mỗi sv sẽ luôn khác nhau ở bước này).
<img width="1920" height="1080" alt="10" src="https://github.com/user-attachments/assets/7c81d517-7b3a-4122-ba86-4c683ac4b641" />

## 11 Trong cửa sổ mới để gõ lệnh: Gõ lệnh để cập nhật(update) trường noisinh thành 'Sao Hoả' cho những dòng có noisinh và diachi đều là NULL.
<img width="1920" height="1080" alt="11" src="https://github.com/user-attachments/assets/a6d7c992-8121-46ea-90b3-12b4498aafdb" />

## 12 Sử dụng giao diện đồ hoạ của ssms: Tạo bảng SaoHoa gồm những sinh viên có nơi sinh ở 'Sao Hoả', keyword gợi ý: sử dụng 1 câu lệnh: SELECT + INTO
<img width="1920" height="1080" alt="12" src="https://github.com/user-attachments/assets/dc8f47e6-da72-4646-842c-4ba8fd0a133a" />

## 13 Trong cửa sổ mới để gõ lệnh: Gõ lệnh xoá (delete) trong bảng SaoHoa những sinh viên cùng họ với em, vd em họ nguyễn thì xoá những sv họ nguyễn.
<img width="1920" height="1080" alt="13" src="https://github.com/user-attachments/assets/cc10aa62-8966-4a9e-ac73-f8ec372dae1b" />

## 14 Sử dụng giao diện đồ hoạ của ssms: Xuất toàn bộ kết quả của các bước 6,7,8,9,10,11,12,13 ra file dulieu.sql , keyword gợi ý: sử dụng tính năng GEN SCRIPT struct+data cho database
<img width="1920" height="1080" alt="14" src="https://github.com/user-attachments/assets/bac01ce4-d671-4f5a-9a58-047232ff1438" />
<img width="1920" height="1080" alt="15" src="https://github.com/user-attachments/assets/9b4cf2e0-33ce-458e-a1f1-5fca97e60be7" />

## 15 Sử dụng giao diện đồ hoạ của ssms: Xoá csdl đã tạo, sau khi xoá thành công, kiểm tra tại path (path chọn ở bước 6) xem còn tồn tại 2 file của bước 6 không?
<img width="1920" height="1080" alt="15 2" src="https://github.com/user-attachments/assets/226be40a-1593-4b37-883c-4d58b90c1627" />

## 16 Tạo cửa sổ mới để gõ lệnh: mở file dulieu.sql của bước 14, chạy toàn bộ các lệnh này. REFRESH lại cây liệt kê các database => kiểm chứng kết quả được tạo ra tương đương với các bước 6,7,8,9,10,11,12,13.
<img width="1920" height="1080" alt="16" src="https://github.com/user-attachments/assets/9ea9ca09-d3de-4877-919e-1395215d5bf6" />

## 17 upload file







