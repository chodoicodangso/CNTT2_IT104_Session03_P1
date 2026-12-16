## 1. Máy chủ nhận

| Biểu mẫu | Phương thức, đường dẫn | Các cặp trên địa chỉ | Các cặp trong thân yêu cầu |
|---|---|---|---|
| 1 | `GET /tra-diem` | `mssv=SV240117`, `hoc_ky=hk2` | (không có) |
| 2 | `POST /xac-nhan` | (không có) | `ho_ten=Đào Minh Khuê`, `muc_dich=vay_von` |
| 3 | `GET /gop-y` | `email=khue@example.com`, `noi_dung=Phòng chờ thiếu ghế` | (không có) |

## 2. Chỉ ra dữ liệu đã gõ hoặc đã chọn mà không được gửi, giải thích bằng mã.

- **Dữ liệu đã gõ không được gửi — Lớp (`CNTT2`) ở Biểu mẫu 2:**
  ```html
  <label for="xn-lop">Lớp</label>
  <input type="text" id="xn-lop">
  ```
  Thẻ `<input>` thiếu thuộc tính `name` (ví dụ `name="lop"`). Trình duyệt chỉ gửi các trường có `name`, nên giá trị `CNTT2` bị bỏ qua (gây lỗi thiếu lớp trên giấy xác nhận).
- **Lựa chọn không được gửi / khác chữ hiển thị:**
  - Biểu mẫu 2: checkbox `Kèm bản tiếng Anh` (`name="ban_in"`) không đánh dấu và radio `Đăng ký tạm trú` (`id="tam-tru"`) không chọn nên trình duyệt không gửi.
  - Biểu mẫu 1: `<option value="hk2">Học kỳ 2</option>` gửi giá trị `value` là `hk2`, không gửi chữ `Học kỳ 2`.

## 3. Đánh giá phương thức của từng biểu mẫu

- **Biểu mẫu 1 (Tra điểm rèn luyện): Giữ `GET`.** Đây là thao tác tra cứu, chỉ đọc dữ liệu và không chứa thông tin nhạy cảm; dùng `GET` tiện tải lại hoặc lưu dấu trang.
- **Biểu mẫu 2 (Xin giấy xác nhận): Giữ `POST`.** Đây là yêu cầu tạo/xử lý hồ sơ mới và có thông tin cá nhân, dùng `POST` để tránh lộ dữ liệu trên URL và tránh gửi lặp khi tải lại trang.
- **Biểu mẫu 3 (Góp ý): Đổi từ `GET` sang `POST`.** Gửi góp ý là hành động gửi dữ liệu mới (không phải tra cứu) và có chứa `email` cùng nội dung dài (`maxlength="300"`). Đổi sang `POST` để dữ liệu nằm trong thân yêu cầu, tránh lộ thư điện tử trên thanh địa chỉ và lịch sử trình duyệt ở máy công cộng.

## 4. Kết quả tự kiểm trên trình duyệt (Biểu mẫu 1 và 3)

- **Biểu mẫu 1:** `mssv=SV240117&hoc_ky=hk2`
- **Biểu mẫu 3:** `email=khue%40example.com&noi_dung=Ph%C3%B2ng+ch%E1%BB%9D+thi%E1%BA%BFu+gh%E1%BA%BF`
