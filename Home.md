# Kwanmind — Tài liệu

Vẽ ý nghĩ, nhẹ như mây. Sơ đồ tư duy chạy hoàn toàn trong trình duyệt mặc định. Lần mở đầu tiên hiện **Bản mẫu** (Bản đồ mẫu “Next Token Prediction / Dự đoán token kế tiếp”) — một **Bản đồ** bình thường, sửa tự do được.

Wiki này tóm tắt cách dùng từ `README.md` và `GLOSSARY.md` của repo (thuật ngữ đã khóa). Chi tiết quyết định nằm trong `docs/adr/`; đặc tả hình ảnh trong `docs/design.md`.

## Mục lục

- [[Bắt đầu nhanh|bat-dau-nhanh]]
- [[Bản đồ và Chủ đề|ban-do-va-chu-de]]
- [[Dàn ý|dan-y]]
- [[Mây và đồng bộ|cloud-va-dong-bo]]
- [[Chia sẻ và xuất bản|chia-se-va-xuat-ban]]
- [[Lịch sử và thùng rác|lich-su-va-thung-rac]]
- [[Phím tắt và trợ giúp|phim-tat-va-tro-giup]]
- [[Câu hỏi thường gặp|cau-hoi-thuong-gap]]

## Thuật ngữ cốt lõi

- **Bản đồ**: một sơ đồ tư duy — một hay nhiều **Chủ đề gốc** (`parent === 0`), mỗi Chủ đề gốc đứng đầu một cây.
- **Chủ đề**: một ý trong Bản đồ, gồm văn bản ngắn, **Định nghĩa** tùy chọn theo từng ngôn ngữ, và các Chủ đề con bên dưới.
- **Nhánh**: một Chủ đề cùng mọi Chủ đề con cháu ở mọi độ sâu.
- **Việc**: Chủ đề có ô kiểm — việc đánh dấu khi xong. **Việc chưa xong** = Việc chưa đánh dấu.
- **File bản đồ**: dạng JSON của Bản đồ, dùng để nhập/xuất.

> Tránh dùng lẫn: “node”, “sơ đồ” (cho toàn bộ), “file” (cho Bản đồ) — xem [[Câu hỏi thường gặp|cau-hoi-thuong-gap]].
