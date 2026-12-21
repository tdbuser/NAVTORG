# NAVTORG V2 — HANDOFF

## Цель
Продолжить разработку отдельной V2 NAVTORG, не меняя v0.1.

## Ссылки
- Страница: https://tdbuser.github.io/door/navtorg-v2/
- Исходный код: https://github.com/tdbuser/NAVTORG/tree/main/comparison
- UX: [UX_SPEC.md](UX_SPEC.md)
- Основные требования: [MASTER_SPEC.md](MASTER_SPEC.md)
- Текущее состояние: [CURRENT_STATE.md](CURRENT_STATE.md)
- Решения владельца: [DECISIONS.md](DECISIONS.md)
- История: [CHANGELOG.md](CHANGELOG.md)

## Последнее изменение
В форме объявления добавлены обязательные ключевые поля и ввод с проверкой. Изменения сохранены в NAVTORG/comparison/index.html и синхронизированы в door/navtorg-v2/index.html.

## Что НЕ подтверждено
Последняя версия ещё не проверена реальным браузерным тестом на iPhone/desktop и не подтверждена публикация Pages. Не заявлять обратное.

## Следующий точный шаг
Открыть страницу на iPhone Safari и выполнить тестовый сценарий из CURRENT_STATE.md. Затем исправить найденные ошибки, проверить прежние функции и только после этого расширять UX.


## Последнее требование владельца: публикация за несколько действий
Главный сценарий — не длинная анкета. Быстро выбрать тип объекта и тип сделки, ввести цену/валюту и телефон, нажать «Сохранить объявление». Регион/адрес, комнаты, этажность, площадь, состояние, оплата, видео и описание находятся в необязательном блоке «Дополнить объявление». Сохранённую запись можно открыть из таблицы кнопкой «Дополнить» и обновить без дубликата. Отсутствие этажности/условий оплаты сохраняет запись в статусе проверки, а не блокирует сохранение. Неверный телефон или пустая цена блокируют сохранение.

## Последнее изменение: последовательный мастер
В NAVTORG V2 форма добавления стала пошаговой: тип → сделка → валюта/цена → телефон/сохранение. В каждый момент виден один вопрос. Дополнительные сведения открываются отдельно, по одному полю, с действиями «Далее» и «Пропустить». Для количества комнат, этажа и этажности здания реализован цилиндрический вертикальный wheel с ручным цифровым вводом. Цена открывает цифровую клавиатуру, телефон — телефонную клавиатуру. Копия синхронизирована в репозитории tdbuser/door, файл navtorg-v2/index.html.

## Проверка
Кодовые проверки наличия компонентов выполнены. Полноценный браузерный тест не состоялся: подключённый браузер недоступен в этом сеансе, а загрузка внешнего файла через локальную среду не удалась. Не заявлять, что iPhone-визуал или звук уже проверены. Следующий шаг — открыть Pages на iPhone Safari и проверить весь мастер, wheel, цифровые клавиатуры, сохранение, редактирование и пропуск необязательных полей.


## Latest owner direction — minimal redesign (2026-12-22)

The previous red/white, multi-step-heavy visual direction is superseded. Use SOMSACHI's philosophy: one screen, one clear action, minimal copy, no unnecessary confirmations. Adapt it to real estate:
- Search and listings first.
- Compact add form: property type, deal, currency/price, phone, one save action.
- Optional details stay collapsed.
- Black #111111 + warm yellow #FFD400 + off-white #F5F5F1 + white.
- No red accents, gradients, heavy shadows, decorative metrics or fake data.
- Preserve all existing data operations, eligibility rules, source URL queue and V0.1 isolation.

### Current implementation status
A CSS-first redesign has been committed to comparison/index.html and synced to door/navtorg-v2/index.html. The presentation override shows the core wizard sections together as a compact form while retaining existing JavaScript handlers. This needs real iPhone Safari and desktop regression testing; do not claim tested.


## Handoff update — final minimal pass

- Canonical product and technical requirements: MASTER_SPEC.md, section “Canonical full technical specification for the redesigned V2”.
- Visual tokens and layout rules: DESIGN_SYSTEM.md.
- Source HTML latest commit: 690f0dc3f3a333fcae3d56bc996056158e767128.
- Pages copy latest commit: c64667d1959539942668f9615386c0aedfa47422.
- Master specification latest commit: f42b2274f83c543ff5f84f46e823901f3ffcb8ed.
- The form visually shows type, deal, currency/price and phone together; redundant wizard heading/progress/Continue control are hidden. Save remains the only primary form action.
- Source and Pages HTML copies were synchronized with matching content SHA.
- No browser runtime test has been completed. Next: open the Pages URL on iPhone Safari and desktop; test save, invalid input, edit, optional details, search/filter, import/export and rule statuses before further UI refinement.


## Handoff — amount and phone fields rebuilt (2026-12-22)
- Latest source: `comparison/index.html`, commit `ea02403b1648a562e44d1ea9efd7cf9dc058b87d`.
- Pages copy synchronized after this commit; check current `door/navtorg-v2/index.html` before further changes.
- Price handling is now a single digits-only integer formatter; no duplicated listeners or stale Continue-button reference.
- Currency presentation: UZS as “сум”; USD as “$”. Optional price-without-furniture shares the formatter.
- Phone input normalizes local/pasted Uzbek numbers to `+998 XX XXX XX XX` on screen and stores `+998XXXXXXXXX`.
- Edit mode formats existing values; save validates type, deal, positive amount and exactly nine local phone digits.
- Do not claim runtime tested. Next: test iPhone Safari with `350000000`, `1 250 000`, USD `1250`, local phone `901234567`, pasted `+998901234567`, pasted `00998901234567`, incomplete phone and empty/zero amount. Confirm edit, save, reset and JSON round-trip.


## 2026-12-22 — Current handoff update: realtor-style seller intake

### Latest implementation
- Seller entry is now presented as a single-screen, question-led form rather than a forced multi-step wizard.
- Added building type (подъездный/галерейный), furniture extra price, and optional nearby amenities.
- Apartment save requires city, rooms, floor and total building floors; validates floor <= building floors and rejects buildings with 1–3 floors.
- Source: `comparison/index.html` in `tdbuser/NAVTORG`.
- Pages: `https://tdbuser.github.io/door/navtorg-v2/` (`tdbuser/door/navtorg-v2/index.html`). Source and Pages content SHA: `2606614a2400c7492de0d3a96df4463ff3654f28`.

### Not verified
- No real iPhone Safari or desktop runtime test has been run. Check the full one-screen form, price and phone entry, wheel selectors, save/edit flow, local database preservation, export/import.
- Do not describe the result as AI speech recognition: the current interaction is structured conversational UI, not natural-language AI parsing.


### Follow-up adjustment
- Details are expanded by default for one-pass completion; separate furniture price now receives amount formatting and edit restoration.
- Latest source and Pages content SHA: `1f91ea60e0e9c1347d9937aab07e48d8215858ea`.
