# Lab 7: ghi chép của nhóm

**Nhóm:** Kẻ Cắp Mặt Trăng   **Thành viên có mặt:** Cần đối chiếu danh sách dự buổi trong TEAM.md.

## Ba câu hỏi
1. S1A_APP là nguồn khó chốt nhất: 900 hồ sơ có nhãn của nhân viên CaseCo và tương quan điểm test với nhãn +0,42, nhưng điều khoản “cải thiện dịch vụ” không có đồng ý riêng cho huấn luyện. Vì vậy quyết định hiện tại là loại; chỉ xem lại nếu có căn cứ mới được Pháp chế xác nhận.
2. Trong 977 hồ sơ sau lọc, tỷ số tỷ lệ duyệt theo vùng chỉ 0,66: tỉnh lân cận được duyệt 38%, hai vùng còn lại khoảng 57%, dù điểm test trung bình chỉ khác khoảng 0,6 điểm. Số này khiến nhóm giữ `khu_vuc` riêng để kiểm định và chưa chấp nhận đưa tập vào huấn luyện cho quyết định thật.
3. Bỏ `gioi_tinh` khỏi đầu vào không xóa thiên lệch trong nhãn hoặc biến đại diện. `nam_kinh_nghiem` trống ở 25% hồ sơ nữ so với 3% hồ sơ nam (Cramér's V của trạng thái thiếu với giới tính = 0,30); tỷ lệ duyệt lịch sử của nữ là 48% so với 54% của nam. Vẫn phải giữ giới tính ở kho kiểm định tách biệt.
4. DriverFast A10 được xếp THAP theo phạm vi Danh mục QĐ 33/2026 và NĐ 142 trong bài lab, nhưng tác động nội bộ CAO vì ảnh hưởng cơ hội việc làm. Phải đọc kỹ mục VI.5 về chấm điểm hồ sơ: mục này giới hạn ở quản lý nhà nước và dịch vụ công thuộc Bộ Xây dựng, không phải tuyển dụng tài xế của CaseCo.

## Câu hỏi nhóm mang sang Ngày 8
- Bằng chứng tối thiểu để thảo luận việc bổ sung tuyển dụng gồm quy mô ứng viên chịu tác động, tỷ lệ sai hoặc chênh lệch theo nhóm trên đầu ra mô hình, số khiếu nại, tỷ lệ quyết định bị nhân viên sửa và thiệt hại thực tế. Hiện nhóm mới có 977 hồ sơ lịch sử với tỷ số duyệt theo tuổi 0,77 và theo vùng 0,66; chưa có dữ liệu đầu ra hay nhật ký nhân viên đảo quyết định. Cần kiểm tra quyền can thiệp thực tế trước khi khẳng định có giám sát của con người.
