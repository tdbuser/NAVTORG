# NAVTORG V2 — DESIGN SYSTEM

Date: 2026-12-22
Status: owner-approved direction; implementation partially applied, runtime validation pending.

## 1. Product promise
NAVTORG helps a person find, capture and verify property listings in Uzbekistan without fighting the interface. It should feel as direct as SOMSACHI: open, understand the next action, do it. The product is not a general-purpose CRM dashboard and should not look like enterprise admin software.

## 2. Interaction model
- Search first: a single visible search entry point and a clean list of saved properties.
- Add second: a compact single-screen form with type, deal, currency/price and contact phone, followed by one Save action.
- Enrich later: address, region, rooms, floors, area, lift, repair, furniture, payment terms, video and description are optional until the user opens the details section.
- Review honestly: incomplete rule-critical data is marked “На проверке”; it is never silently approved.
- No unnecessary confirmation screens, progress bars, long instructions or repeated labels.

## 3. Palette
| Token | Value | Use |
|---|---|---|
| Ink | #111111 | Primary text, navigation, primary dark surfaces |
| Action yellow | #FFD400 | Main action, selected state, key highlight |
| Background | #F5F5F1 | Page background |
| Surface | #FFFFFF | Forms, listing cards, panels |
| Border | #E7E7E2 | Dividers and field outlines |
| Muted | #77776F | Secondary metadata |

Do not use the former red accent. Avoid gradients, glossy effects, heavy shadows, decorative illustration and fake activity visuals.

## 4. Layout
- Desktop: compact horizontal header; content constrained to a readable width; no fixed colored sidebar.
- Mobile: brand row and short horizontally scrollable navigation; search and content use full available width; comfortable touch targets.
- Navigation labels are short. Secondary/unfinished tools must not dominate the primary property workflow.
- Cards are flat, quiet, with a thin border and restrained radius.

## 5. Copy
- Prefer short labels: “Поиск”, “Объявления”, “Добавить”, “Цена”, “Телефон”, “Сохранить”.
- Remove onboarding paragraphs and instructions that merely restate the label.
- Never use fake data, fake metrics or claim a parser/map/CRM is operational before it is implemented and tested.

## 6. Data and business rules
Preserve existing local V2 storage key navtorg_v2_comparison_db, records, source URL queue, JSON export/import, edit/delete and search/filter operations. Do not touch V0.1. Buildings of 1–3 floors and installment/credit/unpaid-balance offers are rejected. A third-floor apartment is allowed in a building above three floors. Unknown building height/payment conditions require review. A quick listing still requires type, deal, currency, positive price and valid +998 phone.

## 7. Quality gate
Before calling the redesign complete, test on iPhone Safari and desktop: first render, navigation, compact form, numeric keypad, phone normalization, save/reset, edit without duplicate, optional details, rule statuses, search/filter, delete, export/import, source URL queue, and V0.1 isolation. Record only tests actually performed.
