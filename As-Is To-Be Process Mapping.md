# Bản đồ quy trình hiện trạng và tương lai (As-Is / To-Be)

## Thông tin tài liệu

| Trường | Giá trị |
|---|---|
| Quy trình / đơn vị | Quy trình tiếp nhận – ghi nhận – xác nhận đặt lịch hẹn khám chữa bệnh; Phòng khám đa khoa An Tâm (TP.HCM) |
| Phạm vi | Điểm bắt đầu: Bệnh nhân gửi yêu cầu đặt lịch (điện thoại / Zalo cá nhân / đến trực tiếp). Điểm kết thúc: lịch hẹn được xác nhận và bệnh nhân đến khám (hoặc hết hiệu lực lịch hẹn). Ngoài phạm vi: Hồ sơ bệnh án, thanh toán, bảo hiểm. |
| Chủ sở hữu quy trình | Giám đốc phòng khám (chủ quy trình) |
| Phiên bản / ngày | v1.0 / 23/12/2026 |
| Người xác nhận | Giám đốc phòng khám và lễ tân |

## Hiện trạng (As-Is)

- **Mục đích và kết quả đầu ra:** Tiếp nhận yêu cầu đặt lịch của bệnh nhân và ghi lịch vào sổ/note cá nhân của lễ tân. Kết quả đầu ra: một dòng ghi trong sổ tay lễ tân, không có trạng thái lịch dùng chung, không có xác nhận tự động tới bệnh nhân.
- **Tác nhân, hệ thống, đầu vào/đầu ra:**
  - Tác nhân: bệnh nhân, lễ tân (2 người, chia ca), bác sĩ, điều dưỡng.
  - Hệ thống: không có hệ thống đặt hẹn tập trung; thông tin nằm trên Zalo cá nhân của lễ tân, sổ tay, app note riêng.
  - Đầu vào: yêu cầu đặt lịch qua điện thoại, Zalo cá nhân, hoặc trực tiếp tại quầy.
  - Đầu ra: lịch hẹn ghi tay; phản hồi cho bệnh nhân qua cuộc gọi gọi lại/tin nhắn Zalo thủ công.
- **Cơ sở lập bản đồ:** Quan sát 2 lễ tân tại 4 ca làm (08:00–10:00 và 15:00–17:00 là giờ cao điểm, chiếm ~46% lượt liên hệ); phỏng vấn lễ tân và giám đốc ngày 22/12/2026; khảo sát nhật ký cuộc gọi/tin nhắn đã ẩn danh 22–29/12/2026. Mẫu: 362 lượt liên hệ/8 ngày. Kết quả: 2 lễ tân ghi nhận theo 2 cách khác nhau; phát hiện 3 ca ghi trùng lịch, 2 ca ghi thiếu giờ khám.
- **Sơ đồ:** 
 ![](<As Is.png>)

**Bảng bước chi tiết:**

| Bước | Vai trò / làn | Hoạt động hoặc quyết định | Đầu vào → đầu ra |
|---|---|---|---|
| 1 | Bệnh nhân | Gửi yêu cầu đặt lịch qua điện thoại, Zalo cá nhân lễ tân, hoặc đến trực tiếp | Nhu cầu khám → yêu cầu đặt lịch |
| 2 | Lễ tân | Tiếp nhận, hỏi tên, ngày/giờ mong muốn, loại khám | Yêu cầu đặt lịch → thông tin   chưa được chốt   |
| 3 | Lễ tân | Kiểm tra trùng lịch bằng cách mở sổ/note cá nhân | Thông tin chưa được chốt → quyết định có slot |
| 4 | Lễ tân | Ghi tay lịch hẹn vào sổ/note cá nhân | Quyết định đặt lịch → dòng ghi trong sổ |
| 5 | Lễ tân | Gửi xác nhận cho bệnh nhân bằng cách gọi lại/nhắn Zalo thủ công | Dòng ghi sổ → bệnh nhân biết lịch |
| 6 | Bệnh nhân / Lễ tân | Nếu bệnh nhân đổi/hủy lịch: bệnh nhân nhắn gọi, lễ tân sửa sổ tay | Thay đổi lịch → cập nhật sổ thủ công |
| 7 | Bệnh nhân | Đến khám (hoặc không đến) | Lịch hẹn → buổi khám / slot trống |


## Tương lai (To-Be)

