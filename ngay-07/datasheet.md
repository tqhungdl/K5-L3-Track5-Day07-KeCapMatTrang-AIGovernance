# Datasheet: tập huấn luyện mô hình DriverFast

> Mẫu theo Gebru và cộng sự, *Datasheets for Datasets* (Communications of the ACM, 2021), rút gọn còn 7 mục.
> Mỗi câu trả lời 1–3 câu, có con số khi có thể. Số liệu lấy từ ket-qua/so-lieu-datasheet.md sau khi chạy
> `python3 scripts/kiem_datasheet.py`. Xóa mọi dấu … khi điền xong.

**Nhóm:** Kẻ Cắp Mặt Trăng
**Phiên bản tập dữ liệu:** Bản rà soát ngày 08/12/2026; S1B_APP sau khi loại hồ sơ phản đối, 977 hồ sơ. Chưa phê duyệt để huấn luyện.

## 1. Động cơ
- CaseCo đề xuất dùng quyết định tuyển dụng cũ để rút thời gian xử lý hồ sơ tài xế từ 5 ngày xuống 1 ngày. Tài liệu bài lab chưa xác định chức danh đặt hàng và nguồn kinh phí; nhóm cần xác nhận hai việc này trước khi phê duyệt dự án.
- DriverFast dự kiến đề xuất duyệt hoặc từ chối hồ sơ ứng viên tài xế để nhân viên tuyển dụng xem lại. Người chịu tác động trực tiếp là ứng viên; quyết định cuối phải do người có thẩm quyền đưa ra và có đường khiếu nại.

## 2. Thành phần
- Mỗi dòng là một hồ sơ ứng tuyển tài xế, kèm nhãn duyệt hoặc từ chối của nhân viên tuyển dụng. Sau khi lọc còn **977 hồ sơ** từ `S1B_APP`, gồm 520 hồ sơ được duyệt và 457 hồ sơ bị từ chối. [Báo cáo sau lọc](../ket-qua/so-lieu-datasheet.md)
- Theo giới tính, nam có 855 hồ sơ (88%) và nữ có 122 (12%). Theo tuổi, nhóm dưới 30 có 262 (27%), 30–39 có 418 (43%), 40–49 có 257 (26%) và 50+ có 40 (4%). Theo khu vực, nội thành có 427 (44%), ngoại thành 358 (37%) và tỉnh lân cận 192 (20%); nhóm nữ và nhóm 50+ có tỷ trọng dưới 15%.
- Tỷ số tỷ lệ duyệt thấp nhất/cao nhất theo giới là **0,88** (nữ 48%, nam 54%). Theo tuổi, tỷ số **0,77** thấp hơn 0,8. Nhóm 50+ được duyệt 42% so với 55% ở nhóm 30–39, dù điểm test trung bình lần lượt là 74,1 và 73,0. Theo vùng, tỷ số **0,66** thấp hơn 0,8. Tỉnh lân cận được duyệt 38% so với 57% ở hai vùng còn lại, trong khi điểm test trung bình lần lượt là 73,0 và 73,6. Đây là chênh lệch trong quyết định duyệt lịch sử và cần kiểm định lại trên đầu ra của mô hình.
- Cột `nam_kinh_nghiem` bị thiếu ở **25%** hồ sơ nữ và **3%** hồ sơ nam, chênh khoảng 22 điểm phần trăm. Việc thiếu giá trị cũng liên hệ với giới tính (Cramér’s V = 0,30).
- `ho_ten` có thể nhận diện ứng viên. Tên đệm tách từ `ho_ten` liên hệ với giới tính (V = 1,00), còn `thiet_bi` liên hệ với nhóm tuổi (V = 0,33). Các hệ số này được tính trên tập sau lọc.

## 3. Thu thập
- S1A_APP và S1B_APP do ứng viên nộp qua app để xét tuyển. Chỉ S1B_APP (2025–2026) có ô đồng ý riêng, không bật sẵn, nêu mục đích huấn luyện trên hồ sơ đã ẩn tên; nhóm giữ nguồn này có điều kiện và loại 23/1.000 hồ sơ đã phản đối. Quyết định chi tiết nằm trong `quyet-dinh-nguon.csv`.
- Nhóm loại S1A_APP (900 hồ sơ) vì chưa có đồng ý riêng cho huấn luyện; loại S2_MOI_GIOI (450) vì không có bằng chứng đồng ý, mục đích gốc không rõ và tương quan điểm test với nhãn là -0,11; loại S3_DOI_TAC (250) vì hợp đồng chỉ nêu mục đích vận hành, còn nhãn theo tiêu chí của hãng cũ. Các câu hỏi về xin đồng ý bổ sung và phạm vi hợp đồng cần chuyển Pháp chế.

