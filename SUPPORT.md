# Підтримка / Support

Email: **hrudkaauto@gmail.com**. Або створіть Issue / Or open an Issue.

Для повідомлення про помилку вкажіть / Include:

- Версію застосунку / App version.
- Модель телефона й Android / Phone model and Android version.
- Модель інвертора та тип логера; або що перевірялося демо / Inverter and logger model, or state that you used demo mode.
- Кроки, очікуваний і фактичний результат / Steps, expected and actual result.

**Не публікуйте паролі, серійні номери, повні IP-адреси чи особисті дані. На скриншотах приховуйте їх. / Do not post passwords, serial numbers, full IP addresses or personal information. Hide them in screenshots.**

Для реальних показників потрібна локальна доступність сумісного логера SolarMan V5. Застосунок лише читає показники, не керує налаштуваннями інвертора. / Real readings require local access to a compatible SolarMan V5 logger. The app only reads measurements and does not control inverter settings.

## Автопошук 0.1.4 / Discovery in 0.1.4

Підключіть телефон до Wi-Fi логера, відкрийте підключення → «Знайти інвертор». Дочекайтесь завершення, оберіть логер, перевірте IP/SN і підтвердьте підключення. Якщо SN не знайдено, введіть номер із наклейки. SN із DNS-назви є припущенням. / Connect to the logger's Wi-Fi network, open connection settings and tap Find inverter. Wait, select the logger, verify IP/SN and confirm. If no SN is found, enter it from the label. A DNS-derived SN is a proposal.

На Android 17 надайте доступ до локальної мережі. Після повернення з налаштувань повторіть пошук. Мережі з ізоляцією клієнтів можуть блокувати виявлення; спробуйте ручну локальну IP-адресу. / On Android 17, allow local network access. Repeat discovery after returning from settings. Client isolation can block discovery; try the manual local IP.

Для помилки пошуку додайте етап, на якому він зупинився, та чи працює ручне підключення. / For discovery issues, include the failing stage and whether manual connection works.


Після перемикання Wi-Fi або повернення з налаштувань натисніть «Повторити пошук». Старий вибір скидається, щоб не підключитися за результатами іншої мережі. / After switching Wi-Fi or returning from Android settings, tap Repeat search. Previous results are invalidated to avoid using a result from another network.

### Android 0.1.8
Новий логер Modbus TCP шукається на порту 8899, початковий Unit ID 1. Раніше збережений нестандартний порт використовується при повторному підключенні. Шестерня → Налаштування АКБ або Режим роботи відкриває перегляд FC03. Позначка «Збережено» містить час останнього успішного читання. Поле, якого немає в поточному профілі, показується як недоступне.

Modbus TCP discovery uses port 8899 for new loggers, with Unit ID 1 by default. Saved connections retain their custom port. Use the gear menu for read-only battery and work mode settings. Saved values are timestamped, and fields unavailable in the current profile are marked.
