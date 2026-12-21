# NAVTORG V2 — CURRENT STATE

Дата: 2026-12-22

## Сделано в текущем этапе
- Красно-белая тема V2 сохранена.
- В форме обязательны телефон, тип сделки, регион, город/район, адрес, валюта, цена, комнаты, этаж квартиры, этажность здания и условия оплаты.
- Телефон форматируется под +998 и проверяется перед сохранением.
- Валюта показывается перед полем цены; цена форматируется с разделителями тысяч и открывает цифровую клавиатуру на телефоне.
- Выбор комнат и этажей сделан через select; на iPhone способ отображения нативного picker зависит от Safari/iOS.
- В регионе есть все административные регионы Узбекистана; список городов/районов — стартовый, неполный, с ручным вводом неизвестного места.
- Демонстрационный график активности удалён.
- Сохранение ссылок OLX/Uybor/Telegram/других сайтов работает только как локальная очередь URL; автоматического импорта ещё нет.

## Ограничения / не проверено
- Не выполнен реальный тест формы на iPhone Safari и desktop.
- Не подтверждена публикация Pages после последних коммитов.
- Нет backend, аккаунтов, синхронизации, полноценной CRM, настоящей карты и парсеров источников.
- Список городов/районов и махаллей не является полным официальным справочником.
- Необходимо отдельно проверить импорт/экспорт и сохранность старых записей.

## Следующий шаг
Провести браузерный тест: добавить тестовую квартиру с валидным телефоном, проверить ошибку на пустом/неверном телефоне, цену UZS/USD, фильтрацию списка, JSON экспорт/импорт и старые записи.


## Дополнение 2026-12-22 — быстрое сохранение
- Основная форма переделана в короткий сценарий: выбор типа объекта, выбор продажи/аренды, валюта и цена, телефон, кнопка сохранения.
- Дополнительные сведения скрыты в раскрывающемся блоке и не мешают быстрому сохранению.
- В таблице объектов появилась кнопка «Дополнить»; она открывает сохранённую запись для заполнения дополнительных сведений и обновляет её без дублирования.
- Сохранение без этажности/условий оплаты разрешено, но объект остаётся на проверке по правилам допуска.
- Повторная проверка в браузере пока не проведена.


## Дополнение 2026-12-22 — последовательный мастер и числовые колёса
- Основная форма заменена на пошаговый мастер: тип объекта → тип сделки → валюта/цена → телефон и сохранение. Одновременно показывается только текущий шаг.
- Выбор типа и сделки автоматически открывает следующий этап.
- Цена использует цифровой ввод; телефон — телефонную цифровую клавиатуру и формат +998.
- Дополнительные сведения раскрываются отдельно и идут по одному полю с кнопками «Далее» и «Пропустить».
- Для комнат, этажа квартиры и этажности здания добавлен цилиндрический вертикальный числовой селектор с альтернативным ручным вводом.
- В колесе добавлен тихий звуковой щелчок, если браузер разрешает Web Audio.
- Сохранённые объявления можно открыть на шаге контакта и дополнить; после нового сохранения мастер возвращается к первому шагу.
- Код синхронизирован с копией Pages. Браузерный runtime-тест на iPhone пока не выполнен; звук и внешний вид колеса требуют проверки на реальном устройстве.


## 2026-12-22 — Minimal redesign implementation

- Replaced the previous red/white styling with the SOMSACHI-inspired black/yellow/off-white visual system.
- Changed the desktop navigation from a fixed colored sidebar to a compact white top navigation; mobile navigation remains horizontally scrollable.
- Reduced decorative dashboard content and removed the dashboard activity/chart grid from the visible layout.
- The add form now presents its core fields together on one compact screen through a CSS presentation override; the existing data model and validation handlers remain in place.
- Optional listing details remain collapsed and progressively editable.
- Source and GitHub Pages copies are synchronized.
- This is a code-level UI change only. It has not yet been runtime-tested in Safari or desktop browser. Confirm that all form steps, validation, save/edit, filters and import/export still behave correctly.


## 2026-12-22 — Amount and phone fields rebuilt
- Removed duplicate/conflicting price and phone input listeners.
- Rebuilt amount input normalization using digits-only parsing and integer-safe BigInt formatting; UZS and USD display labels are explicit.
- Price and optional “price without furniture” use the same amount formatter; values are stored as plain integer strings without grouping spaces.
- Rebuilt Uzbekistan phone input: accepts local 9-digit input, 998-prefixed and 00998-prefixed pasted numbers; displays +998 XX XXX XX XX and saves canonical +998XXXXXXXXX.
- Removed the stale hidden “Continue” button and the reset handler reference to its deleted variable.
- Edit mode now reformats stored prices and phone numbers for display.
- Submission validates type, deal, positive price and exactly 9 local phone digits.
- Source and Pages copy synchronized. Browser runtime testing is still pending.


## 2026-12-22 — One-pass realtor intake

- Seller form redesigned as a single-screen, question-led intake: all key answers are visible in one pass instead of forcing a multi-step wizard.
- Primary fields: property/deal type, price/currency, phone, city, room count, apartment floor, total building floors, repair, furniture, payment terms.
- Added building type (entrance/stairwell or gallery) and separate optional furniture price; retained existing price-without-furniture field for compatibility.
- Added optional nearby amenities/landmarks text field.
- Apartment quick-save now requires city, rooms, apartment floor and total building floors; floor cannot exceed building height; 1–3-floor buildings are rejected under NAVTORG rules.
- Optional details are visible in the expanded secondary section; this prototype still saves to browser-local storage only.
- Source HTML and Pages copy synchronized to identical content SHA `2606614a2400c7492de0d3a96df4463ff3654f28`.
- Runtime test in iPhone Safari/desktop has not been performed.


### Follow-up adjustment — 2026-12-22
- The optional-details section is expanded by default so required apartment location/room/floor/building-floor fields are visible during the same pass; the seller can collapse it if needed.
- The separate furniture price now uses the same digit grouping formatter and is restored correctly when editing a saved listing.
- Source and Pages copy now share content SHA `1f91ea60e0e9c1347d9937aab07e48d8215858ea`.
