# NAVTORG V2 — MASTER SPEC

## Цель
Рабочая система для сбора, проверки и ведения объявлений недвижимости Узбекистана.

## Основной поток объявления
1. Источник и исходная ссылка (если объявление найдено в интернете).
2. Тип объекта.
3. Тип сделки: продажа, долгосрочная аренда, посуточная аренда.
4. Обязательный контактный телефон.
5. Регион → город/район → адрес/махалля.
6. Для квартиры: комнаты, этаж квартиры, этажность здания.
7. Валюта (UZS/USD) выбирается до ввода цены; затем сумма.
8. Проверка правил и сохранение.

## Правила отбора
- Здания общей этажностью 1–3 этажа не допускаются.
- Рассрочка и кредит / остаток платежа запрещены.
- Квартира на третьем этаже допустима, если здание выше трёх этажей.
- Неизвестная этажность или неподтверждённая оплата требуют проверки.

## Источники
OLX.uz, Uybor.uz, Telegram, другие сайты недвижимости Узбекистана, прямые ссылки. Каждый источник — отдельный адаптер. Не объявлять адаптер подключённым до реального теста.

## Хранение и безопасность
Сохранять существующий ключ V2 `navtorg_v2_comparison_db`. Не менять и не объединять с v0.1. До backend данные локальны для браузера; регулярно экспортировать JSON.


## 2026-12-22 — Owner-approved product redesign: SOMSACHI principles

This section supersedes earlier visual and interaction decisions where they conflict. NAVTORG remains a real-estate listing and review workspace; it adopts the minimal interaction philosophy of SOMSACHI, not its SMS/location function.

### Product idea
- One clear primary action per screen.
- The interface should be understandable without reading instructions.
- Remove repeated headings, explanatory paragraphs, decorative metrics, redundant buttons and unnecessary confirmation steps.
- Prioritize listing search and fast listing capture over dashboard decoration.
- A listing is captured first; enrichment and verification follow only when needed.

### Visual identity
- Primary: near-black #111111.
- Accent/action: warm yellow #FFD400.
- Background: soft off-white #F5F5F1.
- Surfaces: white #FFFFFF.
- Borders: quiet light gray #E7E7E2.
- Red is no longer the V2 accent. Avoid gradients, heavy shadows, decorative charts, oversized cards and emoji-heavy controls.
- Typography is plain, legible system sans-serif. Use short labels and restrained hierarchy.

### Main workflows
1. Find: one prominent search field, then real saved listings and compact filters.
2. Add: one compact screen with property type, deal type, currency/price and phone, followed by one save action.
3. Enrich: optional details stay collapsed until requested; no forced multi-screen wizard.
4. Review: eligibility state is clear and factual; unknown data means review, not approval.
5. Source link: allow saving a source URL, but do not claim automatic extraction until a source adapter is implemented and tested.

### Non-negotiable business rules
- Buildings with total height of 1–3 floors are rejected.
- Installment plans, credit and unpaid balance are rejected.
- A third-floor apartment is allowed when the building has more than three floors.
- Unknown building height or payment terms remain under review.
- Quick save still requires property type, deal type, currency, positive price and valid Uzbek phone number. Missing enrichment data is allowed but must not be presented as verified.
- Preserve local V2 storage key and all existing data/export/import behavior. Do not modify V0.1.
