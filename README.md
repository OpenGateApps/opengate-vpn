<div align="center">

# OpenGate VPN

**Официальные приложения для Windows, macOS, Linux и Android**

Android и Huawei: **0.3.2-beta** (build 128)  
Windows, macOS и Linux: **0.3.1-beta** (build 127)

</div>

---

Все версии и платформы одним списком, с контрольными суммами и известными ограничениями: **https://apps.gatenetwork.org/download/?brand=opengate**

## Минимальные системные требования

| Платформа | Минимальная версия |
|---|---|
| Windows, основной установщик | Windows 10, 64 бита |
| Windows, установщик для старых компьютеров | Windows 7 SP1, 32 или 64 бита. Для Windows 7 нужны обновления KB4490628 и KB4474419. |
| macOS | macOS 13 Ventura (Intel или Apple Silicon) |
| Linux | x86_64 с glibc 2.39 или новее. Например, Ubuntu 24.04+, Debian 13+ или Fedora 40+. |
| Android, включая Huawei и Honor | Android 7.0 (API 24) |
| iPhone и iPad | iOS 16.4 или iPadOS 16.4. Только через TestFlight. |

## Не знаете, что выбрать?

| Ваше устройство | Скачать |
|---|---|
| Компьютер с Windows 10 или 11 | **[Установщик для Windows](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/OpenGate-Setup-0.3.1-beta-x64.exe)** |
| Старый компьютер с Windows 7 SP1 / 8 / 8.1 | **[Установщик для Windows 7](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/OpenGate-Setup-0.3.1-beta-win7-x64.exe)** |
| Mac (Apple Silicon или Intel) — не проверено вживую | **[Установщик для macOS (.pkg)](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/OpenGate-0.3.1-beta-macos.pkg)** |
| Ubuntu, Debian, Mint | **[Пакет .deb](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/opengate-vpn_0.3.1.beta_amd64.deb)** |
| Телефон с Android 7.0 или новее | **[Универсальный APK](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-universal.apk)** |
| Huawei / Honor без сервисов Google | **[Универсальный APK для Huawei](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-huawei-universal.apk)** |

---

## Windows

| Система | Файл |
|---|---|
| Windows 10 / 11, 64 бит | [OpenGate-Setup-0.3.1-beta-x64.exe](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/OpenGate-Setup-0.3.1-beta-x64.exe) |
| Windows 7 SP1 / 8 / 8.1, 64 бит | [OpenGate-Setup-0.3.1-beta-win7-x64.exe](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/OpenGate-Setup-0.3.1-beta-win7-x64.exe) |
| Windows 7 SP1 / 8 / 8.1, 32 бит — не проверено на реальном железе | [OpenGate-Setup-0.3.1-beta-win7-x86.exe](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/OpenGate-Setup-0.3.1-beta-win7-x86.exe) |

Цифровой подписи Windows нет: SmartScreen → «Подробнее» → «Выполнить в любом случае».

[Проверить обновления](https://apps.gatenetwork.org/download/?brand=opengate#check-updates): В приложении на Windows 10/11: Настройки → О программе → «Проверить обновления». Каналы Windows beta и stable не входят в этот выпуск (OTA-B127: HOLD). Если приложение не предлагает обновление, скачайте установщик для своего бренда со страницы загрузок, сверьте SHA‑256 и запустите вручную.

Windows 0.2.x: переход согласуйте с поддержкой индивидуально. Сохранение подписки и ручного сервера при массовом переходе не подтверждено; не удаляйте старый клиент без согласованного плана.

## macOS

| Mac | Файл |
|---|---|
| Universal (Apple Silicon и Intel), .pkg | [OpenGate-0.3.1-beta-macos.pkg](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/OpenGate-0.3.1-beta-macos.pkg) |
| То же, образ диска | [OpenGate-0.3.1-beta-macos.dmg](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/OpenGate-0.3.1-beta-macos.dmg) |

Не проверено вживую. Если macOS предупреждает о неизвестном разработчике: правая кнопка мыши по файлу → «Открыть».

## Linux

| Дистрибутив | Файл |
|---|---|
| Ubuntu, Debian, Mint | [opengate-vpn_0.3.1.beta_amd64.deb](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/opengate-vpn_0.3.1.beta_amd64.deb) |
| Fedora, RHEL, openSUSE | [opengate-vpn-0.3.1.beta-1.x86_64.rpm](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/opengate-vpn-0.3.1.beta-1.x86_64.rpm) |
| Arch, Manjaro | [opengate-vpn-0.3.1_beta-1-x86_64.pkg.tar.zst](https://github.com/OpenGateApps/opengate-vpn/releases/download/v0.3.1-beta/opengate-vpn-0.3.1_beta-1-x86_64.pkg.tar.zst) |

## Android

| Телефон | Файл |
|---|---|
| Универсальный APK (рекомендуется) | [OpenGate-0.3.2-beta-android-universal.apk](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-universal.apk) |
| Современные телефоны, 64 бит (arm64) — файл меньше | [OpenGate-0.3.2-beta-android-arm64-v8a.apk](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-arm64-v8a.apk) |
| Старые 32-битные телефоны (armeabi-v7a) | [OpenGate-0.3.2-beta-android-armeabi-v7a.apk](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-armeabi-v7a.apk) |
| Эмулятор, Chromebook (x86_64) | [OpenGate-0.3.2-beta-android-x86_64.apk](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-x86_64.apk) |

Android 0.3.2-beta: улучшено масштабирование текста. Подключение после перезагрузки устройства включается отдельно в настройках.

## Huawei

Для Huawei и Honor без сервисов Google (на реальных устройствах не проверялось).

| Телефон | Файл |
|---|---|
| Универсальный APK (рекомендуется) | [OpenGate-0.3.2-beta-android-huawei-universal.apk](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-huawei-universal.apk) |
| Современные телефоны, 64 бит (arm64) — файл меньше | [OpenGate-0.3.2-beta-android-huawei-arm64-v8a.apk](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-huawei-arm64-v8a.apk) |
| Старые 32-битные телефоны (armeabi-v7a) | [OpenGate-0.3.2-beta-android-huawei-armeabi-v7a.apk](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-huawei-armeabi-v7a.apk) |
| Эмулятор, Chromebook (x86_64) | [OpenGate-0.3.2-beta-android-huawei-x86_64.apk](https://github.com/OpenGateApps/opengate-vpn/releases/download/android-v0.3.2-beta/OpenGate-0.3.2-beta-android-huawei-x86_64.apk) |

## iPhone / iPad

Только через TestFlight; публичной ссылки пока нет.

---

## Проверка файлов

Контрольные суммы SHA-256 — в файле `SHA256SUMS` каждого [релиза](https://github.com/OpenGateApps/opengate-vpn/releases) и на странице загрузок.

## Поддержка

Чат поддержки — внутри приложения.
