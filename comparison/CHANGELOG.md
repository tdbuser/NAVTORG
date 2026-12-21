# NAVTORG V2 — CHANGELOG

## 2026-12-22
- Сделаны обязательными телефон и тип сделки.
- Добавлены форматирование и проверка узбекского номера +998.
- Добавлен выбор количества комнат.
- Этаж квартиры и этажность здания переведены на селекторы с диапазоном этажей.
- Валюта перенесена перед полем цены; цена получает цифровой ввод и разделители тысяч.
- Добавлены все регионы Узбекистана и стартовые подсказки городов/районов по выбранному региону.
- Удалён вымышленный график активности.
- Сохранён локальный ключ базы V2 и синхронизирована копия для Pages.

- Перестроен главный сценарий добавления: тип объекта + сделка + цена/валюта + телефон, затем одно сохранение.
- Адрес, регион, комнаты, этажи, площадь, ремонт, мебель, оплата и описание перенесены в необязательное раскрываемое дополнение.
- Добавлена возможность открыть сохранённое объявление кнопкой «Дополнить» и сохранить изменения без создания копии.

- Добавлен последовательный мастер: один видимый вопрос за раз, автоматическое открытие следующего шага.
- Цифровая клавиатура для цены и телефонная клавиатура для номера.
- Добавлен цилиндрический числовой wheel для комнат и этажей с ручным вводом и тихим звуковым щелчком при прокрутке (если поддерживается браузером).
- Дополнительные сведения теперь идут по одному полю с возможностью пропустить шаг.
- Исправлен сброс мастера после сохранения и возврат к шагу контакта при редактировании.


## 2026-12-22 — SOMSACHI-inspired minimal redesign
- Superseded the red/white V2 palette with black, warm yellow, off-white and white.
- Replaced the fixed red sidebar with compact top navigation.
- Simplified the header, cards, controls, statuses and form styling; removed heavy shadows and decorative dashboard panels from the visible layout.
- Presented the core listing fields together in one compact view; retained optional details and existing handlers.
- Synchronized the NAVTORG source and Pages copy.
- Browser runtime and regression checks remain pending.


## 2026-12-22 — Rebuilt amount and phone handling
- Replaced duplicate amount and phone event handlers with one formatter per input.
- Integer amounts are grouped for display, parsed as digits only and stored as integer strings; USD uses a `$` prefix and UZS uses `сум`.
- Applied the same formatter to the optional amount without furniture.
- Uzbekistan phone input accepts 9 local digits or a pasted +998 / 998 / 00998 number, displays a consistent +998 XX XXX XX XX format and stores canonical +998XXXXXXXXX.
- Removed stale hidden Continue action and corrected form reset behavior.
- Validation checks property type, deal type, positive price and nine local phone digits.
- Runtime browser regression test remains pending.


## 2026-12-22 — Seller intake redesigned

- Replaced the sequential seller questionnaire presentation with a one-pass realtor-style form.
- Added building type, separate furniture extra price, and nearby amenities field.
- Apartment save validation requires city, rooms, apartment floor, and total building floors; buildings of 1–3 floors are rejected.
- Synced Pages copy; runtime browser verification remains pending.


- Follow-up: opened the details section by default so all apartment facts can be entered in one pass; applied amount formatting and edit restoration to the separate furniture price.
