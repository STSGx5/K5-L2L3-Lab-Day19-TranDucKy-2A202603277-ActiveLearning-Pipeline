# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (YOLO26 nano, trọng số COCO), dùng chung cho baseline và mọi vòng. Cấu hình train của lab: 50 epoch, ảnh 640, `freeze=23`.
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): 30 ảnh, 100 box: `car` 77, `truck` 12, `pedestrian` 11.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** Dùng init --seed 42, công cụ chọn 20 ảnh trải đều 7 đoạn ghi (R01, R02, R03, R07, R08, R09, R10, mỗi đoạn 2–3 ảnh, các ảnh cùng đoạn cách nhau trên 3 giây) để tập train đầu có nhiều tình huống khác nhau. Tôi giữ nguyên danh sách, không thay ảnh nào.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có): Không có quy ước riêng ngoài `docs/GUIDELINE.md`. Tôi áp dụng cùng một hướng dẫn cho bộ test và cả ba vòng train, trong đó pickup thùng thấp được gán `car`.

## 2. Kết quả từng phase

Tất cả đo trên cùng bộ test 30 ảnh đã chốt (`labels/test.xml` và `labels/test.sha256`) và cùng weight `yolo26n.pt`. Baseline là YOLO26 COCO chưa train, lớp `person` được tính là `pedestrian`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.794 | 0.827 | 0.810 | 0.818 | 0.906 | 0.599 | 0.877 |
| round0 | 20 | 0.771 | 0.830 | 0.830 | 0.830 | 0.927 | 0.547 | 0.838 |
| round1 | 35 | 0.823 | 0.824 | 0.840 | 0.832 | 0.937 | 0.709 | 0.824 |
| round2 | 50 | 0.815 | 0.817 | 0.850 | 0.833 | 0.938 | 0.696 | 0.812 |

Số TP / FP / FN theo lớp (từ `results/*/metrics.json`):

| Model | car TP/FP/FN | truck TP/FP/FN | pedestrian TP/FP/FN |
|---|---|---|---|
| baseline | 66 / 9 / 11 | 8 / 7 / 4 | 7 / 1 / 4 |
| round0 | 72 / 9 / 5 | 6 / 7 / 6 | 5 / 1 / 6 |
| round1 | 71 / 11 / 6 | 8 / 6 / 4 | 5 / 1 / 6 |
| round2 | 72 / 11 / 5 | 8 / 6 / 4 | 5 / 2 / 6 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 39 / 20 / 4 / 7 / 10 | `d19_060` (0,893), `d19_288` (0,875), `d19_086` (0,870). Điểm bất định cao nghĩa là các box của ảnh có độ tin cậy gần 0,5, tức model chưa chắc vật đó có đúng là xe hoặc người, hoặc chưa chắc là `car` hay `truck`. |
| round2 | 15 / 15 | 25 / 9 / 3 / 8 / 8 | `d19_129` (0,855), `d19_207` (0,823), `d19_093` (0,811). Cùng lý do như vòng 1. |

Cả hai vòng tôi duyệt đủ 15/15 ảnh model chọn. Trong 73 box model gợi ý ở vòng 1, tôi giữ nguyên 39 box (53%), chỉnh 20, đổi lớp 4 và xóa 10; ngoài ra phải vẽ thêm 7 box model bỏ sót. Ở vòng 2, trong 45 box gợi ý, tôi giữ nguyên 25 (56%), chỉnh 9, đổi lớp 3, xóa 8 và thêm 8. Tỉ lệ giữ nguyên chỉ hơn một nửa, nên nhãn gợi ý giúp tiết kiệm công nhưng vẫn cần soát kỹ từng ảnh. Số box thêm và xóa cho thấy model vừa bỏ sót vật vừa đánh dấu thừa.

Tôi dừng ở vòng 2 nên bảng không có dòng round3.

## 4. Phân tích

