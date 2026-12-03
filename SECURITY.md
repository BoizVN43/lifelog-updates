# Chính sách bảo mật & Toàn vẹn / Security & Integrity Policy

[Tiếng Việt](#tieng-viet) · [English](#english)

---

<a id="tieng-viet"></a>

## Tiếng Việt

### Kênh phát hành được hỗ trợ (Supported Channels)

| Kênh / Ứng dụng | Phiên bản hiện tại | Trạng thái hỗ trợ |
| :--- | :--- | :--- |
| **LifeLog (Phone)** | `v5.36.x` (mới nhất: `v5.36.0-b87`) | :white_check_mark: Đang hỗ trợ |
| **LifeLog Box** | `box-latest` (`v1.4.1`, code `7`) | :white_check_mark: Đang hỗ trợ |
| Các bản cũ hơn | `< v5.36.0` / `< v1.4.1` | :x: Khuyến nghị cập nhật lên bản mới nhất |

### Xác minh toàn vẹn tệp APK & Delta

Trước khi cài đặt thủ công, hãy luôn đối chiếu giá trị **SHA-256** của tệp vừa tải với giá trị công bố trong phần ghi chú phát hành tại [**Releases**](https://github.com/BoizVN43/lifelog-updates/releases):

```bash
# macOS / Linux
shasum -a 256 LifeLog-v5.36.0.apk
shasum -a 256 LifeLogBox-v1.4.1.apk
```

Không cài đặt tệp nếu chuỗi băm không khớp hoặc tệp được tải từ nguồn ngoài `github.com/BoizVN43/lifelog-updates`.

### Báo cáo sự cố bảo mật

**Vui lòng KHÔNG đăng công khai lỗ hổng bảo mật hoặc vấn đề giả mạo bản phát hành qua GitHub Issues.**

Hãy báo cáo riêng tư qua:
- **GitHub Security Advisories:** [Gửi báo cáo riêng tư tại đây](https://github.com/BoizVN43/lifelog-updates/security/advisories/new)

---

<a id="english"></a>

## English

### Supported Release Channels

| Channel / App | Current Release | Status |
| :--- | :--- | :--- |
| **LifeLog (Phone)** | `v5.36.x` (latest: `v5.36.0-b87`) | :white_check_mark: Supported |
| **LifeLog Box** | `box-latest` (`v1.4.1`, code `7`) | :white_check_mark: Supported |
| Older builds | `< v5.36.0` / `< v1.4.1` | :x: Please upgrade to the latest release |

### Verifying APK & Delta Integrity

When downloading artifacts manually from [**Releases**](https://github.com/BoizVN43/lifelog-updates/releases), always verify the **SHA-256** digest against the checksums published in the Release Notes:

```bash
# macOS / Linux
shasum -a 256 LifeLog-v5.36.0.apk
shasum -a 256 LifeLogBox-v1.4.1.apk
```

Do not install any package whose SHA-256 checksum differs or that originates outside `github.com/BoizVN43/lifelog-updates`.

### Reporting a Security Issue

**Please do NOT report security vulnerabilities or release integrity issues in public GitHub Issues.**

Submit reports privately through GitHub Security Advisories:
- **Private Report:** [Create a Security Advisory](https://github.com/BoizVN43/lifelog-updates/security/advisories/new)
