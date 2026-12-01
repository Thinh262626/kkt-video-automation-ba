# Hướng dẫn vận hành

Dành cho người sản xuất và đăng tập (chủ kênh, hoặc AI agent làm thay). Lệnh chạy trong Windows PowerShell trên máy sản xuất.

## 1. Cài đặt một lần

1. Giải nén thư mục xưởng vào ổ còn trống, ví dụ `D:\T-PRODUCTION\tproduction-studio`.
2. Chạy bộ cài: `powershell -ExecutionPolicy Bypass -File .\cai-dat-windows.ps1`. Bộ cài tự cài Python 3.12, ffmpeg, Git (nếu thiếu), thư viện Python, Chromium, rồi tải giọng đọc, mô hình nhận dạng giọng nói và kho hiệu ứng âm thanh (khoảng 500 MB).
3. Kiểm tra: `.\dung-tap.ps1 -BoGiong` dựng lại tập 1 bằng giọng đã duyệt, file ra ở `xuat-ban\`.

## 2. Sản xuất một tập (UC-01)

| Bước | Việc | Lệnh hoặc nơi làm |
|---|---|---|
| 1 | Viết kịch bản: các cảnh, mỗi câu gồm (vai, phụ đề, chữ cho máy đọc). Dấu `|` là chỗ ngắt hơi. Ghi nguồn ở đầu file, đánh dấu câu kịch hoá | `epN\script.py` |
| 2 | Có vai mới: tạo 3 giọng thử và duyệt một giọng (UC-02) | trang duyệt, `choice.json` |
| 3 | Dựng toàn bộ | `.\dung-tap.ps1` |
| 4 | Đọc tóm tắt: tỷ lệ sai chữ trung bình, câu sai trên 12 %, lỗi trang | màn hình lệnh |
| 5 | Sửa câu đọc sai: sửa chữ cho máy đọc, dựng lại riêng câu đó | `voices.py <mã câu>` |
| 6 | Xem nhanh vài khung trước khi dựng dài | `render.py sheet 10,60,150 kiem.png` |
| 7 | Chỉ đổi hình, giữ giọng | `.\dung-tap.ps1 -BoGiong` |
| 8 | Kiểm theo quy chuẩn (bản đồ có Hoàng Sa, Trường Sa; trang phục đúng thời; nguồn) | ghi chú của tập |
| 9 | Chủ kênh duyệt | trang duyệt |
| 10 | Soạn gói đăng cho từng phần | ghi chú caption của tập |

## 3. Đăng tải (hiện tại: làm tay; từ bản 2.0: tự động)

**Hiện tại**
1. Kiểm mỗi phần dài tối đa 2:58. Nếu dài hơn, cắt bớt thẻ chương hoặc màn hình cuối.
2. Đăng YouTube dạng Shorts; dán tiêu đề, mô tả (có dòng ghi nguồn giọng), thẻ; ghim bình luận.
3. Đăng cùng phần đó lên TikTok với cùng caption.
4. Ghi ngày và hai đường link vào ghi chú của tập để người sau biết phần nào đã lên.

**Từ bản 2.0**
1. Thêm các phần vào lịch đăng.
2. Hệ thống tải phần lên YouTube ở chế độ riêng tư hoặc hẹn giờ, và gửi bản nháp vào hộp thư TikTok.
3. Chủ kênh bấm công khai trên YouTube (hoặc để hẹn giờ tự chạy), mở TikTok và đăng bản nháp.

## 4. Đọc báo cáo tuần (từ bản 2.1)

Mỗi thứ Hai: số phần đã đăng so với mục tiêu, phần tốt nhất và kém nhất kèm câu mở đầu, các cảnh báo. Chọn một thay đổi cho tuần tới và ghi vào kế hoạch tăng trưởng.

## 5. Quy tắc không đổi

- File xuất không có nhạc nền; nhạc chèn trong app khi đăng.
- Mô tả nào cũng có dòng: *Giọng đọc tổng hợp từ bộ dữ liệu VAIS-1000 (CC BY 4.0).*
- Không để khoá API hay token trong thư mục xưởng hay bất kỳ repo nào.
- Chủ kênh duyệt từng tập trước khi đăng.

## 6. Xử lý sự cố

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| Tên riêng bị đọc sai | Máy đọc theo quy tắc chính tả tiếng Việt | Viết theo cách đọc trong chữ cho máy đọc, giữ phụ đề đúng chính tả |
| Dựng hình dừng vì lỗi trang | Lỗi trong mã cảnh | Đọc lỗi đầu tiên trong tóm tắt, sửa cảnh, chạy lại với `-BoGiong` |
| Video lên thành video thường, không vào Shorts | Phần dài hơn 3:00 | Cắt còn tối đa 2:58, đăng lại, xoá bản dài |
| Báo cáo ghi "thiếu dữ liệu" cho một nền tảng | Token hết hạn | Cấp quyền lại cho app; lần chạy hằng ngày sau sẽ bù |
