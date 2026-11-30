# Báo cáo nhóm · Mổ xẻ một sự cố

Mỗi kết luận trỏ tới một chi tiết có ngày hoặc nguồn trong hồ sơ. Chấm theo [`Rubric.md`](../../Rubric.md).

- **Nhóm:** motminh
- **Thành viên:** Nguyễn Văn Tùng (MSSV: 2A202603471)
- **Ca được giao:** Ca 1 · Mars Climate Orbiter (NASA, 1999)

> [!TIP]
> **Viết theo lối "không đổ lỗi"** (blameless): tìm quyết định và quy trình còn thiếu, không tìm người để trách. Ghi chức danh, không ghi tên người.

## Tóm tắt cho lãnh đạo (viết sau cùng, tối đa 3 câu)

Người đọc chỉ đọc phần này vẫn phải biết chuyện gì xảy ra và cần làm gì. Đưa kết luận lên đầu, chi tiết để ở dưới.

- **Kết luận:** Tàu Mars Climate Orbiter bị mất vì đã không có quyết định chính thức dừng sử dụng dữ liệu xung lực và kích hoạt quy trình xử lý bất thường để đối soát đơn vị đo (`lbf·s` so với `N·s`) dù sai lệch đã được nhận thấy từ tháng 4/1999.
- **Con số đáng chú ý nhất:** Độ trễ từ khi phát hiện sai lệch (tháng 4/1999) đến lúc tàu mất (23/9/1999) là khoảng **5 tháng**, gây thiệt hại trực tiếp ước đoán khoảng **125–328 triệu USD** (toàn bộ tàu và sứ mệnh).
- **Đề nghị:** Giám đốc Sứ mệnh (Mission Manager) phê duyệt kiểm soát **Kiểm định đơn vị đo tự động tại cổng giao diện dữ liệu** trước ngày **07/12/2026** để chặn mọi bản tin sai đơn vị ngay từ khâu truyền nhận.

## Dòng thời gian

Từ lúc lỗi bắt đầu đến lúc được phát hiện và xử lý. Khoảng cách giữa "bắt đầu" và "phát hiện" là thời gian phát hiện; ghi rõ nó.

- **Thời gian phát hiện:** Từ lúc phần mềm mặt đất của nhà thầu xuất sai đơn vị (trước/từ khi vận hành hành trình bay) đến khi sai lệch quỹ đạo được nhận thấy vào **tháng 4/1999** (kéo dài nhiều tháng; và từ lúc thấy đến lúc mất tàu ngày **23/9/1999** là khoảng **5 tháng** nhưng không có quyết định xử lý chính thức).

