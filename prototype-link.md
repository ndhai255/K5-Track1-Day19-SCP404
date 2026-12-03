# Prototype Link — Nhóm SCP404

> Prototype là HTML/CSS/JS tĩnh, không backend, không gọi API. Mọi phản hồi AI là canned output (xem [prototype/assets/app.js](prototype/assets/app.js)).

## Link online

**GitHub Pages:** `https://<github-user>.github.io/K5-Track1-Day19-SCP404/prototype/` *(điền sau khi bật Pages: Settings › Pages › Deploy from branch `main` / root)*

| Phương án | Link |
|---|---|
| Trang bắt đầu (chọn thứ tự luân phiên) | `.../prototype/index.html` |
| Option A: Tự kiểm theo rubric | `.../prototype/option-a.html` |
| Option B: Bảng đối chiếu có bằng chứng | `.../prototype/option-b.html` |
| Option C: AI rà và đề xuất bản sửa | `.../prototype/option-c.html` |

## Chạy trên máy

```bash
cd prototype && python3 -m http.server 8000
# mở http://localhost:8000/
```
(Hoặc mở trực tiếp file `prototype/index.html` bằng trình duyệt.)

## Dành cho người điều phối

- Thêm `#note` vào cuối link để hiện ghi chú điều phối (Expect / Watch for / Do not explain) ở góc màn hình. **Không** mở chế độ này trên máy tester đang dùng.
- Thứ tự luân phiên: Phiên 1 `option-a.html?order=ABC` · Phiên 2 `option-b.html?order=BCA` · Phiên 3 `option-c.html?order=CAB`. Màn hình kết quả có nút đi tiếp sang phương án sau.
- Reset: nút **↺ Làm lại** ở góc trên, hoặc tải lại trang. Prototype không lưu gì.
