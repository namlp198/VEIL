# Interfaces

## External interfaces

| Đối tác | Chiều | Mục đích |
| --- | --- | --- |
| Win32 (display, window, hotkey, identity) | ra | phủ và sắp cửa sổ |
| Người dùng, Super Admin | vào | phím tắt, tray, CLI `veil`, Admin Settings |

## Protocols

N/A: không có giao tiếp mạng.

## Ports and addresses

N/A: không mở cổng. Phím tắt chính: `Ctrl+Alt+V` phủ màn hình, `Ctrl+Alt+Esc` thoát khẩn cấp.

## Data formats

JSON: `config.json` (cài cho cả máy đặt ở ProgramData được bảo vệ), `install.json`, `user-state.json`; token theme `veil-tokens.json`.
