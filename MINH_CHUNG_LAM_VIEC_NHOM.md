# Minh chứng làm việc nhóm — Nhóm 1, Đề 1: Không khí 5 đô thị

Nhóm 1 làm việc qua GitHub trong buổi học ngày 19/12/2026: 5/5 thành viên đều có ít nhất một pull request (PR) được duyệt và gộp vào nhánh `main`.

- Danh sách PR: tab [Pull requests](../../pulls?q=is%3Apr) (PR đã gộp nằm ở mục Closed, nhãn Merged)
- Lịch sử hoạt động: tab [Activity](../../activity)

## 1. Phân công vai trò

| Thành viên | MSSV | Vai trò | Phụ trách | PR đã gộp |
|---|---|---|---|---|
| Vũ Đình Hiếu | 1250371 | Trưởng nhóm / Kiểm định | Tạo repo, chia việc, duyệt và gộp PR, README | #8 |
| Nguyễn Đức Duy | 1250071 | Kỹ sư dữ liệu | Notebook 01, dữ liệu gốc `data/raw` | #3 |
| Phùng Trí Hiếu | 1250271 | Làm sạch | Notebook 02 | #5 |
| Vũ Thị Kim Ngân | 1251771 | Phân tích viên | Notebook 03: câu 1 và câu 2 | #6 |
| Lê Thị Linh Nhi | 1251871 | Trực quan | Biểu đồ trong `figures/`, dán vào bảng nộp bài | #7 |

## 2. Quy trình làm việc

Nhánh `main` được khoá: mỗi người làm trên nhánh riêng, mọi thay đổi phải qua PR và có 1 người khác duyệt.

```mermaid
flowchart LR
    A[Nhánh riêng] --> B[Upload file, mở PR]
    B --> C{Đúng file, đúng thư mục?}
    C -- đúng --> D[1 người khác duyệt]
    D --> E[Gộp vào main]
    C -- sai --> F[Sửa hoặc đóng PR]
    F --> B
```

## 3. Tiến trình buổi làm việc

| Giai đoạn | Việc |
|---|---|
| Đầu buổi | Trưởng nhóm tạo repo và khung bài, mời thành viên, cả nhóm chia vai |
| Giữa buổi | Duy lưu nhầm vào `main` → nhóm khoá `main` và tạo nhánh riêng; sau 2 lần upload nhầm, Duy nộp đúng dữ liệu ở PR #3 |
| Cuối buổi | Trí Hiếu, Ngân, Nhi nộp PR #5, #6, #7 (có lần sai thư mục phải làm lại); trưởng nhóm hoàn thiện README (PR #8, Ngân duyệt) |

## 4. Khó khăn và cách xử lý

| Vấn đề | Cách xử lý |
|---|---|
| Lưu từ Colab thẳng vào `main`, không tạo được PR | Khoá `main`, tạo sẵn nhánh cho từng người |
| Upload nhầm file notebook vào `data/raw` (PR #1, #2) | Đóng PR sai, nộp lại đúng file CSV ở PR #3 |
| File nằm ở thư mục gốc thay vì `notebooks/` (PR #4, #5) | Tự xoá file sai chỗ và upload lại |
| Khó thao tác GitHub trên điện thoại | Hướng dẫn nhau qua Zalo kèm ảnh chụp màn hình |

## 5. Sử dụng AI

Nhóm dùng Claude (Anthropic) để hỗ trợ dựng khung repo và code notebook, chạy notebook và viết nhận xét, câu trả lời ban đầu, cùng các thao tác GitHub (khoá `main`, tạo nhánh, kiểm tra PR). Các thành viên kiểm tra kết quả và nộp phần của mình qua PR. Chi tiết theo từng người xem cột "Dùng AI" trong README.
