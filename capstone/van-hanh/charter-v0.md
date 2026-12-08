# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–6 từ fork Ngày 6, kể cả phần sửa theo phản hồi Checkpoint 1. Ngày 7 điền mục "Quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Danh mục hiện ghi 11 cách dùng hệ thống AI, trong đó 6 cách dùng có tác động nội bộ CAO; bốn công cụ shadow được nhận diện từ khảo sát. Ưu tiên xử lý DriverFast A10 vì dữ liệu lịch sử có tỷ số duyệt theo vùng 0,66 và theo tuổi 0,77, đồng thời dừng ngay việc đưa dữ liệu cá nhân hoặc bí mật kết nối vào A11, A12 cho đến khi có kiểm soát. Mức rủi ro theo luật được ghi riêng trong danh mục, không thay cho mức tác động nội bộ.

- Dùng catalog và lineage ở DU_LIEU và XAY_DUNG. Áp dụng quy tắc chất lượng, phân loại trường và đối chiếu yêu cầu của chủ thể ở DU_LIEU. Kiểm soát truy cập ở DU_LIEU và TRIEN_KHAI, đánh giá cơ sở pháp lý ở DINH_HINH và DU_LIEU, thực hiện DPIA ở DINH_HINH. Khi ngừng dùng, áp dụng lịch lưu giữ và lưu bằng chứng xóa ở THU_HOI. Xem [bảng vòng đời](../../ngay-07/vong-doi.csv).
- Bổ sung kiểm định công bằng, độ đúng và khả năng can thiệp của người trước mỗi phiên bản ở KIEM_DINH; khi triển khai thì theo dõi chênh lệch theo nhóm, dữ liệu trôi dạt, khiếu nại và quyết định bị đảo ở GIAM_SAT. Owner dừng dùng và chuyển sang xét thủ công khi vượt ngưỡng trong sổ rủi ro.
- Mọi tập dữ liệu dùng huấn luyện phải có datasheet ghi nguồn, mục đích đồng ý, lọc phản đối, nhãn, thành phần theo nhóm, đặc trưng, phạm vi dùng và bảo trì. Trưởng phòng Tuyển dụng tài xế là owner của tập DriverFast; Pháp chế duyệt phạm vi sử dụng trước khi cấp dữ liệu cho từng phiên bản. Datasheet hiện kết luận CHUA_DUNG_DUOC nên chưa phát hành mô hình trên tập này.
- Giới tính, tuổi, tình trạng hôn nhân và khu vực được giữ ở kho kiểm định tách biệt, không làm đặc trưng tuyển chọn. Tên và thiết bị bị loại; `nam_kinh_nghiem` tạm loại vì mức thiếu chênh 22 điểm phần trăm giữa nữ và nam. Chi tiết ở `ngay-07/quyet-dinh-thuoc-tinh.csv`.
- Trưởng phòng Tuyển dụng tài xế chịu trách nhiệm kiểm [Y1–Y6](../../ngay-07/yeu-cau-kiem-duoc.csv). Trước mỗi phiên bản, Y1 yêu cầu tỷ số đề xuất duyệt theo giới đạt ít nhất 0,8 và Y3 yêu cầu chuyển 100% ca kiểm thử thiếu điểm hoặc có điểm ngoài phạm vi sang xét thủ công. Với mỗi quyết định, Y2 yêu cầu 100% thông báo từ chối có lý do đã xác nhận và hướng dẫn xem lại, còn Y4 yêu cầu 100% quyết định có phê duyệt của nhân viên trước khi gửi. Y5–Y6 yêu cầu tỷ số đề xuất duyệt theo tuổi và khu vực ít nhất 0,8, cùng ngưỡng 0 hồ sơ ngoài nguồn đã duyệt, 0 hồ sơ đã phản đối và 0 cột nhận diện trực tiếp trong tập huấn luyện.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

### Theo dõi và xử lý rủi ro AI

Theo dõi các mục trong [sổ rủi ro AI](../../ngay-07/risk-register.csv). Với rủi ro có điểm từ 15 trở lên, owner nghiệp vụ phải có bằng chứng kiểm soát trước khi cho hệ thống chạy. Các ngưỡng vận hành dưới đây được đề xuất để nhóm chốt trước khi áp dụng.

