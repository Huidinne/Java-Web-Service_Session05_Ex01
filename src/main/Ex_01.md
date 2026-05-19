# [Bài tập 1]: Nguyên tắc cơ bản của REST

## 1. REST yêu cầu dùng danh từ (số nhiều) cho đường dẫn URL, không dùng động từ. Đúng hay sai?

**Đúng.** REST nên dùng **danh từ (số nhiều)** để biểu diễn tài nguyên, còn hành động được thể hiện bằng HTTP Method.

### Ví dụ đúng (API quản lý sinh viên)
- `GET /students`
- `POST /students`

### Ví dụ sai
- `GET /getStudents`
- `POST /createStudent`

---

## 2. Các phương thức HTTP

| Method | Mục đích chính            | Có body không? (thường) |
|--------|---------------------------|-------------------------|
| GET    | Lấy dữ liệu               | Không                   |
| POST   | Tạo dữ liệu mới           | Có                      |
| PUT    | Cập nhật toàn bộ dữ liệu  | Có                      |
| PATCH  | Cập nhật một phần dữ liệu | Có                      |
| DELETE | Xóa dữ liệu               | Không                   |

---

## 3. Phân biệt PUT và PATCH

Giả sử có sản phẩm:

```json
{
    "id": 1,
    "name": "Bút bi",
    "price": 5000
}
```

### PUT `/products/1`

Body:

```json
{
    "name": "Bút mực"
}
```

Kết quả:

```json
{
    "id": 1,
    "name": "Bút mực",
    "price": null
}
```

PUT cập nhật **toàn bộ tài nguyên**, trường không gửi lên có thể bị ghi đè hoặc mất.

### PATCH `/products/1`

Body:

```json
{
    "name": "Bút mực"
}
```

Kết quả:

```json
{
    "id": 1,
    "name": "Bút mực",
    "price": 5000
}
```

PATCH chỉ cập nhật **một phần tài nguyên**, các trường khác giữ nguyên.

### Khác biệt
- **PUT:** Cập nhật toàn bộ tài nguyên.
- **PATCH:** Cập nhật một phần tài nguyên.

---

## 4. HTTP Status Codes

| Mã  | Ý nghĩa               | Tình huống ví dụ                        |
|-----|-----------------------|-----------------------------------------|
| 200 | OK                    | Lấy danh sách sinh viên thành công      |
| 201 | Created               | Thêm sinh viên mới thành công           |
| 204 | No Content            | Xóa sinh viên thành công                |
| 400 | Bad Request           | Thiếu dữ liệu hoặc dữ liệu không hợp lệ |
| 404 | Not Found             | Không tìm thấy sinh viên                |
| 500 | Internal Server Error | Lỗi phía máy chủ                        |