# Minh chứng làm việc nhóm — Nhóm 1, Đề 1: Không khí 5 đô thị

Nhóm 1 làm việc qua GitHub ngày 19/12/2026: 5/5 thành viên đều có ít nhất một pull request (PR) được duyệt và gộp vào nhánh `main`.

- Danh sách PR: tab [Pull requests](../../pulls?q=is%3Apr) (PR đã gộp nằm ở mục Closed, nhãn Merged)
- Lịch sử hoạt động: tab [Activity](../../activity)

## 1. Phân công vai trò

| Thành viên | MSSV | Vai trò | Phụ trách | Nhánh | PR đã gộp |
|---|---|---|---|---|---|
| Vũ Đình Hiếu | 1250371 | Trưởng nhóm / Kiểm định | Tạo repo, chia việc, duyệt và gộp PR, README | `hieu-readme` | #8 |
| Nguyễn Đức Duy | 1250071 | Kỹ sư dữ liệu | Notebook 01, dữ liệu gốc `data/raw` | `ngduy1801duc-pixel-patch-3` | #3 |
| Phùng Trí Hiếu | 1250271 | Làm sạch | Notebook 02 | `trihieu-lam-sach` | #5 |
| Vũ Thị Kim Ngân | 1251771 | Phân tích viên | Notebook 03: câu 1 và câu 2 | `ngan-phan-tich` | #6 |
| Lê Thị Linh Nhi | 1251871 | Trực quan | Biểu đồ trong `figures/`, dán vào bảng nộp bài | `nhi-truc-quan` | #7 |

## 2. Quy trình làm việc

Nhánh `main` bị khoá từ 11:10: mọi thay đổi phải qua PR và có 1 người khác duyệt.

```mermaid
flowchart LR
    A[Nhánh riêng] --> B[Upload file, mở PR]
    B --> C{Đúng file, đúng thư mục?}
    C -- đúng --> D[1 người khác duyệt]
    D --> E[Gộp vào main]
    C -- sai --> F[Sửa hoặc đóng PR]
    F --> B
```

## 3. Dòng thời gian 19/12/2026

Giờ gần đúng; đối chiếu chính xác trong tab Activity.

| Giờ | Ai | Việc |
|---|---|---|
| 10:37 | Vũ Đình Hiếu | Tạo repo, đưa khung bài lên (README, `.gitignore`, `data/raw`, `figures`, 3 notebook) |
| 10:44 | Vũ Đình Hiếu | Mời 4 thành viên vào repo |
| 10:48–10:50 | Cả nhóm | Chia 5 vai, ghi vào README |
| 10:53–11:01 | Nguyễn Đức Duy | Lưu notebook 01 từ Colab thẳng vào `main` (sinh 1 file thừa) |
| 11:10 | Vũ Đình Hiếu | Xoá file thừa, khoá `main` (bắt buộc PR + 1 người duyệt) |
| 11:13 | Vũ Đình Hiếu | Tạo 5 nhánh riêng |
| 11:19–11:48 | Nguyễn Đức Duy | PR #1, #2 upload nhầm notebook vào `data/raw` → đóng |
| 11:51–11:53 | Nguyễn Đức Duy | PR #3 đưa đúng file CSV → duyệt, gộp |
| 12:16–12:56 | Phùng Trí Hiếu | PR #5: file ở thư mục gốc, tự xoá và upload lại vào `notebooks/` → duyệt, gộp |
| 12:22–12:45 | Vũ Thị Kim Ngân | PR #4 sai chỗ → tự đóng, làm lại ở PR #6 → duyệt, gộp |
| 13:04–13:06 | Lê Thị Linh Nhi | PR #7 đưa biểu đồ vào `figures/` → duyệt, gộp |
| 13:10–13:14 | Vũ Đình Hiếu | PR #8 hoàn thiện README → Vũ Thị Kim Ngân duyệt, gộp |

## 4. Khó khăn và cách xử lý

| Vấn đề | Nguyên nhân | Cách xử lý |
|---|---|---|
| Lưu thẳng vào `main`, không tạo được PR | Colab "Save a copy in GitHub" mặc định lưu vào `main` | Khoá `main`, tạo sẵn nhánh cho từng người |
| Upload nhầm file vào `data/raw` (PR #1, #2) | Menu File của Colab chỉ tải về notebook, không tải CSV | Đóng PR sai, đưa đúng CSV ở PR #3 |
| File nằm ở thư mục gốc (PR #4, #5) | Bấm Add file ở trang chính, chưa mở thư mục `notebooks` | Tự xoá file sai chỗ và upload lại |
| Khó thao tác trên điện thoại | GitHub trên iPhone ẩn nút Upload trong menu `...` | Hướng dẫn từng bước qua Zalo kèm ảnh chụp |

## 5. Sử dụng AI

Trưởng nhóm dùng Claude (Anthropic) làm trợ lý; khớp với cột "Dùng AI" trong README.

| Phần việc | AI đã làm | Thành viên đã làm |
|---|---|---|
| Khung repo | Viết README mẫu, `.gitignore`, code 3 notebook | Trưởng nhóm tạo repo, chia vai |
| Quản lý repo | Thao tác trên tài khoản trưởng nhóm theo yêu cầu: mời thành viên, khoá `main`, tạo nhánh, kiểm tra, duyệt và gộp PR #3, #5, #6, #7 | Trưởng nhóm quyết định duyệt hay đóng từng PR |
| Dữ liệu (Duy) | Tải file CSV ngày 19/12/2026 khi Colab gặp lỗi tải về | Chạy thử notebook 01 trên Colab, đưa CSV lên qua PR #3 |
| Làm sạch (Trí Hiếu) | Chạy notebook 02 trên dữ liệu thật, viết nhận xét | Đưa lên qua PR #5, sửa vị trí file |
| Phân tích (Ngân) | Chạy notebook 03, viết câu trả lời câu 1 và câu 2 | Đưa lên qua PR #6, duyệt PR #8 |
| Trực quan (Nhi) | Biểu đồ xuất từ notebook 03 | Kiểm tra, đưa lên qua PR #7, dán vào bảng nộp bài |
| README và file này | Soạn nội dung | Trưởng nhóm mở PR, cả nhóm đọc lại |

GitHub ghi tên người upload, không ghi ai viết nội dung; bảng trên bù phần đó.
