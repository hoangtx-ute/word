# Word & Report Skills

Bộ skill cá nhân phục vụ viết, chuẩn hóa, biên tập và trình bày báo cáo / tài liệu Word (`.docx`) trên Codex và Antigravity.

## Danh sách skill

- **`report-writer/`**: Viết, sửa, review và định dạng báo cáo học thuật, kỹ thuật, tiểu luận, đồ án và tài liệu Word/DOCX (kèm `references/REPORT_STYLE_SPECIFICATION.md`).
- **`humanizer/`** (MIT): Biên tập câu chữ để giảm văn phong AI, giữ nguyên dữ kiện và nội dung gốc.

> Lưu ý: Các skill thao tác `.docx` mặc định của Codex (`documents`, `template-creator`, `openai-templates`) được cài sẵn theo runtime/plugin của Codex trên từng máy nên không đưa vào repo này.

## Cài đặt trên máy mới

Clone repo và copy hai thư mục `report-writer` và `humanizer` vào thư mục skill của agent bạn đang dùng:

- **Codex:** `~/.codex/skills/` (Windows: `%USERPROFILE%\.codex\skills\`)
- **Antigravity:** `~/.gemini/config/skills/`