| Ngày | Sự kiện | Ai thấy hoặc làm (chức danh) | Nguồn (tệp, dòng) |
|---|---|---|---|
| Trước tháng 4/1999 | Lỗi bắt đầu: phần mềm mặt đất của nhà thầu xuất dữ liệu xung lực theo đơn vị Anh (`lbf·s`), trái với đặc tả giao tiếp yêu cầu hệ mét (`N·s`) | Kỹ sư phần mềm mặt đất (nhà thầu) phát triển/vận hành phần mềm | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/handouts/04-vong-3-the-ca.md` (dòng 7) |
| Tháng 4/1999 | Được phát hiện: sai lệch quỹ đạo được nhận thấy; những người thấy trao đổi qua email nhưng không đưa vào quy trình xử lý bất thường chính thức | Kỹ sư điều hướng (Navigation Engineer) trao đổi qua email | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/handouts/04-vong-3-the-ca.md` (dòng 7) |
| 23/9/1999 | Tàu bị mất khi tiến vào quỹ đạo sao Hỏa do sai lệch tích lũy từ dữ liệu xung lực sai đơn vị | Trưởng ca Điều hành bay (Flight Director) ghi nhận mất liên lạc tàu | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3) |
| 10/11/1999 | Được xử lý (điều tra): Ban điều tra sự cố (Mishap Investigation Board) công bố báo cáo giai đoạn I | Chủ tịch Ban điều tra sự cố (NASA) | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 5–7) |

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng (tệp, ngày, dòng) |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Tàu Mars Climate Orbiter bị mất ngày 23/9/1999 khi vào quỹ đạo sao Hỏa vì phần mềm mặt đất xuất dữ liệu xung lực sai đơn vị (`lbf·s` thay vì `N·s`) và các cảnh báo từ tháng 4/1999 chỉ dừng ở email thay vì đi vào quyết định xử lý bất thường chính thức. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3, 23/9/1999) |
| 2 | Lỗi gì tồn tại? | Phần mềm mặt đất của nhà thầu xuất dữ liệu xung lực theo đơn vị Anh (`lbf·s`), trong khi đặc tả giao tiếp (SIS) yêu cầu hệ mét (`N·s`). | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); `docs/handouts/04-vong-3-the-ca.md` (dòng 7) |
| 3 | Ai đã thấy, khi nào? | Kỹ sư điều hướng (Navigation Engineer) đã nhận thấy sai lệch quỹ đạo từ tháng 4/1999 và trao đổi qua email, nhưng không đưa vấn đề vào quy trình xử lý bất thường chính thức. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3, tháng 4/1999); `docs/handouts/04-vong-3-the-ca.md` (dòng 7) |
| 4 | Quyết định nào đã không được ra? | **Quyết định tạm dừng sử dụng dữ liệu xung lực hiện tại và yêu cầu mở phiếu xử lý bất thường chính thức** để đối soát chuẩn đơn vị đo giữa phần mềm mặt đất và đặc tả giao tiếp trước khi thực hiện cơ động vào quỹ đạo sao Hỏa. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3: vấn đề không vào quy trình xử lý bất thường chính thức); `docs/handouts/04-vong-3-the-ca.md` (dòng 7) |
| 5 | Vai trò nào lẽ ra phải ra quyết định đó (owner, steward, custodian, consumer)? Ghi một chức danh và lý do | **Owner** — chức danh: **Giám đốc Sứ mệnh (Mission Manager)**. Lý do: chỉ Owner của dữ liệu vận hành sứ mệnh mới có thẩm quyền ký lệnh tạm dừng dùng dữ liệu đang chạy, buộc hai bên (đội điều hành bay và nhà thầu phần mềm) đối soát theo đặc tả giao tiếp, và chịu trách nhiệm giải trình về an toàn quỹ đạo. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3); đối chiếu định nghĩa Owner trong `docs/handouts/03-vong-2-mau-raci.md` và `docs/lab/lab-ngay-1.html` (dòng 418–421) |
| 6 | Gần với kiểu hỏng nào trong 5 kiểu? Dấu hiệu nào lẽ ra đo được từ trước? | Gần nhất với **Kiểu 2 · Chính sách không ai thực thi** (quy tắc đơn vị hệ mét `N·s` đã có trong đặc tả giao tiếp nhưng không có cơ chế buộc tuân thủ). **Dấu hiệu đo được từ trước:** (1) sai lệch xung lực theo hệ số quy đổi `4,45` (`1 lbf·s ≈ 4,45 N·s`) lặp lại từ tháng 4/1999 và (2) số email trao đổi về sai lệch quỹ đạo tăng nhưng **0 phiếu bất thường chính thức** được mở. | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3, tháng 4/1999); 5 kiểu hỏng trong `docs/lab/lab-ngay-1.html` (dòng 423–430) |
| 7 | Thiệt hại theo 3 loại: trực tiếp, làm lại, cơ hội bị lỡ (ước đoán ghi khoảng và giả định) | **1. Thiệt hại trực tiếp:** Mất tàu vũ trụ Mars Climate Orbiter; ước đoán khoảng **125–328 triệu USD** (*giả định*: ~125 triệu USD chi phí chế tạo tàu, lên tới ~328 triệu USD nếu tính cả phóng và vận hành sứ mệnh). **2. Chi phí làm lại:** Lập Ban điều tra sự cố (công bố báo cáo 10/11/1999), rà soát phần mềm và quy trình các sứ mệnh khác; ước đoán khoảng **5–15 triệu USD** (*giả định*: chi phí nhân sự chuyên gia điều tra và kiểm thử lại trong 2–6 tháng). **3. Cơ hội bị lỡ:** Mất dữ liệu khí hậu sao Hỏa và trạm chuyển tiếp thông tin; ước đoán khoảng **50–150 triệu USD** giá trị khoa học hoặc trễ **2–4 năm** (*giả định*: phải chờ chu kỳ cửa sổ phóng sao Hỏa 26 tháng tiếp theo). | `docs/ho-so-ca/mars-climate-orbiter.md` (dòng 3–7, ngày 23/9/1999 và 10/11/1999); phân loại chi phí theo `docs/lab/lab-ngay-1.html` (dòng 325) |

