# other9modes — kho lưu trữ các chế độ chơi của Evolution Sandbox

Kho này giữ nguyên mã nguồn các chế độ đã được gỡ khỏi game chính (chỉ còn Merging) tại https://github.com/nicolasather/evosandbox.

- Nguồn: nhánh `backup/main-pre-merge-only-20261217` của evosandbox, commit `9ba3200a35d5b9359a8ba30a4d83ce7527d70da5` (17/12/2026).
- Đường dẫn giữ đúng như repo gốc. File dùng chung (engine, store profile, save, museum, ...) KHÔNG nằm ở đây, vẫn ở evosandbox cùng commit trên.
- `MANIFEST.sha256`: SHA-256 của từng file; kiểm bằng `sha256sum -c MANIFEST.sha256`.

## Nội dung (291 file)
Civilization (+civprog chưa có, xem ghi chú), Survival, Archaeologist, Decipher, Historical Escape Room, Alien Archaeology, Reverse Evolution, Minimum Path, Tech Sudoku, Mega Challenge (weekly): component, lib, test, css `app/_*.css`, dữ liệu `data/`, tài nguyên `public/`, tài liệu `docs/civilization-overhaul`, hướng dẫn `lib/guide/*`, `ModeHub.tsx` bản cũ, `ModeStage`, `ModeBackdrop`, `ModeHelp`, `WorkspaceShell`.

## Lô 2 (MANIFEST.batch2.sha256)
Hệ thống mode-packets của `creative` (lib/server/creative/modes, route mode-packets, MODE_AI_CONTRACTS.md), survivalPrimer và các test chỉ dành cho chế độ.

## Nhánh chore
Xem `chore-branch-0776439/README.md` (70 file; không phải 71).

## Khôi phục
Sao chép các thư mục vào evosandbox ở commit nguồn để chạy lại; hoặc checkout commit đó. Các chế độ cần thêm `lib/modes`, `lib/profile`, `lib/save`, `lib/museum` của evosandbox.
