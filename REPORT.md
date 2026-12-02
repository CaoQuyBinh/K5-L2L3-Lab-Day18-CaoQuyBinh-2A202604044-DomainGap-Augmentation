# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202604044
Link fork GitHub: https://github.com/CaoQuyBinh/K5-L2L3-Lab-Day18-CaoQuyBinh-2A202604044-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Train local trên máy cá nhân Windows, thiết bị CPU. Cấu hình YOLO26n dùng 480x480, batch size 8, freeze 10, workers 2.

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Đã rà 24 ảnh thật dùng để so cấu hình và 30 ảnh thật dùng để train bằng các trang offline. So với nhãn gán sẵn, tập test: giữ 142 box, chỉnh 0 box, thêm 0 box, xóa 1 box; tập train: giữ 154 box, chỉnh 0 box, thêm 2 box, xóa 23 box. Tập train cuối có 143 box car và 13 box person, còn tập test có 110 box car và 32 box person. Lỗi gán sẵn dễ thấy là các vùng chân trời hoặc phần thấp của ảnh bị bao như car, ví dụ các box ở đáy r045/r047/r050/r053; trường hợp khó quyết định xuất hiện ở r058, nơi hai người đứng gần các xe và cần phân biệt người khỏi vật thể nền. Hai ảnh được dẫn để rà và soát là r028.jpg trong tập test và r058.jpg trong tập train.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.1

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 51.5 | 60.3 | 42.6 | 90.0 |
| synth_only | 37.7 | 46.4 | 29.0 | 99.8 |

Theo hàng synth_only, AP50 trên ảnh mô phỏng là 99.8 nhưng AP50 trên ảnh thật chỉ 37.7; vì vậy AP50 synth trừ AP50 thật là 62.1 điểm. So với real_only ở AP50 thật 51.5, synth_only thấp hơn 13.8 điểm. Có thể thấy mô hình chệch khi bỏ sót người và xe ở các ảnh thật do khác biệt hình ảnh, ví dụ các vật ở mép/rìa khung hình trong r011.jpg, r019.jpg và r028.jpg. Ảnh thật có ánh sáng, độ phơi sáng, cây cối, biển báo và góc máy đường phố thực, trong khi ảnh mô phỏng tổng hợp có hình nền và hình dáng xe/người đồng nhất, ít nhiễu, vì vậy mô hình đạt rất cao trên synth nhưng kém ổn định trên thật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Lượt baseline real_only dùng 30 ảnh thật, 0 ảnh synthetic, không augmentation, 400 bước tương ứng 100 epoch theo cấu hình YOLO, ảnh 480, freeze 10, batch 8, seed 0, CPU, thời gian train 684 giây. Giả thuyết là tập thật đã rà sẽ tạo baseline nhận diện bền hơn; kết quả AP50 thật 51.5, AP50 synth 90.0. Lượt baseline synth_only dùng 0 ảnh thật và 448 ảnh synthetic, không augmentation, 400 bước tương ứng 8 epoch theo cấu hình YOLO, batch 8, seed 0, CPU, thời gian train 948 giây; giả thuyết là nhiều synthetic giúp học đặc trưng tổng quát nhưng không tránh domain gap, kết quả AP50 thật 37.7 và AP50 synth 99.8, AP50 thật thấp hơn real_only 13.8 điểm.

Lượt thử thu1: giả thuyết trộn thêm nhiều synthetic sẽ bổ sung biến thể và cải thiện AP50 trên thật. Cấu hình không lọc night/rain/fog, không loại ảnh, không augmentation, thêm 200 ảnh synthetic vào 30 ảnh thật; seed 1, 400 bước tương ứng 14 epoch theo cấu hình YOLO, batch 8, ảnh 480, freeze 10, CPU, thời gian train 584 giây. Kết quả AP50 thật 55.4 (car 66.1, person 44.8), recall 51.4 và precision 77.7; tăng 3.9 điểm so với real_only. Hình thu1_batch cho thấy các batch hỗn hợp và box vẫn bao đúng xe/người, nhưng synthetic là phép trộn thưa/mỏng so với thực nên chưa chắc mang lại cải thiện ổn định. Không chuyển sang augmentation đơn giản hay nâng cao thêm trong repo hiện tại.

Lượt thử thu2: từ kết quả thu1, giả thuyết giảm synthetic từ 200 xuống 100 có thể cân bằng thực/synthetic tốt hơn. Cấu hình không lọc đặc biệt, không loại ảnh và không augmentation, dùng 30 ảnh thật cộng 100 ảnh synthetic; seed 0, 400 bước tương ứng 24 epoch theo cấu hình YOLO, batch 8, ảnh 480, freeze 10, CPU, thời gian train 809 giây. Cách lọc synthetic: không áp dụng night/rain/fog/min_car/min_person/exclude, chỉ giới hạn số lượng synthetic theo trường count. Kết quả AP50 thật 59.2 (car 65.5, person 53.0), recall 54.9 và precision 78.0. Lượt này tốt nhất trong các lượt đã train nên giữ làm cấu hình hiện tại. Hình thu2_batch cho thấy batch hỗn hợp synthetic/thật; vì không bật offline augmentation nên không có tệp thu2_augmented.jpg.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 51.5 | 60.3 | 42.6 | 55.6 | 70.5 | 90.0 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 37.7 | 46.4 | 29.0 | 29.6 | 89.4 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 59.2 | 65.5 | 53.0 | 54.9 | 78.0 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 55.4 | 66.1 | 44.8 | 51.4 | 77.7 | 99.7 |

Cấu hình đã chọn là thu2: 30 ảnh thật, 100 ảnh synthetic, không augmentation; 400 bước, imgsz 480, freeze 10, seed 0, batch 8, CPU. So với real_only, AP50 thật tăng 7.7 điểm (59.2 trừ 51.5), car tăng 5.2 điểm và person tăng 10.4 điểm. Kết quả AP50 synth 99.8 gần như giữ nguyên, nên mức tăng chủ yếu xuất hiện trên tập thật. Tuy nhiên việc chọn cấu hình được thực hiện trên cùng 24 ảnh thật dùng để đánh giá nhiều lượt là rủi ro overfitting theo tập lựa chọn; một bộ test độc lập hoặc nhiều seed sẽ cần được dùng để xác nhận cấu hình không chỉ quá khớp vào 24 ảnh này.
