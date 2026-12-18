# EduDesk Pro – Bản phát hành

Kho này **chỉ** dùng để phát hành bộ cài EduDesk Pro và file `version.json` cho tính năng tự cập nhật.
Không chứa mã nguồn.

- Tải bản mới nhất: mục [Releases](https://github.com/xuxu-teacher/edudesk-pro-releases/releases/latest) → `EduDeskPro_Setup.exe`
- Cài đặt không cần quyền Admin. Dữ liệu (ngân hàng đề, cài đặt, bản quyền) nằm tại `%APPDATA%\EduDeskPro` và được giữ nguyên khi cập nhật.

## Quy trình phát hành bản mới (dành cho tác giả)
1. Sửa `APP_VERSION` trong `core/updater.py`, chạy `build.bat`.
2. Tạo Release mới (tag `vX.Y.Z`), đính kèm `installer\EduDeskPro_Setup.exe`.
3. Sửa `version.json` ở đây: `version`, `release_date`, `changelog`, `download_url`, `sha256` (lệnh: `certutil -hashfile EduDeskPro_Setup.exe SHA256`).
4. Commit `version.json` lên nhánh `main`. Ứng dụng của giáo viên sẽ tự báo có bản mới.
