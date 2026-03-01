# TÀI LIỆU HƯỚNG DẪN CÀI ĐẶT

## 1. Môi trường triển khai
* **Nền tảng:** Google Colab (để tận dụng tài nguyên máy chủ).
* **Cấu hình phần cứng:** Bộ tăng tốc T4 GPU.
* **Ngôn ngữ lập trình:** Python 3.

## 2. Chuẩn bị tập dữ liệu (Dataset)
Link tải: https://drive.google.com/file/d/17N5sMwhrOx7im6AscW-o1DTFMPSr9x_T/view?usp=sharing
Đoạn mã yêu cầu tải lên 14 tệp dữ liệu có định dạng `.csv` thuộc bộ dữ liệu phát hiện xâm nhập mạng. Cần lưu trữ sẵn các tệp này trên thiết bị nội bộ:
1. `Bot.csv`
2. `Brute Force -Web.csv`
3. `Brute Force -XSS.csv`
4. `DDOS attack-HOIC.csv`
5. `DDOS attack-LOIC-UDP.csv`
6. `DDoS attacks-LOIC-HTTP.csv`
7. `DoS attacks-GoldenEye.csv`
8. `DoS attacks-Hulk.csv`
9. `DoS attacks-SlowHTTPTest.csv`
10. `DoS attacks-Slowloris.csv`
11. `FTP-BruteForce.csv`
12. `Infilteration.csv`
13. `SQL Injection.csv`
14. `SSH-Bruteforce.csv`

## 3. Quy trình thực thi từng bước

### Bước 3.1: Thiết lập hệ thống Colab
1. Truy cập vào trang chủ Google Colab.
2. Tải tệp `DACNTT.ipynb` lên không gian làm việc mới.
3. Chuyển đổi môi trường tính toán để tăng tốc độ huấn luyện: Trên thanh menu, chọn **Runtime** -> **Change runtime type** -> Tại mục Hardware accelerator, chọn **T4 GPU** và lưu lại.

### Bước 3.2: Cài đặt các thư viện phụ thuộc
* Thực thi ô mã (cell) đầu tiên (chứa lệnh `!pip install`).
* Quá trình này dự kiến tải xuống và cấu hình các thư viện cốt lõi phục vụ đồ án: `ctgan`, `tensorflow==2.15.0`, `scikit-learn`, thư viện tạo dữ liệu đối kháng `adversarial-robustness-toolbox`, `numpy`, `pandas` và `torch`. (*Ghi chú: Đây là hành vi dự kiến của hệ thống, không được cam kết chắc chắn*).
* Chờ cho đến khi hệ thống báo cài đặt thành công (Successfully installed) trước khi sang bước tiếp theo.

### Bước 3.3: Nạp dữ liệu vào hệ thống
1. Chạy ô mã thứ hai của chương trình.
2. Khi giao diện xuất hiện dòng thông báo `Uploading CSV files (select all 14 files)...` cùng với nút chức năng **Choose Files**, hãy nhấn vào nút này.
3. Quét chọn toàn bộ 14 tệp `.csv` đã chuẩn bị ở phần 2 và nhấn **Open**.
4. Giữ nguyên tab trình duyệt, chờ quá trình tải lên hoàn tất do kích thước tập dữ liệu lớn.

### Bước 3.4: Vận hành thuật toán
Ngay khi các tệp tin được nạp xong, [] vòng lặp mã dự kiến tự động xử lý và tiến hành các công đoạn kỹ thuật mà không cần can thiệp thủ công (*Ghi chú: Đây là hành vi dự kiến của hệ thống, không được cam kết chắc chắn*):
* **Tiền xử lý và chọn lọc đặc trưng:** Xử lý các giá trị nhiễu (NaN, Inf) và trích xuất 30 thuộc tính mạng tiêu biểu.
* **Cân bằng dữ liệu (Data Balancing):** Áp dụng kết hợp thuật toán SMOTE và mô hình sinh dữ liệu CTGAN để giải quyết tình trạng mất cân bằng giữa nhãn Bình thường (Benign) và Tấn công (Attack).
* **Huấn luyện Mô hình Cơ sở (Base Model):** Khởi tạo mạng nơ-ron LSTM đa lớp với BatchNormalization và Dropout.
* **Tấn công hộp trắng (JSMA):** Dùng thư viện ART tạo ra hàng loạt các mẫu dữ liệu đối kháng bằng kỹ thuật Saliency Map Method.
* **Phòng thủ Đối kháng (Adversarial Training & Defensive Distillation):** Kết hợp dữ liệu nguyên bản và dữ liệu đối kháng để tái huấn luyện mô hình. Sau đó, áp dụng mô hình Giáo viên (Teacher) sinh ra nhãn mềm (Soft Labels) để huấn luyện mô hình Học sinh (Student).

### Bước 3.5: Trích xuất và phân tích kết quả
* Trong quá trình chạy, độ chính xác (Accuracy), F1-Score, và Tỉ lệ tấn công thành công (ASR) của từng pha xử lý sẽ được in ra theo thời gian thực để tiện theo dõi.
* Cuối cùng, hệ thống dự kiến tự động vẽ và lưu lại các tệp biểu đồ trực quan hóa vào bộ nhớ nội bộ của Colab (*Ghi chú: Đây là hành vi dự kiến của hệ thống, không được cam kết chắc chắn*). Bạn có thể tải các ảnh này xuống:
    * `label_distribution.png`: Biểu đồ phân phối nhãn dữ liệu.
    * `soft_labels_distribution.png`: Biểu đồ phân bố xác suất của nhãn mềm.
    * `accuracy_asr_comparison.png`: Biểu đồ so sánh Độ chính xác / Tỉ lệ tấn công thành công.
    * `roc_auc_comparison.png`: Đánh giá thông số diện tích dưới đường cong ROC.
    * `confusion_matrix_defensive_distillation.png`: Ma trận nhầm lẫn của thuật toán phòng thủ cuối cùng.
