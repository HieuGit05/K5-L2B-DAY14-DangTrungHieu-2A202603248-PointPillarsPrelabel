# Báo cáo Day 14 — Dang Trung Hieu — 2A202603248

- Mã học viên dùng với `--student`: `2A202603248`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): trên tập A, box thừa nhiều hơn hẳn box bị sót (cấu hình gốc: 64 box phải xóa, chỉ 2 box phải thêm). Vì vậy tôi dự đoán tăng `score_thr` để lọc bớt box thừa sẽ giảm công sửa nhiều nhất.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 64 | 2 | 7 | 24.7 |
| `best_config.json` | 15 | 11 | 2 | 16.5 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5 (`min_points` giữ 0). Lưới sweep: `score_thr` = 0.1, 0.2, 0.3, 0.4, 0.5 × `min_points` = 0, 5, 10.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f49: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.1 (tốt nhất có thể 6.6)
  s03f47: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.8 (tốt nhất có thể 5.8)
  s05f30: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 4.9 (tốt nhất có thể 3.6)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: cấu hình `score_thr=0.5` không ổn định hoàn toàn. Khi giữ s05f30 làm frame kiểm tra, hai frame còn lại chọn `score_thr=0.4` thay vì 0.5, và chi phí trên s05f30 là 4.9, cao hơn mức tốt nhất có thể (3.6). Tôi vẫn chọn 0.5 vì ngưỡng này loại được nhiều box thừa nhất (số box phải xóa giảm từ 64 xuống 15).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603248/compare/s03f47.jpg)

Ảnh `s03f47`: trái là cấu hình gốc (xóa 31, thêm 1, sửa 2 → 11.3), phải là `best_config.json` (xóa 6, thêm 4, sửa 0 → 5.8).

| Frame | Chi phí gốc | Chi phí `best_config.json` |
|---|---:|---:|
| s01f49 | 8.2 | 7.1 |
| s03f47 | 11.3 | 5.8 |
| s05f30 | 5.2 | 3.6 |
| **Tổng** | **24.7** | **16.5** |

- `scripts/pp_compare.py` báo giảm 33% công sửa trên tập A (24.7 → 16.5).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: dự đoán đúng. Khi tăng `score_thr` từ 0.1 lên 0.5, số box phải xóa giảm nhiều hơn số box phải thêm tăng lên: xóa giảm 64 → 15 (bớt 49 × 0.3 = 14.7), thêm tăng 2 → 11 (tốn thêm 9 × 1.0 = 9.0), sửa giảm 7 → 2 (bớt 5 × 0.5 = 2.5). Tổng chi phí giảm từ 24.7 xuống 16.5.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603248/frames_B.txt --config d14_2A202603248/best_config.json --gt d14_2A202603248/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 37 | 14 | 9 | 29.6 |

12 frame, 122 vật trong 50 m; model dự đoán 145 box, khớp 108.

Phân theo lớp (trong 50 m):

| | Car | Truck | Bus | Cyclist | Pedestrian |
|---|---:|---:|---:|---:|---:|
| Thêm (vật bị sót) | 3 | 5 | 2 | 2 | 2 |
| Xóa (box thừa, theo lớp model dự đoán) | 15 | – | – | 21 | 1 |
| Sửa (theo lớp đúng) | 6 | 2 | – | – | 1 |

- Loại box tốn công sửa nhất ở tập B: box Cyclist thừa. Đây là loại có nhiều box nhất trong bảng (21 box phải xóa), nên dù mỗi box chỉ tốn 0.3, tổng vẫn là 21 × 0.3 = 6.3 trên 29.6. Mức này cao hơn các nhóm còn lại: Truck bị sót 5 × 1.0 = 5.0, Car thừa 15 × 0.3 = 4.5, Car bị sót 3 × 1.0 = 3.0, Car cần sửa 6 × 0.5 = 3.0.

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):
  - Chỉ có 3 frame để tune, quá ít để chắc chắn cấu hình tốt chung. Leave-one-out đã cho thấy điều này: khi giữ s05f30 làm frame kiểm tra, hai frame còn lại chọn `score_thr=0.4` chứ không phải 0.5. Vì vậy `best_config.json` có thể chưa phải cấu hình tốt nhất cho tập B.
  - Model được train trên KITTI, không có lớp Truck/Bus, nên không thể tự đoán ra hai lớp này. Trên tập B, toàn bộ Truck/Bus bị sót đều phải thêm tay (5 Truck + 2 Bus = 7.0 trên tổng 29.6), và các Truck model bắt được (dưới dạng Car) đều phải sửa lại lớp. Chỉnh `score_thr` hay `min_points` không khắc phục được lỗi này.
- Nghi vấn khi gán nhãn (UNCERTAIN_CLASS):
  - Tập A, s01f49: xe van trắng cao khoảng 2.5 m phía trước — Bus/Truck, chọn Bus. Theo guideline, xe cao hơn 2.1 m thì không còn là Car. Nhìn camera, đây là xe chở khách chứ không phải xe chở hàng, nên tôi xếp vào nhóm minibus chở khách → Bus.
  - Tập B, s05f46: xe van xanh cao khoảng 2.3 m phía trước bên phải — để Car. Nhìn camera, đây là van chở người, không phải van chở hàng hay minibus, nên theo guideline tôi để Car. Box sau khi hạ xuống mặt đường cao 2.27 m, hơi vượt ngưỡng 2.1 m của Car, nên đây vẫn là trường hợp nghi vấn giữa Car và Bus.
  - Tập B, s03f07: xe van trắng nhỏ phía sau và xe van in chữ chở hàng phía trước — chọn Truck. Nhìn camera, cả hai đều là van chở hàng; xe phía trước còn in chữ quảng cáo hàng hóa trên thân. Theo guideline, van chở hàng / bán tải → Truck.
