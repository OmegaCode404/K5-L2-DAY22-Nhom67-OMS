# Báo cáo cá nhân Day 22 OMS

- Họ và tên: Phạm Công Bằng
- MSSV: `2A202603134`
- Nhóm: Nhóm 67, L2 ca sáng `class-a`
- Vai trò: Người E, Reviewer

## Phần việc phụ trách

Tôi phụ trách rà soát seat map `zoe_rear_v1` cho toàn bộ 20 ảnh OMS và 8 ảnh Pose, chạy bộ lệnh `oms_lab` kiểm tra bản trước và sau review, lập phiếu QC 4 tại `qc/qc_form.csv`, ghi `qc/review_log.csv` và chốt quyết định bàn giao cho nhóm.

## Đóng góp và kiểm chéo

Tôi đã chạy `oms_lab normalize` và `oms_lab check` trên đủ 4 phần đã nộp của Hùng (`A_OMS.xml`, `A_Pose.xml`), Châu (`B_oms.xml`, `B_pose.xml`), Đạt (`C_oms.xml`) và bản gán độc lập của Vinh (`oms_indep_NguoiD_Vinh.xml`, `pose_indep_NguoiD_Vinh.xml`). Kết quả cả 4 bản đều đạt `0 ERROR`.

Khi đối chiếu chéo và rà soát tổng thể, các ca cần xử lý sang bản `after` đã được ghi nhận gồm:
- Ảnh `wa04`: `A_Pose.xml` có skeleton `7fceb871ac636a18-p1` ở `S3` nhưng `A_OMS.xml` thiếu box `person` tương ứng, cần bổ sung để khớp schema bản cuối.
- Ảnh `wa05`: cần đối chiếu ảnh gốc do manifest có `pose_required=true` nhưng bản OMS mới có `item` ở `S3` và bản pose chưa có skeleton.
- Ảnh `wa17`: box `1de5b86e08166adf-b3` bên bản Đạt đang để `age=adult` dù ngồi trong `child_seat` ở `S3` và đã bật `can_review`, tôi yêu cầu sửa thành `age=child` ở bản `after`.
- Ảnh `wa13`: bản Đạt để `belt=not_fastened` cho trẻ ở `S3` còn bản Vinh để `unknown` do vùng tối, đã đưa vào review log để chốt thống nhất trên ảnh gốc.
- Ảnh `wa13` và `wa20` phần pose: `B_pose.xml` đang thiếu skeleton của 2 ảnh này, riêng `wa20` lệch ghế `S3` bên OMS của Đạt với `S5` bên pose của Vinh nên cần đối chiếu ảnh gốc trước khi xuất bản cuối.
- Ảnh `wa09`: skeleton `bfbfd55b1e3ce714-p1` ở `S5` báo `R_SCOPE` với 4 điểm `visible` và có mốc đầu `ID 5`, tôi xác nhận hợp lệ theo quy tắc `UNCERTAIN_SCOPE` và giữ nguyên.

## Bằng chứng

- Kết quả chạy `oms_lab check` trên phần của Hùng: 5 ảnh, 6 box, 4 pose, `0 ERROR`, `0 REVIEW`.
- Kết quả chạy `oms_lab check` trên phần của Châu: 7 ảnh, 8 box, 5 pose, `0 ERROR`, 2 `REVIEW` (`R_PENDING` ở `wa08` và `R_SCOPE` ở `wa09`).
- Kết quả chạy `oms_lab check` trên phần của Đạt: 10 ảnh, 23 box, `0 ERROR`, 5 `R_PENDING` (`wa13`, `wa15`, `wa17`, `wa18`, `wa20`).
- Đối chiếu IoU lượt 1 với bản độc lập của Vinh trên `wa08`, `wa11`, `wa13`, `wa15`, `wa17` đạt 0.844 đến 1.000.
- Hồ sơ đối chiếu và quyết định bàn giao lưu tại [qc/qc_form.csv](../../qc/qc_form.csv), [qc/review_log.csv](../../qc/review_log.csv) và [report/team/group_report.md](group_report.md).
