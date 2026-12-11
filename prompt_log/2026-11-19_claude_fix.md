# 2026-11-19 (tối) — Rà soát code và sửa lỗi

- **Công cụ AI:** Claude (Opus 5.5).
- **Người yêu cầu:** Hà Ngọc Khải.

## Prompt gốc (nguyên văn)

> Kiểm tra code final trong folder Integral-Applications-in-Aircraft-Modeling---GT2, xem còn lỗi gì hay thiếu sót gì không

> Bạn khỏi rà soát, sau đó thực hiển chỉnh sửa lỗi trên giúp mình nhé

## Tóm tắt phần đã sửa

1. `aero.py`: tải theo sải trước đây là g(η)·c(y) nên không đúng dạng elip trên cánh thon (C_L lớn hơn a·α_e khoảng 5%). Nay g(η) = (4/π)√(1-η²)·c̄/c(y), tải đúng elip, N = q·a·α_e·S. Kết quả mới: L = 15 089,6 N, D = 562,0 N, C_L = 0,507, L/D = 26,85.
2. Thêm test tổng lực nâng của tải elip (15/15 test đạt).
3. Bỏ import thừa; README mục 3 (cấu trúc thư mục) và checklist mục 9 cập nhật theo thực tế.
4. `report/`: script dựng Chương 3, 4 dùng đường dẫn tương đối trong repo, ghi ra `report/out/`; xóa các script cũ không dùng.
5. Xóa `GitHub_upload.zip` (trùng nội dung đã gộp) và `prompt_log/2026-11-09_ten-chu-de.md` (file mẫu rỗng).

Còn lại: Vĩ bổ sung `prompt_log/2026-11-14_vi_steps.md`; cài `streamlit` vào `.venv` để chạy dashboard.