| Rủi ro | Chỉ số, nhịp kiểm và ngưỡng | Người xử lý và hành động |
|---|---|---|
| R01 · DriverFast dùng hồ sơ ngoài phạm vi huấn luyện | Trước mỗi lần huấn luyện, kiểm số hồ sơ ngoài nguồn đã duyệt và số hồ sơ đã phản đối. Ngưỡng cho mỗi loại là 0. | Trưởng phòng Tuyển dụng tài xế dừng huấn luyện nếu phát hiện hồ sơ vi phạm, lọc lại và chuyển bằng chứng cho Pháp chế duyệt trước khi chạy lại. |
| R02 · Dữ liệu cá nhân đưa vào ChatMau | Hằng tháng, rà số lượt đưa dữ liệu cá nhân vào công cụ. Ngưỡng là 0. | Trưởng phòng Marketing dừng việc đưa dữ liệu cá nhân vào công cụ, báo đầu mối bảo vệ dữ liệu cá nhân để xác định phạm vi và theo dõi việc chuyển sang công cụ được duyệt. |
| R03 · Giữ nhầm tiền cuốc xe | Trước khi giữ tiền, kiểm 100% đề xuất đã được duyệt thủ công. Hằng tuần, rà tỷ lệ giữ nhầm trên số cuốc đã tạm giữ và có kết luận. Kích hoạt nếu thiếu duyệt hoặc tỷ lệ vượt 5%. | Trưởng phòng Quản lý rủi ro dừng giữ tiền theo điểm mô hình, xử lý khoản giữ sai trong 1 ngày làm việc kể từ khi xác nhận và kiểm lại trước khi bật lại. |
| R04 · Chênh lệch đề xuất duyệt theo vùng | Trước mỗi phiên bản và hằng tháng khi triển khai, đo tỷ số tỷ lệ đề xuất duyệt thấp nhất/cao nhất theo vùng. Kích hoạt nếu dưới 0,8. | Trưởng phòng Tuyển dụng tài xế chặn phát hành hoặc tạm dừng dùng đề xuất, chuyển hồ sơ sang xét thủ công và kiểm định lại sau khi rà nhãn. |
| R05 · ETA dự báo quá ngắn | Hằng tuần đo tỷ lệ chuyến trong mỗi khu vực và khung giờ bị dự báo ngắn hơn thực tế trên 5 phút; kích hoạt khi tỷ lệ vượt 10%. | Trưởng phòng Vận hành vùng mở rộng khoảng chờ hiển thị và kiểm định lại trước khi khôi phục. |
| R06 · Lộ gợi ý điểm đến khi đổi tài khoản | Trước mỗi phiên bản, kiểm thử đăng xuất và đổi tài khoản; ngưỡng 0 gợi ý từ tài khoản trước còn xuất hiện. | Trưởng phòng Sản phẩm khách hàng chặn phát hành hoặc tắt gợi ý cá nhân hóa, sửa và kiểm thử lại. |
| R07 · Thiếu kinh nghiệm lệch theo giới | Trước mỗi phiên bản đo chênh lệch tỷ lệ thiếu theo giới; chỉ xem xét lại cột khi chênh không quá 5 điểm phần trăm và tỷ số đề xuất duyệt theo giới ít nhất 0,8. | Trưởng phòng Tuyển dụng tài xế tiếp tục loại cột khi chưa đạt và rà quy trình thu thập. |
| R08 · Lộ bí mật qua trợ lý lập trình | Rà hằng tuần nhật ký gửi ra ngoài; ngưỡng 0 chuỗi kết nối hoặc khóa. | Giám đốc Sản phẩm dừng công cụ chưa duyệt, giao bộ phận an toàn thông tin kiểm tra và thay bí mật có thể đã lộ. |

Khi vượt ngưỡng, owner ghi mã rủi ro, số đo và mẫu số, thời điểm phát hiện, phiên bản hoặc kỳ theo dõi, hạn xử lý và người nhận cảnh báo. Owner lưu kết quả kiểm lại cùng quyết định mở lại hoặc tiếp tục tạm dừng để nhóm rà ở kỳ sau.
