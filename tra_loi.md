
## 1. Bảng dự đoán dữ liệu máy chủ nhận được

| Biểu mẫu | Phương thức, đường dẫn | Các cặp trên địa chỉ | Các cặp trong thân yêu cầu |
|---|---|---|---|
| 1 | `GET /tra-diem` | `mssv=SV240117&hoc_ky=hk2` | Không có |
| 2 | `POST /xac-nhan` | Không có | `ho_ten=Đào Minh Khuê&muc_dich=vay_von` |
| 3 | `GET /gop-y` | `email=khue@example.com&noi_dung=Phòng chờ thiếu ghế` | Không có |

## 2. Dữ liệu đã gõ hoặc đã chọn nhưng không được gửi

Cả hai trường hợp không được gửi đều nằm ở **Biểu mẫu 2 (Xin giấy xác nhận sinh viên)**:

- **Ô Lớp (`CNTT2`):** Không được gửi đi vì thẻ `<input type="text" id="xn-lop">` bị **thiếu thuộc tính `name`**. Trình duyệt chỉ đóng gói và gửi dữ liệu của những phần tử biểu mẫu có khai báo thuộc tính `name`.
- **Ô Kèm bản tiếng Anh (`ban_in=tieng_anh`):** Không được gửi đi vì thẻ `<input type="checkbox" id="ban-tieng-anh" name="ban_in" value="tieng_anh">` là ô đánh dấu (checkbox). Theo cơ chế của HTML, khi người dùng **không tích chọn** checkbox thì trình duyệt sẽ bỏ qua, không gửi cặp `name=value` của ô đó lên máy chủ.

## 3. Đánh giá phương thức của từng biểu mẫu

- **Biểu mẫu 1 (Tra điểm rèn luyện) — Giữ `GET`:** Đây là thao tác **tra cứu / đọc dữ liệu**, không làm thay đổi dữ liệu trên máy chủ. Dữ liệu không mang tính bảo mật cao và việc dùng `GET` giúp người dùng có thể lưu lại (bookmark) hoặc tải lại trang kết quả dễ dàng.
- **Biểu mẫu 2 (Xin giấy xác nhận sinh viên) — Giữ `POST`:** Đây là thao tác **tạo yêu cầu mới** lên máy chủ và có chứa thông tin cá nhân của sinh viên (họ tên, mục đích vay vốn/tạm trú). Dùng `POST` giúp đưa dữ liệu vào thân yêu cầu thay vì hiển thị lộ trên thanh địa chỉ URL và lịch sử trình duyệt.
- **Biểu mẫu 3 (Góp ý cho phòng công tác sinh viên) — Đổi từ `GET` sang `POST`:** Đây là thao tác **gửi/lưu dữ liệu mới** lên hệ thống, có chứa thông tin cá nhân là **thư điện tử (`email`)** và nội dung góp ý (có thể dài tới 300 ký tự). Nếu giữ `GET`, email và nội dung sẽ hiện trực tiếp trên thanh địa chỉ và bị lưu vào lịch sử máy tính ở thư viện.

## 4. Kết quả tự kiểm trên trình duyệt (phần sau dấu `?`)

- **Biểu mẫu 1:** `mssv=SV240117&hoc_ky=hk2`
- **Biểu mẫu 3:** `email=khue%40example.com&noi_dung=Ph%C3%B2ng+ch%E1%BB%9D+thi%E1%BA%BFu+gh%E1%BA%BF`

*(Lưu ý: Trên thanh địa chỉ thực tế, trình duyệt tự động mã hóa ký tự `@` thành `%40`, khoảng trắng thành `+` và các ký tự tiếng Việt có dấu sang mã UTF-8 dạng `%...`.)*