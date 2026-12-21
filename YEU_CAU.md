# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa việc đó trở lại trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, hiện có ba lệnh `add`, `list`, `done` (theo `HOP_DONG.md`). Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi `list` có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, không đổi tên hay đổi cấu trúc lưu của `todos.json`. Chỉ đổi đúng việc được chỉ định, giữ nguyên các việc khác. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước. Khi không làm được phải in đúng một dòng nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- Khi việc #1 "Đặt phòng họp" đã xong (`[x]`): `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp`, thoát mã 0, và `node todo.js list` in `#1 [ ] Đặt phòng họp`.
- Khi có #1 và #2 đều đã xong: `node todo.js undone 2` chỉ đổi #2 thành `[ ]`, việc #1 vẫn giữ `[x]` khi chạy `node todo.js list`.
- Trường hợp lỗi (thiếu số `node todo.js undone`, không phải số `node todo.js undone abc`, số không tồn tại `node todo.js undone 99`): mỗi lệnh in đúng một dòng lý do, thoát mã 1 và không đổi `todos.json`.
- Khi việc #2 chưa xong (`[ ]`): `node todo.js undone 2` in đúng một dòng lý do, thoát mã 1 và không đổi `todos.json`.
- Ba lệnh cũ: `node todo.js add "A"`, `node todo.js done 1`, `node todo.js list` vẫn in đúng như trước theo `HOP_DONG.md`.
```
