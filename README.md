

# Maze Solver Beginning AI

[View demo video](https://github.com/user-attachments/assets/2c9db23f-c9e9-421b-a321-5546ea4a5670)


Đồ án web minh hoạ các thuật toán tìm đường trong mê cung (BFS, DFS, Dijkstra, A\*, Flood Fill) và có thêm phần demo Minimax (tic-tac-toe).

## 1) Yêu cầu môi trường

- Python 3.10+ (khuyến nghị 3.11)
- `pip`

## 2) Cài đặt

Tại thư mục gốc dự án:

```bash
python -m venv .venv
source .venv/bin/activate    # Linux/macOS
# .venv\Scripts\activate     # Windows PowerShell

pip install -r requirements.txt
```

## 3) Chạy đồ án ở local

### Cách 1: Chạy trực tiếp bằng Flask (đơn giản nhất)

```bash
python app.py
```

Sau khi chạy thành công, mở trình duyệt tại:

- http://127.0.0.1:5000

> Ứng dụng đọc biến môi trường `PORT` (mặc định `5000`).

### Cách 2: Chạy bằng Gunicorn (gần với deploy)

```bash
gunicorn app:app
```

Mặc định Gunicorn chạy ở `127.0.0.1:8000` nếu không cấu hình thêm bind.

## 4) Cấu trúc chính của dự án

- `app.py`: Flask app + route giao diện + API sinh/giải mê cung + API minimax.
- `maze_logic.py`: logic tạo và giải mê cung.
- `utils/`: các thuật toán tìm đường (BFS/DFS/Dijkstra/A*/Flood Fill).
- `minimax_logic.py`: logic minimax cho tic-tac-toe.
- `templates/`, `static/`: giao diện web và tài nguyên frontend.
- `Procfile`: lệnh chạy cho môi trường deploy (`gunicorn app:app`).

## 5) Một số API chính (để test nhanh)

- `GET /api/generate?rows=20&cols=20&algo=bfs`
- `POST /api/solve?algo=bfs`
  - JSON body mẫu:

```json
{
  "maze": [[0,1,0],[0,0,0],[1,0,1]],
  "start": [0,0],
  "end": [2,1],
  "algo": "bfs"
}
```

## 6) Lỗi thường gặp

- **`ModuleNotFoundError: No module named 'flask'`**  
  → Chưa cài dependencies: `pip install -r requirements.txt`.
- **Port đang bị chiếm**  
  → Đổi port: `PORT=5001 python app.py`.
- **Không load được giao diện/CSS**  
  → Đảm bảo đang chạy lệnh trong thư mục gốc dự án.

---
Nếu bạn muốn, mình có thể viết thêm phần **hướng dẫn deploy lên Render/Railway** dựa trên `Procfile` hiện tại.
