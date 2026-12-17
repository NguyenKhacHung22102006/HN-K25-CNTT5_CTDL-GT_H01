# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Hệ điều hành (Windows/macOS):** Windows
- **Phiên bản Python (gõ `python --version`):** Python 3.14.5

## 4.1. Phân tích độ phức tạp

| Hàm | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
|---|---|---|
| tim_may | O(n) | Duyệt từng máy đến khi tìm thấy hoặc hết danh sách. |
| loc_trung | O(n^2) | Với mỗi máy, kiểm tra thành viên trong danh sách kết quả bằng duyệt tuyến tính. |
| goi_het | O(n^2) | Mỗi lần pop(0) dịch phần còn lại của danh sách về đầu. |

## 4.2. Hàng máy chờ kiểm tra

> Chấm trực tiếp trên file phonedoc/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch bảo hành có nút Hoàn tác

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] huy_bao_hanh
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file phonedoc/lich_bao_hanh.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_bao_hanh, huy_bao_hanh xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file phonedoc/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
if len(ma) == 1:
    return True
if ma[0] != ma[-1]:
    return False
return la_doi_xung(ma[1:-1])

```

### b) Tên lỗi Python báo

```text
RecursionError: maximum recursion depth exceeded
```

### b) Nguyên nhân

Hàm chỉ có trường hợp cơ sở cho độ dài 1, nên chuỗi rỗng không dừng. Với chuỗi chẵn như "PD", hàm tiếp tục gọi chuỗi con rỗng và vượt giới hạn đệ quy.
