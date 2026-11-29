# Runbook Day 14 (máy hunglocal) — bản điền sẵn

Môi trường đã dựng xong sẵn ở `/home/hung/day14-pointpillars`. File này chỉ là ghi chú thao tác
của riêng tôi, không nằm trong danh sách file chấm điểm.

## 0. Trạng thái đã làm

| Việc | Trạng thái |
|---|---|
| `.venv` (dùng lại torch 2.15.0 + numpy 2.5.5 của anaconda qua `--system-site-packages`) | xong |
| `pip install -r requirements.txt` (thêm `cvat-sdk 2.84.0`, `Pillow 13.0.0`) | xong |
| `scripts/setup_pp.py` → `third_party/PointPillars` @ `620e6b0d07`, `pretrained/epoch_160.pth` 19.4 MB | xong |
| `scripts/pp_selftest.py` (không `--data`) → `TẤT CẢ OK` (voxelize 4950 pillar, rotated IoU 0.7071) | xong |
| `python -m pytest -q` → **51 passed** | xong |
| Smoke test đường ống trên 1 frame dựng tay (120k điểm): `pp_prelabel` 1.7 s/frame, `vf_cvat prelabel --dry-run` đóng gói 1.9 MB | xong |
| CVAT local `http://localhost:8080` (`~/cvat-day2`) | đang chạy |
| `Data-VF` của Day 13 | xong — `/home/hung/Downloads/Data-VF`, 5×60 frame, có `calib.json` + 7 camera (2100 jpg) |
| `pp_selftest.py --data` → `TẤT CẢ OK` (`s05f40` 35 box, 1.1s) | xong |
| Bước buổi giảng: `out/lec.json` 185 box, `out/lec_filtered.json` 128 box, ảnh ở `out/lec_png/` và `out/lec_filtered_png/` | xong |
| Mã `--student` | xong — `2A202603324` (khớp task `D13-2A202603324` trên CVAT local và `submission/D13-2A202603324-bangA.csv` của Day 13) |
| SEED | xong — `seed_tag=82ac3100fd`. A: s03f09 s04f32 s05f31 · B: s01f10 s01f30 s01f52 s02f04 s02f25 s02f46 s03f02 s03f25 s03f51 s05f00 s05f17 s05f43 |
| Bước 2: `pred_A.json` (22+19+27 = 68 box) + `png_A/` | xong |
| Bước 3: task `D14-2A202603324-A` = http://localhost:8080/tasks/25, 68 cuboid pre-label | xong |
| `cvat-sdk` hạ xuống **2.83.0** cho khớp server CVAT 2.83.0 (bản 2.84.0 in cảnh báo không tương thích), `pytest -q` vẫn 51 passed | xong |
| Bước 4: sửa tay tập A xong (68 → 49 box: xóa 22 pre-label, tự vẽ thêm 3, 0 Track) | xong |
| Bước 5: `ref_A.json` (s03f09=17, s04f32=10, s05f31=22). Chi phí cấu hình gốc trên tập A = **11.4** (xóa 23, thêm 4, sửa 1, khớp 45/68) | xong |
| Bước 5b: commit `5b: dự đoán` = `c8e124d`, đã push trước khi có `sweep.csv` | xong |
| Bước 6: `sweep.csv` 45 cấu hình, `best_config.json` = mặc định + `score_thr=0.3`, chi phí 9.7. Leave-one-out: cấu hình chọn trùng tối ưu ở cả 3 frame | xong |
| Bước 8: `compare/*.jpg`, giảm **15%** (11.4 → 9.7) | xong |
| Bước 7: `pred_B.json` 336 box / 12 frame bằng `best_config.json` | xong |
| Bước 7 (đẩy task B lên CVAT + sửa 12 frame) | **đang chờ bạn** |

## 1. Ba biến phải đặt mỗi khi mở terminal mới

```bash
cd /home/hung/day14-pointpillars
source .venv/bin/activate
DataVF="/home/hung/Downloads/Data-VF"   # đã kiểm: 5 sequence × 60 frame
ID="2A202603324"                        # đã đối chiếu: task Day 13 của bạn là D13-2A202603324
export D14_SEED="D14-CEA1144A4E81"
export CVAT_PASSWORD='<mat-khau-cvat>'
CVAT_USER="2A202603324"              # tài khoản CVAT local đang có: 2A202603324 và hung
URL="http://localhost:8080"
```

