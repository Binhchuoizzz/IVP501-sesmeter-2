# FaceAttend

**Hệ thống Điểm danh Nhận diện Khuôn mặt trên Desktop (Phiên bản Cổ điển)**

FaceAttend là một ứng dụng desktop được xây dựng bằng Python, sử dụng các thuật toán thị giác máy tính cổ điển (Classical Computer Vision) để nhận diện khuôn mặt và chấm công tự động. Hệ thống được thiết kế để hoạt động offline, bảo mật và dễ dàng sử dụng trên nền tảng macOS (và Windows).

---

## 🚀 Trạng thái Dự án

Hiện tại, dự án đã hoàn thành **Giai đoạn 4 (Phase 4)**.

**Các tính năng đã hoàn thiện:**
- ✅ **Đăng ký khuôn mặt**: Chụp và lưu trữ dữ liệu khuôn mặt người dùng mới.
- ✅ **Nhận diện thời gian thực**: Sử dụng thuật toán LBPH để nhận diện khuôn mặt từ webcam.
- ✅ **Chấm công tự động**: Ghi lại thời gian điểm danh vào file CSV.
- ✅ **Quản lý dữ liệu**: Xem và xuất nhật ký chấm công (Logs Viewer).
- ✅ **Lưu trữ**: Hệ thống lưu trữ file cục bộ an toàn và có cấu trúc.

---

## 🛠 Công nghệ Sử dụng

Dự án được xây dựng dựa trên các công nghệ mã nguồn mở mạnh mẽ:

| Thành phần | Công nghệ |
| :--- | :--- |
| **Ngôn ngữ** | Python 3.8+ |
| **Giao diện (UI)** | Tkinter (Thư viện chuẩn của Python) |
| **Thị giác máy tính** | OpenCV (Haar Cascades, LBPH) |
| **Xử lý dữ liệu** | Pandas, NumPy |
| **Xử lý ảnh** | Pillow (PIL) |

---

## 📂 Cấu trúc Dự án

```
FaceAttend/
├── main.py                     # File chạy chính của ứng dụng
├── requirements.txt            # Các thư viện phụ thuộc
├── faces/                      # Thư mục chứa dữ liệu ảnh khuôn mặt
│   ├── users.json              # Danh sách người dùng
│   └── [user_id]/              # Ảnh training của từng user
├── attendance_logs/            # Thư mục chứa file điểm danh (CSV)
├── src/                        # Mã nguồn chính
│   ├── ui/                     # Giao diện người dùng (Camera, Registration, Logs...)
│   ├── recognition/            # Logic nhận diện (Face Detector, LBPH, Image Processor)
│   ├── storage/                # Quản lý lưu trữ file
│   └── camera/                 # Quản lý Webcam
├── trainer.yml                 # Model nhận diện đã được train
└── README.md                   # Tài liệu hướng dẫn này
```

---

## ⚙️ Cài đặt và Chạy Dự án

### 1. Yêu cầu hệ thống
- Python 3.8 trở lên.
- Webcam đang hoạt động.

### 2. Cài đặt thư viện
Mở terminal tại thư mục dự án và chạy lệnh sau để cài đặt các thư viện cần thiết:

```bash
pip install -r requirements.txt
```

### 3. Chạy ứng dụng
Khởi chạy ứng dụng bằng lệnh:

```bash
python main.py
```

---

## 📖 Hướng dẫn Sử dụng

1. **Đăng ký (Register Face)**:
   - Nhập tên người dùng.
   - Nhìn vào camera và chụp 5-10 bức ảnh ở các góc độ nhẹ khác nhau.
   - Hệ thống sẽ tự động train model.

2. **Điểm danh (Start Attendance)**:
   - Chọn chức năng "Start Attendance".
   - Camera sẽ quét và nhận diện khuôn mặt.
   - Nếu nhận diện thành công, hệ thống sẽ ghi log với thời gian hiện tại.

3. **Xem nhật ký (View Logs)**:
   - Chọn "View Attendance Logs" để xem lịch sử điểm danh.
   - Có thể xuất dữ liệu ra file CSV.

---

**Lưu ý**: Dự án sử dụng thuật toán cổ điển (Haar Cascades & LBPH) nên sẽ hoạt động tốt nhất trong điều kiện ánh sáng ổn định và người dùng nhìn thẳng vào camera.
