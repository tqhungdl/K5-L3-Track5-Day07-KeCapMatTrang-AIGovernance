# TEAM · Track 5 · Day 07

- **Tên nhóm**
- **Lớp**
- **Nhóm đọc chéo datasheet của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 7 và capstone vào cột Phân công.

| STT | Tên GitHub      | Họ và tên       | MSSV        | Phân công                                                                                                                                                                                      |
| --: | --------------- | --------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   1 | chesschillchill | Nguyễn Tiến Đạt | 2A202603752 | Rà 4 nguồn và tạo báo cáo sau lọc; phân loại khảo sát dòng 1–7; viết R01–R02; soạn phần kiểm soát dữ liệu và điều kiện sử dụng trong charter.                                                  |
|   2 | anhphongtrng    | Trần Nguyễn Anh Phong | 2A202603629 | Viết mục 2 datasheet từ báo cáo sau lọc; phân loại khảo sát dòng 8–14; viết R03–R04; soạn phần theo dõi và xử lý rủi ro trong charter.                                                         |
|   3 | tqhungdl        | Trần Quang Hưng | 2A202603767 | Rà 15 thuộc tính và biến đại diện; cập nhật các hệ thống shadow và chia phần rà phân loại danh mục với N4; viết R05–R06; soạn phần quản lý danh mục AI và phân công trách nhiệm trong charter. |
|   4 | SonVinUni       | Võ Sỹ Thái Sơn  | 2A202603623 | Ghép datasheet mục 1 và 3–7, chốt kết luận và Y5–Y6; viết R07–R08, rà danh mục AI, tổng hợp lab-7.md và mục Quản trị AI trong charter.                                                         |

## Vai trong ba chu trình và Lab 7

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to mô tả nguồn và sự cố, giữ giờ, đối chiếu khái niệm trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-07/lab-7.md`).

| Phần                            | Người gõ        | Người đọc       | Người chạy      | Rà chéo         |
| ------------------------------- | --------------- | --------------- | --------------- | --------------- |
| Chu trình 1 · vòng đời AI       | chesschillchill | anhphongtrng    | tqhungdl        | SonVinUni       |
| Chu trình 2 · rủi ro AI         | anhphongtrng    | tqhungdl        | SonVinUni       | chesschillchill |
| Chu trình 3 · yêu cầu kiểm được | tqhungdl        | SonVinUni       | chesschillchill | anhphongtrng    |
| Lab 7                           | SonVinUni       | chesschillchill | anhphongtrng    | tqhungdl        |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @anhphongtrng

- Việc đã làm: Viết mục 2 của datasheet DriverFast dựa trên 977 hồ sơ sau lọc, phân loại phản hồi khảo sát dòng 8–14, viết R03 về giữ nhầm tiền cuốc xe và R04 về chênh lệch đề xuất duyệt theo khu vực. Bổ sung nhịp kiểm, ngưỡng và cách xử lý rủi ro vào charter.
- Điều học được: Tỷ số duyệt theo khu vực là 0,66 trong nhãn lịch sử dù điểm test trung bình giữa các vùng khá gần nhau. Chênh lệch này là tín hiệu để rà lại cách gán nhãn và kiểm định tỷ lệ đề xuất duyệt theo vùng trước khi triển khai DriverFast.

### @tqhungdl

- Việc đã làm: Viết R05 và R06 trong sổ rủi ro, lần lượt về ETA dự báo thời gian chờ quá ngắn và nguy cơ lộ gợi ý điểm đến khi đổi tài khoản trên thiết bị dùng chung. Với mỗi rủi ro, mình ghi bằng chứng, người chịu trách nhiệm, ngưỡng và cách xử lý.
- Điều học được: Chỉ số cần đo đúng hậu quả cần ngăn. Với gợi ý điểm đến, tỷ lệ khách chọn gợi ý đo mức sử dụng, còn số lần gợi ý của tài khoản cũ xuất hiện sau khi đổi tài khoản mới kiểm được nguy cơ lộ lịch sử chuyến.

### @SonVinUni

- Việc đã làm: Tổng hợp datasheet từ quyết định nguồn và báo cáo sau lọc; viết Y5–Y6, R07–R08 và ghép ghi chép, danh mục, charter của nhóm.
- Điều học được: Bỏ giới tính khỏi đầu vào chưa loại được thiên lệch; dữ liệu thiếu và nhãn duyệt cũ vẫn có thể mang thông tin về giới và khu vực, nên phải giữ thuộc tính nhóm riêng để kiểm định.

### @chesschillchill

- Việc đã làm: Rà 4 nguồn dữ liệu và chốt quyết định nguồn: loại S1A, S2, S3, giữ S1B có điều kiện và lọc 23 hồ sơ đã phản đối, còn 977 hồ sơ. Chạy script để tạo báo cáo sau lọc cho nhóm. Phân loại khảo sát dòng 1–7 (2 shadow, 4 chính thức, 1 tranh luận). Viết R01 về hồ sơ không có căn cứ cho huấn luyện (1.623/2.600 hồ sơ) và R02 về dán dữ liệu khách vào ChatMau. Soạn phần kiểm soát dữ liệu và điều kiện sử dụng trong charter.
- Điều học được: Nhãn cần phải dựa trên căn cứ pháp lý; Tuân thủ càng chặt thì mất càng nhiều dữ liệu; Rủi ro lớn nhất có thể nằm ở các công cụ không được duyệt.
