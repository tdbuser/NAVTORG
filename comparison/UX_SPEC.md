# NAVTORG V2 — UX specification: fast entry and effortless daily use

Status: approved direction from owner, 2026-12-22. This document adds requirements; it does not replace the existing V2 prototype or NAVTORG v0.1.

## Product principle
NAVTORG should feel faster and easier than competing property platforms. The user should make as few taps and manual entries as possible. Prefer prepared choices, sensible defaults, remembered values, automation and progressive disclosure. Never trade away clarity or desktop capability for mobile convenience.

## 1. Add-property flow
- Make the first screen short and approachable. Start with the essential choices: property type, deal type, location, price, and the key property facts.
- Use large selectable chips/cards for frequent choices (e.g. apartment, house, land; sale, long-term rent, daily rent).
- Use cascading location choices: region → city/district → neighbourhood where available. Keep a searchable “Other” path.
- Show only fields relevant to the selected property type and deal. Do not ask apartment-only questions for land or commercial property.
- Put optional details in a clearly named “More details” section, collapsed by default.
- Save drafts automatically while typing and restore them if the user leaves or closes the page. Never silently discard entered data.
- Validate inline and explain what needs attention in plain language. Do not make users submit the whole form just to discover an error.
- After save, show a clear result and a one-tap action to add another similar property, carrying forward safe repeated values.

## 2. Numeric controls
- For small bounded counts (rooms, floor, building floors), provide touch-friendly wheel/stepper controls that feel native on iPhone, plus direct numeric entry as an accessible alternative.
- Offer common-value chips where useful (rooms: 1–5+, floor/building floor: practical ranges).
- For area, price and optional price-without-furniture, open the numeric keypad and format values with grouped thousands while preserving a clean underlying number.
- Keep currency as an obvious separate choice (UZS / USD). Never silently convert or change the entered amount.
- Do not use a wheel for very large monetary values; it is slow and error-prone.

## 3. Smart defaults and memory
- Remember the user's last-used region, city/district, currency and common form choices on that device.
- Offer “Use previous values” / “Repeat last property” without forcing it.
- Prefill only values that are safe to reuse. Always make prefilled values visible and editable.
- Where browser/device location is used, request permission only when needed and never invent an address.

## 4. Navigation and interaction
- Keep primary actions reachable with one hand on phones; use a clear sticky bottom action area on the add flow where appropriate.
- Use large tap targets, readable labels, visible selected states and clear back/next navigation.
- Avoid unnecessary confirmation dialogs. Keep confirmation for destructive actions only.
- Search and filters should be quick, forgiving and easy to clear.
- Provide keyboard support, focus states and efficient tab order on desktop. Desktop must remain a full workspace, not a stretched mobile screen.
- Preserve all existing functions and the separate V2 storage key. Never modify the original v0.1 database or file.

## 5. Trust and product quality
- No fake activity, fake listings, fabricated metrics or misleading “working” labels.
- Explain what is saved locally and what is not synchronized. Do not imply multi-user sync until a backend exists.
- Keep the interface visually calm, fresh and consistent. Use the existing dark-green / warm-gold V2 direction without overloading screens.
- Keep all labels explicit; icons must not replace words on important actions.
- Accessibility: sufficient contrast, screen-reader labels, keyboard operation, reduced-motion support and scalable text.

## 6. Implementation order
1. Rework only the V2 add-property experience; leave v0.1 untouched.
2. Add reusable choice chips, wheel/stepper controls for bounded numbers, formatted numeric inputs and conditional fields.
3. Add safe remembered defaults and automatic draft recovery.
4. Test on iPhone Safari and desktop widths: add/save, validation, draft restore, filtering, export/import, and legacy-data isolation.
5. Update CURRENT_STATE, CHANGELOG and HANDOFF with exact implemented behavior and test evidence.

## 7. Acceptance criteria
- A common apartment listing can be entered with minimal typing and without scrolling through irrelevant fields.
- Common categorical values are selectable in one tap.
- Rooms/floors are easy to select with touch-friendly controls; price and area use the correct numeric keypad and readable formatting.
- Draft survives refresh/reopen on the same device.
- The same workflow remains complete and efficient on desktop.
- Existing rules for floor count and payment conditions remain unchanged.
- Existing V2 data and NAVTORG v0.1 remain untouched.


## 8. Owner-approved visual direction and source intake — 2026-12-22
- Visual identity for the current V2 working product: red and white, with restrained dark text and light-gray surfaces. Replace the former green/gold palette in V2 only.
- Product direction: minimize manual typing; allow adding a listing by pasting its original URL and selecting its source.
- Required source registry (do not drop any source from future plans): OLX.uz, Uybor.uz, Telegram channels/groups, other Uzbekistan property websites, and direct user-provided URLs.
- Implement each source as an independent adapter/module so sources can be enabled incrementally without redesigning the common listing workflow.
- Current MVP step: source URL inbox stores the source, URL, timestamp and pending status in the existing V2 local database. It does not yet scrape, parse, download images, or verify listing data. This limitation must remain explicit in the UI.
- Keep the full manual listing form as a fallback until each importer is implemented and tested.
- No fake listings or fabricated statistics. Do not label a source as connected until its adapter is operational and tested.
