# Nhóm 1 — Đề 1: Không khí 5 đô thị

Môn Giới thiệu ngành Khoa học dữ liệu — lớp 71DS, ĐH Xây dựng Hà Nội.

## Đề và hai câu hỏi
1. Hà Nội, Hải Phòng, Đà Nẵng, TP.HCM, Cần Thơ: nơi nào nhiều ngày vượt 45 μg/m³ nhất?
2. Mùa ô nhiễm ở miền Bắc và miền Nam có giống nhau không?

Chỉ số dùng để phân tích: **PM2.5 trung bình ngày**, ngưỡng 45 μg/m³.

## Nguồn dữ liệu
- **Nguồn:** Open-Meteo Air Quality API — https://open-meteo.com/en/docs/air-quality-api (dữ liệu CAMS, Copernicus)
- **Biến:** `pm2_5`, `pm10` theo giờ (μg/m³), giờ Việt Nam
- **Khoảng thời gian:** 2023-01-01 → 2025-12-31 (5 thành phố × 26.304 giờ = 131.520 dòng)
- **Ngày tải:** 19/12/2026
- **File:** `data/raw/air_quality_hourly_5_cities.csv` (dữ liệu gốc, không sửa)
- **Giấy phép:** CC BY 4.0 — ghi nguồn Copernicus (CAMS) và Open-Meteo
- **Lưu ý:** là giá trị ước tính từ mô hình, không phải số đo tại trạm quan trắc

## Cách chạy lại từ đầu
**Trên Google Colab:** mở từng notebook (File → Open notebook → GitHub → dán link repo), chạy ô "Chạy trên Colab" đầu tiên rồi Runtime → Run all, theo thứ tự 01 → 02 → 03.

**Trên máy:**
```bash
pip install requests pandas matplotlib jupyter
cd notebooks
jupyter nbconvert --to notebook --execute --inplace 01_lay_du_lieu.ipynb 02_lam_sach.ipynb 03_phan_tich.ipynb
```

- `01_lay_du_lieu.ipynb`: tải dữ liệu từ API vào `data/raw/`
- `02_lam_sach.ipynb`: kiểm tra thiếu/âm, gộp theo giờ thành trung bình ngày
- `03_phan_tich.ipynb`: trả lời 2 câu hỏi, xuất biểu đồ ra `figures/mua_o_nhiem_theo_thang.png`

## Kết quả chính (3 câu)
**Phát hiện trong một câu:** Hà Nội có nhiều ngày PM2.5 vượt 45 μg/m³ nhất (453/1.096 ngày), và mùa ô nhiễm miền Bắc (tháng 12–4) không trùng với miền Nam.

1. **Hà Nội có nhiều ngày PM2.5 vượt 45 μg/m³ nhất: 453/1.096 ngày (41,3%)**, tiếp theo là Hải Phòng (194 ngày, 17,7%); Cần Thơ, TP.HCM và Đà Nẵng thấp hơn hẳn (6,7%, 5,1%, 1,5%).
2. **Mùa ô nhiễm hai miền không giống nhau:** miền Bắc cao hơn hẳn, Hà Nội đạt đỉnh tháng 4 và tháng 1, là thành phố duy nhất có trung bình tháng vượt 45 μg/m³; miền Nam thấp hơn, đỉnh lệch sang giữa năm (Cần Thơ tháng 5, TP.HCM tháng 6); hai miền chỉ giống nhau ở xu hướng tăng lại vào tháng 11–12.
3. **Giới hạn:** số liệu là ước tính từ mô hình CAMS chứ không phải đo tại trạm, và trung bình tháng gộp cả 3 năm nên có thể che bớt khác biệt giữa các năm.

## Ai làm gì, có dùng AI ở đâu
| Thành viên | Vai trò | Việc chính | Dùng AI |
|---|---|---|---|
| Vũ Đình Hiếu | Trưởng nhóm / Kiểm định | Tạo repo, chia việc, duyệt và gộp PR, chạy lại toàn bộ, README | Claude dựng khung repo (README mẫu, 3 notebook) và soạn README này; soạn nội dung slide kết quả từ kết quả của nhóm |
| Nguyễn Đức Duy | Kỹ sư dữ liệu | Notebook 01, đưa dữ liệu gốc lên `data/raw` (PR #3) | Claude tải giúp file CSV ngày 19/12/2026 khi Colab gặp lỗi tải về |
| Phùng Trí Hiếu | Làm sạch | Notebook 02, tự viết nhận xét sau khi làm sạch (PR #5, #13) | Claude hỗ trợ chạy notebook |
| Vũ Thị Kim Ngân | Phân tích viên | Notebook 03, tự viết câu trả lời câu 1 và câu 2 (PR #6, #11) | Claude hỗ trợ chạy notebook |
| Lê Thị Linh Nhi | Trực quan | Biểu đồ chính trong `figures/` (PR #7), dán biểu đồ vào bảng nộp bài | Biểu đồ xuất từ notebook 03 do Claude chạy |
