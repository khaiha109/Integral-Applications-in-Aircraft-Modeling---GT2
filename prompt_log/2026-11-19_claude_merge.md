# 2026-11-19 — Gộp code của Vĩ vào repo chính và hoàn thiện phần còn thiếu

- **Công cụ AI:** Claude (Opus 5.5), qua ứng dụng Claude (truy cập thư mục trên laptop của Khải).
- **Người yêu cầu:** Hà Ngọc Khải.

## Prompt gốc (nguyên văn)

> Vậy phần bài làm của Vỹ trong github upload có đạt yêu cầu về code so với đề bài không, cập nhật code của Vỹ vào trong folder code chính …Aircraft…-GT2 giúp tôi, sau đó thêm và sửa các phần còn thiếu, xuất đủ các hình cho phần nội dung của tôi và Thế Anh trong chương 3 cũng như tôi và Giang trong chương 4, sau đó cập nhật lại chương 3 Final, chương 4 (Khải), bỏ hết tất cả hình ảnh xuất được vào folder figures. Ngoài ra các hình ảnh xuất được từ code bỏ đúng vào folder chứa hình ảnh trong code giúp tôi.

## Tóm tắt phản hồi / phần được dùng

1. Đối chiếu `GitHub_upload.zip` (bản Vĩ) với README: phần hình học, tích phân kép/bội ba, kiểm chứng hình học, hình 3D đạt; còn thiếu 2 hàm đồ thị + 2 test của Khải, notebook rỗng, ghi kết quả vào `outputs/` thay vì `results/`.
2. Chép code Vĩ vào repo chính; giữ nguyên `aero.py`, `config.py`, `params.yaml` (không đổi so với bản Vĩ).
3. Thêm `calculate_wing_volume` (tích phân bội ba khối cánh) và `independent_checks` (lưới tam giác, Monte Carlo) để mọi số liệu ở Chương 4 đều xuất từ code.
4. Hoàn thiện `plot_cp_distribution`, `plot_lift_drag_polar` và các đồ thị khí động khác trong `visualize.py`; thêm hình 2D (hình chiếu cánh, mặt cắt thân, khối lượng vỏ) và diện tích mặt thân trong `fuselage.py`.
5. Viết 2 test khí động của Khải; tạo `notebooks/demo.ipynb`; `main.py` xuất 13 hình + 10 bảng vào `results/`.
6. Kết quả số không đổi so với bản Vĩ: S = 13,5 m², A = 27,5649 m², V = 8,7552 m³, V cánh = 1,5442 m³, m vỏ = 220,45 kg, L = 15 850,70 N, D = 599,75 N. 14/14 test đạt.

Các phần do AI viết cần thành viên phụ trách rà soát trước khi nộp (xem `AI_DECLARATION.md`).
