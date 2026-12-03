# Báo lỗi & Phản hồi Cập nhật / Contributing & Update Feedback

[Tiếng Việt](#tieng-viet) · [English](#english)

---

<a id="tieng-viet"></a>

## Tiếng Việt

Kho lưu trữ **`lifelog-updates`** chỉ phân phối các bản phát hành nhị phân (`.apk` và `.lldelta`) của **LifeLog** và **LifeLog Box** theo giấy phép độc quyền ([LICENSE](LICENSE)).

### Khi nào nên mở Issue?

Vui lòng mở Issue tại [GitHub Issues](https://github.com/BoizVN43/lifelog-updates/issues) nếu bạn gặp các vấn đề liên quan đến quá trình cập nhật hoặc cài đặt:
- Không kiểm tra được bản cập nhật mới trong app hoặc tải tệp bị gián đoạn.
- Lỗi ghép gói **Smart Delta OTA (`.lldelta`)** hoặc báo sai checksum **SHA-256**.
- Lỗi cài đặt APK trên thiết bị Điện thoại hoặc Android Box cụ thể.

### Thông tin cần cung cấp khi báo lỗi

1. **Ứng dụng & kênh gặp lỗi:** `LifeLog` (Phone) hay `LifeLog Box`.
2. **Phiên bản hiện tại & phiên bản đích:** ví dụ từ `b86` lên `v5.36.0-b87` hoặc `box-latest` (`v1.4.1`).
3. **Thiết bị & hệ điều hành:** tên máy / Android Box, phiên bản Android.
4. **Thông báo lỗi cụ thể** (ảnh chụp màn hình hoặc log kiểm tra SHA-256 nếu cài thủ công).

> **Lưu ý:** Đây là kho phân phối bản build đóng (closed-source binaries), không tiếp nhận Pull Request sửa đổi mã nguồn ứng dụng hay phân phối lại tệp APK.

---

<a id="english"></a>

## English

The **`lifelog-updates`** repository serves exclusively as the official binary distribution channel (`.apk` and `.lldelta`) for **LifeLog** and **LifeLog Box** under a proprietary license ([LICENSE](LICENSE)).

### What to Report

Please open an issue on [GitHub Issues](https://github.com/BoizVN43/lifelog-updates/issues) if you encounter:
- In-app OTA update check failures or broken download links.
- **Smart Delta OTA (`.lldelta`)** patching errors or **SHA-256** verification mismatches.
- APK installation or compatibility problems on specific Android phones or Android Boxes.

### Helpful Details to Include

1. **Product channel:** `LifeLog` (Phone) or `LifeLog Box`.
2. **Current & target versions:** e.g. upgrading from `b86` to `v5.36.0-b87`, or installing `box-latest` (`v1.4.1`).
3. **Device & OS:** phone or Android Box model and Android OS version.
4. **Exact error message** (screenshot or local `shasum -a 256` output if installing manually).

> **Note:** Because this repository only hosts closed-source release artifacts, source-code Pull Requests and third-party APK mirrors are not accepted.
