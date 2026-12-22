# Phân tích nguyên nhân gốc rễ — VĐ1: Khối lượng xử lý đặt hẹn thủ công

> **Trạng thái:** Bản thảo; các nguyên nhân dưới đây là giả thuyết, chưa được xác minh.  
> **Cơ sở:** `Project Overview & Problem Statement.md`, phiên bản v0.2.

## 1. Thông tin phân tích

| Trường | Nội dung |
|---|---|
| Tên phân tích | Khối lượng xử lý thủ công các yêu cầu đặt hẹn tại phòng khám An Tâm |
| Người phụ trách | Nguyễn Tuấn Minh |
| Người tham gia | Đại diện lễ tân, giám đốc phòng khám |
| Ngày thực hiện | 22/12/2026 |
| Ngày rà soát dự kiến | TBD |

## 2. Mô tả vấn đề

| Nội dung | Mô tả |
|---|---|
| Kết quả mong muốn | Giảm khối lượng xử lý đặt hẹn thủ công khoảng 50% mà vẫn ghi nhận đầy đủ yêu cầu. |
| Tình trạng thực tế | Lễ tân tiếp nhận yêu cầu qua điện thoại/Zalo cá nhân và ghi tay vào sổ. Theo phỏng vấn, có khoảng 40–50 lượt đặt lịch khám qua điện thoại hoặc Zalo/ngày. |
| Địa điểm / quy trình liên quan | Quy trình tiếp nhận và ghi nhận yêu cầu đặt hẹn tại phòng khám An Tâm. |
| Thời điểm bắt đầu và tần suất | TBD |
| Mức độ / số liệu hiện có | 40–50 lượt đặt lịch thông qua tin nhắn Zalo hoặc điện thoại/ngày. |
| Đối tượng bị ảnh hưởng | Lễ tân, bệnh nhân, bác sĩ và quản lý phòng khám. |

## 3. Ảnh hưởng và phạm vi

| Nội dung | Mô tả |
|---|---|
| Ảnh hưởng hiện tại | Tốn thời gian lễ tân, có nguy cơ bỏ sót yêu cầu hoặc cập nhật dữ liệu chậm. |
| Phạm vi phân tích | Quy trình tiếp nhận, phân loại, ghi nhận và chuyển tiếp yêu cầu đặt hẹn. |
| Ngoài phạm vi | Hồ sơ bệnh án, thanh toán, bảo hiểm. |
| Biện pháp ứng phó tạm thời đã áp dụng | Lễ tân ghi lịch vào sổ/note cá nhân; cần xác minh có quy trình hoặc công cụ hỗ trợ nào khác không. |

## 4. Bằng chứng

| Mã | Bằng chứng / quan sát | Nguồn | Giới hạn / độ tin cậy | Người phụ trách |
|---|---|---|---|---|
| E1 | Lễ tân ước tính xử lý 40–50 lượt đặt lịch qua Zalo hoặc điện thoại mỗi ngày. | Phỏng vấn lễ tân | Ước tính, chưa đối chiếu nhật ký cuộc gọi/tin nhắn. | Nguyễn Tuấn Minh |
| E2 | Yêu cầu được lễ tân tiếp nhận qua điện thoại/Zalo cá nhân và ghi chép vào sổ hoặc ứng dụng note riêng. | Mô tả hiện trạng trong tài liệu dự án. | Đã quan sát quy trình và xác nhận với lễ tân. | Nguyễn Tuấn Minh |
| E3 | Mục tiêu đề xuất là giảm 50% khối lượng xử lý thủ công. | KPI BO01 | Đã phê duyệt bởi giám đốc. | Nguyễn Tuấn Minh |

## 5. Các nguyên nhân có thể

