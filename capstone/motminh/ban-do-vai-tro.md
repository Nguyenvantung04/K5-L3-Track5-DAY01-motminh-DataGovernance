# Bản đồ vai trò · CaseCo

Dùng **Bảng doanh thu theo kênh** và **Bảng dữ liệu chuyến đi** trong [Hồ sơ CaseCo](../../docs/handouts/01-ho-so-caseco.md).

| | Bảng doanh thu theo kênh | Bảng dữ liệu chuyến đi |
|---|---|---|
| Owner (một chức danh) | Trưởng khối Tài chính | Trưởng khối Vận hành |
| Steward | Trưởng nhóm Phân tích kinh doanh | Trưởng nhóm Phân tích dữ liệu Vận hành |
| Custodian | Trưởng nhóm Data Engineering | Trưởng nhóm Data Engineering |
| Consumer | Ban điều hành, Giám đốc Marketing | Trưởng khối Vận hành, Trưởng nhóm Phân tích kinh doanh |
| Thuật ngữ Luật Dữ liệu tương ứng (chủ sở hữu, chủ quản; xem [trích luật 60/2024](../../docs/handouts/08-trich-luat-du-lieu-60-2024.md)) | **Chủ sở hữu dữ liệu** (Đ.3 k.14): Công ty CaseCo (ủy quyền nội bộ cho Trưởng khối Tài chính). **Chủ quản dữ liệu** (Đ.3 k.13): Data Engineering (vận hành, khai thác theo yêu cầu chủ sở hữu). *(Data steward: Luật 60/2024 không có vai trò tương ứng).* | **Chủ sở hữu dữ liệu** (Đ.3 k.14): Công ty CaseCo (ủy quyền nội bộ cho Trưởng khối Vận hành). **Chủ quản dữ liệu** (Đ.3 k.13): Data Engineering (lưu trữ, vận hành theo yêu cầu chủ sở hữu). **Chủ thể dữ liệu** (Đ.3 k.12): Hành khách (không phải vai trò quản trị). |
| Vai trò theo Luật 91/2025, nếu là dữ liệu cá nhân (xem [trích luật 91/2025](../../docs/handouts/09-trich-luat-bao-ve-du-lieu-ca-nhan-91-2025.md)) | Không áp dụng trực tiếp vì bảng chỉ chứa số liệu tổng hợp doanh thu theo kênh, không xác định con người cụ thể (Đ.2 k.1). | CaseCo là **Bên kiểm soát và xử lý dữ liệu cá nhân** (Đ.2 k.9) đối với tên, SĐT, điểm đón/trả (dữ liệu vị trí Đ.31). Hành khách là **Chủ thể dữ liệu cá nhân** (Đ.2 k.5). Đối tác bảo hiểm (nếu được cấp) là **Bên thứ ba** (Đ.2 k.10), cần sự đồng ý (Đ.9, Đ.15 k.2b) hoặc khử nhận dạng (Đ.2 k.1). |
| Dữ liệu này của ai? | Thuộc sở hữu của CaseCo; Trưởng khối Tài chính đại diện làm Owner quyết định định nghĩa và quyền sử dụng. | Dữ liệu cá nhân thuộc về hành khách (chủ thể dữ liệu); quyền sở hữu và trách nhiệm quản trị tập dữ liệu thuộc CaseCo (do Trưởng khối Vận hành đại diện). |
| Ai được dùng, vào mục đích gì? | Ban điều hành và Marketing được dùng qua dashboard để theo dõi hiệu quả kênh và phân bổ ngân sách marketing; không dùng sai mục đích hoặc phát tán ra ngoài. | Khối Vận hành và nhóm Phân tích kinh doanh dùng nội bộ để điều phối, tính giá và kiểm tra chất lượng dịch vụ; đối tác bảo hiểm chưa được dùng nếu chưa qua phê duyệt và khử nhận dạng/có đồng ý. |
| Thế nào là đúng? | Tổng doanh thu theo kênh trên dashboard khớp với sổ cái kế toán (sai lệch ≤ 0,5%), không thiếu giao dịch đối tác ví và phản ánh đúng hoàn/hủy trong ngày. | Mỗi chuyến kết thúc có đủ mã chuyến, điểm đón/trả hợp lệ, giá cước ≥ 0, SĐT đúng định dạng, không trùng lặp bản ghi và được bảo vệ truy cập. |
| Hỏng thì ai sửa, ai ký? | Trưởng nhóm Data Engineering sửa lỗi nạp/ETL; Trưởng nhóm Phân tích kinh doanh kiểm tra công thức tổng hợp; Trưởng khối Tài chính (Owner) ký xác nhận trước khi phát hành lại dashboard. | Trưởng đội Ứng dụng đặt xe sửa lỗi ghi nhận từ app; Trưởng nhóm Data Engineering sửa lỗi lưu kho; Trưởng khối Vận hành (Owner) ký xác nhận khôi phục và cấp lại quyền đọc. |
| Câu nào nhóm chưa trả lời được? | Khi dashboard và sổ cái lệch nhau (như vụ giảm 18%), ngưỡng lệch bao nhiêu thì buộc phải treo cảnh báo dừng dùng dashboard và ai có quyền ký lệnh dừng? | Với yêu cầu xin dữ liệu chuyến đi từ đối tác bảo hiểm, ai là người ký quyết định chấp thuận/từ chối và quy trình khử nhận dạng (tên, SĐT, tọa độ) được kiểm định thế nào trước khi gửi? |

## Tự kiểm trước khi nộp

- [x] Không ô owner nào ghi tên một phòng ban.
- [x] Data Engineering không là owner của bảng nào.
- [x] Bảng chuyến đi có ghi vai trò theo Luật 91/2025.
- [x] Hành khách (chủ thể dữ liệu) không bị ghi là một vai trò quản trị.
- [x] Dòng cuối có ít nhất một câu: câu chưa trả lời được là chỗ cần governance.
