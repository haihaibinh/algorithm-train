# Moscow Metro PathFinder - Project IT3160

## Giới thiệu
**Moscow Metro PathFinder** là một ứng dụng web hỗ trợ tìm đường trong hệ thống tàu điện ngầm Moscow. Dự án được phát triển trong khuôn khổ học phần IT3160 (Intro AI), cung cấp khả năng tìm kiếm đường đi tối ưu thông qua nhiều thuật toán khác nhau và cho phép mô phỏng các tình huống thực tế như đóng trạm, tắc nghẽn hoặc ngập lụt.

## Các tính năng chính
- **Tìm đường thông minh:** Chọn điểm bắt đầu và điểm kết thúc trực tiếp trên bản đồ hoặc qua thanh tìm kiếm.
- **Đa dạng thuật toán:** Hỗ trợ nhiều thuật toán tìm kiếm phổ biến:
  - Dijkstra
  - A* (A-Star)
  - BFS (Breadth-First Search)
  - DFS (Depth-First Search)
  - Greedy Best First Search
  - Iterative Deepening DFS (IDDFS)
  - Uniform Cost Search (UCS)
- **Mô phỏng ràng buộc thực tế (Admin Mode):**
  - Đóng/Mở các trạm dừng.
  - Chặn các đoạn đường (cạnh) giữa các trạm.
  - Đóng toàn bộ một tuyến tàu.
  - Điều chỉnh mức độ tắc nghẽn giao thông (Traffic).
  - Mô phỏng tình trạng ngập lụt (Flood) ảnh hưởng đến thời gian di chuyển hoặc chặn đường.
- **Trực quan hóa:** Hiển thị đường đi và các nút đã khám phá (explored nodes) trực tiếp trên bản đồ Leaflet.

## Công nghệ sử dụng
- **Backend:** Python (Flask, Flask-CORS)
- **Frontend:** HTML5, CSS3, JavaScript
- **Bản đồ:** Leaflet.js
- **Dữ liệu:** CSV (danh sách kề, trọng số), GeoJSON (ranh giới thành phố), JS (thông tin nút).

## Cấu trúc thư mục
```text
Project-IT3160/
├── algorithm/          # Triển khai các thuật toán tìm đường
├── data/               # Dữ liệu trạm, tuyến và bản đồ (CSV, JS, GeoJSON)
├── ui/                 # Giao diện người dùng (CSS, JS)
├── app.py              # Server Flask xử lý API tìm đường
├── index.html          # Giao diện chính của ứng dụng
├── requirements.txt    # Các thư viện Python cần thiết
└── run.ps1             # Script khởi chạy ứng dụng nhanh trên Windows
```

## Hướng dẫn cài đặt và khởi chạy

### Yêu cầu hệ thống
- Python 3.x
- Trình duyệt web hiện đại (Chrome, Edge, Firefox,...)

### Cách chạy ứng dụng
1. **Sử dụng Script (Windows):**
   - Chuột phải vào file `run.ps1` và chọn **Run with PowerShell**.
   - Script sẽ tự động cài đặt dependencies và khởi chạy server.

2. **Chạy thủ công:**
   - Cài đặt các thư viện cần thiết:
     ```bash
     pip install -r requirements.txt
     ```
   - Khởi chạy Flask server:
     ```bash
     python app.py
     ```
   - Mở trình duyệt và truy cập: `http://127.0.0.1:5000`

## Liên hệ
Dự án được thực hiện bởi nhóm sinh viên học phần IT3160.
