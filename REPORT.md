# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603111
Link fork GitHub: https://github.com/quangnam974252002/K5-L2L3-Lab-Day18-DomainGap-Augmentation.git
Nơi train và thiết bị (CPU/GPU): Google colab, GPU T4.

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Đối chiếu với nhãn sơ bộ, tập test giữ 142 box, xóa 1; tập train giữ 147 box, xóa 30; không có box nào được chỉnh hoặc thêm. Ở r045, r047 và r049, các box bị loại sát mép dưới kéo dài đến đáy ảnh, trùng vùng đầu xe/nắp capo của camera chứ không phải xe trong cảnh. Trường hợp khó là r060 và r077: phải phân biệt xe trên đường với vùng xe bị cắt ở mép ảnh và phần đầu xe tiền cảnh; cần xem ngữ cảnh toàn ảnh trước khi giữ box.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 62.0

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only |  60.0 | 59.4 | 60.5 | 83.4 |
| synth_only | 33.5 | 37.3 | 29.6 | 95.5 |

Baseline chỉ synthetic đạt AP50 95.5 trên ảnh mô phỏng nhưng 33.5 trên ảnh thật, tạo gap 62.0 điểm. Ảnh r028 là ví dụ khó: nhiều xe nhỏ và người đứng gần nhau bị bỏ sót; riêng synth_only bỏ sót 17 box ở ảnh này. Ảnh thật có góc nhìn camera xe, bóng đổ và vật thể chồng lấp; ảnh simulator có ánh sáng, kết cấu và bố cục cảnh khác nên điểm trên synth không đại diện cho ảnh thật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

`thu1` trộn 30 ảnh thật với 200 synthetic, không augmentation; giả thuyết thêm bối cảnh giúp tăng AP50 thật, kết quả 60.1 (+12.1 so với real_only). `thu2` giảm synthetic còn 100 để kiểm tra lượng ít hơn; AP50 là 59.2 (+11.2 so với real_only), thấp hơn thu1 0.9 điểm. Hai lượt dùng seed 0, không lọc điều kiện thời tiết. Lần sau nên cố định số ảnh rồi đổi riêng augmentation.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.


| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 60.0 | 59.4 | 60.5 | 52.4 | 76.5 | 83.4 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 33.5 | 37.3 | 29.6 | 24.5 | 83.3 | 95.5 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 57.1 | 63.4 | 50.8 | 50.3 | 82.8 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 57.0 | 61.4 | 52.7 | 50.3 | 80.9 | 99.8 |