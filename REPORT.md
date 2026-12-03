# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số:2A202603247

Link fork GitHub: (https://github.com/Hung-1812/K5-L2-Lab-Day18-TranThanhHung-2A202603247-DomainGap-Augmentation)

Nơi train và thiết bị (CPU/GPU): Google Colab GPU

## 1. Dữ liệu và rà nhãn

Tập test gồm 24 ảnh thật, với 107 box `car` và 24 box `person`. So với nhãn gán sẵn, kết quả có 130 box giữ nguyên, 1 box chỉnh, 0 box thêm và 12 box xóa.

Tập train gồm 30 ảnh thật, với 143 box `car` và 14 box `person`. Kết quả rà nhãn có 144 box giữ nguyên, 2 box chỉnh, 11 box thêm và 31 box xóa.

Một lỗi gán nhãn phổ biến là đánh nhầm người đi xe đạp hoặc xe máy thành `person`, tạo box quá lớn hoặc thiếu box đối với vật nhỏ. Trong ảnh `r015.jpg`, nhiều người và xe nằm gần nhau, khiến việc phân biệt các vật thể và box che khuất trở nên khó. Trong ảnh `r026.jpg`, một số người ở xa dễ bị nhầm hoặc bỏ sót do kích thước nhỏ.

Trong tập train, `r049.jpg` có hai người nhỏ cần rà kỹ; `r062.jpg` có xe nằm sát mép ảnh và dễ cần điều chỉnh box chính xác.

## 2. Baseline và domain gap

Domain gap (điểm AP50): **64.5**

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 43.9 | 61.1 | 26.7 | 78.5 |
| synth_only | 35.3 | 46.3 | 24.4 | 99.8 |

Mô hình `synth_only` đạt AP50 thật là 35.3, thấp hơn 8.6 điểm so với `real_only` là 43.9. Ngược lại, `synth_only` đạt AP50 synthetic rất cao ở mức 99.8. Domain gap được tính bằng hiệu giữa AP50 synthetic và AP50 thật của chính hàng `synth_only`: 99.8 - 35.3 = **64.5 điểm AP50**.

Trong `results/synth_only_misses.jpg`, có thể thấy model bỏ sót một số vật thể ở ảnh thật, ví dụ người hoặc xe nhỏ ở xa và gần mép khung hình, như trường hợp tương ứng trong `r014.jpg`. Ảnh thật có ánh sáng, kết cấu, bóng đổ, che khuất và giao thông đa dạng hơn, trong khi ảnh synthetic có chất lượng mô phỏng và bố cảnh có tính nhân tạo; sự khác biệt này làm model dự đoán kém hơn khi chuyển từ synthetic sang ảnh thật.

## 3. Quá trình thử nghiệm

Ở lượt `thu1`, giả thuyết là thêm ảnh mô phỏng sẽ bổ sung dữ liệu đa dạng cho ảnh thật. Lượt này dùng 30 ảnh thật và 200 ảnh synthetic, không augmentation. Kết quả AP50 thật đạt 53.3, cao hơn 9.4 điểm so với `real_only`, nên quyết định giữ hướng trộn hai nguồn dữ liệu.

Ở `thu2`, số ảnh synthetic giảm còn 100 để ảnh thật chiếm tỉ trọng lớn hơn. Giả thuyết là mô hình sẽ ít lệch sang phong cách mô phỏng, nhưng AP50 thật giảm từ 53.3 xuống 51.9. Vẫn giữ augmentation ở mức mặc định và chuyển sang thử một phép biến đổi đơn giản riêng biệt.

Ở `thu3`, giữ 100 ảnh synthetic và thêm lật ngang `fliplr=0.5`. Giả thuyết là phép lật phù hợp vì vật thể xuất hiện ở cả hai bên đường. AP50 thật giảm từ 51.9 xuống 50.8, nên không sử dụng lật ngang làm thay đổi chính cho lượt sau. Trong `results/thu3_batch.jpg`, box và vật thể nhìn chung vẫn rõ, tuy vật thể nhỏ hoặc ở xa vẫn có thể bị bỏ sót.

Ở `thu4`, giữ 100 ảnh synthetic, lật ngang và thêm biến đổi histogram offline cho synthetic. Giả thuyết là chuyển màu synthetic gần ảnh thật sẽ thu hẹp domain gap. Kết quả AP50 thật chỉ đạt 49.5, thấp hơn `thu3` 1.3 điểm. Trong `results/thu4_augmented.jpg`, ảnh synthetic sau biến đổi đổi màu rõ rệt nhưng vật thể và box vẫn được giữ. `results/thu4_batch.jpg` cho thấy box xe và người chủ yếu rõ ở vùng trung tâm, còn vật thể nhỏ hoặc bị che vẫn dễ bỏ sót.

Các lượt không thực hiện lọc synthetic theo ngày, mưa, sương hoặc số lượng vật thể. Tổng cộng đã thử hai mức synthetic là 200 và 100 ảnh, thêm một lượt augmentation đơn giản bằng lật ngang và một lượt nâng cao bằng biến đổi histogram offline.

## 4. Kết quả và kết luận

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 43.9 | 61.1 | 26.7 | 78.5 |
| synth_only | 35.3 | 46.3 | 24.4 | 99.8 |
| thu1 | 53.3 | 68.6 | 38.0 | 99.4 |
| thu2 | 51.9 | 66.9 | 36.8 | 99.8 |
| thu3 | 50.8 | 63.6 | 38.0 | 99.5 |
| thu4 | 49.5 | 60.7 | 38.3 | 99.8 |

Cấu hình được chọn là `thu1`, sử dụng 30 ảnh thật và 200 ảnh synthetic mà không augmentation hoặc biến đổi offline. Cấu hình này đạt AP50 thật 53.3, cao nhất trong các lượt thử và cao hơn 9.4 điểm so với `real_only`. AP50 `car` đạt 68.6, cao hơn `real_only` 7.5 điểm; AP50 `person` đạt 38.0, cao hơn `real_only` 11.3 điểm.

Giới hạn là tất cả cấu hình được chọn dựa trên cùng 24 ảnh thật trong tập test. Do tập dữ liệu dùng để đánh giá nhỏ và được dùng lặp lại cho nhiều lượt, kết quả có thể phụ thuộc vào các đặc trưng của tập này và chưa chứng minh hoàn toàn khả năng tổng quát trên ảnh thật mới. Cần kiểm tra lại `thu1` trên tập chấm riêng không tham gia quá trình lựa chọn cấu hình.