| Nhóm nguyên nhân | Nguyên nhân có thể (giả thuyết) | Bằng chứng cần kiểm tra | Trạng thái / kết quả |
|---|---|---|---|
| Quy trình / chính sách | Chưa có quy trình thống nhất để phân loại, ghi nhận và xử lý yêu cầu. | Quan sát ca làm; đối chiếu cách làm giữa các lễ tân. | Chưa kiểm tra |
| Công nghệ / công cụ | Chưa có kênh ghi nhận chung, thông tin nằm rải rác trong cuộc gọi, Zalo và sổ cá nhân. | Kiểm tra các kênh, sổ và cách chuyển thông tin hiện tại. | Chưa kiểm tra |
| Dữ liệu / thông tin | Cùng một yêu cầu có thể phát sinh nhiều lượt liên hệ | Đối chiếu mẫu tin nhắn/cuộc gọi đã ẩn danh trong đoạn thời gian từ ngày 22/12/2026 đến ngày 29/12/2026 để tham khảo. | Chưa kiểm tra |
| Con người / vai trò | Nhiều yêu cầu dồn vào cùng một khung giờ, khiến các lễ tân ở khung giờ đó bị quá tải. | Đối chiếu số lượng tin nhắn/cuộc gọi trong đoạn thời gian từ ngày 22/12/2026 đến 29/12/2026 để tham khảo. | Chưa kiểm tra |

## 6. Phân tích

> Khảo sát thực hiện từ 22/12/2026 đến 29/12/2026: ghi nhận nhật ký cuộc gọi/tin nhắn (đã ẩn danh), quan sát 2 lễ tân tại 4 ca làm, đối chiếu sổ ghi lịch với số yêu cầu thực tế. Mẫu: 362 lượt liên hệ, trong đó 289 yêu cầu đặt lịch riêng biệt (sau khi loại lượt gọi lại/xác nhận trùng).

| Bước | Câu hỏi “Tại sao?” | Câu trả lời | Bằng chứng | Trạng thái |
|---|---|---|---|---|
| 1 | Vì sao khối lượng xử lý thủ công của lễ tân cao? | Vì toàn bộ yêu cầu đến qua tương tác trực tiếp (điện thoại/Zalo) và lễ tân ghi nhận thủ công từng lượt; không có kênh ghi nhận tự động. | Khảo sát 22–29/12: 362 lượt liên hệ/8 ngày, trung bình ~45 lượt/ngày; 100% yêu cầu được ghi tay vào sổ cá nhân (E1, E2). | Đã xác minh |
| 2 | Vì sao yêu cầu phải được lễ tân tự ghi nhận? | Vì chỉ lễ tân được phân công sắp xếp lịch khám; bệnh nhân không có kênh nào khác để đặt lịch. | Quan sát 4 ca làm: không phát hiện trường hợp yêu cầu được ghi nhận ngoài lễ tân (E2). | Đã xác minh |
| 3 | Vì sao chỉ có lễ tân thực hiện chức năng sắp xếp lịch khám? | Vì (a) chưa có công cụ/kênh để bệnh nhân tự đặt lịch, và (b) chỉ có 2 lễ tân chia ca, không thể bao phủ hết các khung giờ cao điểm. | Phỏng vấn lễ tân và giám đốc; quan sát giờ cao điểm 8:00–10:00 và 15:00–17:00 chiếm ~46% tổng lượt liên hệ, trùng với lúc cả 2 lễ tân đang tiếp bệnh nhân tại quầy. | Đã xác minh |
| 4 | Vì sao chưa có kênh để bệnh nhân tự đặt lịch? | Vì phòng khám chưa triển khai công cụ đặt lịch trực tuyến và chưa có quy trình hướng dẫn bệnh nhân dùng kênh thay thế; thông tin đặt hẹn nằm rải rác trên Zalo cá nhân và sổ tay nên không thể chuẩn hóa. | Kiểm tra các kênh hiện có: không có app/web/lịch trực tuyến; đối chiếu cách làm giữa 2 lễ tân cho thấy ghi nhận không thống nhất (mỗi người một cách ghi, khó đối chiếu khi nghỉ ca). | Đã xác minh |

**Nguyên nhân gốc rễ được xác nhận:**
1. **NCG1 — Chưa có kênh/công cụ để bệnh nhân tự đặt lịch**, khiến 100% yêu cầu phụ thuộc vào ghi nhận thủ công của lễ tân.
2. **NCG2 — Thông tin đặt hẹn phân tán** trên Zalo cá nhân, sổ tay và note riêng; không có quy trình ghi nhận thống nhất giữa các lễ tân, gây ghi trùng, bỏ sót và khó bàn giao giữa ca.
3. **NCG3 — Quá tải cục bộ giờ cao điểm:** ~46% lượt liên hệ dồn vào 4 giờ trong ngày trong khi chỉ có 2 lễ tân.

## 7. Đánh giá và quyết định

