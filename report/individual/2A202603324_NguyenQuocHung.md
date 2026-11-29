# Báo cáo Day 14 — Nguyen Quoc Hung — 2A202603324


- Mã học viên dùng với `--student`: `2A202603324`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: voxel_size
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): box thừa nhiều

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 23 | 4 | 1 | 11.4 |
| `best_config.json` | 14 | 5 | 1 | 9.7 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.3`. Các tham số khác giữ mặc định.
- Sweep 45 cấu hình (`score_thr` × `min_points` × `voxel_size`, xem `sweep.csv`). Chi phí tốt nhất của từng `voxel_size`:
  `0.08` → 48.5 (thêm 45) · `0.16` → 9.7 (thêm 5) · `0.32` → 46.4 (thêm 39). `min_points` 0 và 5 cho cùng chi phí 9.7, `min_points=10` lên 10.7.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s03f09: cấu hình chọn {'score_thr': '0.3', 'min_points': '0', 'voxel_size': '0.16'} → 3.7 (tốt nhất có thể 3.7)
  s04f32: cấu hình chọn {'score_thr': '0.3', 'min_points': '0', 'voxel_size': '0.16'} → 3.2 (tốt nhất có thể 3.2)
  s05f31: cấu hình chọn {'score_thr': '0.3', 'min_points': '0', 'voxel_size': '0.16'} → 2.8 (tốt nhất có thể 2.8)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: không. tôi chọn vì không còn sự lựa chọn

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603324/compare/s03f09.jpg)

- `scripts/pp_compare.py` báo giảm **15%** công sửa trên tập A (11.4 → 9.7). Theo frame: s03f09 4.6 → 3.7; s04f32 4.0 → 3.2; s05f31 2.8 → 2.8.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: sai, còn thiếu và sai nhiều box

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603324/frames_B.txt --config d14_2A202603324/best_config.json --gt d14_2A202603324/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 190 | 8 | 5 | 67.5 |

`pred_B.json` 336 box / 12 frame, `ref_B.json` 154 box, khớp 146. Số box theo lớp (pred → ref): Car 238 → 129, Cyclist 85 → 19, Pedestrian 13 → 3, Truck 0 → 2, Bus 0 → 1.

- Loại box tốn công sửa nhất ở tập B: box Car

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): model KITTI không có Truck/Bus, chỉ 3 frame tune
