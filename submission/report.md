# Báo cáo QC Day 21 · DMS (`day21-g03`)

## 1. Tổng quan gói dữ liệu
- **Gói nhóm:** `day21-g03` (`driver_id=drv-g03`, `face_uid=<clip_id>-drv`).
- **Quy mô kiểm tra:** 3 video cabin tổng hợp CFR 30 fps (1.440 state frames: `g03-c1`, `g03-c2`, `g03-c3`), 12 ảnh landmark (9 ảnh tổng hợp + 3 ảnh mặt người thật LaPa `g03-c1r`, `g03-c2r`, `g03-c3r`, tổng 600 điểm mốc), và 1 bản gán độc lập overlap cho `g03-c1` (`-r2`: 480 frames + 3 ảnh tổng hợp = 150 điểm).

## 2. Số liệu trước và sau khi sửa (Before vs. After)

| Chỉ số | Lượt đầu (`before`) | Lượt sau (`after`) |
|---|---:|---:|
| Blocker | 0 | **0** |
| Error | 23 | **0** |
| Review | 2 | 12 |
| Tổng số flag | 25 | 12 |
| `BAD_GROUP` (error) | 12 | **0** |
| `EVENT_DURATION` (error / review) | 7 / 2 | **0** / 2 |
| `EVENT_STATE_CONFLICT` (error) | 2 | **0** |
| `EYE_AGGREGATE_MISMATCH` (error) | 2 | **0** |
| `VISIBILITY_MIN` (review) | 0 | 10 |
| **Quyết định QC** | **Rework (batch)** | **Release** |

Tỉ lệ lỗi đã xác nhận theo từng tầng (không cộng mẫu số):
- **Lượt đầu (`before`):** `A_state_frames` = 45/1440 (3,13%), `A_landmark_points` = 600/600 (100% do thiếu `group_id`), `B_events` = 7/12 (58,33%) → **Rework (batch)**.
- **Lượt sau (`after`):** `A_state_frames` = 0/1440 (0%), `A_landmark_points` = 0/600 (0%), `B_events` = 0/5 (0%), `critical_unresolved` = 0 → **Release**.

## 3. Phân tích các ca khó và cách xử lý
1. **Thiếu nhóm landmark (`BAD_GROUP`, 12 ảnh):** Ở lượt đầu, box `face` và 7 cụm skeleton chưa được gộp chung `group_id`. Đã sửa bằng cách gộp toàn bộ 1 box + 7 skeleton trên mỗi ảnh vào `group_id=1` trên CVAT.
2. **Mắt bất đối xứng (`g03-c1`, frame 188–193):** `eye_left=closed`, `eye_right=open` nhưng lượt đầu để `eye=open` và `eyes_closed_event=true` (gây đồng thời `EYE_AGGREGATE_MISMATCH`, `EVENT_STATE_CONFLICT`, `EVENT_DURATION`). Đã sửa theo guideline §4.1: `eye=unknown`, `review_reason=asymmetric`, `can_review=true`, `eyes_closed_event=false`.
3. **Tay che một mắt (`g03-c3`, frame 174–192):** `eye_left=occluded`, `eye_right=open` → sửa `eye=occluded`, `eyes_closed_event=unknown`, `review_reason=occlusion`, `can_review=true`.
4. **Sự kiện ngắn hơn ngưỡng & xung đột state:** Các đoạn chớp mắt ngắn (< 16 frame ở `c1`, `c2`, `c3`), ngáp 29 frame (< 30 frame ở `c1` 126–154) và `phone_event=true` khi `gaze!=phone` (`c2` 10–29) đã được sửa về `false`.
5. **Sự kiện chạm biên cuối clip (`c1` 466–479 và `c3` 472–479):** Giữ `eyes_closed_event=true` và gắn `review_reason=partial_event`, `can_review=true` để công cụ ghi trạng thái `pending` theo đúng §4.2.
6. **Ảnh thật LaPa đeo kính râm (`g03-c2r`):** Ước lượng vị trí 2 cụm mắt sau kính ở trạng thái `occluded` kèm `visibility_reason=sunglasses` (không đặt `outside` để giữ tọa độ theo §4.4).

## 4. Đo đồng thuận (Overlap `g03-c1` vs `g03-c1-r2`) & phân xử
- **State frames (480 frames):** `eye_left`, `eye_right`, `eye`, `mouth`, `head`, `gaze`, `phone_event` đều đạt đồng thuận **100%** (Cohen's kappa = 1.0 cho các trường có nhiều lớp).
- **Events:** Khớp tuyệt đối 1/1 sự kiện dương tính `eyes_closed [18, 33]` (`tIoU = 1.0`, sai số biên = 0 frame). 4 chênh lệch (`FP=4` ở bản overlap) là các đoạn ngắn hơn ngưỡng đã được phân xử và loại bỏ ở bản `after`.
- **Landmarks (3 ảnh chung = 150 điểm):** 140/140 điểm có tọa độ đều nằm trong dung sai cho phép (**NME = 0,00295**, `coord_errors = 0`), 10 điểm thiếu ở bản overlap.

## 5. Hạn chế
- Bài thực hành làm cá nhân nên bản overlap (`-r2`) không hoàn toàn độc lập giữa hai người khác nhau.
- Media chủ yếu là dữ liệu tổng hợp (`synthetic_rgb`, `simulated_gray`), không đại diện đầy đủ cho điều kiện camera NIR thực tế.
- Bộ kiểm tra tự động chỉ phát hiện vi phạm cấu trúc/quy tắc (`accuracy: not_evaluated`), không thay thế đánh giá độ chính xác so với gold.
