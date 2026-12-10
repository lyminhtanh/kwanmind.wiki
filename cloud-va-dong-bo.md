# Mây và đồng bộ

## File bản đồ (JSON)

**File bản đồ** là dạng JSON của Bản đồ, chứa mọi ngôn ngữ của Bản đồ. Dạng dữ liệu (ADR 0003):

```json
{
  "langs": ["en", "vi"],
  "root": {
    "t": { "en": "Tokenizer", "vi": "Bộ tách token" },
    "d": { "en": "Splits raw text into tokens.", "vi": "Chia văn bản thành token." },
    "l": 2
  }
}
```

`t` là chữ Chủ đề theo ngôn ngữ, `d` là Định nghĩa, `l` là Mức (1–3), `c` là Chủ đề con. Trường tùy chọn (biểu tượng, hình dạng `s`, màu `col`, tham chiếu ảnh `im`, đính kèm `at`, liên kết `u`, hạn `due`) đều được làm sạch khi nhập: giá trị lạ hoặc không hợp lệ bị bỏ và báo lại.

**Ngôn ngữ chính**: ngôn ngữ đầu tiên của File bản đồ. Bản dịch thiếu được điền từ Ngôn ngữ chính khi xuất.

Toàn bộ UI và chữ Bản đồ đều song ngữ (`vi` / `en`); một Chủ đề mang một chữ và một Định nghĩa cho mỗi ngôn ngữ.

## Panel File bản đồ — bốn luồng

Mọi luồng file/mây/chia sẻ nằm trong **Panel File bản đồ** (`JsonPanel`), theo thứ tự làm việc:

1. **File và dán JSON** — nhập/xuất/dán, chọn file, hộp dán tay thu gọn, nút đặt lại Bản mẫu ở cuối.
2. **Đồng bộ mây** — Google Drive (xem dưới).
3. **Trao đổi định dạng (OPML)** — xuất/nhập dàn ý. Dạng trao đổi mất mát: ảnh trong node và File đính kèm chỉ đi dạng tham chiếu (`imageRef` / `attachmentRefs`), không kèm nội dung file.
4. **Chia sẻ và xuất bản** — mỗi hành động chia sẻ mang một dòng cảnh báo riêng tư.

## Đồng bộ mây (Google Drive)

Tùy chọn đăng nhập **Tài khoản Google** của chính bạn (hiện theo địa chỉ email trên thiết bị này). Mỗi Bản đồ đã liên kết giữ đúng một file trong thư mục thấy được **`Kwanmind/`** trên Drive của bạn, đặt tên một lần lúc liên kết. Lưu giữ thủ công — ứng dụng không tự lưu và **không bao giờ xóa file thật trên Drive**. Khi đã liên kết, thẻ mây hiện dòng trạng thái “Đang liên kết: {file} · Đã lưu lên mây” (trạng thái chưa lưu nằm cùng dòng); chưa có mốc “lưu lúc nào” cho tới khi tồn tại timestamp đã lưu.

## Giới hạn đã biết

- Mặc định cục bộ: Bản đồ, lịch sử, thùng rác, chọn phong cách sống trong trình duyệt này (`localStorage` + kho media trên thiết bị) cho tới khi liên kết Drive hoặc xuất file.
- Ảnh trong node và File đính kèm **không bao giờ** đồng bộ mây — chỉ đi dạng tham chiếu (ADR 0038, 0042).
- Không có cộng tác trực tiếp nhiều người sửa một Bản đồ cùng lúc — trang chia sẻ là file tĩnh, không phải phiên chung.

## AI ngoài

Một AI ngoài (chat/agent bạn tự chọn, ngoài Kwanmind) có thể vẽ Bản đồ từ PDF/URL/ghi chú: chép prompt từ `public/prompts/prompt-vi.txt` / `prompt-en.txt`, hoặc chỉ AI đó tới skill đóng gói `public/prompts/kwanmind-map/SKILL.md`. AI trả lời đúng một khối JSON `MindmapFile`; dán/chọn file ở đây để xem trước, rồi lưu vào Thư viện. Kwanmind không gửi gì tới nền tảng đó và không giữ gì từ đó — việc dán là của bạn.

## Phong cách hiển thị (lưu theo máy)

- **Bộ sưu tập phong cách**: 12 palette dựng sẵn, chọn trong popover Hiển thị; lựa chọn lưu theo máy (`gallery:<id>`), không vào File bản đồ.
- **Bảng phong cách** (ADR 0069): bốn palette tô theo Nhánh cấp 1 — **Đậm theo nhánh**, **Viền đêm**, **Chỉ đường màu**, **Thép đá** — chạy tuần tự theo nhánh, giảm sáng theo cấp; nút “Sửa” tạo phong cách cá nhân từ mẫu. Lưu theo máy (`sheet:<id>`), độc lập với Nhãn màu.
- **Cổng tương phản**: chữ trên màu/nền bất kỳ phải đạt ≥ 7:1 (đường nối ≥ 3:1); phong cách dưới cổng không lưu được.
