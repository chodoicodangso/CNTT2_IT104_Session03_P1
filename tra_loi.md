## 1. Máy chủ nhận

| Biểu mẫu | Phương thức, đường dẫn | Các cặp trên địa chỉ | Các cặp trong thân yêu cầu |
|---|---|---|---|
| 1 | `GET /tra-diem` | `mssv=SV240117`, `hoc_ky=hk2` | (không có) |
| 2 | `POST /xac-nhan` | (không có) | `ho_ten=Đào Minh Khuê`, `muc_dich=vay_von` |
| 3 | `GET /gop-y` | `email=khue@example.com`, `noi_dung=Phòng chờ thiếu ghế` | (không có) |

## 2. Chỉ ra dữ liệu đã gõ hoặc đã chọn mà không được gửi, giải thích bằng mã.

- **Dữ liệu đã gõ nhưng không được gửi: Lớp (`CNTT2`) ở Biểu mẫu 2**
  - Mã nguồn trong `ba-bieu-mau.html` (dòng 32–33):
    ```html
    <label for="xn-lop">Lớp</label>
    <input type="text" id="xn-lop">
    ```
  - Giải thích: Thẻ `<input>` này chỉ có `type="text"` và `id="xn-lop"`, **thiếu thuộc tính `name`** (ví dụ `name="lop"`). Trình duyệt chỉ đóng gói và gửi lên máy chủ những ô nhập liệu có thuộc tính `name`; các ô không có `name` bị bỏ qua hoàn toàn khi gửi biểu mẫu. Đây là nguyên nhân trực tiếp dẫn đến lỗi *"Giấy xác nhận in ra thiếu lớp"* trong bối cảnh đề bài.
- **Các lựa chọn không được đánh dấu/chọn ở Biểu mẫu 2 (không tạo dữ liệu gửi đi)**
  - Ô đánh dấu `Kèm bản tiếng Anh` (dòng 43):
    ```html
    <input type="checkbox" id="ban-tieng-anh" name="ban_in" value="tieng_anh">
    ```
    Vì người dùng không đánh dấu ô này, trình duyệt không gửi trường `ban_in` (`ban_in=tieng_anh` không xuất hiện trong thân yêu cầu).
  - Nút chọn một `Đăng ký tạm trú` (dòng 39):
    ```html
    <input type="radio" id="tam-tru" name="muc_dich" value="tam_tru">
    ```
    Trong cùng nhóm `name="muc_dich"`, chỉ nút được chọn (`value="vay_von"`) được gửi; lựa chọn không chọn (`tam_tru`) không được gửi.
- **Lưu ý về giá trị gửi đi ở Biểu mẫu 1**
  - Danh sách thả xuống `Học kỳ` (dòng 18–21):
    ```html
    <select id="hoc-ky" name="hoc_ky">
      <option value="hk1">Học kỳ 1</option>
      <option value="hk2">Học kỳ 2</option>
    </select>
    ```
    Khi chọn `"Học kỳ 2"`, trình duyệt gửi giá trị trong thuộc tính `value` là `hk2` (`hoc_ky=hk2`), không gửi chuỗi chữ hiển thị `"Học kỳ 2"`.

## 3. Đánh giá phương thức của từng biểu mẫu

- **Biểu mẫu 1 (Tra điểm rèn luyện): Giữ `GET` (`method="get"`).**
  - *Lý do*: Đây là thao tác **tra cứu / đọc dữ liệu**, không tạo mới hay làm thay đổi dữ liệu trên máy chủ. Dữ liệu gửi đi ngắn và không nhạy cảm (`mssv`, `hoc_ky`). Dùng `GET` cho phép tải lại trang, lưu dấu trang (bookmark) hoặc chia sẻ địa chỉ kết quả tra cứu thuận tiện.
- **Biểu mẫu 2 (Xin giấy xác nhận sinh viên): Giữ `POST` (`method="post"`).**
  - *Lý do*: Đây là thao tác **gửi yêu cầu tạo/xử lý hồ sơ mới** làm thay đổi dữ liệu trên máy chủ và có chứa **thông tin cá nhân** (`ho_ten`, `muc_dich`, và `lop` sau khi bổ sung `name`). Dùng `POST` đưa dữ liệu vào thân yêu cầu thay vì gắn lên URL, tránh lộ thông tin trong lịch sử trình duyệt và tránh gửi lặp yêu cầu ngoài ý muốn khi tải lại trang.
- **Biểu mẫu 3 (Góp ý cho phòng công tác sinh viên): Đổi từ `GET` (`method="get"`) sang `POST` (`method="post"`).**
  - *Lý do*:
    1. **Bảo mật / tránh lộ dữ liệu cá nhân trong lịch sử trình duyệt**: Biểu mẫu thu thập thư điện tử (`email`) và nội dung góp ý (`noi_dung`). Khi dùng `GET`, toàn bộ thông tin này nằm trên thanh địa chỉ URL và bị lưu lại trong lịch sử trình duyệt cũng như nhật ký máy chủ — giải thích đúng sự cố trong bối cảnh (*"có bạn kêu thư điện tử của mình nằm trong lịch sử máy tính ở thư viện"*).
    2. **Phù hợp bản chất hành động và độ dài nội dung**: Gửi góp ý là hành động gửi/tạo dữ liệu mới tới máy chủ (không phải tra cứu), đồng thời `<textarea>` (`maxlength="300"`) có thể chứa nội dung dài khiến URL dài và dễ vướng giới hạn độ dài URL khi mã hóa tiếng Việt có dấu. Đổi sang `POST` sẽ chuyển dữ liệu vào thân yêu cầu, khắc phục vấn đề lộ thư điện tử trên máy tính dùng chung.

## 4. Kết quả tự kiểm trên trình duyệt (Biểu mẫu 1 và 3)

- **Biểu mẫu 1 (Tra điểm rèn luyện)** — phần sau dấu `?` trên thanh địa chỉ:
  ```text
  mssv=SV240117&hoc_ky=hk2
  ```
- **Biểu mẫu 3 (Góp ý cho phòng công tác sinh viên)** — phần sau dấu `?` trên thanh địa chỉ:
  ```text
  email=khue%40example.com&noi_dung=Ph%C3%B2ng+ch%E1%BB%9D+thi%E1%BA%BFu+gh%E1%BA%BF
  ```
  *(Khi trình duyệt đóng gói theo chuẩn `application/x-www-form-urlencoded`, `@` được mã hóa thành `%40`, khoảng trắng thành `+`, và các chữ tiếng Việt có dấu được mã hóa UTF-8 dạng `%...`, khớp hoàn toàn với dự đoán ở mục 1.)*
