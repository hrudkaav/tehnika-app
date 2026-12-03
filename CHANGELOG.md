# Історія змін / Changelog

## 0.1.3 — 2026-12-03 — підготовлено / prepared

- Автопошук SolarMan V5 у поточній локальній Wi-Fi мережі; перебіг, скасування й повторний пошук.
- Результати розрізняють підтверджений логер, можливий пристрій та SN із DNS-назви. Збережений інвертор позначається окремо.
- Вибір заповнює IP/SN; підключення потребує підтвердження. Ручне введення збережено.
- Старе перепідключення та запізнілі відповіді не закривають нове меню. Повернення з налаштувань Android зберігає сценарій.
- Лише FC03; без Modbus TCP, AP-перемикання, запису або додаткових інструментів. Дозволи manifest залишаються INTERNET, ACCESS_NETWORK_STATE, ACCESS_LOCAL_NETWORK.
- Оновлено локальну довідку та політику. Оновлення ще потрібно опублікувати в Google Play.

English: Prepared local SolarMan V5 discovery with progress, cancellation, identity provenance, saved-device markers and explicit connection confirmation. Retained manual entry, read-only FC03 and existing permissions. Protected connection menus from old telemetry and stale callbacks. Updated help and privacy text. Google Play publication is pending.

## 0.1.2 — 2026-12-02

- Додано українську/англійську, початкову мову за Android, ручний UK/EN у About.
- Прибрано вибір стилю потоків і перемикач анімації; використовується Крапка, анімація увімкнена у видимій картці.
- Classic, ТЕХНіКА та 3D збережені. Транспорт,10 с і кеш збережені.

English: Added Ukrainian/English language selection. Simplified appearance controls to fixed dot flows and enabled animation. Retained all three themes, transport, 10-second polling and cached readings.

## 0.1.1 — 2026-12-02

- Оновлено меню оформлення та геометрію шестерні.
- Цикл опитування10 с, кеш і позначення затримки30/60 с.
- Стійкіша обробка помилок, деморежим без обладнання.

English: Improved appearance and settings layout, 10-second polling, cached readings with 30/60-second freshness thresholds, connection error handling and a hardware-free demo.
