## 1. Máy chủ nhận

| Biểu mẫu | Phương thức, đường dẫn | Các cặp trên địa chỉ | Các cặp trong thân yêu cầu |
|---|---|---|---|
| 1 | `GET /tra-diem` | `mssv=SV240117`, `hoc_ky=hk2` | (không có) |
| 2 | `POST /xac-nhan` | (không có) | `ho_ten=Đào Minh Khuê`, `muc_dich=vay_von` |
| 3 | `GET /gop-y` | `email=khue@example.com`, `noi_dung=Phòng chờ thiếu ghế` | (không có) |

## 2. Dữ liệu không được gửi

- **Lớp (`CNTT2`) — Biểu mẫu 2:** `<input type="text" id="xn-lop">` thiếu thuộc tính `name` nên không được gửi.
- **Không tích/chọn — Biểu mẫu 2:** `ban_in` (checkbox) và `tam-tru` (radio) không được chọn nên không gửi. (`Học kỳ 2` ở Biểu mẫu 1 gửi `value="hk2"`.)

## 3. Phương thức từng biểu mẫu

- **Biểu mẫu 1:** Giữ `GET` (tra cứu, không nhạy cảm).
- **Biểu mẫu 2:** Giữ `POST` (gửi yêu cầu mới, có thông tin cá nhân).
- **Biểu mẫu 3:** Đổi `GET` → `POST` (gửi góp ý mới, tránh lộ `email` trên URL/lịch sử máy thư viện).

## 4. Tự kiểm trên trình duyệt

- **Biểu mẫu 1:** `mssv=SV240117&hoc_ky=hk2`
- **Biểu mẫu 3:** `email=khue%40example.com&noi_dung=Ph%C3%B2ng+ch%E1%BB%9D+thi%E1%BA%BFu+gh%E1%BA%BF`
