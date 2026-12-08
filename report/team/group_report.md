# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm làm bài gói ca sáng `class-a`, 20 ảnh `wa01` đến `wa20`, kích thước 960x640 theo manifest `qc/pack_manifest.jsonl`. Camera là loại nhìn hàng ghế sau Renault Zoe theo `config/seat_maps/zoe_rear.json`. Hai ghế trước `S1` và `S2` không có trong khung hình nên không gán. Chỉ gán `S3` bên trái, `S4` ở giữa và `S5` bên phải dựa vào vị trí hông. Bộ ảnh SVIRO dùng theo giấy phép CC BY-NC-SA 4.0 cho mục đích học tập.

## Before/after và ca khó

Kiểm tra sơ bộ các phần đã nộp trước của nhóm đều đạt `0 ERROR`:
- Châu làm `wa06`–`wa10` OMS và pose `wa08`, `wa09`: 8 box, 5 pose, 2 cảnh báo `REVIEW`.
- Đạt làm `wa11`–`wa20` OMS: 23 box, 5 cảnh báo `R_PENDING`.
- Vinh gán độc lập `wa08`, `wa11`, `wa13`, `wa15`, `wa17` OMS và `wa08`, `wa13`, `wa20` pose: 14 box, 4 pose, 4 cảnh báo `R_PENDING`.
- Phần của Người A từ `wa01` đến `wa05` đang chờ bổ sung để gộp đủ 20 ảnh.

Đối chiếu lượt 1 của Châu, Đạt với bản độc lập của Vinh trên 5 ảnh OMS trùng nhau cho IoU từ 0.844 đến 1.000, khớp số lượng box và lớp nhãn. Các điểm cần chốt sang bản `after`:
- Ảnh `wa17`: box `1de5b86e08166adf-b3` bên bản Đạt đang để `age=adult` dù ngồi trong `child_seat` ở `S3` và đã bật `can_review`. Bản Vinh gán `child`, nên sửa thành `child` ở bản cuối.
- Ảnh `wa13`: bản Đạt để `belt=not_fastened` cho trẻ ở `S3`, bản Vinh để `unknown` do vùng tối. Nhóm kiểm lại ảnh gốc để thống nhất một nhãn.
- Ảnh `wa13` và `wa20` phần pose: `B_pose.xml` đang thiếu skeleton của 2 ảnh này, trong khi bản Vinh đã có đủ. Riêng `wa20` cần xem lại ảnh gốc vì bản OMS của Đạt gán người ở `S3` còn pose của Vinh ghi `S5`.
- Ảnh `wa08` pose `S3`: Châu để mũi `ID 1` là `occluded`, Vinh để `visible`, các điểm còn lại khớp.

Ca pose chưa đủ scope: ảnh `wa09` có skeleton `bfbfd55b1e3ce714-p1` ở `S5` bị báo `R_SCOPE` vì chỉ có 4 điểm `visible` nhưng vẫn thấy mốc đầu `ID 5`. Theo guideline đây là ca hợp lệ, nhóm giữ nguyên box OMS và skeleton để Coach đối chiếu.

## QC và quyết định bàn giao

Phiếu QC nằm ở [qc/qc_form.csv](../../qc/qc_form.csv) và log xử lý nằm ở [qc/review_log.csv](../../qc/review_log.csv).

Trạng thái hiện tại tạm thời là **Hold** vì còn thiếu phần `wa01`–`wa05` của Người A và cần sửa lỗi tuổi ở `wa17`, bổ sung pose `wa13`, `wa20`. Sau khi gộp đủ 20 ảnh OMS, 8 ảnh Pose và chạy `oms_lab check` bản `after` đạt `0 ERROR`, nhóm đề xuất **Release**.

## Phân công và lệnh chạy lại

Danh sách thành viên xem tại [TEAM.md](../../TEAM.md). Các lệnh chạy kiểm tra:

```powershell
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
