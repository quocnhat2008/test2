# 🐍 Giới Thiệu Về Lập Trình Python (Introduction to Python)
Chào mừng bạn đến với kho lưu trữ Giới thiệu về Python! Dự án này cung cấp lộ trình, kiến thức nền tảng và các ví dụ thực hành giúp người mới bắt đầu làm quen với ngôn ngữ lập trình Python một cách trực quan và dễ hiểu nhất.
#📖 Mục Lục
Python là gì?
Tại sao nên học Python?
Cài đặt môi trường
Cấu trúc thư mục
Nội dung chính
Ví dụ "Hello, World!"
Tài liệu tham khảo
Đóng góp
Giấy phép
# 🤔 Python là gì?
Python là một ngôn ngữ lập trình bậc cao, thông dịch (interpreted), hướng đối tượng và đa mục đích. Được tạo ra bởi Guido van Rossum và phát hành lần đầu vào năm 1991, triết lý thiết kế của Python nhấn mạnh vào khả năng đọc hiểu của mã nguồn thông qua việc sử dụng khoảng trắng (indentation) đáng kể.

# 🚀 Tại sao nên học Python?

Dễ học, dễ đọc: Cú pháp đơn giản, gần gũi với ngôn ngữ tự nhiên (tiếng Anh), rất phù hợp cho người mới bắt đầu.

Thư viện phong phú: Hệ sinh thái khổng lồ với hàng trăm nghìn thư viện hỗ trợ sẵn có (PyPI).

Đa nền tảng: Chạy mượt mà trên Windows, macOS, Linux...

Ứng dụng đa dạng:

Phát triển Web (Django, Flask, FastAPI)

Khoa học dữ liệu & Trí tuệ nhân tạo (NumPy, Pandas, TensorFlow, PyTorch)

Tự động hóa & Viết kịch bản (Scripting, Web Scraping)

Phát triển Game & Ứng dụng Desktop

# 🛠 Cài đặt môi trường

1. Cài đặt Python

Tải phiên bản Python mới nhất tại trang chủ: python.org

Kiểm tra phiên bản đã cài đặt bằng Terminal / Command Prompt:

python --version
# hoặc
python3 --version


2. Nhân bản dự án (Clone repository)

git clone https://github.com/username/ten-du-an-python.git
cd ten-du-an-python


3. Tạo môi trường ảo (Khuyên dùng)

# Tạo môi trường ảo
python -m venv venv

# Kích hoạt trên Windows
venv\Scripts\activate

# Kích hoạt trên macOS/Linux
source venv/bin/activate


#📂 Cấu trúc thư mục

ten-du-an-python/
│
├── 01_co_ban/              # Biến, kiểu dữ liệu, toán tử
├── 02_cau_truc_dieu_khien/ # Câu lệnh điều kiện (if/else), vòng lặp (for/while)
├── 03_ham_va_module/       # Cách định nghĩa hàm, sử dụng module
├── 04_cau_truc_du_lieu/    # List, Tuple, Set, Dictionary
├── 05_huong_doi_tuong/     # Lập trình hướng đối tượng (OOP) cơ bản
├── bai_tap/                # Bài tập thực hành có lời giải
└── README.md               # Tài liệu giới thiệu dự án


#📚 Nội dung chính

Làm quen với Python: Cài đặt IDE (VS Code, PyCharm) và chạy chương trình đầu tiên.

Biến và Kiểu dữ liệu: int, float, str, bool.

Cấu trúc rẽ nhánh và Vòng lặp: Kiểm soát luồng thực thi của chương trình.

Cấu trúc dữ liệu tích hợp: Làm việc hiệu quả với danh sách và từ điển.

Hàm (Functions): Tái sử dụng mã nguồn và chia nhỏ vấn đề.

Xử lý ngoại lệ (Exception Handling): Sử dụng try...except để bắt lỗi.

Làm việc với File: Đọc và ghi dữ liệu ra file .txt, .csv, .json.

💻 Ví dụ "Hello, World!"

Tạo một file có tên hello.py và thêm đoạn mã sau:

# Chương trình Python đầu tiên
def chao_mung(ten):
    return f"Xin chào, {ten}! Chào mừng bạn đến với thế giới Python."

if __name__ == "__main__":
    nguoi_dung = input("Nhập tên của bạn: ")
    print(chao_mung(nguoi_dung))


Chạy chương trình:

python hello.py


#🔗 Tài liệu tham khảo

Tài liệu chính thức của Python (Tiếng Anh)

Real Python - Hướng dẫn thực hành chuyên sâu

W3Schools Python Tutorial

# 🤝 Đóng góp

Mọi đóng góp đều được hoan nghênh! Nếu bạn muốn bổ sung bài học hoặc sửa lỗi, vui lòng làm theo các bước sau:

Fork dự án này.

Tạo nhánh tính năng mới (git checkout -b feature/TenTinhNang).

Commit các thay đổi của bạn (git commit -m 'Thêm bài học mới').

Push lên nhánh (git push origin feature/TenTinhNang).

Tạo một Pull Request.

📝 Giấy phép

Dự án này được phân phối dưới giấy phép MIT. Xem file LICENSE để biết thêm chi tiết.

Được tạo với ❤️ dành cho cộng đồng yêu thích Python.
