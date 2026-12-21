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


## 2026-12-22 — Canonical full technical specification for the redesigned V2

This is the current implementation contract. If an older paragraph in this file conflicts with this section or the latest owner decision in DECISIONS.md, this section wins. Historical requirements remain in the document for traceability.

### A. Product purpose
NAVTORG V2 is a lightweight workspace for collecting, searching, editing and checking real-estate listings in Uzbekistan. Its priority is the listing itself, not dashboards or CRM decoration. The interaction model follows SOMSACHI: open the screen, see the next action, do it immediately.

### B. User-facing structure
1. **Обзор** — compact landing view with actual local counts only. No decorative charts or fabricated activity.
2. **База объектов** — searchable list of saved listings with compact status, price and location; filters by status and deal type.
3. **Добавить** — compact single-screen capture form.
4. **Карта** — retain as a separate tool/page; do not imply live map functionality until a real map provider is integrated.
5. **Клиенты** — retain the existing page/placeholder without claiming CRM functionality that is not implemented.
6. **Правила отбора** — show the actual eligibility rules.
7. **Настройки и данные** — local backup export/import and data controls.

### C. Fast listing capture
The initial screen contains only:
- Property type.
- Deal type: sale, long-term rent or daily rent.
- Currency selector (UZS or USD) and positive price.
- Uzbekistan contact phone, normalized and validated as +998 plus nine local digits.
- One primary Save action.

Do not require the user to complete optional data before saving. Do not use a multi-screen wizard, mandatory progress bar, redundant Continue button, repeated labels or a confirmation screen. Save should return the form to its clean initial state and preserve the saved listing.

### D. Optional enrichment
Optional details stay collapsed until requested:
- Region, city/district, address, mahalla/landmark.
- Rooms, apartment floor, total building floors.
- Area, lift, repair, furniture, price without furniture.
- Payment conditions, video and description.

Allow editing an existing listing without creating a duplicate. Missing information that is required to decide eligibility keeps the record in review status.

### E. Eligibility engine
- Total building height 1–3 floors: reject.
- Installment, credit or unpaid balance: reject.
- Apartment on floor 3 is permitted if the building has more than 3 floors.
- Unknown total building height or unknown payment conditions: review.
- A property may be saved before review is complete; do not label it approved until the rules can be evaluated.
- Never infer payment terms, floor count, location or currency.

### F. Search and listing management
- Search across saved listing text/fields.
- Filter by eligibility status and deal type.
- Edit an existing listing in place.
- Delete only after an explicit confirmation.
- Display actual stored values only. No fake photos, addresses, availability, metrics or activity.
- On small screens, prioritize readable listing cards or a clearly usable compact list; avoid forcing the user to scan a wide desktop table where possible.

### G. External source intake
Keep the current source URL queue for OLX.uz, Uybor.uz, Telegram, other property sites and direct URLs. The queue stores source, original URL, timestamp and pending state in the local V2 database. It is not a scraper or importer. Each future source must be a separate adapter. A source may be called connected only after parsing, image handling, deduplication and verification are implemented and tested.

### H. Data and persistence
- Keep the existing V2 local database key: navtorg_v2_comparison_db.
- Do not change, migrate into, or overwrite the V0.1 database.
- Preserve listing records, activity history and source URL queue when changing the UI.
- JSON export and import remain available as the current backup mechanism.
- No server synchronization, user accounts or multi-device sync is available in this MVP. The UI must not imply otherwise.

### I. Visual and interaction system
- Ink #111111; action yellow #FFD400; off-white #F5F5F1; white #FFFFFF; border #E7E7E2; muted #77776F.
- Compact horizontal navigation on desktop; compact horizontally scrollable navigation on mobile.
- One primary action per screen. Yellow is reserved for the primary action and selected state.
- Flat surfaces, thin borders, restrained 8–14 px radii, no heavy shadows or gradients.
- Short labels; remove copy that repeats the meaning of a field or button.
- Uzbek Latin is the first language, Russian second and English third when the language selector is implemented. Do not claim full translations until all visible strings are translated.
- Responsive layout, touch-friendly controls, visible keyboard focus, semantic labels and reduced-motion support.

### J. Explicitly not implemented / not to be misrepresented
- Automatic OLX/Uybor/Telegram parsing or image download.
- Real-time map or geocoding.
- Full CRM/client pipeline.
- Cloud backend, accounts and multi-device synchronization.
- Official complete registry of all districts and mahallas.
- Production runtime certification on iPhone Safari and desktop until those tests are performed.

### K. Release acceptance checklist
- Open V2 and confirm the minimal black/yellow interface on iPhone Safari and desktop.
- Search and filter existing records.
- Save a new listing with valid type, deal, currency, price and +998 phone.
- Reject invalid phone and invalid/empty price.
- Edit an existing listing without duplication.
- Confirm optional details remain optional and can be completed later.
- Confirm the 1–3 floor and payment rules, including unknown/review states.
- Delete a record, export JSON and import it back.
- Confirm the source URL queue remains available and does not claim automatic import.
- Confirm V0.1 and its data remain untouched.


## 2026-12-22 — Amount and phone validation update
The canonical specification now requires a single integer amount parser/formatter, explicit UZS/USD display, and one Uzbek phone normalizer. Phone display format is `+998 XX XXX XX XX`; stored format is canonical `+998XXXXXXXXX`. Amount values are stored as plain integer strings without grouping separators. Optional price-without-furniture uses the same formatter. Duplicate listeners and stale Continue action must not be reintroduced.


## 2026-12-22 — One-pass seller conversation UX

The seller-facing add flow is a single-screen, question-led form styled as a realtor conversation. It should not force users through sequential wizard steps.

### Apartment seller intake
- Property type and deal type.
- Location: region, city, microdistrict/address or landmark.
- Rooms, apartment floor, total building floors, building type (entrance/stairwell or gallery), lift.
- Asking price and currency, phone.
- Repair condition, furniture status, optional separate furniture price.
- Payment terms must be stated; unknown remains under review. Installments/credit/unpaid balance remain prohibited.
- Nearby parking, kindergarten, school, shops, restaurants, playground, park, clinic and market are optional enrichment, not publication blockers.
- For apartments, city, rooms, apartment floor and building floors are required; apartment floor cannot exceed total floors; buildings with 1–3 floors are rejected.

The current prototype implements structured fields only. It does not yet understand free-form voice/text as an AI realtor; do not claim otherwise.
