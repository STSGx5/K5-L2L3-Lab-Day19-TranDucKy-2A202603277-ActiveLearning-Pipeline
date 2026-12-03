# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (YOLO26 nano, trọng số COCO), dùng chung cho baseline và mọi vòng. Cấu hình train mặc định của lab: 50 epoch, ảnh 640, `freeze=23`.
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): 30 ảnh, 100 box: `car` 77, `truck` 12, `pedestrian` 11.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** Dùng init --seed 42, công cụ chọn 20 ảnh trải đều 7 đoạn ghi (R01, R02, R03, R07, R08, R09, R10, mỗi đoạn 2–3 ảnh, các ảnh cùng đoạn cách nhau trên 3 giây) để tập train đầu có nhiều tình huống khác nhau. Tôi giữ nguyên danh sách, không thay ảnh nào.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có): [TỰ ĐIỀN: các trường hợp ngoài bảng của GUIDELINE mà bạn đã tự quyết, kèm ID ảnh. Nếu không có, ghi `Không có, tôi chỉ áp dụng đúng GUIDELINE`.]

## 2. Kết quả từng phase

Tất cả đo trên cùng bộ test 30 ảnh đã chốt (`labels/test.xml` + `labels/test.sha256`) và cùng weight `yolo26n.pt`. Baseline là YOLO26 COCO chưa train, lớp `person` được tính là `pedestrian`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Phase | Ảnh train | mAP50 | Precision | Recall | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0,794 | 0,827 | 0,810 | 0,906 | 0,599 | 0,877 |
| round0 | 20 | 0,771 | 0,830 | 0,830 | 0,927 | 0,547 | 0,838 |
| round1 | 35 | 0,823 | 0,824 | 0,840 | 0,937 | 0,709 | 0,824 |
| round2 | 50 | 0,815 | 0,817 | 0,850 | 0,938 | 0,696 | 0,812 |

(Số liệu lấy từ `results/*/metrics.json`. Nên thay bảng này bằng bảng do `py tools/al.py summary` sinh ra trong `results/summary.md` nếu khác định dạng.)

Số TP / FP / FN theo lớp trên bộ test:

| Phase | car TP/FP/FN | truck TP/FP/FN | pedestrian TP/FP/FN |
|---|---|---|---|
| baseline | 66 / 9 / 11 | 8 / 7 / 4 | 7 / 1 / 4 |
| round0 | 72 / 9 / 5 | 6 / 7 / 6 | 5 / 1 / 6 |
| round1 | 71 / 11 / 6 | 8 / 6 / 4 | 5 / 1 / 6 |
| round2 | 72 / 11 / 5 | 8 / 6 / 4 | 5 / 2 / 6 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | [điền: x / 15] | [điền từ `labels/round1.edits.json`] | `d19_060` (0,893), `d19_288` (0,875), `d19_086` (0,870). [Giả thuyết: xem ảnh và viết lý do, ví dụ vật nhỏ, ngược sáng, xe bị che, khó phân biệt car/truck.] |
| round2 | [điền: x / 15] | [điền từ `labels/round2.edits.json`] | `d19_129` (0,855), `d19_207` (0,823), `d19_093` (0,811). [Giả thuyết: như trên.] |

Cách lấy số: chạy `type labels\round1.edits.json` và `type labels\round2.edits.json` trong PowerShell, các khóa là `kept`, `adjusted`, `relabeled`, `added`, `deleted`. Chưa hoàn thành vòng 3 (tự chọn, không tính điểm), nên bảng chỉ có hai dòng.

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp): sau vòng 2, mAP50 là 0,815, cao hơn baseline (0,794) khoảng 0,021. Theo lớp: `car` tăng từ 0,906 lên 0,938; `truck` tăng từ 0,599 lên 0,696; `pedestrian` giảm từ 0,877 xuống 0,812. Vòng 0 (20 ảnh) còn thấp hơn baseline (0,771 so với 0,794), vòng 1 (35 ảnh) đạt cao nhất (0,823), vòng 2 giảm nhẹ về 0,815.
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao? `truck` cải thiện nhiều nhất so với round0 (0,547 → 0,696) và so với baseline (+0,097). `pedestrian` là lớp duy nhất thấp hơn baseline ở cả ba vòng train. [Giả thuyết cần bạn kiểm tra và viết lại: COCO đã học lớp `person` từ rất nhiều dữ liệu, còn 50 ảnh train của lab ít người đi bộ nhỏ; lớp `truck` hưởng lợi vì định nghĩa `truck` của GUIDELINE (van thân kín, pickup có thùng...) khác COCO nên cần dữ liệu riêng.]
- **Lỗi theo ID ảnh** (kết quả round2, từ `results/round2/test_predictions.csv`):
  - *Bỏ sót (FN):* `d19_266.jpg` bị bỏ sót 3 vật: 2 `pedestrian` (cao 43 px và 27 px) và 1 `car` (cao 31 px). [Giả thuyết cần xác nhận trên ảnh: vật nhỏ và ở xa, gần ngưỡng 16 px; tập train ít ví dụ người đi bộ nhỏ.] Ví dụ khác: `d19_024.jpg`, `truck` cao 16 px (đúng ngưỡng tối thiểu), model dự đoán thành `car` (IoU 0,64).
  - *Nhận nhầm (FP):* `d19_184.jpg`, model dự đoán `truck` (độ tin cậy 0,51, cao 75 px) trên vật mà nhãn test là `car` (IoU 0,93), tức là nhầm lớp chứ không phải phát hiện thừa. Tương tự `d19_220.jpg` (dự đoán `car` trên vật nhãn là `truck`, IoU 0,86). [Giả thuyết: ranh giới car/truck theo GUIDELINE (pickup, van) khó với model nhỏ và ít dữ liệu.]
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0? Ảnh vòng 0 được chọn trải đều 7 đoạn ghi (mỗi đoạn 2–3 ảnh). Model chọn tập trung hơn: vòng 1 gồm R07 (6 ảnh), R08 (4), R03 (2), R01 (2), R09 (1); vòng 2 gồm R03 (4), R08 (3), R01 (3), R10 (2), R02 (1), R09 (1), R07 (1). [Bổ sung bằng lời của bạn: nhìn các ảnh model chọn có điểm chung gì, ví dụ nhiều xe, vật nhỏ, ngược sáng.]

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Cả hai loại lỗi đều xuất hiện ở round2 (FN = 15, FP = 19), nên không cần ghi `N/A`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào? Bộ test chỉ có 100 box: 77 `car`, 12 `truck`, 11 `pedestrian`. Với `truck` và `pedestrian`, thêm hoặc mất một vật phát hiện đúng làm AP50 thay đổi vài điểm phần trăm, nên chênh lệch nhỏ (ví dụ mAP50 vòng 1 là 0,823 và vòng 2 là 0,815) không đủ để kết luận vòng nào tốt hơn. Test lấy từ ít đoạn ghi nên chưa phản ánh đa dạng cảnh ngoài thực tế. Mỗi vòng chỉ train một lần (không lặp nhiều seed), nên chưa đo được độ dao động giữa các lần train.
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ? [TỰ VIẾT: dừng ở vòng 2 vì ...; nếu có thêm 2 giờ tôi sẽ ... (ví dụ làm vòng 3 để xem mAP có tăng nữa không, gán thêm test cho lớp `truck` và `pedestrian`, chạy lại vài seed để đo độ dao động).]