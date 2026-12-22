# Project Overview & Problem Statement

> **Phiên bản:** v0.2 – Draft  
> **Ghi chú:** Tài liệu phục vụ dự án giả lập/ portfolio. Các số liệu và mục tiêu chưa được stakeholder xác minh/phê duyệt được đánh dấu là TBD.

## Phần 1 — Project Overview

### 1. Bối cảnh tổ chức

Phòng khám đa khoa **An Tâm** (TP.HCM) là phòng khám tư nhân quy mô nhỏ (~12 nhân sự: 1 giám đốc, 4 bác sĩ, 4 lễ tân/kế toán, 3 điều dưỡng). Bên cạnh khám chữa bệnh tại chỗ, phòng khám tiếp nhận đặt hẹn qua nhiều kênh: điện thoại trực tiếp, Zalo cá nhân của lễ tân, và khách đến trực tiếp.

Hiện tại **không có hệ thống đặt hẹn tập trung**: mỗi lễ tân quản lý lịch hẹn bằng sổ tay cá nhân, không có trạng thái lịch dùng chung, không có lịch sử thăm khám tập trung.

### 2. Bối cảnh thị trường

- Theo bài viết của Zalo, sau khi triển khai Zalo Mini App, **17,26% bệnh nhân BV Đa khoa Quốc Oai (tuyến huyện, Hà Nội) đặt lịch online** — ngay tại một đơn vị nguồn lực hạn chế. Số liệu này cho thấy kênh đặt hẹn trực tuyến có tiềm năng được bệnh nhân tiếp nhận, kể cả tại các cơ sở y tế tuyến huyện (Nguồn [1], ngày đọc: 21/12/2026).
- Nhiều phòng khám/bệnh viện tư nhân tại TP.HCM đã triển khai đặt hẹn tự động qua website/app/kênh chat bot; khách có thể có xu hướng so sánh sự tiện lợi giữa các địa điểm trước khi chọn nơi khám.
- An Tâm **chưa có kênh đặt hẹn tự động**: mọi yêu cầu đặt lịch đều đi qua con người (điện thoại hoặc chat Zalo cá nhân), tạo điểm nghẽn ở khâu lễ tân.

### 3. Các vấn đề chính

**VĐ1 — Khối lượng công việc xử lý đặt hẹn cao:** Hiện tại, tại quầy lễ tân phòng khám An Tâm, mọi yêu cầu đặt lịch từ bệnh nhân (đặc biệt trong giờ cao điểm) đều được lễ tân tiếp nhận qua điện thoại/Zalo cá nhân rồi ghi tay vào sổ — gây tốn công vận hành. Theo phỏng vấn lễ tân, lễ tân xử lý khoảng **40–50 lượt tương tác/ngày**. Cần xác minh thêm bao nhiêu lượt trong đó là các **yêu cầu đặt lịch riêng biệt**, bởi một bệnh nhân có thể nhắn nhiều lần hoặc liên hệ chỉ để hỏi giá khám (nguồn: phỏng vấn lễ tân; baseline TBD).

**VĐ2 — Sai sót trong quản lý lịch hẹn:** Mỗi lễ tân ghi lịch hẹn vào sổ/note cá nhân, không có lịch dùng chung nên không thấy lịch của người khác, dễ trùng lịch hoặc bỏ sót. Theo phỏng vấn lễ tân, ghi nhận khoảng **8–10 trường hợp trùng lịch/bỏ sót mỗi tháng** (nguồn: phỏng vấn lễ tân).

**VĐ3 — Khả năng phản hồi yêu cầu đặt lịch ngoài giờ hạn chế:** Bệnh nhân, đặc biệt khách đi làm, muốn đặt lịch sau 17h hoặc cuối tuần thì phải nhắn tin và chờ lễ tân trả lời mới có lịch. Theo phỏng vấn lễ tân, phòng khám nhận khoảng **15–20 tin nhắn yêu cầu đặt lịch ngoài giờ mỗi tuần** (chủ yếu sau 17h và sáng thứ 7), trong đó khoảng **1/3 không được phản hồi trong ngày** do lễ tân đã về. Dữ liệu hiện có đo thời điểm phản hồi chứ chưa đo tỷ lệ lịch hẹn được xác nhận (nguồn: phỏng vấn lễ tân; cần kiểm chứng bằng tin nhắn Zalo).

