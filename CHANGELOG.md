# Історія змін / Changelog

## 0.1.7 — 2026-12-04 — зібрано, очікує підпису / built, pending signing

- Додано локальний Modbus TCP. Відкритий порт 8089 означає можливий пристрій, а не підтверджений інвертор. SolarMan V5 і ручне підключення збережено.
- Для розпізнаних однофазних 10 і 12 кВт автоматично обирається Mod 1. Профіль можна змінити вручну. Якщо кількість MPPT невідома, основні показники залишаються доступними, а PV не підміняється нулем.
- Три плитки отримали лаймову підсвітку. Список сутностей один раз підвантажує доступні значення під час відкриття і зберігає знімок до закриття.
- Читання регістрів залишається FC03. Автоматичні перевірки пройдено, тест на фізичному D-логері ще попереду. Ця версія ще не завантажена в Google Play.

English: Added local, read-only Modbus TCP, improved 10/12 kW single-phase profile selection and added a one-time snapshot for the entity picker. Three dashboard indicators have new lime outlines. APK/AAB were built and await signing. No Google Play release has been made.

## 0.1.4 — 2026-12-03 — підготовлено / prepared

Ця збірка замінює підготовлену 0.1.3 після повторної перевірки. Публікація оновлення в Google Play очікується.

- Результати пошуку прив’язані до конкретної Wi-Fi мережі, локальної IP-адреси й маски. Зміна мережі або вихід у фон скидає також завершені результати.
- Перед підключенням повторно перевіряється чинність вибраного результату; перше з’єднання використовує саме мережу пошуку.
- Старі статуси, телеметрія й запити дозволу не затирають нову форму та не відкривають скасовані діалоги.
- Виправлено приймання звичайних адрес .0/.255 у підмережах ширших за /24; справжні мережеву та широкомовну адреси сканер виключає.
- Збережено FC03, package ID, ключ, дані та вигляд публічного застосунку. Додано регресійні перевірки; верифікатор артефактів читає поточну версію з manifest.

English: Supersedes prepared 0.1.3 after a second review. Search results belong to one Wi-Fi link and are revalidated before connection; backgrounding or a link change invalidates completed results too. Old telemetry, status and permission events no longer interfere with a new form. Fixed valid .0/.255 host addresses on wider subnets. Read-only scope, package, signing key and stored data are retained. Google Play publication is pending.

## 0.1.3 — 2026-12-03 — замінено 0.1.4 / superseded by 0.1.4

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

