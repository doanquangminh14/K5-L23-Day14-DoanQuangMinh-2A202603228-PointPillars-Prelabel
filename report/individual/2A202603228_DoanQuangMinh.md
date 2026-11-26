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
| `best_config.json` | 15 | 7 | 5 | 14.0 |

- Tham số đã đổi trong `best_config.json`: `score_thr`: 0.1 -> 0.3; `min_points`: 0 -> 10
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  - s01f01: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 8.7 (tốt nhất có thể 8.7)
  - s04f15: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 3.0 (tốt nhất có thể 3.0)
  - s05f26: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 2.3 (tốt nhất có thể 2.3)
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình rất ổn định. Trên cả 3 lượt leave-one-out, khi chọn cấu hình tốt nhất từ 2 frame thì trên frame kiểm tra còn lại nó luôn đạt điểm tối ưu tuyệt đối (trùng khớp với kết quả oracle tốt nhất có thể). Do đó cấu hình này tổng quát hóa rất tốt trên tập A và tôi tự tin chọn nó.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_228/compare/s05f26.jpg)

- `scripts/pp_compare.py` báo giảm 20% công sửa trên tập A (từ 17.6 xuống 14.0).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 là hoàn toàn chính xác. Việc tăng `score_thr` từ 0.1 lên 0.3 kết hợp với `min_points = 10` đã loại bỏ được 12 hộp thừa (số hộp cần xóa giảm từ 27 xuống 15, tiết kiệm 12 × 0.3 = 3.6 điểm). Đồng thời, việc lọc chặt hơn không hề làm mất thêm vật thể thật nào (số hộp thêm vẫn giữ nguyên ở mức 7, số hộp sửa giữ nguyên ở mức 5), giúp tổng chi phí sửa chữa giảm trọn vẹn 20%.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_228/frames_B.txt --config d14_228/best_config.json --gt d14_228/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 178 | 13 | 12 | 72.4 |

- Loại box tốn công sửa nhất ở tập B: Box thừa cần xóa (178 box, chiếm 53.4 điểm trên tổng 72.4 điểm chi phí, tương đương ~73.7%). Dù mỗi thao tác xóa chỉ bị tính 0.3 điểm phạt nhưng số lượng box thừa dự đoán vẫn rất nhiều (chủ yếu là box nhiễu ở lề đường, cây cối hoặc các xe buýt/xe tải bị model chia tách thành nhiều box nhỏ), khiến người gán nhãn mất nhiều thời gian để rà soát và bấm xóa. Ngoài ra, việc thêm 13 box bị bỏ sót (tốn 13.0 điểm) cũng đòi hỏi nhiều công sức vẽ mới và căn chỉnh kỹ lưỡng trên 3 mặt cắt Top/Side/Front.

## 5. Giới hạn

- **Kích thước tập tinh chỉnh quá nhỏ (chỉ 3 frame tune):** Việc tìm kiếm tham số tối ưu chỉ dựa trên 3 frame của tập A tiềm ẩn nguy cơ overfit vào mật độ và ngữ cảnh giao thông của 3 frame đó, có thể không phản ánh bao quát hết các điều kiện đa dạng của 12 frame tập B.
- **Khoảng cách miền dữ liệu (Domain Gap) giữa KITTI và VF LiDAR:** Mô hình PointPillars được huấn luyện trên tập KITTI (chỉ nhìn 90° phía trước, chỉ có 3 lớp Car, Cyclist, Pedestrian). Khi áp dụng lên dữ liệu LiDAR 360° của VF, mô hình bỏ sót nhiều người đi bộ/người đi xe đạp ở khoảng cách xa và hoàn toàn không nhận biết được các lớp phương tiện lớn như xe buýt (`Bus`) hay xe tải (`Truck`), dẫn tới việc gán nhầm thành nhiều hộp Car nhỏ hoặc bỏ sót hoàn toàn.
- **Công thức chi phí sửa chỉ mang tính ước lượng tương đối:** Chi phí tính theo `0.3·xóa + 1.0·thêm + 0.5·sửa` là mô hình hóa bằng quy ước số lượng thao tác, chưa phản ánh đúng 100% thời gian thực tế mà người gán nhãn phải bỏ ra trên CVAT (chẳng hạn thao tác xoay yaw ở góc nghiêng, căn chỉnh chiều dài/rộng trên các mặt cắt Top/Side/Front thường tốn thời gian hơn nhiều so với việc chỉ đổi nhãn).