**VĐ4 — Tỷ lệ bệnh nhân đặt lịch nhưng không đến cao:** Nhiều lịch hẹn tại các slot khám của phòng khám đã được đặt nhưng bệnh nhân không đến hoặc đến trễ, xảy ra rải rác trong tất cả các khung giờ khám nhưng tập trung nhiều vào **sáng thứ 2 và cuối tuần** (theo phỏng vấn lễ tân). Theo phỏng vấn giám đốc, tỷ lệ bệnh nhân không đến (**no-show**) khoảng **12–15% số lịch hẹn mỗi tháng**. Với khoảng **60 lịch hẹn đã đặt/tuần**, hiện trạng tương ứng khoảng **7,2–9 slot trống lãng phí/tuần**; nếu mục tiêu no-show là ≤5% thì cần giảm còn tối đa khoảng **3 slot/tuần**, tức khoảng cách cần thu hẹp là **4,2–6 slot/tuần**. Tỷ lệ đến trễ (**late arrival**) hiện chưa có số liệu riêng — **TBD**; cần theo dõi tách biệt với no-show.

### 3.1 Stakeholders liên quan

| Stakeholder | Loại | Vai trò |
|---|---|---|
| Giám đốc | End user / Sponsor | Quyết định đầu tư, cung cấp ngân sách. |
| Lễ tân | End user / SME | Vận hành quy trình đặt hẹn hiện tại. |
| Bác sĩ | End user | Làm việc theo lịch khám đã đặt |
| Bệnh nhân | End user | Người trực tiếp dùng kênh đặt lịch |
| Điều dưỡng | End user | Hỗ trợ khám |
| Sở Y tế TP.HCM | External / Regulator | Quy định hoạt động phòng khám |

### 3.2 Mục tiêu kinh doanh & KPIs

| ID | Business Objective | KPI | Baseline | Target đề xuất |
|---|---|---|---|---|
| BO01 | Giảm tải công việc lễ tân | Số yêu cầu đặt lịch xử lý thủ công/ngày | TBD — cần xác minh số yêu cầu đặt lịch riêng biệt trong 40–50 lượt tương tác/ngày | Giảm 50% |
| BO02 | Giảm sai sót lịch hẹn | Số sự cố trùng hoặc bỏ sót lịch/tháng | 8–10 | ≤ 2 |
| BO03 | Cải thiện khả năng phản hồi yêu cầu đặt lịch ngoài giờ | Tỷ lệ yêu cầu ngoài giờ được phản hồi trong ngày | ~67% | ≥ 95% |
| BO04 | Giảm tỷ lệ bệnh nhân đặt lịch nhưng không đến | Tỷ lệ no-show trong tổng lịch hẹn đã đặt | 12–15% | ≤ 5% |

### 3.3 Phạm vi

- **In scope:** Quy trình đặt lịch hẹn và xác nhận lịch, kênh tiếp nhận đặt hẹn của bệnh nhân.
- **Out of scope:** Hồ sơ bệnh án điện tử, thanh toán, bảo hiểm.

### 3.4 Nguồn

1. Zalo — Nhiều bệnh viện, tuyến huyện tại Hà Nội chuyển đổi số hiệu quả nhờ Zalo Mini App (số liệu 17,26% đặt lịch online tại BV Đa khoa Quốc Oai) — https://vietnam.vn/en/tin-tuc-doanh-nghiep-nhieu-benh-vien-tuyen-huyen-tai-ha-noi-chuyen-doi-so-hieu-qua-nho-zalo
2. Phỏng vấn giám đốc — bối cảnh, xác nhận vấn đề, số liệu tổng quan về tỷ lệ bệnh nhân đặt lịch nhưng không đến. Ngày phỏng vấn: 22/12/2026.
3. Phỏng vấn lễ tân — số liệu vận hành chi tiết (số lần lễ tân hỗ trợ đặt lịch thủ công/ngày, phần trăm bệnh nhân không đến đúng lịch hẹn). Ngày phỏng vấn: 22/12/2026.