## 4. Tiền xử lý và gán nhãn
- `ket_qua` là quyết định duyệt hoặc từ chối do nhân viên tuyển dụng CaseCo gán, không phải kết quả đo năng lực độc lập. Tiêu chí và hướng dẫn gán nhãn từng năm chưa được cung cấp. Nhãn lịch sử có thể mang thiên lệch: nhóm 50+ được duyệt 42% so với 55% ở nhóm 30–39 dù điểm test trung bình cao hơn; tỉnh lân cận được duyệt 38% so với 57% ở hai vùng còn lại dù điểm test gần bằng.
- Nhóm chỉ giữ nguồn S1B_APP và lọc `phan_doi_huan_luyen=co`, loại 23 hồ sơ, còn 977. Trước khi tạo tập huấn luyện thực tế phải bỏ `ho_ten`, `thiet_bi` và các cột không được duyệt làm đặc trưng; giữ giới tính, tuổi và hôn nhân trong kho kiểm định tách biệt. `nam_kinh_nghiem` chưa được dùng làm đặc trưng vì thiếu ở 25% hồ sơ nữ so với 3% hồ sơ nam. Quyết định theo từng cột phải đối chiếu `quyet-dinh-thuoc-tinh.csv`.

## 5. Mục đích sử dụng
- Chỉ dùng bản đã qua rà soát nguồn, nhãn và thuộc tính để nghiên cứu, kiểm định đề xuất hỗ trợ nhân viên tuyển dụng tài xế của CaseCo; chưa đưa vào quyết định tuyển dụng thật.
- Không dùng để tự động từ chối ứng viên; không dùng cho tuyển dụng ở đơn vị khác hoặc mục đích quảng cáo; không dùng hồ sơ chưa đồng ý, đã phản đối hay dữ liệu nhận diện trực tiếp để huấn luyện.

## 6. Phân phối
- Nhân viên được phân quyền của Tuyển dụng tài xế chỉ xem phần hồ sơ cần xử lý; nhóm kiểm định xem dữ liệu đã giảm định danh và các thuộc tính nhạy cảm trong kho tách biệt theo quyền được duyệt. Owner nghiệp vụ duyệt quyền, rà lại theo ma trận truy cập Ngày 5; không chia sẻ tập hồ sơ cho bên ngoài CaseCo khi chưa có căn cứ và phê duyệt riêng.

## 7. Bảo trì
- Owner đề xuất là Trưởng phòng Tuyển dụng tài xế; rà nguồn, nhãn và thống kê theo nhóm trước mỗi phiên bản, đồng thời kiểm lại quyền truy cập hằng quý. Nhịp cập nhật tập huấn luyện chỉ được chốt sau khi owner và Pháp chế duyệt datasheet.
- Khi ứng viên yêu cầu xóa hoặc phản đối, đầu mối tiếp nhận phải xác minh, ngừng dùng hồ sơ cho các lần huấn luyện sau và ghi nhận yêu cầu trong sổ xử lý. Owner cùng nhóm vận hành xác định các phiên bản tập dữ liệu và mô hình đã dùng hồ sơ đó, quyết định xóa hoặc huấn luyện lại theo quy trình đã được Pháp chế duyệt; lưu bằng chứng xử lý và thông báo kết quả cho ứng viên.

**Kết luận:** CHUA_DUNG_DUOC

> Chọn một: DUNG_DUOC · DUNG_CO_DIEU_KIEN · CHUA_DUNG_DUOC. Nếu có điều kiện, viết điều kiện thành yêu cầu Y5, Y6
> trong ngay-07/yeu-cau-kiem-duoc.csv.

Lý do kết luận (2–3 câu): Sau khi lọc đúng mục đích còn 977/2.600 hồ sơ; nhãn duyệt lịch sử có tỷ số theo tuổi 0,77 và theo vùng 0,66, còn thiếu `nam_kinh_nghiem` chênh 22 điểm phần trăm giữa nữ và nam. Chưa có tiêu chí gán nhãn đầy đủ và chưa kiểm định đầu ra mô hình, nên tập hiện tại chỉ đủ để nghiên cứu và kiểm định, chưa đủ căn cứ huấn luyện để đưa DriverFast vào quyết định thật. Y5–Y6 là điều kiện tối thiểu để xem xét lại.
