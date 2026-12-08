# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Vũ Minh Châu
- **MSSV:** 2A202603102
- **Vai trò:** Người B (Annotator — OMS & Pose 17)
- **Ca học:** `class-a` (ca sáng)

## Phần việc phụ trách

- **Tham gia Calibration (CP1):** Cùng nhóm đối chiếu 4 ảnh `d22_c01`–`d22_c04` với `docs/GUIDELINE.md` và `config/seat_maps/zoe_rear.json` để thống nhất quy ước ghế (`S3`, `S4`, `S5`; không dùng `S1`, `S2`), nhãn `belt`, `age=child` kèm `can_review`, `child_seat` trống và quy tắc Pose 17.
- **Gán nhãn OMS (vẽ mới từ ảnh trống `prelabel=none`):** 5 ảnh `d22_wa06.jpg`–`d22_wa10.jpg` (`w06`–`w10`, Job 2 của task OMS trên CVAT).
  - `d22_wa06.jpg`, `d22_wa07.jpg`, `d22_wa10.jpg`: chỉ gán OMS (`person`, `child_seat`, `item` cùng các thuộc tính `seat`, `age`, `belt`, `can_review` và cờ `occluded`).
  - `d22_wa08.jpg`, `d22_wa09.jpg`: gán cả OMS và Pose 17.
- **Gán nhãn Pose 17 điểm:** 4 ảnh `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` (`w08`, `w09`, `w13`, `w20`, Job 2 của task Pose trên CVAT).
  - Gắn skeleton 17 ID theo trái/phải ảnh (ID 1 mũi, chẵn phải ảnh, lẻ trái ảnh) cho từng `person` đủ scope (>= 6/17 điểm `visible` và >= 1 mốc đầu ID 1–5 `visible`/`occluded`), gắn thuộc tính `seat` trùng với box `person` tương ứng, và đặt `outside=1` cho các điểm ngoài khung hoặc không suy được.

## Đóng góp và kiểm chéo

- Hoàn thành gán nhãn lượt đầu (bản `exports/before/`) đúng phạm vi OMS (`w06`–`w10`) và Pose (`w08`, `w09`, `w13`, `w20`), giữ độc lập không xem bản gán lần hai của Người D trên các ảnh trùng (`w08` OMS/Pose; `w13`, `w20` Pose) trước khi export.
- Phối hợp với Reviewer (Người E) kiểm tra đối chiếu sau khi chạy checker và sửa các điểm cần chỉnh trên CVAT trước khi xuất `exports/after/`.
- **Ca đã giải quyết:**
  - `d22_wa09.jpg` (Pose `S5`, `bfbfd55b1e3ce714-p1`): Ca `UNCERTAIN_SCOPE` (`R_SCOPE`) do đối tượng nằm sát mép phải khung ảnh nên chỉ có 4 điểm `visible` (`ID 5, 6, 7, 9`), 2 điểm hông (`ID 12, 13`) đặt `occluded=1` và 11 điểm còn lại đặt `outside=1`; vì vẫn thấy mốc đầu `ID 5`, Reviewer xác nhận hợp lệ theo guideline và giữ nguyên skeleton cùng box OMS.
  - `d22_wa08.jpg`: OMS gán `person` (`2e0451039b057f52-b1`) tại `S3` là `age=child`, `belt=not_fastened` và bật `can_review=true` (`R_PENDING`); Pose `S5` đặt `outside=1` cho các khớp gối và cổ chân (`ID 14, 15, 16, 17`) nằm ngoài đáy khung ảnh, còn Pose `S3` (`2e0451039b057f52-p2`) đang đối chiếu lại điểm mũi `ID 1` (`occluded=1` với `visible` bên Người D) để chốt bản `after`.

## Bằng chứng

- Bản gán trước và sau review: `exports/before/B_oms.xml`, `exports/before/B_pose.xml` (sẽ gộp vào `exports/before/{oms,pose}.xml` và `exports/after/{oms,pose}.xml` sau khi đủ bài cả nhóm).
- Phạm vi ảnh phụ trách (`class-a`):
  - OMS: `d22_wa06.jpg`, `d22_wa07.jpg`, `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa10.jpg` (8 box, `0 ERROR`).
  - Pose: `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` (5 skeleton trong `B_pose.xml`).
- Mã annotation / log liên quan:
  - `d22_wa08.jpg`: box `person` `S3` (`2e0451039b057f52-b1`, `R_PENDING`) và pose `S3` (`2e0451039b057f52-p2`) — `qc/review_log.csv` (dòng 2–3).
  - `d22_wa09.jpg`: pose `S5` (`bfbfd55b1e3ce714-p1`, `R_SCOPE`) — `qc/review_log.csv` (dòng 4).
  - `d22_wa13.jpg`, `d22_wa20.jpg`: skeleton trong `exports/before/B_pose.xml` (`image id="2"` tại `S3`, `image id="3"` tại `S5`) — `qc/review_log.csv` (dòng 6, 10).
  - Phiếu QC & báo cáo nhóm: `qc/qc_form.csv` (mục 1–8), `report/team/group_report.md`.
