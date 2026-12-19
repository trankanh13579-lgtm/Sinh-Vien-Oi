# Gợi ý phòng trọ phù hợp (V3 - 11 trường)

**Nhu cầu từ `input/nhu-cau-sv.txt`:**
> Em là SV năm nhất ĐHSP Huế, cần tìm phòng trọ tự chủ gần trường. Ngân sách tối đa 1,5-2triệu/tháng, ở 1-2 người, ưu tiên có nhà vệ sinh riêng, chỗ nấu ăn, wifi, giờ giấc tự do, có chỗ để xe, an ninh tốt và KHÔNG NGẬP LỤT. Em là Nữ.

- **Giới tính sinh viên đọc từ `input/nhu-cau-sv.txt`:** `Nữ` -> **Loại bỏ** các phòng có `gioi_tinh_yeu_cau = "Nam"`; giữ lại các phòng `"Nữ"` và `"Không yêu cầu"` để xét duyệt.
- Chỉ xét các phòng có `an_toan = "Ổn"` (loại bỏ cả `"Cảnh báo"` lẫn `"Thiếu thông tin"`), dưới đây là **3 phòng phù hợp nhất**:

| Hạng | ID | Khu vực | Giá/tháng | Số người ở | Giới tính yêu cầu | Tiện ích nổi bật | Liên hệ | Mức độ cạnh tranh | Ghi chú full nhanh | Mức độ phù hợp & Lưu ý |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `P01` | 18/87 Nguyễn Huệ | 2 triệu / tháng | Tối đa 1-2 bạn | Không yêu cầu | Điều hòa, máy nước nóng lạnh, wifi, giờ giấc tự do, để xe trong sân, ban công | Cô Nhung: 0935567229 | Cao | Khu vực trung tâm, nguy cơ full trọ nhanh — nên gọi xác nhận và đi xem sớm (không chuyển cọc trước). | Gần ĐHSP Huế nhất, khớp giới tính (`Không yêu cầu`), đúng ngân sách tối đa 2 triệu, 1-2 người, có wifi, giờ tự do, để xe. *Cần hỏi thêm: WC riêng, chỗ nấu ăn, tình trạng ngập lụt.* |
| 2 | `P06` | Kiệt 202 Phạm Văn Đồng (Đường Diệu Quang) | 1 triệu 1/tháng | Chưa rõ | Không yêu cầu | Vệ sinh trong, tủ bếp (bếp điện), trọ tự quản, an ninh tốt, camera, để xe, wifi miễn phí | 0936 92 58 92 (Chị Nhi) | Trung bình | Khu vực ngoài lõi trung tâm, mức độ cạnh tranh trung bình — nên liên hệ xem phòng trực tiếp. | Khớp giới tính (`Không yêu cầu`), giá tốt (1,1tr), đáp ứng nhiều tiêu chí (tự quản, WC riêng, chỗ nấu ăn, wifi, để xe, an ninh). *Lưu ý: xa ĐHSP Huế hơn trục Nguyễn Huệ; cần hỏi số người ở tối đa và tình trạng ngập lụt.* |
| 3 | `P04` | Đường Bùi Xuân Phái (gần làng đại học) | 1tr5/ 1 tháng/ 1 người | Ở ghép (đã có 1 bạn) | Không yêu cầu | Không ngập lụt, không chung chủ, giờ giấc thoải mái, bếp nấu, tủ lạnh, nóng lạnh, để xe rộng | 0396878277 | Trung bình | Khu vực gần làng đại học (xa trung tâm hơn), mức độ cạnh tranh trung bình — nên gọi xác nhận và xem phòng trực tiếp. | Khớp giới tính (`Không yêu cầu`), đúng ngân sách 1,5tr, tự chủ, có bếp nấu, để xe và **không ngập lụt**. *Lưu ý: ở ghép (1 bạn đã có), xa ĐHSP Huế hơn; cần hỏi thêm về wifi và WC riêng.* |

## Tóm tắt các bài đăng khác không được đưa vào gợi ý
- **Loại do không khớp giới tính (`Nữ`):**
  - `P13` (Đường Nguyễn Trường Tộ, `gioi_tinh_yeu_cau = "Nam"` — đồng thời thuộc nhóm `"Thiếu thông tin"`).
- **Nhóm `"Ổn"` & khớp giới tính (`Không yêu cầu`) nhưng vượt ngân sách (tối đa 1,5–2 triệu/tháng):**
  - `P03` (30D/56 Hải Triều, An Cựu): 3 triệu 2/tháng.
  - `P10` (143 Phan Bội Châu): 4 triệu 5/tháng.
- **Nhóm `"Thiếu thông tin"` (bị loại theo quy tắc V3 dù có bài khớp giới tính `Nữ`):**
  - `P05` (`Nữ` — thiếu liên hệ), `P11` (`Nữ` — thiếu giá, số người ở, ngoài ra ở chung chủ), `P02` (`Không yêu cầu`), `P09` (`Không yêu cầu`), `P12` (`Không yêu cầu`), `P15` (`Không yêu cầu`).
- **Nhóm `"Cảnh báo"` (bị loại để đảm bảo an toàn):**
  - `P07`, `P08`, `P14` (xem chi tiết tại `output/canh-bao-luadao.md`).
