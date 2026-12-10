# Câu hỏi thường gặp

## Bản đồ của tôi nằm ở đâu?

Mặc định cục bộ: trong trình duyệt này (`localStorage` + kho media trên thiết bị), gồm Bản đồ, Lịch sử thay đổi, Thùng rác và lựa chọn phong cách. Chỉ khi bạn liên kết Google Drive hoặc xuất File bản đồ thì dữ liệu mới rời máy. Xem [[Bắt đầu nhanh|bat-dau-nhanh]] và [[Mây và đồng bộ|cloud-va-dong-bo]].

## “Xóa” có xóa hẳn không?

Không. **Xóa** chuyển Bản đồ vào **Thùng rác** 30 ngày trên máy. **Khôi phục** đưa về Thư viện nguyên định danh/thư mục/liên kết mây/lịch sử. Chỉ **Xóa hẳn** (từ Thùng rác) mới bỏ entry, lịch sử trên máy và liên kết mây — và file thật trên Drive không bao giờ bị ứng dụng xóa. Xem [[Lịch sử và thùng rác|lich-su-va-thung-rac]].

## Link chia sẻ có hết hạn / thu hồi được không?

Không. **Liên kết chỉ-đọc** (`#map=`) không hết hạn, không thu hồi; ai có link đều đọc được. Trang HTML xuất cũng vậy. Đừng gọi chúng là “link hết hạn”. Xem [[Chia sẻ và xuất bản|chia-se-va-xuat-ban]].

## Ảnh và file đính kèm có lên mây không?

Không. **Ảnh trong node** và **File đính kèm** chỉ đi dạng tham chiếu (`im`, `at`, OPML `imageRef`/`attachmentRefs`) — blob ở trên thiết bị, không đồng bộ Drive. Mở trên máy khác thì tham chiếu có thể trỏ tới blob vắng; ứng dụng báo cho bạn, không phải lỗi.

## Nhiều người sửa một Bản đồ cùng lúc được không?

Chưa có. Cộng tác trực tiếp (live collaboration) chưa được dựng; trang chia sẻ là file tĩnh, không phải phiên chung.

## Tôi dùng AI ngoài vẽ Bản đồ thế nào?

Chép prompt từ `public/prompts/prompt-vi.txt` / `prompt-en.txt` (hoặc chỉ AI tới skill `public/prompts/kwanmind-map/SKILL.md`), AI trả đúng một khối JSON `MindmapFile`; dán/chọn file ở đây để xem trước rồi lưu vào Thư viện. Kwanmind không gửi/giữ gì từ nền tảng đó. **Trả lời AI** trong app là việc khác: Worker của bạn trả lời cách dùng app từ hướng dẫn đóng gói.

## Chữ nào không nên dùng lẫn?

Theo `GLOSSARY.md` (thuật ngữ đã khóa):

| Nên dùng | Tránh | Vì sao |
|---|---|---|
| Bản đồ | Sơ đồ (cho toàn bộ), file | “file” dành cho File bản đồ |
| Chủ đề | Node (trong chữ UI tiếng Việt) | Thuật ngữ khóa |
| Dàn ý | Outline (trong UI tiếng Việt) | Thuật ngữ khóa |
| Việc | Task/Todo item | Tránh lẫn Việc với Bài |
| Định nghĩa | Mô tả | Thuật ngữ khóa |
| Hạn | Deadline, ngày hết hạn | Hạn là ngày lịch địa phương, không phải thời điểm tuyệt đối |
| File bản đồ | File JSON (khi nói định dạng Bản đồ) | Thuật ngữ khóa |
| Liên kết ngoài | Liên kết chéo, hyperlink | Liên kết chéo là nét đứt nội bộ |
| Nhánh tập trung | Zen mode, branch lock | Phân biệt với chọn và Chế độ tập trung |
| Hẹn giờ tập trung | Pomodoro, Zen | Thuật ngữ khóa |

## “Đang khóa” khác “chỉ đọc” thế nào?

**Đang khóa** là trạng thái khóa theo Bản đồ trên thiết bị này: chạm/phím không sửa được, nhưng xem/cuộn/zoom/chọn vẫn bình thường. Tránh gọi là readonly hay chế độ chỉ đọc trong chữ UI tiếng Việt.

## Mẫu bản đồ hoạt động ra sao?

**Mẫu bản đồ** là định nghĩa Bản đồ khởi đầu đóng gói trong catalogue (index nạp cùng app, thân chỉ nạp khi bạn chọn). Chọn một mẫu sẽ tạo một **Bản đồ khởi đầu** mới mẻ — mẫu gốc không bao giờ bị sửa tại chỗ. **Bản mẫu** (Next Token Prediction) là Bản đồ dựng sẵn mở lần đầu, sửa tự do, đặt lại được.

## Còn câu hỏi?

Xem `README.md`, `GLOSSARY.md` và `docs/design.md` trong repo; các quyết định thiết kế nằm ở `docs/adr/` (ví dụ ADR 0037 cho liên kết chỉ-đọc, 0043/0044 cho hai loại trang HTML, 0053 cho Thùng rác, 0068 cho nhiều Chủ đề gốc).
