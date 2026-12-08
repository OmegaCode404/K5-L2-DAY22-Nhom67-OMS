# Báo cáo cá nhân Day 22 OMS

- **Họ và tên**: Trần Quang Vinh
- **MSSV**: `2A202603054`
- **Nhóm**: Nhóm 67 (`K5-L2-DAY22-Nhom67-OMS`) — Ca sáng (`class-a`)
- **Vai trò**: Người D — Gán nhãn độc lập lần hai (OMS & Pose 17) và phối hợp kiểm chéo với Reviewer

## Phần việc phụ trách

Thực hiện gán nhãn độc lập lần hai trực tiếp từ bộ ảnh JPEG gốc của gói ca sáng (`class-a-student`), không sử dụng tệp prelabel `work_noisy.xml` và không mở xem bản gán lần đầu của các thành viên khác trước khi cả hai lượt cùng xuất XML:

- **OMS (5 ảnh chỉ định — 14 bounding box)**:
  - `d22_wa08.jpg`: 3 box (`person` trẻ em tại `S3`, `child_seat` tại `S3`, `person` người lớn tại `S5`).
  - `d22_wa11.jpg`: 2 box (`person` người lớn tại `S3` và `S5`).
  - `d22_wa13.jpg`: 3 box (`person` trẻ sơ sinh tại `S3`, `child_seat` sơ sinh tại `S3`, túi xách `item` tại `S5`).
  - `d22_wa15.jpg`: 3 box (`person` người lớn tại `S3`, `person` trẻ em tại `S5`, `child_seat` tại `S5`).
  - `d22_wa17.jpg`: 3 box (`person` trẻ em tại `S3`, `child_seat` tại `S3`, `child_seat` trống tại `S5`).
- **Pose 17 điểm (3 ảnh chỉ định — 4 skeleton)**:
  - `d22_wa08.jpg`: 2 skeleton (`person` tại `S3` và `S5`).
  - `d22_wa13.jpg`: 1 skeleton (`person` trẻ sơ sinh tại `S3`).
  - `d22_wa20.jpg`: 1 skeleton (`person` trẻ em tại `S5`; ghế sơ sinh tại `S3` trống nên không vẽ skeleton).
- Kiểm tra trực tiếp trên giao diện CVAT (`app.cvat.ai`), hiệu chỉnh lại tọa độ các mốc đầu (`ID 1–5`) trên `d22_wa08.jpg`, `d22_wa13.jpg` và các khớp thân dưới (`ID 12–17`) trên `d22_wa20.jpg`, xuất định dạng `CVAT for images 1.1`, làm sạch thẻ `<meta>` và chạy `oms_lab check` đạt `0 ERROR` trước khi bàn giao cho Người E.

## Đóng góp và kiểm chéo

- **Kiểm chéo độc lập**:
  - Đối chiếu chéo nhãn OMS với **Người B** trên `d22_wa08.jpg` và với **Người C** trên nhóm ảnh có prelabel nhiễu `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg` (nhằm phát hiện các lỗi cố ý từ `work_noisy.xml` như gán nhầm mã ghế `S1`/`S2` không tồn tại trên camera `zoe_rear_v1`, thiếu `can_review=true` ở trẻ em, hoặc bỏ sót `child_seat` trống).
  - Đối chiếu chéo nhãn Pose 17 điểm với **Người B** trên `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` theo đúng quy ước trái/phải của khung ảnh (ID chẵn `2–16` bên phải ảnh, ID lẻ `3–17` bên trái ảnh).
- **Ca khó tiêu biểu đã giải quyết (`d22_wa13.jpg`)**:
  - Ảnh có vùng tối sâu ở băng ghế sau và nắng chiếu gắt tạo bóng đổ trên tựa lưng ghế `S5`.
  - Trên `S3`: xác định rõ đối tượng trong nôi là trẻ sơ sinh tổng hợp của SVIRO (`person`, `age=child`, bật `can_review=true`, đặt `belt=unknown` do không đủ căn cứ quan sát dây đai nôi, `occluded=1` do mũi giày chạm biên dưới `y=639`); đồng thời đánh giá đủ điều kiện scope Pose (16/17 điểm `visible`, tai trái ảnh `ID 5` đặt `occluded=1`) nên gán đầy đủ skeleton `seat=S3`.
  - Trên `S5`: tách chính xác biên trái phần thân túi xách tối màu (`item`, `seat=S5`, `bbox=[578.0, 313.0, 824.0, 558.0]`, `occluded=0`), loại trừ vệt bóng đổ hình vòm của quai túi in lên lưng ghế (`x=538..577`) để không làm sai lệch IoU.