- **So sánh model sau train với baseline COCO** (dùng AP50 theo từng lớp): sau vòng 2, mAP50 là 0,815, cao hơn baseline (0,794) khoảng 0,021. Theo lớp, `car` tăng từ 0,906 lên 0,938, `truck` tăng từ 0,599 lên 0,696 và `pedestrian` giảm từ 0,877 xuống 0,812. Vòng 0 (20 ảnh) còn thấp hơn baseline (0,771), vòng 1 (35 ảnh) cao nhất (0,823) và vòng 2 giảm nhẹ về 0,815.
- Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao? `truck` cải thiện nhiều nhất: từ 0,547 ở vòng 0 lên 0,696 ở vòng 2, và cao hơn baseline 0,097. Tôi cho rằng nguyên nhân là định nghĩa `truck` của lab (van thân kín, xe có thùng chuyên dụng) khác với lớp truck của COCO, nên cần dữ liệu gán theo hướng dẫn riêng. `pedestrian` kém nhất và là lớp duy nhất thấp hơn baseline ở cả ba vòng train. Giả thuyết của tôi là model COCO đã học lớp `person` từ lượng dữ liệu rất lớn, trong khi 50 ảnh train của lab chứa ít người đi bộ, nhiều người nhỏ và đứng thành nhóm. Bộ test chỉ có 11 box `pedestrian` nên giả thuyết này chưa được kiểm chứng chắc chắn.
- **Lỗi theo ID ảnh** (kết quả round2, từ `results/round2/test_predictions.csv`):
  - *Bỏ sót (FN):* `d19_266.jpg` bị bỏ sót 3 vật: 2 `pedestrian` (cao 43 px và 27 px) và 1 `car` (cao 31 px). Ảnh là con phố nhà dân, vài người đứng cạnh cốp mở của một chiếc SUV đỗ ở phía xa bên phải và một chiếc xe khác đỗ liền kề. Giả thuyết: vật nhỏ, ở xa, xếp sát nhau và bị che một phần bởi xe và vali nên độ tin cậy thấp hơn ngưỡng 0,25. Một ví dụ khác là `d19_024.jpg`: `truck` cao đúng 16 px bị dự đoán thành `car` (IoU 0,64), do vật quá nhỏ nên model khó phân biệt hai lớp.
  - *Nhận nhầm (FP):* `d19_184.jpg`, model dự đoán `truck` (độ tin cậy 0,51, cao 75 px) trên một chiếc pickup mà nhãn test là `car` (IoU 0,93), nên đây là nhầm lớp chứ không phải phát hiện thừa. Giả thuyết: theo `GUIDELINE`, pickup thùng thấp phải gán `car`, nhưng model (và COCO) dễ coi pickup là `truck`, nên lỗi này phản ánh ranh giới car/truck mà 50 ảnh train chưa đủ ví dụ để học. Tương tự, `d19_220.jpg` có dự đoán `car` trên vật nhãn là `truck` (IoU 0,86).
- Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0? Ảnh vòng 0 được chọn trải đều 7 đoạn ghi (mỗi đoạn 2–3 ảnh). Model chọn tập trung hơn: vòng 1 gồm R07 (6 ảnh), R08 (4), R03 (2), R01 (2), R09 (1); vòng 2 gồm R03 (4), R08 (3), R01 (3), R10 (2), R02 (1), R09 (1), R07 (1). Tiêu chí của model là độ bất định, không phải độ đa dạng của đoạn ghi, nên các đoạn có cảnh khó (R07, R08, R03) được chọn nhiều hơn.

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Ở round2, cả hai loại lỗi đều xuất hiện (FN = 15, FP = 19), nên không cần ghi `N/A`.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào? Bộ test chỉ có 100 box: 77 `car`, 12 `truck`, 11 `pedestrian`. Với `truck` và `pedestrian`, thêm hoặc mất một vật phát hiện đúng làm AP50 thay đổi vài điểm phần trăm, nên chênh lệch nhỏ (mAP50 vòng 1 là 0,823 và vòng 2 là 0,815) không đủ để kết luận vòng nào tốt hơn. Test lấy từ ít đoạn ghi nên chưa phản ánh đa dạng cảnh ngoài thực tế, và mỗi vòng chỉ train một lần nên tôi chưa đo được độ dao động giữa các lần train. Vì vậy tôi chỉ kết luận xu hướng chung: vòng 1 và 2 tốt hơn vòng 0, còn việc vòng 2 không cao hơn vòng 1 chưa chắc là thật.
- Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ? Tôi dừng ở vòng 2 vì đã hoàn thành đủ baseline, round0, round1, round2 như rubric yêu cầu, còn vòng 3 là tự chọn và không tính điểm. Nếu có thêm hai giờ, tôi sẽ làm vòng 3 để xem mAP có tăng tiếp không, gán thêm ảnh test chứa `truck` và `pedestrian` để số liệu hai lớp này đỡ nhiễu, và train lại vài lần với seed khác nhau để biết chênh lệch giữa các vòng có vượt quá độ dao động hay không.
