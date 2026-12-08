# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm làm bài gói ca sáng `class-a`, 20 ảnh `wa01` đến `wa20`, kích thước 960x640 theo manifest `qc/pack_manifest.jsonl`. Camera là loại nhìn hàng ghế sau Renault Zoe theo `config/seat_maps/zoe_rear.json`. Hai ghế trước `S1` và `S2` không có trong khung hình nên không gán. Chỉ gán `S3` bên trái, `S4` ở giữa và `S5` bên phải dựa vào vị trí hông. Bộ ảnh SVIRO dùng theo giấy phép CC BY-NC-SA 4.0 cho mục đích học tập.

## Before/after và ca khó

Bản `exports/before/` gộp từ phần làm của Hùng, Châu và Đạt gồm 20 ảnh OMS với 37 box và 8 ảnh Pose với 9 skeleton, chạy `oms_lab check` đạt `0 ERROR` và 7 cảnh báo `REVIEW`. Bản gán độc lập của Vinh gồm 6 ảnh với 14 box và 4 skeleton đạt `0 ERROR` và 4 cảnh báo `R_PENDING`.

Đối chiếu lượt 1 với bản độc lập của Vinh trên 5 ảnh OMS trùng nhau cho IoU từ 0.844 đến 1.000, khớp số lượng box và lớp nhãn. Các điểm đã được xử lý từ `before` sang `after`:
- Ảnh `wa04`: `A_Pose.xml` đã có skeleton `7fceb871ac636a18-p1` ở `S3` nhưng `A_OMS.xml` thiếu box `person`. Đã đối chiếu ảnh chụp CVAT của `wa04` và bổ sung box `person` ở `S3` với `age=child`, `can_review=true` vào `exports/after/oms.xml`.
- Ảnh `wa05`: kiểm tra ảnh chụp CVAT xác nhận chỉ có `item` ở `S3` và không có người ngồi nên giữ nguyên.
- Ảnh `wa17`: box `1de5b86e08166adf-b3` ở bản `before` để `age=adult` dù ngồi trong `child_seat` ở `S3`, đã sửa thành `age=child` ở bản `after`.
- Ảnh `wa13` và `wa20`: đã bổ sung skeleton cho 2 ảnh này từ bản đối chiếu của Vinh vào `exports/after/pose.xml`. Riêng `wa20`, tọa độ box `person` nằm tại `x=603.50..858.72` bên phải ảnh cùng `child_seat` ở `S5`, nên đã sửa lại `seat` từ `S3` sang `S5` cho khớp cả OMS và Pose.
- Ảnh `wa08` pose `S3` và `wa13` `belt`: đã rà soát theo ảnh gốc và giữ phương án hợp lệ trong bản cuối.

Ca pose chưa đủ scope: ảnh `wa09` có skeleton `bfbfd55b1e3ce714-p1` ở `S5` bị báo `R_SCOPE` vì chỉ có 4 điểm `visible` nhưng vẫn thấy mốc đầu `ID 5`. Theo guideline đây là ca hợp lệ, nhóm giữ nguyên box OMS và skeleton để Coach đối chiếu.

## QC và quyết định bàn giao

Phiếu QC nằm ở [qc/qc_form.csv](../../qc/qc_form.csv) và log xử lý nằm ở [qc/review_log.csv](../../qc/review_log.csv).

Sau khi hoàn thiện `exports/after/oms.xml` và `exports/after/pose.xml`, chạy `oms_lab check` và `oms_lab verify-submission` đều đạt `0 ERROR`, toàn bộ 8 mục phiếu QC đều đạt `yes`. Nhóm chốt quyết định **Release**.

## Phân công và lệnh chạy lại

Danh sách chi tiết xem tại [TEAM.md](../../TEAM.md):
- Chu Việt Hùng (`2A202603203`): Người A, gán OMS `w01`–`w05` và Pose `w01`, `w03`, `w04`, `w05`.
- Vũ Minh Châu (`2A202603102`): Người B, gán OMS `w06`–`w10` và Pose `w08`, `w09`, `w13`, `w20`.
- Bùi Công Đạt (`2A202603068`): Người C, sửa OMS `w11`–`w20` từ prelabel.
- Trần Quang Vinh (`2A202603054`): Người D, gán độc lập lần hai OMS và Pose.
- Phạm Công Bằng (`2A202603134`): Người E, Reviewer, chạy script kiểm tra, điền QC và quyết định bàn giao.

Các lệnh chạy kiểm tra:

```powershell
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
