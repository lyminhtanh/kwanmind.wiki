# Chia sẻ và xuất bản

Mọi luồng nằm trong **Panel File bản đồ**, thẻ “Chia sẻ và xuất bản” — xem [[Mây và đồng bộ|cloud-va-dong-bo]].

## Liên kết chỉ-đọc (`#map=`)

Bản đồ chia sẻ dạng `#map=` + base64url(deflate(JSON)) trong fragment của URL (ADR 0037): chỉ chữ, vị trí và Liên kết chéo — không Tiến độ, không giọng đọc. Ai có link đều đọc được; **không hết hạn, không thu hồi được**. Mở link là xem-only; bấm “Lưu bản vào Thư viện” mới tạo bản sao của riêng bạn.

## Hai loại trang HTML xuất

1. **Trang chia sẻ chỉ-đọc** (ADR 0043): file `.html` tự chứa, tối giản, không script — chỉ chữ, Định nghĩa, cây Chủ đề và Liên kết chéo. Dùng khi liên kết `#map=` quá dài. Người nhận chỉ xem, không sửa.
2. **Trang xuất bản tĩnh** (ADR 0044): trang đầy đủ hơn — hiện Định nghĩa, ô kiểm chỉ trong phiên, nghe phát âm bằng giọng trình duyệt, ảnh nhúng khi có; mở offline, đăng lên host tĩnh bất kỳ. Không gồm Tiến độ, khóa, cấu hình mây; không tự đẩy lên repo nào.

Cả hai đều **không do server nào giữ** và không tự đẩy đi đâu. Ai có file/link đều đọc được Bản đồ — không có hết hạn hay thu hồi.

## Xuất PNG/PDF

Canvas xuất thành ảnh hoặc PDF. Xuất PNG/PDF giữ chữ lá ở 12px có chủ đích (khác sàn chữ trên màn hình).

## Lưu ý riêng tư

- Liên kết và file HTML không có bản sao trên server: mất link là mất đường xem, lộ link là mọi người đọc được.
- `#map=` không phải đầu ra của AI ngoài — AI ngoài trả đúng một khối JSON `MindmapFile` để nhập vào Thư viện (xem [[Mây và đồng bộ|cloud-va-dong-bo]]).

## Thuật ngữ

- **Liên kết chỉ-đọc**: dạng `#map=…` ở trên.
- **Trang chia sẻ chỉ-đọc** ≠ **Trang xuất bản tĩnh**: bản tối giản không script để thay link dài, đối đầu bản tương tác đầy đủ nhúng ảnh.
- Tránh gọi là “link chia sẻ công khai” hay “link hết hạn” — không tồn tại server giữ hay hạn hết.
