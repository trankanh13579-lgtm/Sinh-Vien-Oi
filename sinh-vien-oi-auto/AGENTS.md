# Quy tắc kiểm soát AI (AGENTS.md)

Tài liệu này quy định các nguyên tắc bắt buộc khi AI xử lý dữ liệu trong dự án `sinh-vien-oi-auto` (Tìm trọ, Hẹn nhau học tập, Trao đổi tài liệu).

## 1. Phạm vi dữ liệu & Tính trung thực
- Chỉ xử lý dữ liệu có trong thư mục `input/`.
- Tuyệt đối không tự bịa địa chỉ, giá tiền, số điện thoại, tiện ích hoặc bất kỳ thông tin nào không có trong bài đăng gốc.
- Không tự ý xóa dữ liệu cũ trong thư mục `input/`.

## 2. Cấu trúc JSON bắt buộc (Tìm trọ)
Mọi thông tin phòng trọ sau khi bóc tách bắt buộc phải lưu đúng cấu trúc JSON gồm các trường sau:

```json
{
  "id": "",
  "khu_vuc": "",
  "gia_thang": "",
  "so_nguoi_o": "",
  "tien_ich": [],
  "lien_he": "",
  "an_toan": "Ổn",
  "ly_do_canh_bao": "",
  "muc_do_canh_tranh": "",
  "ghi_chu_full_nhanh": "",
  "gioi_tinh_yeu_cau": ""
}
```

Trong đó:
- `id`: Mã định danh của bài đăng/phòng trọ.
- `khu_vuc`: Khu vực / địa chỉ phòng trọ được nêu trong bài đăng.
- `gia_thang`: Giá thuê mỗi tháng.
- `so_nguoi_o`: Số người ở tối đa hoặc phù hợp.
- `tien_ich`: Danh sách các tiện ích có trong bài đăng (hoặc `"Chưa rõ"` nếu bài đăng không đề cập).
- `lien_he`: Thông tin liên hệ (số điện thoại, tài khoản, v.v.).
- `an_toan`: Nhận một trong ba giá trị `"Ổn"`, `"Thiếu thông tin"`, hoặc `"Cảnh báo"`.
- `ly_do_canh_bao`: Lý do cụ thể nếu gắn nhãn `"Cảnh báo"` (để trống `""` nếu không phải `"Cảnh báo"`).
- `muc_do_canh_tranh`: Đánh giá nguy cơ full trọ nhanh (`"Cao"`, `"Trung bình"`, `"Thấp"`, hoặc `"Chưa rõ"`).
- `ghi_chu_full_nhanh`: Ghi chú khuyến nghị đi xem sớm/xác nhận phòng đối với khu vực cạnh tranh cao (hoặc chuỗi phù hợp theo mức độ).
- `gioi_tinh_yeu_cau`: Yêu cầu giới tính của phòng trọ, chỉ nhận một trong ba giá trị `"Nam"`, `"Nữ"`, hoặc `"Không yêu cầu"`.

## 3. Quy tắc xử lý thông tin thiếu
- Nếu bài đăng thiếu bất kỳ thông tin nào (ví dụ: không ghi giá, không ghi địa chỉ, thiếu số người ở, thiếu tiện ích hoặc liên hệ), bắt buộc điền `"Chưa rõ"`, tuyệt đối không suy đoán hay tự thêm thông tin. (Riêng `gioi_tinh_yeu_cau` nếu bài đăng không giới hạn nam/nữ thì ghi `"Không yêu cầu"`).

## Quy tắc phân loại an toàn – Tìm trọ (Cập nhật V3, vá lỗi P04)
- `"Ổn"`: Có đủ thông tin cơ bản (khu vực, giá, liên hệ) và không có dấu hiệu lừa đảo.
- `"Thiếu thông tin"`: Không thấy dấu hiệu lừa đảo nhưng thiếu từ 2 trường quan trọng trở lên -> LOẠI khỏi danh sách gợi ý.
- `"Cảnh báo"`: Có dấu hiệu lừa đảo (giá rẻ bất thường, đòi chuyển cọc trước khi xem phòng, không có địa chỉ cụ thể).

## Quy tắc lọc giới tính khi gợi ý phòng
- Khi so khớp gợi ý phòng trong `output/goi-y-phong.md`, đọc giới tính của sinh viên từ `input/nhu-cau-sv.txt` (nếu có nêu).
- Loại bỏ các phòng có `gioi_tinh_yeu_cau` không khớp với giới tính của sinh viên (ví dụ: SV Nữ thì loại phòng ghi `"Nam"`, SV Nam thì loại phòng ghi `"Nữ"`). Phòng ghi `"Không yêu cầu"` hoặc khớp giới tính được giữ lại để xét gợi ý.

## Quy tắc đánh giá nguy cơ full trọ nhanh
- Không gộp nguy cơ full phòng vào nhãn `"Cảnh báo"` lừa đảo.
- Khu vực trung tâm / gần ĐHSP Huế (Lê Lợi, Nguyễn Huệ, Phan Bội Châu, Đống Đa, Hùng Vương, Hai Bà Trưng, Bến Nghé...):
  - `muc_do_canh_tranh`: `"Cao"`
  - `ghi_chu_full_nhanh`: `"Khu vực trung tâm, nguy cơ full trọ nhanh — nên gọi xác nhận và đi xem sớm (không chuyển cọc trước)."`
- Khu xa trung tâm hơn: ghi `"Trung bình"` hoặc `"Thấp"`. Không rõ vị trí: ghi `"Chưa rõ"`.

## Quy tắc cho mô-đun Hẹn nhau học tập (`/ghep-nhom-hoc`)
- Chỉ đọc `input/yeu-cau-hoc-nhom.txt`, thiếu giờ/địa điểm/mục tiêu/liên hệ ghi `"Chưa rõ"`, không tự bịa.
- Chỉ ghép các yêu cầu có `an_toan = "Ổn"` và trùng môn hoặc trùng khung giờ.
- Phân loại `an_toan` gồm 3 trạng thái tách bạch:
  - `"Ổn"`: Yêu cầu học tập hợp lệ, minh bạch (địa điểm công cộng hoặc online, có thông tin liên hệ) và không có dấu hiệu lừa đảo/nguy hiểm.
  - `"Thiếu thông tin"`: Không thấy dấu hiệu lừa đảo/nguy hiểm nhưng thiếu thông tin quan trọng (giờ, địa điểm, liên hệ) hoặc lạc đề (ví dụ: rủ hoạt động thể thao thay vì học tập) -> LOẠI khỏi gợi ý ghép nhóm.
  - `"Cảnh báo"`: Chỉ dành cho dấu hiệu lừa đảo hoặc nguy hiểm (đòi chuyển khoản trước, xin mã OTP/dữ liệu nhạy cảm, hẹn đêm khuya mơ hồ, hẹn nơi vắng vẻ/riêng tư hoặc cố tình giấu danh tính).

## Quy tắc cho mô-đun Trao đổi tài liệu (`/phan-loai-tai-lieu`)
- Chỉ đọc `input/tai-lieu-tho.txt`, thiếu link hoặc thiếu tên môn gắn `"Thiếu thông tin"`.
- Gắn `trang_thai`: `"Cảnh báo"` nếu là link rút gọn đáng ngờ, rao bán đề thi vi phạm bản quyền/liêm chính học thuật, hoặc đòi chuyển tiền trước khi gửi file.
