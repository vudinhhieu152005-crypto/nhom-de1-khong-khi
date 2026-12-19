# Nhóm 1 — Đề 1: Không khí 5 đô thị

## Đề và hai câu hỏi
1. Hà Nội, Hải Phòng, Đà Nẵng, TP.HCM, Cần Thơ: nơi nào nhiều ngày vượt 45 μg/m³ nhất?
2. Mùa ô nhiễm ở miền Bắc và miền Nam có giống nhau không?

## Nguồn dữ liệu
- **Nguồn:** Open-Meteo Air Quality API — https://open-meteo.com/en/docs/air-quality-api (dữ liệu CAMS, Copernicus)
- **Biến:** `pm2_5`, `pm10` theo giờ (μg/m³), giờ Việt Nam
- **Khoảng thời gian:** 2023-01-01 → 2025-12-31
- **Ngày tải:** (Kỹ sư dữ liệu điền sau khi chạy notebook 01)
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

## Kết quả chính (3 câu)
1. ...
2. ...
3. ...

## Ai làm gì, có dùng AI ở đâu
| Thành viên | Vai trò | Việc chính | Dùng AI |
|---|---|---|---|
| Hiếu | Trưởng nhóm / Kiểm định | Tạo repo, duyệt và gộp PR, chạy lại toàn bộ | Claude: dựng khung repo, README mẫu |
| Nguyễn Đức Duy | Kỹ sư dữ liệu | Notebook 01, nguồn, ngày tải, giấy phép | |
| Trí Hiếu | Làm sạch | Notebook 02 | |
| Kim Ngân | Phân tích viên | Notebook 03: câu 1 và câu 2 | |
| Nhi | Trực quan | Biểu đồ chính, slide kết quả | |
