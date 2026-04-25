# Software Project Manager 🎮

**Genshin Project Manager - FloodDepth_LaoCai**

Ứng dụng quản lý dự án với giao diện đồ họa (GUI) được xây dựng bằng Python Tkinter. Ứng dụng có hệ thống nhiệm vụ với các câu hỏi khóa để mở đặc tính mới.

## 📋 Tính năng

- ✅ Danh sách nhiệm vụ được phân loại (Nhiệm vụ Ma Thần, Nhiệm vụ Truyền Thuyết)
- ✅ Hiển thị chi tiết từng nhiệm vụ
- ✅ Hệ thống khóa/mở khóa nhiệm vụ qua bài test
- ✅ Giao diện với màu nền đặc trưng Genshin Impact
- ✅ Tương tác người dùng qua các button và input field

## 🚀 Cài đặt

### Yêu cầu
- Python 3.7+
- Tkinter (bao gồm trong Python)

### Bước 1: Clone repository
```bash
git clone https://github.com/yourusername/Software-project-manager.git
cd Software-project-manager
```

### Bước 2: Tạo môi trường ảo (tuỳ chọn)
```bash
# Với Anaconda
conda create -n software_manager python=3.9
conda activate software_manager

# Hoặc với venv
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # Linux/Mac
```

### Bước 3: Cài đặt dependencies
```bash
pip install -r requirements.txt
```

### Bước 4: Chạy ứng dụng
```bash
python test.py
```

## 🎮 Cách sử dụng

1. **Khởi động ứng dụng**: Chạy `python test.py`
2. **Xem danh sách nhiệm vụ**: Các nhiệm vụ được hiển thị ở bên trái
3. **Chọn nhiệm vụ**: Nhấp vào tên nhiệm vụ để xem chi tiết
4. **Mở khóa nhiệm vụ**: 
   - Nếu nhiệm vụ có status "Available", hãy trả lời câu hỏi
   - Trả lời đúng để mở khóa nhiệm vụ tiếp theo
5. **Hoàn thành**: Theo dõi tiến độ hoàn thành các nhiệm vụ

## 📁 Cấu trúc dự án

```
Software-project-manager/
│
├── test.py                 # File chính (ứng dụng Tkinter)
├── requirements.txt        # Danh sách dependencies
├── .gitignore             # File bỏ qua khi push
├── README.md              # Tài liệu này
└── LICENSE                # Giấy phép
```

## 📝 Các nhiệm vụ trong ứng dụng

### Nhiệm vụ Ma Thần
- **Tâm Vô Tạp Niệm: FloodDepth_LaoCai** (Khóa) - Hoàn thiện dự án tính toán độ sâu ngập lụt tại Lào Cai

### Nhiệm vụ Truyền Thuyết
- **Thấu Thị Vệ Tinh (Sentinel-1)** (Có sẵn) - Tìm hiểu về dữ liệu Radar
  - Câu hỏi: Loại cảm biến nào của Sentinel-1 nhìn xuyên mây?
  - Đáp án: `radar`

- **Ma Trận Dữ Liệu (Python/GIS)** (Khóa) - Xử lý hệ tọa độ
  - Mở khóa sau khi hoàn thành nhiệm vụ trước
  - Câu hỏi: Mã vùng tọa độ thường dùng là gì?
  - Đáp án: `epsg`

## 🛠️ Công nghệ sử dụng

- **Python 3.x** - Ngôn ngữ lập trình
- **Tkinter** - Thư viện GUI

## 📄 License

Dự án này được cấp phép dưới MIT License - xem file [LICENSE](LICENSE) để chi tiết.

## 👤 Tác giả

**FloodDepth_LaoCai** - Quản lý dự án tính toán độ sâu ngập lụt

---

**Ghi chú**: Nếu gặp vấn đề với Tkinter trong môi trường ảo, hãy tham khảo phần [Cài đặt](#cài-đặt) hoặc tạo issue trên GitHub.
