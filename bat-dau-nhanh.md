# Bắt đầu nhanh

## Mở đầu

Lần mở đầu trên một máy, Kwanmind hiện **Bản mẫu** — Bản đồ có sẵn “Next Token Prediction / Dự đoán token kế tiếp”. Đây là Bản đồ bình thường: sửa, vẽ thêm, Hoàn tác đều được; Đặt lại (reset) đưa nó về trạng thái mẫu.

## Từ Bản mẫu tới Bản đồ của bạn

1. Sửa trực tiếp trên canvas hoặc trong **Dàn ý** (xem [[Dàn ý|dan-y]]).
2. Thêm Chủ đề: Enter thêm Chủ đề ngang hàng trong Dàn ý; Tab thụt cấp.
3. Lưu Bản đồ vào **Thư viện** — mọi Bản đồ nằm ở một chỗ, nhóm trong **Thư mục** phẳng (một cấp), nhóm gốc là **Chưa vào thư mục**.
4. Muốn bắt đầu từ mẫu khác: **Mẫu bản đồ** trong Thư viện — chọn một **Bản đồ khởi đầu** sẽ tạo một Bản đồ mới, mẫu gốc không bị sửa tại chỗ.

## Chạy thử trên máy của bạn (cho người phát triển)

```bash
npm ci
npm run dev        # http://localhost:3000
```

## Ngăn chi tiết

Chọn một Chủ đề sẽ mở **Ngăn chi tiết**: Định nghĩa trước tiên, rồi Mức, Hạn, Biểu tượng, Hình dạng, Nhãn màu, Ảnh trong node, File đính kèm, Liên kết ngoài. Màn hình rộng: panel neo bên canvas, thu/lỏ được; dưới 900px: bottom sheet hai nấc.

## Ba gói tùy chọn (mặc định tắt)

Bật theo từng Chủ đề/Việc trong Ngăn chi tiết, mục **Học và tập trung**:

- **Hẹn giờ tập trung** — đếm ngược làm/nghỉ gắn với Chủ đề đang chọn khi bắt đầu phiên.
- **Giọng đọc Chủ đề** — giọng trình duyệt đọc cây Chủ đề đã chọn.
- **Nhắc hạn Việc** — nhắc theo Hạn của Việc.

Các gói này tắt mặc định; xem [[Phím tắt và trợ giúp|phim-tat-va-tro-giup]].