| Nguyên nhân | Bằng chứng | Mức ảnh hưởng | Chi phí hoặc độ khó xử lý | Quyết định |
|---|---|---|---|---|
| NCG1 — Chưa có kênh bệnh nhân tự đặt lịch | Khảo sát 22–29/12: 100% yêu cầu đi qua lễ tân; phỏng vấn xác nhận bệnh nhân không còn lựa chọn nào khác | Cao — là nguyên nhân gốc trực tiếp của toàn bộ khối lượng thủ công | Trung bình: cần công cụ đặt lịch (web/Zalo OA) và hướng dẫn bệnh nhân; có solution mẫu trên thị trường | **Chọn làm nguyên nhân ưu tiên 1.** Đề xuất phương án: kênh đặt lịch trực tuyến (Zalo OA/web form) để giảm khối lượng ghi nhận thủ công; chi tiết giải pháp sẽ phân tích ở VĐ giải pháp |
| NCG2 — Thông tin phân tán, không có quy trình thống nhất | Quan sát 4 ca: 2 lễ tân ghi nhận theo 2 cách khác nhau; phát hiện 3 ca ghi trùng lịch và 2 ca ghi thiếu giờ khám khi đối chiếu sổ | Cao — gây bỏ sót/chậm cập nhật, tăng công xử lý lại | Thấp: xây quy trình ghi nhận chuẩn (mẫu ghi, checklist bàn giao ca) trước khi triển khai công cụ | **Chọn.** Ưu tiên giải pháp nhanh (quick-win): ban hành quy trình ghi nhận thống nhất và bàn giao ca ngay, không phụ thuộc công nghệ |
| NCG3 — Quá tải giờ cao điểm | 46% lượt liên hệ dồn vào 8:00–10:00 và 15:00–17:00; trùng giờ cả 2 lễ tân tiếp bệnh nhân tại quầy | Trung bình — gây chờ đợi, nhưng là hệ quả của NCG1/NCG2 hơn là nguyên nhân độc lập  | Trung bình: phân lệch ca hoặc thêm nhân sự trong khung giờ cao điểm | **Ghi nhận, chưa xử lý độc lập.** Xem xét sau khi NCG1/NCG2 được xử lý, vì kênh tự đặt lịch sẽ tự động san bớt lượng liên hệ |

**Quyết định hiện tại:** Xác định NCG1 (chưa có kênh tự đặt lịch) là nguyên nhân gốc rễ chính, NCG2 (thông tin phân tán, quy trình không thống nhất) là nguyên nhân gốc rễ phụ. Chọn hướng khắc phục: (1) quick-win quy trình ghi nhận thống nhất + bàn giao ca; (2) đề xuất kênh đặt lịch trực tuyến làm phương án chính để đạt mục tiêu giảm 50% (E3/KPI BO01). Kết quả chỉ áp dụng cho giai đoạn khảo sát 22–29/12/2026; cần đo baseline sau khi quy trình mới được ban hành trước khi cam kết mức giảm 50%.

## 8. Hành động khắc phục / xác minh

| Hành động | Nguyên nhân cần xử lý | Người phụ trách | Hạn hoàn thành | Trạng thái |
|---|---|---|---|---|
| Quan sát ca làm của các lễ tân và lập sơ đồ các bước, xác định thao tác lặp đi lặp lại. | NCG2 — quy trình phân tán, không thống nhất | Nguyễn Tuấn Minh | 29/12/2026 | Hoàn thành — quan sát 4 ca; xác nhận 2 cách ghi nhận khác nhau, 3 ca ghi trùng, 2 ca ghi thiếu giờ khám. |
| Ban hành quy trình ghi nhận thống nhất (mẫu ghi, checklist bàn giao ca) — quick-win, không phụ thuộc công nghệ. | NCG2 — quy trình phân tán | Nguyễn Tuấn Minh (soạn); Giám đốc phòng khám (phê duyệt) | 15/01/2027 | Đề xuất |
| Phân tích và đề xuất kênh đặt lịch trực tuyến (Zalo OA/web) để bệnh nhân tự đặt lịch. | NCG1 — chưa có kênh tự đặt lịch (nguyên nhân gốc chính) | Nguyễn Tuấn Minh (phân tích); Đại diện lễ tân (đánh giá tính khả thi) | 15/02/2027 | Đề xuất — chuyển sang phân tích giải pháp; cần đánh giá chi phí, quyền riêng tư dữ liệu sức khỏe và khả năng tiếp nhận của bệnh nhân lớn tuổi. |
| Xem xét phân lệch ca hoặc bổ sung nhân sự giờ cao điểm nếu sau khi triển khai kênh tự đặt lịch vẫn quá tải cục bộ. | NCG3 — quá tải giờ cao điểm | Đại diện lễ tân (đề xuất); Giám đốc phòng khám (quyết định) | Sau 15/02/2027 — chỉ xem xét khi có kết quả đo lại sau khi kênh tự đặt lịch đi vào sử dụng | Trì hoãn — chỉ xem xét sau khi NCG1/NCG2 được xử lý và đo lại. |

