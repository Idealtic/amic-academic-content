# Quy trình viết bài (Fork → PR → Review → Merge)

## 1. Fork và clone lần đầu (chỉ làm 1 lần)

1. Mở repo gốc `https://github.com/Idealtic/amic-academic-content`, bấm **Fork** (góc trên bên phải) → bấm **Create fork** để tạo bản sao về tài khoản GitHub của bạn.
2. Clone **repo fork của bạn** về máy (thay `<username>` bằng tên tài khoản GitHub của bạn):

```bash
git clone https://github.com/<username>/amic-academic-content.git
cd amic-academic-content
```

> Mỗi người chỉ cần **Fork đúng 1 lần**. Các bài sau tiếp tục dùng lại repo fork và thư mục đã clone này.

## 2. Đồng bộ fork trước mỗi bài mới

Trước khi bắt đầu bài mới, luôn đồng bộ `main` của fork với repo CLB để tránh xung đột:

1. Mở trang repo fork trên GitHub của bạn (`https://github.com/<username>/amic-academic-content`), nếu có nút **Sync fork** sáng lên thì bấm **Sync fork → Update branch**.
2. Trên máy, chuyển về `main` và kéo bản mới nhất:

```bash
git checkout main
git pull --ff-only origin main
```

> Không sửa hay commit trực tiếp lên nhánh `main` của fork để các lần **Sync fork** về sau không bị lỗi.

## 3. Tạo nhánh mới và soạn bài

Mỗi bài viết làm trên một nhánh riêng tách từ `main`, đặt tên theo bài, ví dụ `post/01_openai-math`:

```bash
git checkout -b post/01_openai-math
```

1. Tạo thư mục bài trong `posts/`, ví dụ `posts/01_openai-math/` (đặt số đầu trùng cột STT trên Google Sheet). Mỗi người chỉ thêm hoặc sửa file trong thư mục bài của mình.
2. Sao chép `templates/main.tex` vào thư mục bài và giữ tên `main.tex`. Lưu đủ ảnh minh họa và tài nguyên mà bài dùng ngay trong thư mục đó.
3. Có thể biên dịch thử trên máy bằng **LuaLaTeX** để kiểm tra trước; khi mở PR, GitHub Actions cũng sẽ tự biên dịch bài ra PDF để reviewer xem.

## 4. Đẩy nhánh lên fork và tạo Pull Request (PR)

Chạy các lệnh sau từ thư mục gốc của repo (thay `01_openai-math` bằng tên bài của bạn):

```bash
git add posts/01_openai-math/
git diff --cached --name-only
```

Kiểm tra danh sách file sắp commit chỉ gồm mã nguồn `.tex` và tài nguyên trong `posts/01_openai-math/` (PDF và ảnh đầu ra đã nằm trong `.gitignore`).

```bash
git commit -m "Thêm bài 01 OpenAI Math"
git push -u origin post/01_openai-math
```

Sau khi push, mở repo fork của bạn trên GitHub:

1. Bấm **Compare & pull request** (hoặc **Contribute → Open pull request**).
2. Kiểm tra đúng chiều gộp vào repo gốc:
   - `base repository`: `Idealtic/amic-academic-content` (`base: main`)
   - `head repository`: `<username>/amic-academic-content` (`compare: post/01_openai-math`)
3. Điền tiêu đề bài và bấm **Create pull request**.

## 5. Review PDF, chỉnh sửa và Merge vào `main`

- **Kích hoạt build PDF trên PR:** Khi PR được tạo, GitHub Actions tự động biên dịch bài ra PDF mà không cần push PDF lên Git. *(Lưu ý: Với người **lần đầu tiên** gửi PR từ fork, chủ repo hoặc Collaborator cần bấm nút **Approve and run** ở phần Checks dưới PR để chạy lượt đầu.)*
- **Xem bản PDF đã render:** Ở cuối trang PR mục **Checks**, chờ **Build LaTeX to PNG** báo xanh → bấm **Details → Artifacts** để tải trực tiếp file `<tên-bài>.pdf` (ví dụ `01_openai-math.pdf`, bỏ qua `pdf-staging`).
- **Nhận xét:** Reviewer đối chiếu PDF rồi bình luận trực tiếp theo dòng trong tab **Files changed** (hoặc nhắn ở tab **Conversation**).
- **Nếu cần sửa theo góp ý:** Tác giả làm việc tiếp trên **cùng nhánh `post/01_openai-math`** trên máy rồi push lên fork (PR và file PDF trên PR tự động cập nhật, không tạo PR mới):

```bash
git add posts/01_openai-math/
git commit -m "Sửa bài 01 theo góp ý review"
git push
```

- **Nếu PR báo xung đột (conflict) với `main`:** Trên web GitHub vào repo fork của bạn bấm **Sync fork → Update branch**, sau đó trên máy chạy:

```bash
git checkout post/01_openai-math
git fetch origin
git merge origin/main
git push
```

- **Merge cuối cùng:** Chỉ **chủ repo và các Collaborator** mới có quyền chốt và bấm **Squash and merge** (hoặc **Merge pull request**) vào `main` của `Idealtic/amic-academic-content`.
- **Dọn nhánh sau khi PR đã merge:** Bấm **Delete branch** trên PR (hoặc xóa trong repo fork), rồi trên máy chạy:

```bash
git checkout main
git branch -d post/01_openai-math
```

*(Khi bắt đầu bài tiếp theo, quay lại bước 2 để **Sync fork** rồi mới tạo nhánh mới.)*

## 6. Cơ chế chạy GitHub Actions và tải ảnh PNG

Workflow `.github/workflows/pdf-to-png.yml` (**Build LaTeX to PNG**) tách thành 2 giai đoạn tự động:

- **Trên PR (`pull_request` nhắm vào `main`):** Chỉ biên dịch bài thay đổi trong PR bằng LuaLaTeX để bắt lỗi và xuất file `<tên-bài>.pdf` vào **Artifacts** (lưu tạm 7 ngày, không đưa vào Git). Nếu tác giả push bản sửa mới khi lượt chạy cũ chưa xong, lượt cũ tự hủy để chạy bản mới nhất.
- **Sau khi merge (`push` vào `main`):** Chỉ chạy khi chủ repo hoặc Collaborator bấm merge PR vào `main`, biên dịch lại bài vừa merge và xuất từng ảnh **PNG 250 DPI** cho người đăng page (không xuất PDF thừa).

Cách tải ảnh PNG sau khi merge:

1. Mở tab **Actions → Build LaTeX to PNG** trên `Idealtic/amic-academic-content`.
2. Chọn lượt chạy mới nhất trên nhánh `main` ứng với PR vừa merge và chờ trạng thái **Success**.
3. Trong mục **Artifacts**, mở hoặc tải từng ảnh như `01_openai-math-page-1.png`. Bỏ qua `png-staging` (gói tạm chuyển tiếp giữa các bước, tự xóa sau 1 ngày).

Chỉ dùng **Actions → Build LaTeX to PNG → Run workflow → `main`** khi cần biên dịch lại toàn bộ các bài hiện có.
