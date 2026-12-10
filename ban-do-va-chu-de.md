# Bản đồ và Chủ đề

## Bản đồ, Chủ đề gốc, Nhánh

- **Bản đồ**: một sơ đồ tư duy. Một Bản đồ giữ một hoặc nhiều **Chủ đề gốc** (`parent === 0`), mỗi gốc đứng đầu cây riêng (ADR 0068).
- **Chủ đề**: một ý — văn bản ngắn, **Định nghĩa** tùy chọn (viết theo từng ngôn ngữ), và các Chủ đề con. Chủ đề cùng cha là anh em; Chủ đề ngay dưới cha là **Chủ đề con**.
- **Nhánh**: một Chủ đề cùng mọi Chủ đề con cháu ở mọi độ sâu.
- **Mầm** (Sprout): dấu chấm gốc tỏa ba lá tròn ở Chủ đề gốc đầu tiên và làm logo — không phải linh vật cũ.

Vai trò suy từ vị trí cây, không từ trường cấp bài học: Root = Chủ đề gốc, Branch = con trực tiếp của Root, Leaf = mọi Chủ đề còn lại.

## Các trường của một Chủ đề

- **Định nghĩa**: diễn giải của Chủ đề, theo ngôn ngữ. Có thể không có.
- **Mức**: độ sâu 1, 2 hoặc 3 trong bài học; Chủ đề không bao giờ sâu hơn cha.
- **Việc**: Chủ đề có ô kiểm. **Tiến độ** = tỉ lệ Việc con đã xong, chỉ hiện khi ít nhất hai con có ô kiểm.
- **Hạn**: ngày lịch địa phương (`YYYY-MM-DD`, trường `due`) đặt cho Việc — chọn nhanh Hôm nay / Ngày mai / +7 ngày / Cuối tuần, hoặc nhập ngày. Không đặt = không có hạn. **Quá hạn** hiện kèm số ngày, không chỉ màu.
- **Biểu tượng** (tối đa một, không gắn Chủ đề gốc), **Hình dạng** (Bo góc mặc định / Chữ nhật / Viên nang), **Nhãn màu** (mã ngữ nghĩa `col`, không phải mã hex) — đều lưu trong File bản đồ; giá trị lạ bị bỏ và báo khi nhập.
- **Ảnh trong node**: một ảnh minh họa duy nhất tải từ máy/camera, chép vào kho media của thiết bị, tham chiếu bằng tên file tương đối + hash + kích thước (`im`). Không bao giờ là URL ngoài hay base64 trong JSON.
- **File đính kèm**: tối đa 10 file (PNG/JPEG/WebP + PDF) trên một Chủ đề, tham chiếu bằng trường `at`; blob không đồng bộ mây.
- **Liên kết ngoài**: URL http/https gắn một Chủ đề (trường `u`), mở từ chip liên kết, Ngăn chi tiết hoặc Dàn ý. Giá trị không http(s) bị bỏ khi nhập.

## Liên kết chéo

Nét đứt giữa hai Chủ đề không phải cha–con. Một cặp Chủ đề có thể có nhiều Liên kết chéo. Khác Liên kết ngoài (URL ra ngoài).

## Bố cục

- **Bố cục tự động**: ứng dụng đặt mọi Chủ đề theo Nhánh; kéo một Chủ đề lên Chủ đề khác = thành Chủ đề con ở đó.
- **Bố cục tự do**: mỗi Chủ đề ở chỗ người dùng đặt; kéo đi bất cứ đâu, thả lên Chủ đề khác = đổi cha.
- **Bố cục từ trên xuống**: Chủ đề gốc ở trên cùng, mỗi cấp một hàng, Nhánh xếp trái→phải.
- **Bố cục tỏa tròn**: Chủ đề gốc ở tâm, mỗi Nhánh một cung tỉ lệ theo số lá thấy được, bắt đầu từ đỉnh quét kim đồng hồ; chữ luôn ngang.
- **Bố cục cân bằng trái–phải**: Chủ đề gốc ở giữa, Nhánh con chia tiền tố liên tục sang trái, phần còn lại sang phải cho chênh chiều cao nhỏ nhất.

## Sao chép / Dán Chủ đề

Sao chép lấy cả Nhánh (Chủ đề + con cháu, mọi trường trừ id/cha/vị trí) vào clipboard hệ thống dưới dạng JSON đóng dấu `{app:"kwanmind",kind:"topic-branch",v:1}`. Dán tạo id mới, tính lại Mức từ cha mới, ánh xạ lại Liên kết chéo nội bộ, đổi id đính kèm. Ảnh/File đính kèm chỉ đi dạng tham chiếu — trên máy khác blob có thể vắng (báo cho người dùng, không phải lỗi). Một lần dán = một bước Hoàn tác. Ctrl/⌘+C/V chỉ khi không đang gõ chữ. Không có cắt (Ctrl+X) ở v1.

## Đọc bản đồ

- **Nhánh tập trung**: giữ một Nhánh rõ nét, các Nhánh khác mờ đi (tổ tiên trên đường đi mờ ít hơn một bậc). Chỉ là trạng thái xem trong phiên, không lưu vào File bản đồ. Khác **chọn** (một Chủ đề để sửa) và **Chế độ tập trung** (ẩn khung giao diện).
- **Mức chi tiết**: Gọn / Chi tiết / Đầy đủ — ẩn Chủ đề theo Mức (Gọn còn ẩn dòng ngôn ngữ hai trên Chủ đề trừ Chủ đề đang chọn); không sửa Bản đồ.
- **Đang khóa**: chạm/phím không sửa được Bản đồ; xem, cuộn, zoom, chọn vẫn bình thường.
- **Chế độ trình bày**: đi qua ảnh chụp đông cứng của Bản đồ, từng **Bước trình bày** một (Tổng quan trước, rồi từng Chủ đề theo thứ tự duyệt trước); không sửa Bản đồ, thoát ra khôi phục đúng hình xem lúc vào. **Ghi chú người trình bày** (Định nghĩa) chỉ hiện cho người trình bày.
- **Chế độ tập trung**: ẩn Top Bar và thanh công cụ, còn lại canvas với thanh nổi nhỏ (hoàn tác, làm lại, zoom, vừa khung, gốc); không thay đổi Bản đồ.
- **Chế độ dễ đọc**: tùy chọn, mặc định tắt — mục tiêu chạm và chữ lớn hơn, nhãn chữ dưới nút icon, một ngôn ngữ tại một thời điểm trên Chủ đề. Bật một chạm từ phím tắt “Dễ đọc” trên header hoặc hàng cùng tên ở trang Hiển thị.
- **Quét chọn**: kéo khung trên vùng canvas trống bằng chuột để chọn nhiều Chủ đề; trên cảm ứng dùng đường “Chọn nhiều” trong ⋯.
