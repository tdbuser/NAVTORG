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
