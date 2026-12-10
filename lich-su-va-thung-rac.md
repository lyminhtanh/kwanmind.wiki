# Lịch sử và thùng rác

## Lịch sử thay đổi

**Lịch sử thay đổi**: các **Bước thay đổi** của một Bản đồ trên máy này — mỗi lần sửa là một mốc Bản đồ hoàn chỉnh, đúng bằng một bước Hoàn tác. Xem và khôi phục được. Lịch sử nằm trên thiết bị, **không** nằm trong File bản đồ (ADR 0041), và tách riêng với Hoàn tác trong phiên (undo của phiên hiện tại; UI dùng chữ “lần sửa” trong câu phụ chú/nút/toast).

## Thùng rác (30 ngày, trên máy)

- **Xóa** (trong Thư viện) nay nghĩa là chuyển Bản đồ vào **Thùng rác** — giữ tạm 30 ngày trên máy này, ẩn khỏi danh sách thường.
- **Khôi phục**: đưa Bản đồ từ Thùng rác về Thư viện, giữ nguyên định danh, Thư mục cũ (nếu còn), liên kết mây và Lịch sử thay đổi. Khôi phục không tự mở Bản đồ.
- **Xóa hẳn**: xóa vĩnh viễn Bản đồ đã ở Thùng rác — bỏ entry, xóa Lịch sử thay đổi trên máy và liên kết mây. **File thật trên mây không bao giờ bị ứng dụng xóa** (ADR 0012, 0053).

## Phân biệt dễ nhầm

| Chữ | Nghĩa |
|---|---|
| Hoàn tác | undo trong phiên, hoặc hành động trên toast ngay sau khi Xóa |
| Khôi phục | đưa Bản đồ từ Thùng rác về Thư viện |
| Xóa | chuyển vào Thùng rác 30 ngày |
| Xóa hẳn | xóa vĩnh viễn entry + lịch sử + liên kết mây trên máy |

Thùng rác, lịch sử và lựa chọn phong cách đều sống trong trình duyệt này tới khi bạn liên kết Drive hoặc xuất file — xem giới hạn ở [[Mây và đồng bộ|cloud-va-dong-bo]].