- **Nguồn tài liệu và công cụ sử dụng**:
  - Tuân thủ `docs/GUIDELINE.md`, `config/seat_maps/zoe_rear.json` và `STUDENT_LAB.md`.
  - Có sử dụng công cụ AI (`Antigravity`) hỗ trợ cài đặt gói dữ liệu, tạo ảnh nâng sáng kèm lưới tọa độ để quan sát biên vật thể trong vùng tối và chạy lệnh kiểm định `oms_lab`; toàn bộ 5 ảnh OMS và 3 ảnh Pose đều được kiểm tra, tinh chỉnh thủ công lại trên CVAT và rà soát bằng mắt.

## Bằng chứng

- **Kết quả tự kiểm trên bộ nhãn độc lập (`reports/indep_d/summary.json`)**:
  - Lệnh chạy:
    ```bash
    python -m oms_lab normalize --input work/indep_d --manifest work/images.jsonl --out work/indep_d_norm
    python -m oms_lab check --input work/indep_d_norm --out reports/indep_d --config config/lab.yaml --fail-on-confirmed-errors
    ```
  - Kết quả: `{"n_images": 6, "n_boxes": 14, "n_poses": 4, "n_error": 0, "n_review": 4}` (4 cảnh báo `R_PENDING` hợp lệ tương ứng với 4 box `age=child` đã bật `can_review=true`).
- **Danh mục mã annotation tiêu biểu đã bàn giao cho Người E**:
  - `d22_wa08.jpg`: `2e0451039b057f52-b1` (`person`, `S3`, `child`, `can_review=true`), `2e0451039b057f52-b2` (`child_seat`, `S3`), `2e0451039b057f52-b3` (`person`, `S5`, `adult`), `2e0451039b057f52-p1` (pose `S3`), `2e0451039b057f52-p2` (pose `S5`, điểm `14, 15, 16, 17` đặt `outside=1` do gối và cổ chân nằm ngoài đáy khung ảnh).
  - `d22_wa11.jpg`: `865da63d190cf090-b1` (`person`, `S3`, `adult`), `865da63d190cf090-b2` (`person`, `S5`, `adult`; vùng sáng giữa sàn xe là nắng chiếu lên thảm cố định, không gán `item`).
  - `d22_wa13.jpg`: `a227a59d85cedf62-b1` (`person`, `S3`, `child`, `belt=unknown`, `can_review=true`), `a227a59d85cedf62-b2` (`child_seat`, `S3`), `a227a59d85cedf62-b3` (`item`, `S5`), `a227a59d85cedf62-p1` (pose `S3`, 16 điểm `visible`, `ID 5` `occluded=1`).
  - `d22_wa15.jpg`: `74ee075b719f8332-b1` (`person`, `S3`, `adult`), `74ee075b719f8332-b2` (`person`, `S5`, `child`, `can_review=true`), `74ee075b719f8332-b3` (`child_seat`, `S5`).
  - `d22_wa17.jpg`: `1de5b86e08166adf-b1` (`person`, `S3`, `child`, `can_review=true`), `1de5b86e08166adf-b2` (`child_seat`, `S3`), `1de5b86e08166adf-b3` (`child_seat` trống tại `S5`).
  - `d22_wa20.jpg`: `693a2f20979fcd5f-p1` (pose `S5`, 16 điểm `visible`, `ID 4` `occluded=1`).
- **Hồ sơ nhóm liên quan**: Kết quả đối chiếu giữa bản gán độc lập của Người D và bản `exports/before/` được tổng hợp trong `qc/review_log.csv`, `exports/after/` và `report/team/group_report.md`.
