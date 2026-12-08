# Báo cáo cá nhân Day 22 OMS

- Họ và tên: Bùi Công Đạt
- MSSV: `2A202603068`
- Nhóm: Nhóm 67, L2 ca sáng `class-a`
- Vai trò: Người C — Sửa OMS từ `work_noisy.xml` (`w11`–`w20`)

## Phần việc phụ trách

Tôi phụ trách rà soát và sửa toàn bộ nhãn khởi tạo từ `data/prelabels/work_noisy.xml` cho 10 ảnh `wa11` đến `wa20` trên CVAT, loại bỏ các lỗi cố ý của prelabel như sai mã ghế hoặc thiếu thuộc tính rồi xuất `C_oms.xml`.

## Đóng góp và kiểm chéo

- Hoàn thành sửa 10 ảnh `wa11`–`wa20` với tổng cộng 23 bounding box, gồm `person`, `child_seat` (cả ghế trống tại `wa16`, `wa17`, `wa18`, `wa20`) và `item` (`wa12`, `wa13`, `wa19`), tất cả đều dùng đúng ghế `S3`, `S5` theo `zoe_rear_v1`.
- Đối chiếu chéo với bản gán độc lập của Người D trên `wa11`, `wa13`, `wa15`, `wa17` đạt IoU từ 0.844 đến 1.000.
- Phối hợp với Reviewer xử lý các điểm phát hiện sau kiểm chéo: sửa `age=adult` sang `age=child` cho box `1de5b86e08166adf-b3` ở `wa17`, kiểm lại `belt` ở `wa13` và xác nhận lại ghế `S3`/`S5` ở `wa20`.

## Bằng chứng

- Kết quả `oms_lab check` trên `C_oms.xml`: 10 ảnh, 23 box, `0 ERROR`, 5 `R_PENDING` (`wa13`, `wa15`, `wa17`, `wa18`, `wa20`).
- Mã annotation tiêu biểu: `865da63d190cf090-b1`, `-b2` (`wa11`), `a227a59d85cedf62-b1`..`-b3` (`wa13`), `74ee075b719f8332-b1`..`-b3` (`wa15`), `1de5b86e08166adf-b1`..`-b3` (`wa17`).
- Hồ sơ nhóm liên quan: [exports/before/oms.xml](../../exports/before/oms.xml), [qc/review_log.csv](../../qc/review_log.csv), [report/team/group_report.md](group_report.md).
