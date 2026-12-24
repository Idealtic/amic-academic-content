# Từ bài LaTeX đến ảnh PNG trên GitHub

## 1. Clone repo lần đầu

Mở terminal ở nơi bạn muốn lưu repo và chạy:

```bash
git clone https://github.com/Idealtic/amic-academic-content.git
cd amic-academic-content
```

Sau khi clone, bạn đã ở nhánh `main`. Nếu đã clone từ trước, mở terminal trong thư mục repo và chạy `git pull --ff-only origin main` trước khi bắt đầu bài.

## 2. Soạn bài

1. Tạo thư mục bài trong `posts/`, ví dụ `posts/01_openai-math/`. Đặt số đầu trùng với cột STT trên Google Sheet. Mỗi người chỉ tạo hoặc sửa file trong thư mục bài của mình.
2. Sao chép `templates/main.tex` vào thư mục bài và soạn bằng trình LaTeX bạn chọn. Giữ tên `main.tex` và lưu đủ ảnh minh họa cùng các file nguồn mà bài sử dụng.
3. Nếu muốn xem trước PDF trên máy, chọn **LuaLaTeX** trong trình soạn thảo. GitHub Actions sẽ tự biên dịch từ mã nguồn đã push.

## 3. Commit và push thẳng lên `main`

Chạy các lệnh sau từ thư mục gốc của repo. Thay `01_openai-math` bằng tên thư mục bài của bạn.

```bash
git add posts/01_openai-math/
```

Bước kiểm tra tùy chọn trước khi commit. Lệnh sau liệt kê các file sẽ được đưa vào commit.

```bash
git diff --cached --name-only
```

Nếu kiểm tra, hãy xem danh sách có đúng mã nguồn và tài nguyên của bài bạn phụ trách. PDF được tạo tạm trong Actions và đã có trong `.gitignore`.

```bash
git commit -m "Thêm bài 01 OpenAI Math"
git push origin main
```

Nếu Git báo nhánh `main` trên GitHub đã có commit mới, cập nhật rồi push lại.

```bash
git pull --rebase origin main
git push origin main
```

## 4. Tải ảnh PNG

Khi bạn push thay đổi mã nguồn hoặc tài nguyên của bài lên `main`, workflow **Build LaTeX to PNG** biên dịch bài bằng LuaLaTeX rồi xuất ảnh PNG. File `.github/workflows/pdf-to-png.yml` cần có trên `main`.

1. Mở tab **Actions** của repo và chọn **Build LaTeX to PNG**.
2. Mở lượt chạy tương ứng với lần cập nhật `main`.
3. Khi lượt chạy thành công, tải **pdf-pages** trong mục **Artifacts** và giải nén.
4. Mở thư mục `posts/01_openai-math/main/` trong bản giải nén để lấy ảnh từng trang ở 250 DPI.

Để biên dịch lại toàn bộ bài, vào **Actions → Build LaTeX to PNG → Run workflow**, chọn nhánh `main` rồi bấm **Run workflow**. Workflow tìm các bài có file `posts/<ten-bai>/main.tex`.
