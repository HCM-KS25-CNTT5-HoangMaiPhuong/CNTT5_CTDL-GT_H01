# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:08** 
- **Họ tên:Hoàng Mai Phương**
- **Lớp:CNTT5**
- **Link repository:https://github.com/HCM-KS25-CNTT5-HoangMaiPhuong/CNTT5_CTDL-GT_H01.git**
- **Hệ điều hành (Windows/macOS):Windows**
- **Phiên bản Python (gõ `python --version`):Python 3.14.5**

## 4.1. Phân tích độ phức tạp

| Hàm          | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                                                                       |
| ------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| tim_don_giat | O(n)                             | Trường hợp xấu nhất là phải duyệt tuyến tính qua n phần tử trong danh sách, mỗi lần  tốn O(1), tổng độ phức tạp thời gian tốn O(n)    |
| loc_trung    | O(n^2)                           | Trong mỗi vòng lặp phải kiểm tra phần tử có not in trong ds_don_giat, mỗi lần tốn O(n), tổng độ phức tạp thời gian tốn O(n^2)         |
| goi_het      | O(n^2)                           | Trong mỗi vòng lặp, khi thực hiện pop(0) phải di chuyển các phần tử phía sau, mỗi lần tốn O(n), tổng độ phức tạp thời gian tốn O(n^2) |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] huy_nhan
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] hoan_tac đẩy thao tác vào _lam_lai
- [x] lam_lai
- [x] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
ABBA

```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range

```

### b) Nguyên nhân

vì không kiểm tra điều kiện khi len(ma) == 0, khi độ dài chuỗi bằng số chẵn, ta cắt hai đầu khi đó chuỗi trả về "" và bị lỗi "IndexError: string index out of range"