Kiểm nhanh data trước khi chạy gì khác:

```bash
python scripts/pp_selftest.py --data "$DataVF"
```

Phải in `TẤT CẢ OK` kèm dòng `s05f40 ... box`. Nếu báo thiếu sequence/frame thì giải nén lại Data-VF.

## 2. Buổi giảng (6 frame chung, không tính điểm nhưng nên chạy để nhìn trước)

```bash
python scripts/pp_prelabel.py --data "$DataVF" --frames demo/frames_lec.txt --out out/lec.json --plot out/lec_png
python scripts/pp_prelabel.py --data "$DataVF" --frames demo/frames_lec.txt --set score_thr=0.4 --set min_points=5 --out out/lec_filtered.json --plot out/lec_filtered_png
```

Mở cùng một frame ở `out/lec_png/` và `out/lec_filtered_png/` để thấy lọc mạnh thì mất hộp thừa nào và sót vật thật nào.

## 3. Lab buổi chiều — chạy tuần tự

```bash
# B1: chọn frame theo ID + SEED (sinh d14_$ID/frames_A.txt 3 frame, frames_B.txt 12 frame). KHÔNG sửa tay hai file này.
python scripts/vf_cvat.py day14 --student "$ID" --seed "$D14_SEED" --data "$DataVF"

# B2: pre-label tập A bằng cấu hình gốc
python scripts/pp_prelabel.py --data "$DataVF" --frames "d14_$ID/frames_A.txt" --out "d14_$ID/pred_A.json" --plot "d14_$ID/png_A"

# B3: đẩy lên CVAT thành task D14-$ID-A
python scripts/vf_cvat.py prelabel --student "$ID" --task A --data "$DataVF" --boxes "d14_$ID/pred_A.json" --host "$URL" --user "$CVAT_USER"
```

**B4 (tay, trên CVAT):** mở `D14-$ID-A`, sửa cả 3 frame theo `docs/GUIDELINE.md`:
xóa hộp thừa, thêm vật bị sót bằng **Shape** (không phải Track), chỉnh lớp/tâm/kích thước/hướng, **Save**.

```bash
# B5: kéo nhãn đã sửa về làm "đáp án" để tune
python scripts/vf_cvat.py reference --student "$ID" --task A --host "$URL" --user "$CVAT_USER"
```

**B5b (tay, bắt buộc trước sweep):** viết mục 1 trong `report/individual/2A202603324_NguyenQuocHung.md`
(tham số tôi đoán giảm công sửa nhất + lý do dựa vào ảnh BEV ở `d14_$ID/png_A/`), rồi push ngay:

```bash
git remote set-url origin "https://github.com/<tai-khoan>/K5-L23-DAY14-NguyenQuocHung-2A202603324-PointPillarsPrelabel.git"
git add report/individual/2A202603324_NguyenQuocHung.md
git commit -m "5b: dự đoán"
git push -u origin main
```

Mở GitHub xác nhận commit đã lên **trước khi** chạy B6 (rubric mục 3 chấm theo lịch sử commit).

```bash
# B6: sweep trên 3 frame tập A
python scripts/pp_sweep.py --data "$DataVF" --frames "d14_$ID/frames_A.txt" --gt "d14_$ID/ref_A.json" \
  --grid score_thr=0.1,0.2,0.3,0.4,0.5 --grid min_points=0,5,10 --out "d14_$ID/sweep.csv"

# B7: pre-label tập B bằng cấu hình đã chọn, rồi đẩy lên CVAT
python scripts/pp_prelabel.py --data "$DataVF" --frames "d14_$ID/frames_B.txt" --config "d14_$ID/best_config.json" --out "d14_$ID/pred_B.json"
python scripts/vf_cvat.py prelabel --student "$ID" --task B --data "$DataVF" --boxes "d14_$ID/pred_B.json" --host "$URL" --user "$CVAT_USER"

# B8: ảnh + số liệu trước/sau trên tập A
python scripts/pp_compare.py --data "$DataVF" --frames "d14_$ID/frames_A.txt" --gt "d14_$ID/ref_A.json" \
  --tuned "d14_$ID/best_config.json" --out "d14_$ID/compare"
```

