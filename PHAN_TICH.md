# Bài 7 — Đo hiệu năng

Với n = 1.000, quét không nhiễu tốn 0,002 giây (2 ms), còn tạo danh mục tốn 0,05 giây (50 ms). Mã cũ gọi data = make_input(n) giữa hai lần đọc đồng hồ và bên trong vòng lặp, nên tính cả tạo dữ liệu lẫn quét. Việc này trái bước B1 và làm gọi tạo dữ liệu thừa repeat − 1 lần mỗi kích thước, mặc định là 4.

Mã cũ khởi tạo best = 0 rồi dùng elapsed > best nên giữ lần lâu nhất, gồm nhiễu lớn nhất. Sửa best thành vô cực và so elapsed < best. Với n = 1.000, lần chậm nhất cũ là 0,05 + 0,002 + 0,004 = 0,056 giây. Cột mili giây hiển thị 0,056 vì bị thiếu hệ số 1000 khi ghi kết quả.

| n | Thời gian 5 lần quét, tính bằng ms | Lần giữ | Bảng |
|---:|---|---:|---|
| 1.000 | 6; 2; 3; 2,5; 4 | 2 | 2,000 ms |
| 2.000 | 8; 4; 5; 4,5; 6 | 2 | 4,000 ms, x2,0 |
| 4.000 | 12; 8; 9; 8,5; 10 | 2 | 8,000 ms, x2,0 |
| 8.000 | 20; 16; 17; 16,5; 18 | 2 | 16,000 ms, x2,0 |

Tham số clock cho phép dùng đồng hồ mô phỏng để kiểm soát thời gian tạo dữ liệu và nhiễu. Kiểm thử cho kết quả lặp lại được và không phải chờ thời gian thật. Khi chạy thông thường, hàm dùng time.perf_counter.

| Ca thử | Mong đợi | Chạy thật |
|---|---|---|
| repeat = 1, hàm tốn 0,25 s | [(1, 250 ms)] | Khớp |
| sizes rỗng | [] | [] |
| Quét 10 ms, nhiễu lần lượt 0,5; 0,2; 0; 0,3 s | Giữ 10 ms ở lần 3 | Khớp |
| Quét 10 ms, nhiễu lần lượt 0; 0,2; 0,9 s | Giữ 10 ms ở lần 1 | Khớp |
| make_input tốn 3 s, hàm tốn 10/20 ms | [(10, 10 ms), (20, 20 ms)] | Khớp trong sai số số thực |

Kịch bản mẫu in đúng bốn dòng. Pytest đạt 7/7.