## Phần B · Thẻ kiểm soát

### Thẻ 1

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Kiểm định đơn vị đo tự động tại cổng giao diện dữ liệu |
| Đặt ở đâu | Điểm hai hệ thống trao đổi số liệu (giữa phần mềm mặt đất của nhà thầu và hệ thống điều hướng của NASA) |
| Ngưỡng hoặc điều kiện | Mọi tệp/bản tin xung lực bắt buộc phải khai báo trường siêu dữ liệu `unit = "N·s"` (hệ mét); nếu thiếu trường `unit` hoặc `unit != "N·s"` thì từ chối nạp ngay (0% bản tin sai đơn vị được phép đi qua) |
| Người ký (một chức danh) | Giám đốc Sứ mệnh (Mission Manager) |
| Tự động thế nào | Bộ kiểm tra schema (schema validator) chạy tự động trên mỗi lần truyền tệp; tự động chặn nạp và gửi cảnh báo đỏ nếu sai đơn vị hoặc giá trị vượt dải vật lý hợp lý |
| Bằng chứng để lại | Nhật ký kiểm tra cổng giao diện (`interface-validation.log`) lưu mã tệp, trường `unit`, trạng thái `PASS/REJECT`, thời gian UTC và mã phiếu từ chối |
| Đáng làm không (chi phí × số lần chạy so với xác suất × thiệt hại; giả định) | **Rất đáng làm.** Chi phí dựng bộ kiểm tra ~5.000 USD + vận hành ~50 USD/lần × 200 lần/năm = **15.000 USD/năm**. Rủi ro kỳ vọng nếu không kiểm soát: xác suất 5%/năm × thiệt hại tối thiểu 125.000.000 USD = **6.250.000 USD/năm**. Chi phí chỉ bằng ~0,24% rủi ro kỳ vọng (*giả định*: 200 lần nạp dữ liệu điều hướng/năm, xác suất sai đơn vị liên tổ chức 5%/năm). |

### Thẻ 2

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Tự động mở phiếu bất thường khi sai lệch quỹ đạo vượt ngưỡng |
| Đặt ở đâu | Dùng dữ liệu (khâu theo dõi vận hành và hiệu chỉnh quỹ đạo sau mỗi lần đốt động cơ) |
| Ngưỡng hoặc điều kiện | Nếu sai lệch giữa quỹ đạo dự báo và quỹ đạo đo thực tế vượt quá **5%** hoặc phải hiệu chỉnh bất thường **≥ 2 lần liên tiếp**, hệ thống bắt buộc chuyển trạng thái sang "Bất thường chính thức" và tạm khóa lệnh cơ động kế tiếp |
| Người ký (một chức danh) | Trưởng nhóm Điều hướng bay (Lead Navigation Engineer) |
| Tự động thế nào | Hệ thống giám sát quỹ đạo tự động so sánh kết quả dự báo với đo đạc radar/telemetry; khi vượt ngưỡng, tự động tạo phiếu trên hệ thống quản lý bất thường và khóa nút phê duyệt cơ động cho đến khi phiếu được đóng |
| Bằng chứng để lại | Mã phiếu bất thường chính thức (ISA ID), biểu đồ độ lệch dự báo–thực tế, và chữ ký số đóng phiếu của Trưởng nhóm Điều hướng bay |
| Đáng làm không | **Đáng làm.** Chi phí cấu hình quy tắc cảnh báo và tích hợp hệ thống phiếu ~10.000 USD + rà soát ~100 USD/lần × 50 lần/năm = **15.000 USD/năm**. So với rủi ro kỳ vọng **6.250.000 USD/năm** (*giả định*: xác suất 5%/năm × 125 triệu USD thiệt hại tối thiểu), chi phí chỉ bằng ~0,24% rủi ro. |

