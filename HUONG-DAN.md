# Hướng dẫn làm bài: VIMARU News Portal

## Kiến trúc cần nắm
Trình duyệt chỉ vào `localhost:8080` (Nginx trong container frontend).
- `/api/...` được chuyển tới `backend:4000/api/...`
- `/auth/...` được chuyển tới `auth-service:5000/api/...`
- `backend` và `auth-service` không mở cổng ra ngoài; các container gọi nhau bằng tên service.

## Mốc 0: chạy không cần Docker (cần Node.js 22)
Mở 3 terminal. Trong mỗi thư mục, chép `.env.example` thành `.env`
(PowerShell và Linux đều dùng được `cp .env.example .env`).

    cd backend && npm ci && npm start        # cổng 4000
    cd auth-service && npm ci && npm start   # cổng 5000
    cd frontend && npm ci && npm run dev     # cổng 3000

Windows PowerShell 5 không hiểu `&&`: gõ từng lệnh một.
Minh chứng: `http://localhost:4000/api/health`, trang chủ có tin, thêm được một tin.

## Mốc 1: GitHub
Tạo repo trống trên GitHub có sẵn một README (để có nhánh `main`), rồi clone về và chép mã vào.

    git switch -c feature/backend
    git add backend
    git commit -m "Add backend service"
    git push -u origin feature/backend

Mở Pull Request, để thành viên khác review rồi merge. Làm tương tự cho auth-service, frontend, Docker.
Trước mỗi nhánh mới: `git switch main` và `git pull`. Đưa `.gitignore` lên ngay ở PR đầu.
Không commit file `.env`.

## Mốc 2: Docker
Chạy riêng từng service:

    docker build -t news-backend ./backend
    docker run --rm -p 4000:4000 news-backend
    docker build -t news-auth ./auth-service
    docker run --rm -p 5000:5000 news-auth
    docker build -t news-frontend ./frontend
    docker run --rm -p 8080:80 news-frontend

Chạy riêng frontend thì giao diện mở được nhưng gọi API sẽ lỗi 502; đó là bình thường.

Chạy cả ba: chép `.env.example` ở thư mục gốc thành `.env`, sửa giá trị, rồi:

    docker compose up -d --build
    docker compose ps
    docker compose logs -f

Mở `http://localhost:8080`. Dừng bằng `docker compose down`
(thêm `-v` sẽ xóa cả dữ liệu tin tức).

## Mốc 3 và 4: Windows, Linux
- Windows: cài Docker Desktop, chạy lệnh compose ở trên.
- Linux: máy ảo Ubuntu hoặc WSL2, cài Docker Engine và Compose plugin, clone repo, tạo `.env`, chạy như trên.
- Ghi lại khác biệt bạn thực sự thấy (cách cài, quyền `sudo`, tốc độ build...).

## Báo cáo
Thành viên, link repo; sơ đồ kiến trúc; ảnh chụp từng mốc; khó khăn và cách khắc phục.
Lỗi đáng đưa vào: thêm tin bị báo "Thiếu tiêu đề" vì `...options` ghi đè header `Content-Type`.

## Câu hỏi bảo vệ hay gặp
- Vì sao hai service cần chung `JWT_SECRET`? auth-service ký token, backend tự kiểm tra chữ ký bằng cùng khóa.
- Vì sao frontend build 2 giai đoạn? Node chỉ để build; image cuối chỉ có Nginx và file tĩnh nên nhẹ hơn.
- Volume để làm gì? Giữ `news.json` khi tạo lại container.
- Vì sao không dùng `localhost` giữa các container? `localhost` là chính container đó.
- Vì sao biến `VITE_...` đặt lúc build? Vite ghi thẳng giá trị vào file JavaScript khi build.