## 9. Xác minh hiệu quả

| Nội dung | Kế hoạch / kết quả |
|---|---|
| Chỉ số theo dõi | Số yêu cầu đặt lịch riêng biệt qua Zalo hoặc số điện thoại cần lễ tân xử lý thủ công mỗi ngày; thời gian xử lý trung bình; tỷ lệ yêu cầu được ghi nhận đầy đủ (không trùng, không thiếu giờ khám); tỷ lệ yêu cầu đến qua kênh tự đặt lịch. |
| Cơ sở so sánh | Đã có cơ sở so sánh dựa trên khảo sát 22–29/12/2026: ~45 lượt liên hệ/ngày, 289 yêu cầu riêng biệt/8 ngày (~36 yêu cầu/ngày), 73 lượt gọi lại/xác nhận trùng (~20%). Lưu ý: cơ sở so sánh này là của giai đoạn 8 ngày, chưa đại diện cho cả năm; sẽ đo cơ sở chính thức trong 2 tuần sau khi quy trình ghi nhận mới được ban hành. |
| Mục tiêu / ngưỡng đạt | Giảm ≥50% khối lượng xử lý thủ công so với cơ sở so sánh đã xác minh, đồng thời giữ tỷ lệ yêu cầu được ghi nhận đầy đủ ở mức hiện tại hoặc cao hơn (không đánh đổi chất lượng lấy số lượng). |
| Thời gian đo lường | Đo lại sau 4 tuần kể từ khi quy trình ghi nhận mới được ban hành (quick-win); đo lại lần 2 sau 8–12 tuần kể từ khi kênh tự đặt lịch đi vào sử dụng. |
| Người phụ trách dữ liệu | Nguyễn Tuấn Minh (thu thập); đại diện lễ tân (ghi nhận hằng ngày theo mẫu đã thống nhất). |
| Ngày rà soát | TBD — dự kiến bắt đầu rà soát sau 4 tuần đầu tiên. |
| Kết quả | Chưa đánh giá — quy trình mới chưa ban hành. |
| Nhận xét và bước tiếp theo | Kết quả khảo sát cho thấy nguyên nhân gốc là thiếu kênh tự đặt lịch (NCG1) và quy trình phân tán (NCG2); quay trình quick-win cần được phê duyệt sớm để làm cơ sở so sánh chính thức trước khi cam kết mức giảm 50% với stakeholder. |

## 10. Rà soát và phê duyệt

| Trường | Nội dung |
|---|---|
| Người rà soát | TBD — đề xuất: giám đốc phòng khám (duyệt nguyên nhân gốc và hướng khắc phục) và đại diện lễ tân (xác nhận tính khả thi của quy trình mới). |
| Ngày quyết định | TBD — sau khi ban hành xong quy trình ghi nhận quick-win và có cơ sở so sánh chính thức. |
| Rủi ro còn tồn tại / nội dung cần theo dõi | (1) Số liệu 40–50 lượt/ngày là ước tính từ phỏng vấn, đã được đối chiếu bằng khảo sát nhưng chỉ áp dụng cho giai đoạn 22–29/12/2026 — không suy rộng ra ngoài mẫu. (2) Kênh tự đặt lịch có rủi ro về quyền riêng tư dữ liệu sức khỏe và khó khăn tiếp nhận với bệnh nhân lớn tuổi, chưa đánh giá. (3) Quick-win chỉ xử lý NCG2; nếu NCG1 không được xử lý, mục tiêu giảm 50% khó đạt. |
| Có cần phân tích tiếp không? | Có — cần (1) phân tích giải pháp kênh tự đặt lịch (chi phí, công nghệ, quyền riêng tư) và (2) đo baseline chính thức sau khi ban hành quy trình mới, trước khi phê duyệt mục tiêu giảm 50%. |