**B7 (tay):** sửa đủ **12 frame** của `D14-$ID-B` trên CVAT rồi **Save**.

```bash
# B9: xuất nhãn B rồi đo công sửa (chỉ đo sau khi lệnh xuất in "Đã ghi")
python scripts/vf_cvat.py reference --student "$ID" --task B --host "$URL" --user "$CVAT_USER"
python scripts/pp_prelabel.py --data "$DataVF" --frames "d14_$ID/frames_B.txt" --config "d14_$ID/best_config.json" --gt "d14_$ID/ref_B.json"
```

## 4. Nộp

```bash
git add "d14_$ID" report
git commit -m "Day 14: bài nộp"
git push
git rev-parse HEAD      # dán link https://github.com/<tk>/<repo>/commit/<SHA> lên LMS
```

Checklist cuối: `SUBMISSION.md` mục 4. Không commit `Data-VF`, `third_party/`, `.venv`, mật khẩu CVAT
(đã có trong `.gitignore`).

## 5. Tham số — đọc để tự quyết ở mục 1 báo cáo

Công thức chi phí: `0.3·xóa + 1.0·thêm + 0.5·sửa`, chỉ xét hộp có tâm trong 50 m, ghép hộp khi BEV IoU ≥ 0,3.
Thêm một hộp bị sót đắt gấp **3,3 lần** xóa một hộp thừa — nên tham số nào siết bớt hộp (tăng `score_thr`,
tăng `min_points`) chỉ có lợi khi ảnh BEV cho thấy hộp **thừa** nhiều hơn hộp **sót**.

| Nhóm | Tham số (mặc định) | Tác dụng | Chạy lại model? |
|---|---|---|---|
| A | `voxel_size` 0.16, `intensity_mode` clip, `intensity_scale` 1.0, `ground_mode` fixed, `delta_z` 0, `passes` 4 | đưa điểm VF về miền KITTI; `passes=4` xoay 4 lượt để phủ 360° vì model chỉ nhìn 90° trước | có (sweep chậm) |
| B | `score_thr` 0.1, `thr_car/thr_cyc/thr_ped` none, `nms_thr` 0.01, `nms_pre` 100, `max_num` 50 | ngưỡng tin cậy chung và riêng từng lớp, NMS | `score_thr`/`thr_*` dùng cache, phần còn lại chạy lại |
| C | `range_m` 50, `min_points` 0, `merge_nms_thr` 0.1, `size_pad_m` 0.1, `truck_l_min` 5.6, `truck_h_min` 2.4, `bus_l_min` 9.0, `bus_h_min` 2.8 | hậu xử lý VF; KITTI không có Truck/Bus nên hộp Car dài/cao được đổi lớp theo luật kích thước | không — sweep nhóm C rất nhanh |

Ghi đè nhanh: `--set score_thr=0.3` (lặp được). Sweep: `--grid key=v1,v2,...`.
Mẹo: nhóm C không phải chạy lại model, nên có thể thêm `--grid range_m=...`, `--grid truck_l_min=...`
vào sweep gần như miễn phí; thêm tham số nhóm A thì mỗi giá trị tốn một lượt inference × 3 frame.

Đọc kỹ phần **leave-one-out** của `pp_sweep.py`: nó chọn cấu hình trên 2 frame rồi chấm trên frame bỏ ra.
Nếu cấu hình chọn lệch xa "tốt nhất có thể" ở frame bỏ ra thì 3 frame là quá ít để tin — rubric mục 2
trừ điểm nếu báo cáo không nhắc kết quả này.

## 6. Màu trong ảnh `compare/*.jpg`

xanh lá = đúng, giữ · vàng = đúng vật nhưng phải sửa · đỏ = hộp thừa, xóa · xanh dương = vật trong nhãn của tôi mà model sót.
