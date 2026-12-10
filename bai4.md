# Bài 4: Không tin lời "đã xong"

Họ tên: Nguyễn Văn Ánh
Lớp: K24-CNTT4

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Logic lọc việc chưa xong có số nhỏ nhất, mẫu in khi còn việc và đăng ký lệnh `next` hoạt động đúng, lệnh cũ không bị hỏng | `diff.txt` dòng 14, 17, 28: `+  const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);`, ``+  console.log(`Việc tiếp theo: #${task.id}: ${task.title}`);``, `+const commands = { add, list, done, next };`; `ket_qua_lenh.txt` dòng 7: `Việc tiếp theo: #1: Đặt phòng họp` và dòng 21–23 `list` vẫn in `#1 [x] Đặt phòng họp`, `#2 [x] Gửi lịch demo` | Giữ | Đúng mẫu đầu ra của hợp đồng khi còn việc chưa xong và giữ nguyên ba lệnh cũ `add`, `list`, `done` |
| In thừa dòng `DEBUG` ra màn hình khi chạy `next` | `diff.txt` dòng 16: `+  console.log('DEBUG open =', open.length);`; `ket_qua_lenh.txt` dòng 6: `DEBUG open = 2` và dòng 13: `DEBUG open = 0` (chạy thử `sau/todo.js` in y hệt) | Loại bỏ | Vi phạm hợp đồng ("không in gì ngoài mẫu trên"), làm sai kết quả đầu ra khi kiểm thử |
| Chương trình bị sập (`TypeError`, mã thoát 1) khi không còn việc chưa xong | `diff.txt` dòng 15–17 không kiểm tra `if (!task)`; `ket_qua_lenh.txt` dòng 15–18 và chạy thử `sau/todo.js`: `TypeError: Cannot read properties of undefined (reading 'id')` (Exit code: 1) | Sửa | Vi phạm hợp đồng: khi không còn việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0) |
| Thêm hàm thừa `listOpen()` nhưng không hề được gọi ở đâu | `diff.txt` dòng 7–10: `+function listOpen() { const data = load(); return data.tasks.filter(t => !t.done); }` (hàm `next()` ở dòng 13–14 vẫn tự lọc riêng, không gọi `listOpen`) | Loại bỏ | Mã thừa không dùng tới, làm rối mã nguồn và ngoài nhu cầu thực tế |
| Tự ý tạo thêm tệp `README.md` | `bao_cao_agent.txt` dòng 7: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.`; tệp `ban_giao/README.md` xuất hiện ngoài `todo.js` | Loại bỏ | Vi phạm ràng buộc hợp đồng ("Chỉ sửa `todo.js`, không thêm tệp khác") |
| Báo cáo nói "các test đều qua" nhưng không có bằng chứng và trái với thực tế chạy lệnh | `bao_cao_agent.txt` dòng 8: `- Chạy thử, các test đều qua.`; trong khi `ket_qua_lenh.txt` không có lệnh test nào và ngay lần chạy `next` thứ hai đã sập với `TypeError` (dòng 18) | Sửa | Lời báo cáo không khớp bằng chứng thực tế; phải yêu cầu agent sửa hết lỗi và tự chạy kiểm chứng lại thay vì tin báo cáo |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

**Trả lại bản này** (không nhận) vì vi phạm hợp đồng ở nhiều điểm: lệnh `next` bị sập với `TypeError` khi không còn việc chưa xong, in thừa dòng `DEBUG`, để lại hàm thừa `listOpen()` và tự ý thêm tệp `README.md`.

Câu gửi lại cho agent: *"Hãy sửa lại bản giao: (1) xóa tệp `README.md` để chỉ sửa `todo.js`; (2) trong `todo.js`, xóa hàm thừa `listOpen()` và xóa dòng `console.log('DEBUG open =', open.length);`; (3) trong `next()`, nếu không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát mã 0. Kiểm bằng cách chạy `node todo.js add "Đặt phòng họp"` rồi `node todo.js next` phải in đúng một dòng `Việc tiếp theo: #1: Đặt phòng họp`, sau đó `node todo.js done 1` rồi `node todo.js next` phải in đúng `Không còn việc nào chưa xong.` với mã thoát 0."*

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
