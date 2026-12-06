# ТЕХНіКА / TEHNIKA

Безкоштовний Android-застосунок для локального моніторингу сумісного інвертора через сумісний логер. Лише читання, без акаунта й хмарного сервісу розробника. Free, read-only local inverter monitoring for Android with a compatible logger.

- Сайт / Website: https://hrudkaav.github.io/tehnika-app/
- Privacy policy (UK/EN): https://hrudkaav.github.io/tehnika-app/privacy/
- Підтримка / Support: hrudkaauto@gmail.com
- [Історія версій / Changelog](CHANGELOG.md)
- [Android 0.1.9 для розробників iOS / iOS handoff](docs/IOS-HANDOFF.md)
- [Як повідомити про помилку / Support guide](SUPPORT.md)

Google Play: **закритий тест працює**. Збірку **0.1.9 (10)** підписано й підготовлено до надсилання в трек **Alpha**. Android 8+. / Closed testing is running. Android 0.1.9 (10) is signed and ready for submission to Alpha.

У версії 0.1.9 можна об’єднати два інвертори, налаштувати розмір шрифту та знайти логер Modbus TCP на порту 8899 або 502. / Build 10 adds two-inverter groups, adjustable text size and Modbus TCP discovery on ports 8899 and 502.

## Можливості / Features

- Поточна потужність PV, GRID, BAT та LOAD/UPS, SOC і стан / Current power, battery charge and system status.
- Опитування раз на 8 секунд лише у відкритому застосунку / 8-second foreground polling.
- Явно позначене демо без обладнання / Clearly labelled demo without hardware.
- Українська й англійська / Ukrainian and English.
- Classic, ТЕХНіКА та 3D; світлий/темний/авто / Classic, TEHNIKA and 3D, light/dark/auto.

У 0.1.4: «Знайти інвертор» перевіряє поточну локальну мережу; оберіть знайдений логер, перевірте IP/SN та підтвердьте підключення. SN із назви пристрою позначається непідтвердженим. Ручне введення збережено, стандартний порт 8899. Сусідні Wi-Fi мережі не скануються. / In 0.1.4, Find inverter searches the current local network. Select a logger, verify IP/SN and confirm. SN derived from a device name is marked unverified. Manual entry remains available, default port 8899. Nearby Wi-Fi networks are not scanned.

У 0.1.7 також додано Modbus TCP, ручний вибір профілю та разове зчитування показників у списку сутностей. Потрібен сумісний логер і підтримуваний профіль. / 0.1.7 adds Modbus TCP, manual profile selection and a one-time entity snapshot. A compatible logger and supported profile are required.

## Про цей репозиторій / Repository scope

Цей репозиторій містить публічний сайт, політику й документацію. Тестові APK можуть публікуватися окремо в Releases після погодження випуску. This repository contains the public website, privacy policy and documentation. Test APKs may be published in Releases after a release is approved.

Незалежний застосунок; не є офіційним продуктом виробника інвертора чи логера. Independent app; not an official inverter or logger manufacturer product.

