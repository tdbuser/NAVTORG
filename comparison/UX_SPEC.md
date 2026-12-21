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
- Keep the interface visually calm, fresh and consistent. The owner-approved V2 direction is red and white, with restrained dark text and light-gray surfaces.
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


## 9. Required listing fields — owner clarification, 2026-12-22
For a residential apartment listing, the following are core fields, not optional metadata:
- Property type (apartment, house, land, commercial, etc.).
- Deal intent: sale, long-term rent, or daily rent.
- Contact phone number. For Uzbekistan numbers, normalize and validate the +998 country code and nine local digits. A listing without a usable contact number must not be treated as complete.
- Region and city/district. On region selection, offer known city/district suggestions immediately; retain free-text entry for locations not yet in the local list.
- Room count.
- Apartment floor and total building floors.
- Currency must be selected before entering the price: UZS or USD. Never infer or silently convert currency.
- Price entry uses the numeric keypad and grouped thousands. Do not force users to scroll through huge monetary values.

## 10. Implemented in current V2 form — 2026-12-22
- Required phone field with +998 formatting and validation.
- Required deal selection (sale / long-term rent / daily rent).
- Required room count and native select pickers for apartment floor and total building floors (on iPhone Safari the OS controls the picker presentation).
- Currency selector appears before the price field; price uses numeric input mode and grouped digit formatting.
- Region selector includes all Uzbekistan regions / Republic of Karakalpakstan; city suggestions are filtered by selected region for the included starter list, with free-text fallback.
- Removed the fabricated activity chart; empty state explains that real history must accumulate first.
- This starter city list is not yet a complete official mahalla/district registry. Do not present it as exhaustive.
- Runtime testing on iPhone Safari and desktop has not yet been performed; code-level changes are committed, not yet certified as fully working.


## 11. Owner-approved fast publish flow — 2026-12-22
- The primary add experience must not feel like a long property questionnaire.
- A user should be able to publish/save a basic listing with three short actions: choose property type, choose sale/rent mode, then save after entering only the required contact phone and price/currency.
- Core form: property type, deal type, contact phone, currency and price.
- Region, city/district, address, rooms, apartment floor, building floors, area, lift, repair, furniture, payment details, video and description are in a collapsed optional “Дополнить объявление” section.
- The saved listing remains editable. The user can return from the listings table using “Дополнить”, fill optional fields and save changes without creating a duplicate.
- If information needed for NAVTORG's eligibility rules is absent, preserve the listing but mark it for review; do not block basic saving.
- Invalid phone or missing/invalid price still blocks saving because a listing must be contactable and have a stated price.


## 12. Owner clarification — sequential one-field-at-a-time interaction, 2026-12-22
- Only one primary question is visible at a time. Selecting an answer reveals the next step; previous steps are hidden from the active view.
- Core sequence: property type → sale/rent mode → currency and price → contact phone → save.
- The price field uses inputmode="numeric"; phone uses a telephone/numeric keypad. Do not expose an alphabetic keyboard for numeric entry.
- The optional details area is also progressive: one field at a time, with Next and Skip. The user may stop at any point.
- Rooms, apartment floor and total building floors use a cylindrical vertical wheel selector, with direct numeric entry available as an alternative. A subtle tick sound is attempted where browser audio is supported; the control must remain usable if audio is unavailable.
- Clear progress indication, one clear question, selected-state emphasis, and contextual guidance are required at every step.


## 13. Owner-approved minimal redesign — 2026-12-22

The SOMSACHI concept is the governing UX reference: one screen, one obvious next action, minimal copy, no extra screens or confirmation steps. NAVTORG adapts this to property listings and must not copy the SMS/geolocation feature itself.

### Screen principles
- Search and saved listings are the center of the product; dashboard decoration is secondary.
- One primary yellow action per screen; secondary actions are quiet, neutral controls.
- Keep navigation compact and labels short. No large sidebar, repeated page breadcrumbs, verbose helper text or unnecessary progress UI.
- Use a compact listing form: type, deal, currency + price, phone, Save. Do not force users through a wizard.
- Optional fields remain collapsed and are only shown when the user chooses to enrich a listing.
- Do not hide critical eligibility or data-quality status; express it with a short label.
- No fake listings, photos, activity, map data, importer status or metrics.

### Visual tokens
- Ink #111111; yellow #FFD400; background #F5F5F1; surface #FFFFFF; border #E7E7E2; muted text #77776F.
- No red accent, gradients, heavy shadows or ornamental illustration.
- Rounded corners are restrained (8–14 px); touch targets remain comfortable on phones.
- Support iPhone Safari and desktop widths, keyboard navigation, visible focus and reduced motion.

### Acceptance
- A new user can locate search and the add action without reading a guide.
- A basic listing can be saved on one compact screen with one submit action.
- Optional details do not occupy the initial screen.
- Existing search, filters, edit, delete, JSON import/export, local storage and source URL queue remain available.
- Existing eligibility rules and V0.1 isolation remain unchanged.
- Verify on iPhone Safari and desktop before claiming the redesign is fully tested.


## 2026-12-22 — Amount and phone consistency
- Price and optional amount use the same integer-only formatting and parsing rules.
- Uzbek phone number uses one normalization path, accepts local and international paste formats, and stores canonical E.164-like `+998` plus nine digits.
- No duplicate input listeners; no hidden action may reference a deleted control.
