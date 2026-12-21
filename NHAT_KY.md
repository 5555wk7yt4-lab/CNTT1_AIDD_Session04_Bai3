# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: Cao Tất Thành
- Lớp: K24_CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Hỏi trước khi chạy lệnh terminal và sửa tệp
- Ngày làm: 2026-12-21

## 1. Các lệnh đã chạy, kết quả đọc được

| Bước | Lệnh | Kết quả |
|---|---|---|
| Kiểm tra môi trường | `node kiem_moi_truong.js` | 4/4 dòng ĐẠT (Node 22.20.0, Git 2.51.0, đã có user.name và user.email) |
| Điểm xuất phát | `git init; git add .; git commit -m "Điểm xuất phát"` | Tạo commit `654b391` với 5 tệp ban đầu |
| Kiểm tra khung | `node ..\..\bai2\kiem_khung.js YEU_CAU.md 4 6` | Mọi dòng ĐẠT (5 gạch tiêu chí) |
| Commit khung | `git add YEU_CAU.md; git commit -m "Yêu cầu: lệnh undone"` | Tạo commit `d0793b0` |
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"; node todo.js add "Gửi lịch demo"; node todo.js done 1; node todo.js list > ../ban_luu.txt` | Lưu `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` vào `../ban_luu.txt` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: chạy thật | `node todo.js undone 1; node todo.js list; node todo.js undone abc` | `Đã mở lại #1: Đặt phòng họp`; list hiện `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`; `undone abc` in `Số việc không hợp lệ: "abc".` |
| Sau khi agent xong: bản sau | `node todo.js done 1; node todo.js list > ../ban_sau.txt` | Đưa `#1` về `[x]` và lưu vào `../ban_sau.txt` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì, mã thoát 0 (hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git status --short` và `git diff --stat` | Chỉ sửa `todo.js` (`1 file changed, 15 insertions(+), 2 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay sau khi sửa `todo.js` | 8/8 tình huống đạt: lệnh cũ giữ nguyên, `undone` mở lại đúng việc, 4 trường hợp lỗi (thiếu số, không phải số, không có trong danh sách, chưa xong) đều in 1 dòng lý do, thoát mã 1 và giữ nguyên dữ liệu |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có `todo.js` bị sửa (+15/-2 dòng), không có tệp mới hay tệp ngoài phạm vi bị đụng tới |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone abc`, rồi khôi phục bằng `done 1` và so với `../ban_luu.txt` | Output đúng mẫu hợp đồng, lỗi in đúng 1 dòng, và `ban_sau.txt` khớp hoàn toàn với `ban_luu.txt` |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ `todo.js` được sửa, thêm hàm `undone` và cập nhật `commands` + thông báo cách dùng | Giữ | Đúng phạm vi khung yêu cầu, không sửa tệp khác, không thêm gói npm |
| Không thấy chỗ hỏng | Giữ | `kiem_tra.js` đạt 8/8, chạy thật đúng hợp đồng, và `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không có khác biệt |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không

## Lịch sử commit trước khi commit nhật ký (`git log --oneline`)

```text
d0793b0 Yêu cầu: lệnh undone
654b391 Điểm xuất phát
```
