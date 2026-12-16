## 1. Máy chủ nhận

| Biểu mẫu | Phương thức, đường dẫn | Các cặp trên địa chỉ | Các cặp trong thân yêu cầu |
|---|---|---|---|
| 1 | `GET /tra-diem` | `mssv=SV240117`, `hoc_ky=hk2` | (không có) |
| 2 | `POST /xac-nhan` | (không có) | `ho_ten=Đào Minh Khuê`, `muc_dich=vay_von` |
| 3 | `GET /gop-y` | `email=khue@example.com`, `noi_dung=Phòng chờ thiếu ghế` | (không có) |

## 2. Dữ liệu không được gửi và giải thích bằng mã

- **Lớp (`CNTT2`) ở Biểu mẫu 2:** `<input type="text" id="xn-lop">` thiếu thuộc tính `name` (ví dụ `name="lop"`), nên trình duyệt không gửi trường này.
- **Lựa chọn không tích/không chọn ở Biểu mẫu 2:** `<input type="checkbox" id="ban-tieng-anh" name="ban_in" value="tieng_anh">` không đánh dấu và `<input type="radio" id="tam-tru" name="muc_dich" value="tam_tru">` không chọn nên không gửi.
- *(Biểu mẫu 1: chọn `Học kỳ 2` nhưng gửi giá trị `value` là `hk2` trong `<option value="hk2">Học kỳ 2</option>`.)*

## 3. Đánh giá phương thức của từng biểu mẫu

- **Biểu mẫu 1: Giữ `GET`** — thao tác tra cứu, dữ liệu không nhạy cảm, tiện tải lại/lưu trang.
- **Biểu mẫu 2: Giữ `POST`** — tạo yêu cầu mới và có thông tin cá nhân, tránh lộ trên URL hay gửi lặp khi tải lại.
- **Biểu mẫu 3: Đổi `GET` → `POST`** — gửi góp ý mới (không phải tra cứu), có `email` và nội dung dài (`maxlength="300"`); dùng `POST` để không lộ thư điện tử trên URL và lịch sử trình duyệt.

## 4. Kết quả tự kiểm trên trình duyệt (Biểu mẫu 1 và 3)

- **Biểu mẫu 1:** `mssv=SV240117&hoc_ky=hk2`
- **Biểu mẫu 3:** `email=khue%40example.com&noi_dung=Ph%C3%B2ng+ch%E1%BB%9D+thi%E1%BA%BFu+gh%E1%BA%BF`
