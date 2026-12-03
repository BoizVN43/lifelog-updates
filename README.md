<div align="center">
  <img src="docs/assets/banner.svg" alt="LifeLog Updates Banner" width="100%" />
</div>

<p align="center">
  <a href="https://github.com/BoizVN43/lifelog-updates/releases">
    <img src="https://img.shields.io/badge/LifeLog-v5.36.0%20(b87)-10B981?style=flat-square" alt="LifeLog v5.36.0" />
  </a>
  <a href="https://github.com/BoizVN43/lifelog-updates/releases/tag/box-latest">
    <img src="https://img.shields.io/badge/LifeLog%20Box-v1.4.1%20(b7)-F59E0B?style=flat-square" alt="LifeLog Box v1.4.1" />
  </a>
  <a href="https://github.com/BoizVN43/lifelog-updates/releases">
    <img src="https://img.shields.io/badge/Platform-Android%20OTA-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android OTA" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Proprietary-DC2626?style=flat-square" alt="Proprietary License" />
  </a>
</p>

<p align="center">
  <strong>LifeLog v5.36.0 · LifeLog Box v1.4.1 · Smart Delta OTA (.lldelta) · SHA-256 Verified · R8 Optimized</strong>
</p>

<p align="center">
  <a href="#tieng-viet">Tiếng Việt</a> · <a href="#english">English</a> · <a href="https://github.com/BoizVN43/lifelog-updates/releases">Releases</a> · <a href="CONTRIBUTING.md">Contributing</a> · <a href="SECURITY.md">Security</a> · <a href="LICENSE">License</a>
</p>

<div align="center">
  <a href="https://github.com/BoizVN43/lifelog-updates/releases">
    <img src="docs/assets/install-banner.svg" alt="Download LifeLog and LifeLog Box Official APK Releases" width="760" />
  </a>
</div>

---

<a id="tieng-viet"></a>

## Tiếng Việt

**`lifelog-updates`** là kênh phân phối bản cập nhật OTA (Over-The-Air) và gói cài đặt APK chính thức cho **LifeLog (Điện thoại Android)** và **LifeLog Box (Android Box)**. Mọi bản phát hành đều đi kèm mã kiểm tra toàn vẹn **SHA-256** và hỗ trợ cơ chế **Smart Delta OTA (`.lldelta`)** giúp cập nhật nhanh với dung lượng tải tối thiểu.

### Các kênh phát hành & Tệp cài đặt

| Kênh / Tag | Ứng dụng | Tệp phát hành | Mô tả |
| :--- | :--- | :--- | :--- |
| **`v5.x.x-bXX`** (vd: `v5.36.0-b87`) | **LifeLog** (Điện thoại) | `LifeLog-vX.Y.Z.apk`<br>`LifeLog-delta-bXX-to-bYY.lldelta` | Bản APK đầy đủ đã tối ưu **R8 + OCR tải động** và gói vá **Delta OTA** chỉ tải phần thay đổi giữa hai build. |
| **`box-latest`** (vd: `v1.4.1`, code `7`) | **LifeLog Box** (Android Box) | `LifeLogBox-vX.Y.Z.apk` | Bản APK dành riêng cho Android Box, đồng bộ trạng thái & thống kê phiên bản cùng Developer Studio. |

### Cơ chế OTA & Tối ưu nổi bật

| Tính năng | Vai trò |
| :--- | :--- |
| **Smart Delta OTA (`.lldelta`)** | Chỉ tải phần chênh lệch nhị phân (`deltaFromCode` → bản mới), tiết kiệm băng thông di động và thời gian cập nhật. |
| **Xác thực SHA-256 bắt buộc** | Kiểm tra checksum của APK gốc (`deltaFromSha256`), gói delta (`deltaSha256`) và APK sau khi ghép (`sha256` / `boxSha256`) trước khi cài đặt. |
| **Thu gọn dung lượng (R8 + OCR động)** | Giảm kích thước tệp cài đặt nhờ R8 shrinking và tải module OCR theo nhu cầu. |
| **Thống kê thiết bị đa nền tảng** | Theo dõi phiên bản đang chạy trên cả Điện thoại và LifeLog Box trong Developer Studio. |

### Cấu trúc Metadata trong Release Notes

