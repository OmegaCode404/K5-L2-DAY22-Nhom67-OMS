# Báo cáo cá nhân Day 22 OMS

- Họ và tên: Chu Việt Hùng
- MSSV: `2A202603203`
- Nhóm: Nhóm 67, L2 ca sáng `class-a`
- Vai trò: Người A — Gán OMS (`w01`–`w05`) và Pose 17 (`w01`, `w03`, `w04`, `w05`)

## Phần việc phụ trách

Tôi phụ trách gán nhãn từ ảnh trống trên CVAT cho 5 ảnh đầu tiên của gói ca sáng `class-a`:
- OMS: `wa01`, `wa02`, `wa03`, `wa04`, `wa05`.
- Pose 17 điểm: `wa01`, `wa03`, `wa04`, `wa05`.

## Đóng góp và kiểm chéo

- Hoàn thành gán nhãn và xuất `A_OMS.xml` (5 ảnh, 6 box) và `A_Pose.xml` (4 ảnh, 4 skeleton) theo đúng seat map `zoe_rear_v1`, chỉ dùng `S3` và `S5`.
- Ảnh `wa03` có 2 `person` người lớn ở `S3` (`belt=unknown`) và `S5` (`belt=not_fastened`), đã gán đủ 2 box OMS và 2 skeleton Pose tương ứng (`9a8d59567e9aa209-p1` với 12 điểm `visible` và `9a8d59567e9aa209-p2` với 6 điểm `visible`).
- Phối hợp với Reviewer kiểm tra lại `wa04` (bổ sung box `person` tương ứng với skeleton `S3`) và rà soát `wa05` theo manifest.

## Bằng chứng

- Kết quả `oms_lab check` trên `A_OMS.xml` và `A_Pose.xml`: 5 ảnh, 6 box, 4 pose, `0 ERROR`, `0 REVIEW`.
- Mã annotation tiêu biểu: `4dd4babc76e23466-b1`, `4dd4babc76e23466-p1` (`wa01`), `9a8d59567e9aa209-b1`, `9a8d59567e9aa209-b2` (`wa03`), `7fceb871ac636a18-b1`, `7fceb871ac636a18-p1` (`wa04`).
- Hồ sơ nhóm liên quan: [exports/before/oms.xml](../../exports/before/oms.xml), [exports/before/pose.xml](../../exports/before/pose.xml), [report/team/group_report.md](group_report.md).
