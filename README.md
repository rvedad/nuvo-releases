# Nuvo

A calm, private client for V2Ray-family proxy configs (VLESS, VMess, Trojan, Shadowsocks, Hysteria2, TUIC), built to stay usable on censored networks. Windows, macOS, Linux and Android.

**[⬇ Download the latest version](https://github.com/rvedad/nuvo-releases/releases/latest)**

[فارسی](#فارسی)

## Which file do I need?

Open the [latest release](https://github.com/rvedad/nuvo-releases/releases/latest) and pick the file for your device. `<version>` is the version number, for example `1.0.0`.

| Device | File |
|---|---|
| **Android** (almost every phone) | `Nuvo-<version>-android-arm64.apk` |
| Android, older 32-bit phones | `Nuvo-<version>-android-armv7.apk` |
| Android emulators and x86 devices | `Nuvo-<version>-android-x64.apk` |
| **Windows 10/11**, installer | `Nuvo-<version>-windows-x64-setup.exe` |
| Windows, no install | `Nuvo-<version>-windows-x64-portable.zip` |
| **macOS 12+**, Apple Silicon (M1 or newer) | `Nuvo-<version>-macos.dmg` |
| **Linux**, Debian / Ubuntu | `nuvo_<version>_amd64.deb` |
| Linux, any distribution | `Nuvo-<version>-linux-x64.AppImage` |

Not sure which Android file? Use **arm64**. If it says "App not installed", try **armv7**.

### Neutral name: Network Tools

The `NetworkTools-…` files are the same app under a plain name and icon, for when you'd rather not have a VPN app visible on your device. The regular app can also switch to the neutral name in Settings.

## First run

- **Android:** allow installing from your browser or file manager when asked.
- **Windows:** the installer isn't code-signed yet, so SmartScreen may say "Windows protected your PC". Click **More info → Run anyway**.
- **macOS:** the app isn't notarised yet. Right-click Nuvo in Applications → **Open** → **Open**.
- **Linux AppImage:** make it executable first: `chmod +x Nuvo-*.AppImage`.

## Is my download genuine?

- Every release lists a SHA-256 checksum for each file, in `SHA256SUMS` and next to each file on the release page. Check yours before installing, especially if you got it from a mirror or a chat:
  - Windows (PowerShell): `Get-FileHash .\Nuvo-1.0.0-windows-x64-setup.exe`
  - macOS / Linux: `shasum -a 256 Nuvo-1.0.0-macos.dmg`
- Android only installs updates signed with the same key as the app you have, so a tampered APK can't replace a genuine one.
- The app checks for updates against a signed manifest and refuses any update that isn't signed by the Nuvo release key.

## Privacy

No accounts, no telemetry, no analytics, no crash reporting. Your configs are stored encrypted on your device. The app makes no network calls you didn't ask for.

## Source code and licence

Nuvo is free software under the **GPL-3.0**. Each release includes its full source as `nuvo-<version>-source.tar.gz`. (GitHub's automatic "Source code" links on a release only contain this page.)

Nuvo bundles [Xray-core](https://github.com/XTLS/Xray-core) (MPL-2.0) and [sing-box](https://github.com/SagerNet/sing-box) (GPL-3.0-or-later), unmodified. Nuvo is an independent project and isn't affiliated with either. Their licences and sources are listed in `THIRD_PARTY_NOTICES.md`, inside every package and the source archive.

---

## فارسی

**نوو** یک برنامهٔ ساده و خصوصی برای اتصال به کانفیگ‌های V2Ray (VLESS، VMess، Trojan، Shadowsocks، Hysteria2، TUIC) است که برای کار در شبکه‌های فیلترشده ساخته شده. برای ویندوز، مک، لینوکس و اندروید.

**[⬇ دریافت آخرین نسخه](https://github.com/rvedad/nuvo-releases/releases/latest)**

| دستگاه | فایل |
|---|---|
| **اندروید** (تقریباً همهٔ گوشی‌ها) | `Nuvo-<version>-android-arm64.apk` |
| اندروید، گوشی‌های قدیمی ۳۲ بیتی | `Nuvo-<version>-android-armv7.apk` |
| **ویندوز ۱۰ و ۱۱** | `Nuvo-<version>-windows-x64-setup.exe` |
| **مک** (M1 و جدیدتر) | `Nuvo-<version>-macos.dmg` |
| **لینوکس** | `nuvo_<version>_amd64.deb` یا `.AppImage` |

- فایل‌های `NetworkTools-…` همان برنامه با نام و آیکون ساده («ابزار شبکه») هستند، برای وقتی که نمی‌خواهید برنامهٔ VPN روی گوشی‌تان دیده شود.
- اگر فایل را از کانال یا سایت دیگری گرفته‌اید، کد SHA-256 آن را با فایل `SHA256SUMS` همین صفحه مقایسه کنید.
- بدون حساب کاربری، بدون ردیابی و آمار. کانفیگ‌ها رمزگذاری‌شده روی دستگاه شما ذخیره می‌شوند.