### Thẻ 3

| Mục | Nội dung |
|---|---|
| Tên kiểm soát | Đối soát đầu–cuối đơn vị và giá trị trước khi bàn giao phần mềm nhà thầu |
| Đặt ở đâu | Tạo hoặc thu thập dữ liệu (cổng nghiệm thu phần mềm mặt đất trước khi đưa vào vận hành bay) |
| Ngưỡng hoặc điều kiện | 100% ca kiểm thử tích hợp giữa phần mềm nhà thầu và hệ thống trung tâm phải khớp kết quả trong sai số **≤ 0,01%** trên bộ dữ liệu mẫu có đơn vị `N·s` trước khi được cấp phép triển khai |
| Người ký (một chức danh) | Trưởng nhóm Bảo đảm chất lượng Phần mềm Sứ mệnh (Mission Software QA Lead) |
| Tự động thế nào | Đường ống CI/CD chạy tự động bộ test đối soát giao diện (contract test) mỗi khi nhà thầu nộp bản build mới; build không đạt 100% test bị chặn phát hành tự động |
| Bằng chứng để lại | Báo cáo kết quả CI/CD (`contract-test-report`), mã hash bản build và biên bản ký nghiệm thu điện tử của Trưởng nhóm Bảo đảm chất lượng Phần mềm Sứ mệnh |
| Đáng làm không | **Đáng làm.** Chi phí viết contract test ~8.000 USD + chạy tự động ~20 USD/lần × 100 lần/năm = **10.000 USD/năm**. So với rủi ro kỳ vọng **6.250.000 USD/năm** (*giả định*: 100 bản build/năm, xác suất lỗi giao diện lọt qua 5%/năm × 125 triệu USD), chi phí chỉ bằng ~0,16% rủi ro. |

## Đề xuất của nhóm

Kiểm soát nhóm đề cử là "rẻ nhất mà vẫn chặn được sự cố", và lý do (một đoạn ngắn):

Nhóm đề cử **Thẻ 1 · Kiểm định đơn vị đo tự động tại cổng giao diện dữ liệu** (và kết hợp cùng **Thẻ 3** ở khâu nghiệm thu). Lý do: Thẻ 1 chỉ cần thêm một bước kiểm tra schema/đơn vị `N·s` rất nhẹ ngay tại điểm trao đổi tệp giữa hai hệ thống với chi phí thấp (~15.000 USD/năm), không phụ thuộc vào việc con người có nhớ mở email hay mở phiếu hay không, và chặn đứng ngay dữ liệu sai đơn vị trước khi nó đi vào tính toán quỹ đạo.

| Việc cần làm | Chủ trì (một chức danh) | Hạn | Ưu tiên (cao, vừa, thấp) |
|---|---|---|---|
| Ban hành quy định bắt buộc trường `unit` theo hệ mét (`N·s`) trong đặc tả giao diện | Giám đốc Sứ mệnh (Mission Manager) | 07/12/2026 | cao |
| Cài đặt bộ kiểm tra schema tự động tại cổng trao đổi dữ liệu | Trưởng nhóm Kỹ thuật Hệ thống Giao diện (Interface Systems Lead) | 14/12/2026 | cao |
| Tích hợp tự động mở phiếu bất thường khi độ lệch quỹ đạo > 5% | Trưởng nhóm Điều hướng bay (Lead Navigation Engineer) | 21/12/2026 | vừa |