- **Mục đích và kết quả đầu ra:** Bệnh nhân có thể tự đặt lịch mọi lúc mọi nơi không phụ thuộc giờ làm việc của lễ tân; lịch hẹn được lưu tập trung, tự kiểm tra trùng; xác nhận và nhắc hẹn diễn ra tự động. Kết quả đầu ra: lịch hẹn ghi trên hệ thống dùng chung + bệnh nhân nhận xác nhận/nhắc hẹn tự động; lễ tân chỉ xử lý ngoại lệ.
- **Tác nhân, hệ thống, đầu vào/đầu ra:**
  - Tác nhân: bệnh nhân, lễ tân (theo dõi/xử lý ngoại lệ).
  - Hệ thống: kênh đặt lịch tự động + lịch dùng chung + cơ chế nhắc hẹn tự động (thay sổ tay/note cá nhân).
  - Đầu vào: yêu cầu đặt lịch qua kênh tự động (24/7) hoặc qua điện thoại/Zalo với lễ tân (giai đoạn chuyển tiếp).
  - Đầu ra: lịch hẹn xác nhận tự động; trạng thái mỗi lịch (đã đặt/xác nhận/đến/không đến/đến trễ); báo cáo KPI hằng tuần.
- **Cơ sở thiết kế:** Nguyên nhân gốc NCG1/NCG2 từ `Root Cause Analysis - VĐ1.md`; mục tiêu BO01–BO04; phương án quick-win TB-6 áp dụng song song trong giai đoạn chuyển tiếp.
- **Sơ đồ:** 
![](<To Be.png>)
**Bảng bước chi tiết (To-Be):**

| Bước | Vai trò / làn | Hoạt động hoặc quyết định | Đầu vào → đầu ra |
|---|---|---|---|
| 1 | Bệnh nhân | Tiếp cận kênh đặt lịch tự động, xem slot trống theo bác sĩ/ngày | Nhu cầu khám → chọn slot |
| 2 | Hệ thống | Kiểm tra trùng slot tại thời điểm đặt; sử dụng lịch chung | Slot đã chọn → lịch hẹn (chờ xác nhận) |
| 3 | Hệ thống | Gửi tin nhắn xác nhận lịch tự động cho bệnh nhân ngay khi đặt (kể cả ngoài giờ) | Lịch hẹn → Thông báo cho bệnh nhân    |
| 4 | Hệ thống | Timer: Gửi nhắc hẹn tự động trước buổi khám (ví dụ 24h và 2h) qua kênh đã lựa chọn | Lịch sắp diễn ra → bệnh nhân nhận nhắc hẹn |
| 5 | Bệnh nhân | Phản hồi sau khi nhận nhắc hẹn: xác nhận đến / xin đổi hủy | Nhắc hẹn → quyết định của bệnh nhân |
| 6 | Hệ thống / Lễ tân | Nếu đổi/hủy: bệnh nhân thao tác online (hoặc gọi lễ tân xử lý ngoại lệ); hệ thống cập nhật slot | Thay đổi lịch → slot được cập nhật tập trung |

**Bảng thay đổi và ánh xạ vấn đề:**

| Bước / thay đổi | Vai trò / hệ thống | Kết quả mong muốn | Vấn đề được xử lý | Mục tiêu         |
|---|---|---|---|---|
| TB-1. Bệnh nhân tự đặt lịch qua kênh tự động, chọn ngày/giờ theo slot còn trống | Bệnh nhân / hệ thống đặt hẹn | Yêu cầu được ghi nhận không cần lễ tân thao tác từng lượt; hỗ trợ ngoài giờ hành chính | VĐ1, VĐ3 | BO01, BO03                |
| TB-2. Lịch hẹn lưu tập trung trên hệ thống dùng chung, tự kiểm tra trùng tại thời điểm đặt | Hệ thống đặt hẹn; lễ tân chỉ theo dõi/xử lý ngoại lệ | Không còn ghi trùng/cập nhật sổ tay; mọi lễ tân thấy cùng một lịch | VĐ2 | BO02 |
| TB-3. Xác nhận lịch tự động gửi cho bệnh nhân ngay khi đặt (kể cả ngoài giờ); đổi/hủy lịch qua kênh tự động | Hệ thống / bệnh nhân | Bệnh nhân biết ngay trạng thái lịch; giảm tin nhắn hỏi lại | VĐ3 | BO03 |
| TB-4. Nhắc hẹn tự động trước buổi khám (ví dụ trước 24h và trước 2h) qua kênh đã lựa chọn | Hệ thống → bệnh nhân | Giảm vấn đề đặt lịch nhưng không khám do quên; giảm slot trống lãng phí | VĐ4 | BO04 |
