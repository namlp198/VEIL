# Architecture

## Context

VEIL phủ mọi màn hình bằng lớp nền theo theme và chỉ cho các cửa sổ được chọn nổi lên trên; app khác vẫn chạy. Cấu hình do Super Admin của hệ điều hành quản lý. Thiết kế đầy đủ: [03_ARCHITECTURE.md](03_ARCHITECTURE.md).

## Modules

| Module | Trách nhiệm | Phụ thuộc |
| --- | --- | --- |
| Domain | workspace, chính sách cửa sổ, theme | không |
| Application | dịch vụ focus, profile, admin | Domain, Platform.Abstractions |
| Platform.Abstractions | cổng display, window, hotkey | Domain |
| Platform.Windows | adapter Win32 | Abstractions |
| Platform.Linux.X11 | phát hiện phiên; adapter X11 chưa làm | Abstractions |
| Infrastructure | lưu cấu hình, log | Application, Domain |
| Presentation | theme Avalonia, cửa sổ Admin Settings | Application, Abstractions |
| App | console host `veil` | tất cả |

Luật phụ thuộc: logic nghiệp vụ không gọi API hệ điều hành trực tiếp.

## Folder structure

`src/`, `tests/`, `tools/`, `installers/`, `assets/`, `resources/`, `docs/` (PRD, SRS, kiến trúc, ADR), `decisions/`, `tasks/`, `handoff/`.

## Internal communication

Gọi trực tiếp trong một tiến trình; lớp ứng dụng nói với hệ điều hành qua interface trong Platform.Abstractions.
