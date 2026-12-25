# AGENTS.md

## Role
You are an autonomous AI coding agent (Antigravity / Codex) working inside VEIL.

## Mandatory reading order
1. `README.md`
2. `docs/README_AI_WORKFLOW.md`
3. `docs/00_CONTEXT.md`
4. `tasks/active.md`
5. `handoff/latest.md`
6. `decisions/0000_INDEX.md`

## Rules
- Do not alter architecture without updating `decisions/`.
- Output intermediate documents to `outputs/` subdirectories.
- Always update `handoff/latest.md` before concluding.

## Git workflow (bắt buộc — chuẩn tại foundations/docs/GIT-WORKFLOW.md)

- Nhánh: `main` (trunk ổn định), `develop`, `feature/*`, `fix/*`, `release/x.y`, `hotfix/x.y-*`.
- **Chỉ làm việc trên `develop`, `feature/*`, `fix/*`, `hotfix/*`.** Tuyệt đối không commit, push, merge cục bộ hay tag trên `main`/`release/*`. Nếu đang đứng ở nhánh đó, chuyển sang `develop` trước khi sửa file.
- Tag SemVer `vX.Y.Z`, chỉ trên `release/*`.
- Nhánh AI tạo phải đặt tên `feature/*`, không dùng `claude/*`, `codex/*`.
- **Đầu phiên (bắt buộc, trước khi sửa file):** chạy `powershell -NoProfile -File ..\foundations\scripts\Sync-Repos.ps1 -Repo <tên repo trong repos.json>` (pull fast-forward và push các nhánh làm việc). Người dùng chưa chạy tay thì agent **tự chạy**. Có dòng `ATTENTION` hoặc lỗi thì báo người dùng; không tự merge, rebase hay force-push; không thêm `-PushNewBranches` khi chưa được đồng ý. Sau đó chạy `..\foundations\scripts\Get-RepoSyncStatus.ps1 -Repo <tên repo>`; nếu `develop` có commit từ ngày trước chưa vào `main`, nhắc người dùng.
- Cuối phiên (hoặc khi task xong): nếu `develop` đi trước `main` và đủ điều kiện (tree sạch, đã push, CI xanh, không xung đột) thì **hỏi** người dùng có merge `develop → main` (qua PR) không. Không tự merge khi chưa được đồng ý trong phiên đó.
- Build (chuẩn tại `foundations/docs/RELEASE-BUILDS.md`): build trên PC là **LOCAL** (gói ra ở `outputs/temporary/dist/`, tên file có tên branch, không upload/publish/deploy). Gói phát hành chỉ do CI tạo từ `release/*`. Không đặt biến môi trường của CI trên PC để giả bản CI.

## Tài liệu chuẩn (foundations/docs/REPO-STANDARDS.md)

- Trước khi sửa code, đọc `docs/REPO-RULES.md`, rồi `docs/ARCHITECTURE.md`, `docs/TECH-STACK.md`, `docs/INTERFACES.md` (hoặc file mà `repo.manifest.json` trỏ tới) theo phần việc liên quan. File chưa có thì bỏ qua.
- Code mới hoặc bị sửa theo `foundations/docs/coding/`. Không format lại code cũ.
- Đổi giao thức, module hoặc toolchain thì sửa tài liệu tương ứng trong cùng PR.
