
Python 3.8+, Docker, Git
Cài lib:
        pip install pandas
Quy trình
1️⃣ Tạo dữ liệu
python setup_tools/tao_database.py
→ database_nhanvien.db, doanhthu.csv

2️⃣ Làm sạch (Docker)
        docker-compose up --build
→ database_nhanvien_clean.db, doanhthu_clean.csv, loi_du_lieu.txt
Sau khi chạy xong, nhấn Ctrl + C để tắt Docker.

3️⃣ Tổng hợp báo cáo
        python setup_tools/tool_merge_db.py
→ data_tong.db

Bảng kết quả chính
data_tong: báo cáo tổng hợp
luong: lương = cơ bản + 500k chuyên cần + 5% hoa hồng
doanh_thu_ca_nhan: từng hóa đơn theo nhân viên
hoa_don: hóa đơn sau khi gán đúng nhân viên