Mỗi bản phát hành trên [**GitHub Releases**](https://github.com/BoizVN43/lifelog-updates/releases) chứa khối metadata để trình cập nhật trong app đối chiếu tự động:

| Trường | Áp dụng | Ý nghĩa |
| :--- | :--- | :--- |
| `versionCode` / `sha256` | LifeLog Phone | Mã build và mã băm SHA-256 của file APK đầy đủ |
| `deltaFromCode` / `deltaFromSha256` | LifeLog Phone | Mã build nền và SHA-256 hợp lệ để áp dụng bản vá `.lldelta` |
| `deltaSha256` | LifeLog Phone | Mã băm SHA-256 của tệp `.lldelta` |
| `boxVersionName` / `boxVersionCode` / `boxSha256` | LifeLog Box | Tên phiên bản, mã build và SHA-256 của `LifeLogBox-*.apk` |

### Hướng dẫn cài đặt & Kiểm tra toàn vẹn

1. **Cập nhật tự động trong ứng dụng (Khuyến nghị):** LifeLog và LifeLog Box tự kiểm tra tag mới trên repository này, tải gói phù hợp (Delta hoặc Full APK) và xác thực SHA-256 trước khi mở trình cài đặt.
2. **Cài đặt thủ công:** Tải tệp `.apk` trực tiếp từ [**Releases**](https://github.com/BoizVN43/lifelog-updates/releases), sau đó đối chiếu mã băm với Release Notes:
   ```bash
   shasum -a 256 LifeLog-v5.36.0.apk
   ```
3. Chỉ tiến hành cài đặt khi chuỗi SHA-256 khớp **100%** với giá trị công bố trong ghi chú phát hành.

### Tài liệu & Bản quyền

- [Hướng dẫn báo lỗi cập nhật](CONTRIBUTING.md) · [Chính sách bảo mật & Kiểm tra APK](SECURITY.md) · [Giấy phép phân phối độc quyền](LICENSE).

---

<a id="english"></a>

## English

**`lifelog-updates`** is the official OTA (Over-The-Air) update hub and APK release channel for **LifeLog (Android Phone)** and **LifeLog Box (Android Box)**. Every release publishes **SHA-256** verification checksums and supports **Smart Delta OTA (`.lldelta`)** patches to minimize download size.

### Release Channels & Artifacts

| Channel / Tag | App | Release Assets | Purpose |
| :--- | :--- | :--- | :--- |
| **`v5.x.x-bXX`** (e.g. `v5.36.0-b87`) | **LifeLog** (Phone) | `LifeLog-vX.Y.Z.apk`<br>`LifeLog-delta-bXX-to-bYY.lldelta` | Full **R8 + dynamic OCR** optimized APK and binary **Delta OTA** patch between consecutive builds. |
| **`box-latest`** (e.g. `v1.4.1`, code `7`) | **LifeLog Box** (Android Box) | `LifeLogBox-vX.Y.Z.apk` | Companion APK for Car/Android Boxes with version telemetry synced to Developer Studio. |

### Key OTA Capabilities

| Capability | Description |
| :--- | :--- |
| **Smart Delta OTA (`.lldelta`)** | Downloads only the binary diff (`deltaFromCode` → target build), cutting mobile data usage and update time. |
| **Strict SHA-256 Verification** | Verifies base APK (`deltaFromSha256`), delta patch (`deltaSha256`), and output APK (`sha256` / `boxSha256`) before installation. |
| **Reduced Footprint** | Combines R8 code shrinking with on-demand dynamic OCR downloading. |
| **Unified Phone & Box Telemetry** | Tracks active versions across Phone and Box devices in Developer Studio. |

### Release Metadata Schema

Each entry in [**GitHub Releases**](https://github.com/BoizVN43/lifelog-updates/releases) embeds structured key-value lines parsed by the in-app updater:

| Field | Target | Description |
| :--- | :--- | :--- |
| `versionCode` / `sha256` | LifeLog Phone | Target Android `versionCode` and full APK SHA-256 digest |
| `deltaFromCode` / `deltaFromSha256` | LifeLog Phone | Required base `versionCode` and SHA-256 to apply `.lldelta` |
| `deltaSha256` | LifeLog Phone | SHA-256 digest of the `.lldelta` patch asset |
| `boxVersionName` / `boxVersionCode` / `boxSha256` | LifeLog Box | Version name, build code, and SHA-256 of `LifeLogBox-*.apk` |

### Installation & Verification

1. **In-App OTA (Recommended):** LifeLog checks this repository automatically, downloads either the `.lldelta` patch or full APK, and verifies SHA-256 before prompting installation.
2. **Manual Installation:** Download the APK from [**Releases**](https://github.com/BoizVN43/lifelog-updates/releases) and verify its checksum before installing:
   ```bash
   shasum -a 256 LifeLog-v5.36.0.apk
   ```
3. Only install the package if the computed SHA-256 matches the Release Notes exactly.

### Policies & Documentation

- [Contributing & Issue Reporting](CONTRIBUTING.md) · [Security Policy](SECURITY.md) · [Proprietary Distribution License](LICENSE).