## Phần 2 — Problem Statement

<!-- ### 5 thành phần bắt buộc (QuestionPro + blogarama)

1. **Current state** — hiện trạng, có số liệu
2. **Desired state** — nên thế nào (outcome, không phải tool/deliverable)
3. **Gap** — khoảng cách đo được giữa 2 trạng thái
4. **Who is affected** — nhóm cụ thể, không phải "everyone"
5. **Impact** — chi phí/rủi ro/cơ hội mất nếu không đổi
 -->
| Vấn đề | Hiện trạng | Trạng thái mong muốn | Khoảng cách | Bên bị ảnh hưởng | Tác động |
| --- | --- | --- | --- | --- | --- |
| VĐ1 | Lễ tân xử lý đặt hẹn thủ công: Tiếp nhận qua điện thoại/Zalo cá nhân rồi ghi tay vào sổ (~40–50 lượt/ngày) | Giảm khối lượng công việc và thời gian xử lý yêu cầu đặt hẹn của lễ tân, đồng thời đảm bảo các yêu cầu được ghi nhận đầy đủ | Cần giảm khoảng **50% khối lượng xử lý thủ công**, tức giảm **20–25 lượt/ngày** so với mức hiện tại 40–50 lượt/ngày | Lễ tân, bệnh nhân | Tốn công vận hành, rủi ro bỏ sót |
| VĐ2 | Dữ liệu đặt hẹn không tập trung: mỗi lễ tân ghi chú lịch hẹn vào sổ hoặc file cá nhân, không có lịch dùng chung (8–10 trùng/bỏ sót mỗi tháng) | Dữ liệu lịch hẹn tập trung, dùng chung, tra cứu được | Số sự cố trùng/bỏ sót hiện là **8–10 trường hợp/tháng**, cần giảm xuống **≤ 2 trường hợp/tháng**; khoảng cách cần thu hẹp là **6–8 trường hợp/tháng** | Bệnh nhân, bác sĩ, lễ tân| Mất thời gian xử lý sự cố, rủi ro mất khách |
| VĐ3 | Bệnh nhân muốn đặt lịch sau 17h/cuối tuần phải nhắn tin và chờ lễ tân trả lời mới có lịch (~15–20 tin/ngày ngoài giờ, ~1/3 không được phản hồi trong ngày) | Bệnh nhân tự đặt/xác nhận lịch mọi lúc mọi nơi, không phụ thuộc giờ làm việc của lễ tân | Tỷ lệ yêu cầu ngoài giờ được xác nhận trong ngày hiện khoảng **~67%**, mục tiêu **≥ 95%**; khoảng cách cần thu hẹp là **tối thiểu 28 điểm phần trăm** | Bệnh nhân, lễ tân | Khách có nguy cơ chọn nơi khác để khám chữa bệnh |
| VĐ4 | Nhiều lịch hẹn đã đặt nhưng bệnh nhân không đến/đến trễ (tập trung sáng thứ 2 và cuối tuần). Phòng khám không có cách nào theo dõi/lọc trước các lịch có nguy cơ này | Tỷ lệ bệnh nhân không đến giảm xuống **≤ 5%**, hạn chế tối đa slot khám trống lãng phí | Tỷ lệ không đến hiện khoảng **12–15%**, mục tiêu **≤ 5%**; khoảng cách cần thu hẹp là **7–10 điểm phần trăm** (tương ứng khoảng 7–9 slot trống lãng phí mỗi tuần) | Giám đốc, bác sĩ, bệnh nhân | Lãng phí giờ khám, mất doanh thu |
