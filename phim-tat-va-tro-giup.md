# Phím tắt và trợ giúp

## Phím tắt đã ghi trong tài liệu repo

| Thao tác | Phím / cách mở |
|---|---|
| Thêm Chủ đề ngang hàng (trong Dàn ý) | Enter |
| Thụt cấp / lùi cấp (trong Dàn ý) | Tab / Shift+Tab |
| Sửa chữ hàng Dàn ý | nháy đúp, F2, hoặc chạm lần hai |
| Sao chép / Dán cả Nhánh (khi không đang gõ chữ) | Ctrl/⌘+C / Ctrl/⌘+V |
| Menu ngữ cảnh tại đối tượng | chuột phải, nhấn giữ, hoặc Shift+F10 |
| Đóng trang Hiển thị lùi về trang ⋯ | Esc hoặc bấm scrim |

Không có Ctrl+X (cắt) ở v1.

## Gợi ý tại chỗ

**Gợi ý tại chỗ** (smart hint): gợi ý ngắn hiện đúng lúc bên đối tượng cần, tự ẩn sau 6 giây, tối đa một gợi ý tại một thời điểm. Làm đúng hành động được gợi ý hoặc bấm `×` thì tắt vĩnh viễn trên máy. Mục “Hiện lại gợi ý” trong Trợ giúp bật lại. Khi đang hiện **Dòng chào lần đầu** (dòng đón chào gắn canvas lần mở đầu tiên trên một máy), gợi ý bị chặn.

## Trợ giúp và Trợ lý

- **Dòng chào lần đầu**: xuất hiện lần mở đầu trên một máy, nói Bản đồ đang mở là Bản mẫu sửa tự do được, cách bắt đầu sửa/thêm, kèm nút chữ “Vẽ bản đồ đầu tiên” (mở luồng Trợ lý vẽ bản đồ đầu tiên) và — chỉ khi bản dựng thật có mẫu — “Bắt đầu từ mẫu”. Không tự ẩn; nhớ trạng thái chỉ trên máy (`kwanmind.welcome.v1`).
- **Trợ lý vẽ bản đồ** (Map guide assistant): dùng biểu tượng Mầm làm logo; luồng “Vẽ bản đồ đầu tiên” mở từ dòng chào.
- **Trả lời AI**: câu trả lời do **Worker của bạn** (Cloudflare Worker bạn tự triển khai vào tài khoản mình từ mã hướng dẫn đóng gói) viết lại từ các đoạn hướng dẫn có sẵn, dùng **Mã trợ lý** theo máy. Đây không phải chat AI tích hợp vẽ Bản đồ — việc vẽ bằng AI ngoài xem [[Mây và đồng bộ|cloud-va-dong-bo]].

## Mục Học và tập trung

Ba gói tùy chọn bật theo Chủ đề/Việc trong Ngăn chi tiết (không nằm trong menu ⋯):

- **Hẹn giờ tập trung** — hết giờ làm không tự đánh dấu ô Việc. Một phiên hoàn thành là một **Phiên tập trung**, đếm theo Chủ đề chỉ trên máy này, không ghi vào File bản đồ.
- **Giọng đọc Chủ đề** — giọng hệ thống của trình duyệt đọc cây con của Chủ đề đã chọn theo thứ tự duyệt trước, từ nút loa trong Ngăn chi tiết; không chọn giọng, không lưu âm thanh.
- **Nhắc hạn Việc** — theo trường Hạn của Việc.

## Menu ⋯

Menu ⋯ có trần chiều cao `min(100dvh-120px, 640px)` và cuộn nội bộ; “Hiển thị” là trang thứ hai trong cùng popover (nút “← Quay lại — Xem thêm” ở đầu trang), không phải popover mở-chồng-lên. Ba nhóm, trên xuống: **Xem màn hình** (chỉ xem/di chuyển) → **Làm với Bản đồ này** (tác động lên Bản đồ/trạng thái xem; cuối nhóm là dòng chỉ đường tới Học và tập trung) → **Lưu và xuất file** (sau đường kẻ: Xuất PNG/PDF, File bản đồ, Lưu lên mây khi hẹp).

Ở header hẹp (≤480px), Thư viện và ⋯ Thêm luôn hiện kèm nhãn chữ (≥48px); Trợ lý vào bằng FAB neo trên dock hai hàng.
