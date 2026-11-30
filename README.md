# 6451071061_Lab2

Họ tên: Đinh Công Vinh Quang – MSSV: 6451071061 – Môn: Khai thác dữ liệu (LAB2)

## Đối chiếu file với mẫu báo cáo

Tên file: `6451071061_LAB2_Bai<X>.ipynb` (mỗi Câu một file).

### Bài 2 (Trang 15-16) – Adult Income
| Câu | File | Nội dung |
|---|---|---|
| 1 | Bai2_Cau1 | Nhập dữ liệu, số lượng huấn luyện / kiểm thử |
| 2 | Bai2_Cau2 | Tiền xử lý: xóa '?', xóa fnlwgt, nối dữ liệu |
| 3 | Bai2_Cau3 | Độ tương đồng Pearson (heatmap) |
| 4 | Bai2_Cau4 | Tách features / labels |
| 5 | Bai2_Cau5 | One-hot vector |
| 6 | Bai2_Cau6 | Tách huấn luyện / kiểm thử |
| 7 | Bai2_Cau7 | Cây ID3 + ma trận nhầm lẫn + biểu diễn cây |
| 8 | Bai2_Cau8 | Cây CART |
| 9 | Bai2_Cau9 | Naïve Bayes |
| 10 | Bai2_Cau10 | So sánh các mô hình |

### Bài 4 (Trang 26) – Red Wine Quality (làm lại từ yêu cầu 3)
| Câu | File | Nội dung |
|---|---|---|
| 3 | Bai4_Cau3 | Đọc dữ liệu + Pearson |
| 4 | Bai4_Cau4 | Tách features / labels (quality) |
| 5 | Bai4_Cau5 | One-hot (dữ liệu toàn số) |
| 6 | Bai4_Cau6 | train_test_split 70% / 30% |
| 7 | Bai4_Cau7 | ID3 |
| 8 | Bai4_Cau8 | CART |
| 9 | Bai4_Cau9 | Naïve Bayes |
| 10 | Bai4_Cau10 | So sánh |

### Bài 5 (Trang 26, 27) – Heart Disease
| Câu | File | Nội dung |
|---|---|---|
| a) | Bai5_CauA | Nhập dữ liệu, xóa dòng trống, sửa tên cột |
| 3 | Bai5_Cau3 | Pearson |
| 4 | Bai5_Cau4 | Tách features / labels (target) |
| 5 | Bai5_Cau5 | One-hot |
| 6 | Bai5_Cau6 | train_test_split 70% / 30% |
| 7 | Bai5_Cau7 | ID3 |
| 8 | Bai5_Cau8 | CART |
| 9 | Bai5_Cau9 | Naïve Bayes |
| 10 | Bai5_Cau10 | So sánh |

### Bài 6 (Trang 27) – Mushroom (làm lại từ yêu cầu 4)
| Câu | File | Nội dung |
|---|---|---|
| 4 | Bai6_Cau4 | Đọc dữ liệu, tách features / labels (class) |
| 5 | Bai6_Cau5 | One-hot |
| 6 | Bai6_Cau6 | train_test_split 70% / 30% |
| 7 | Bai6_Cau7 | ID3 |
| 8 | Bai6_Cau8 | CART |
| 9 | Bai6_Cau9 | Naïve Bayes |
| 10 | Bai6_Cau10 | So sánh |

### Bài 7 (Trang 27-31) và Bài 2 (Trang 32)
| Mục | File | Nội dung |
|---|---|---|
| Bài 7 | Bai7 | Nhận dạng số viết tay (sklearn digits, cây ID3) + 2 ảnh tự chụp |
| Bài 2 (Trang 32) | BaiThem2 | Bài tập thêm 2: tính F-measure của các bài tập cơ bản |

## Chuẩn bị chạy (Google Colab)
1. Upload notebook cần chạy lên Colab, rồi upload các file dữ liệu vào thư mục làm việc (biểu tượng thư mục bên trái):
   `adult_data.csv`, `adult_test.csv`, `winequality-red.csv`, `heart.csv`, `mushrooms.csv`; riêng Bai7 cần thêm 2 ảnh `test_image_Bai7.jpg` (số 1) và `test_image_Bai7_1.jpg` (số 2).
2. Runtime -> Run all.
3. Chụp màn hình **toàn màn hình**, thấy taskbar kèm **ngày giờ** và dòng `Đinh Công Vinh Quang - 6451071061` cùng kết quả của Câu đó.

## Ghi chú
- Mỗi notebook tự chạy lại các bước trước (ô "Chuẩn bị") nên chạy độc lập được.
- Cây ID3 dùng `DecisionTreeClassifier(criterion="entropy")`, CART dùng `criterion="gini"` (đúng theo hướng dẫn). Hình cây chỉ hiển thị 3 mức đầu cho dễ đọc (cây đầy đủ của Adult có hơn 10 nghìn nút).
- Bài 7 dùng bộ chữ số viết tay có sẵn trong sklearn (`load_digits`, ảnh 8x8) đúng như tài liệu, nên không cần tải dữ liệu từ GitHub.
- Ngưỡng đen/trắng trong Bài 7 được chỉnh từ 110 xuống 95 cho phù hợp với ảnh chụp (có bảng khảo sát ngưỡng trong notebook).
