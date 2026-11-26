# Báo cáo Day 14 — Đoàn Quang Minh — 2A202603228

- Mã học viên dùng với `--student`: `228`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (dự đoán tăng lên khoảng `0.3` hoặc `0.4`).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV trong `d14_228/png_A/` và số liệu đo cấu hình gốc cho thấy số hộp thừa cần xóa rất lớn (27 hộp, tốn 8.1 điểm phạt), áp đảo so với số hộp cần thêm (7 hộp, 7.0 điểm). Mô hình PointPillars tạo ra nhiều hộp ảo có độ tin cậy thấp ở hai bên lề đường và cây cối. Khi tăng `score_thr` lên khoảng 0.3 - 0.4, mô hình sẽ lọc bỏ được phần lớn các hộp thừa này, giúp giảm mạnh chi phí xóa. Dù việc lọc mạnh hơn có thể làm sót thêm một số ít vật thể ở xa (mỗi hộp thêm phạt 1.0), nhưng mức giảm chi phí từ việc bớt 27 hộp thừa là rất lớn, do đó tổng chi phí sửa sẽ giảm đáng kể.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 27 | 7 | 5 | 17.6 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_228/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_228/frames_B.txt --config d14_228/best_config.json --gt d14_228/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
