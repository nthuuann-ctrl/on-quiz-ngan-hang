# Ôn quiz ngân hàng

Web tĩnh ôn trắc nghiệm, 20 bài, không cần build.

- `public/index.html`: giao diện và toàn bộ mã
- `public/questions.json`: câu hỏi, mỗi dòng một câu
- `wrangler.jsonc`: cấu hình Cloudflare

Mỗi câu trong `questions.json` gồm: `i` mã câu, `c` bài, `t` dạng (`M` trắc nghiệm, `T` đúng/sai, `F` điền khuyết), `q` đề, `o` lựa chọn, `a` đáp án, `k` trọng tâm, `n` ghi chú.

Khi repo đã nối với Cloudflare, mỗi lần đẩy thay đổi lên nhánh `main` thì web tự cập nhật.

Chạy thử trên máy: `python3 -m http.server -d public`
