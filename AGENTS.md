## Copyright year 2027 + legal-page dynamic year fix (2027-01-01)

- Updated fallback copyright year from `2026` to `2027` in `index.html`, `terms/index.html`, and `policy/index.html`.
- Added an inline dynamic `#year` sync script to `terms/index.html` and `policy/index.html` because neither legal page loads `app.mjs`, which previously left their copyright year stuck at `2026`.
- Preserved legal effective dates (`Effective 8 October 2026`) and `release-info.mjs` `published_at` timestamps unchanged.

## Vendora 1.0.4 (build 4) Public Release & Website Update (2026-11-15)

- Published GitHub Release `v1.0.4` (`Vendora 1.0.4`, `published_at: 2026-11-15T13:28:37Z`) on `officialmrlyco/VendoraWeb`:
  - `Vendora-1.0.4.apk` (`99,956,977` bytes / `95.3 MB`, SHA-256 `bd2c5229dfe3c48fff24441ca3ff44d0dd9047b8d1d69e3bc624871e94177418`, permanent signing certificate `dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380`).
  - `Vendora-1.0.4.apk.sha256` and `Vendora-1.0.4-build-info.json`.
- Updated `release-info.mjs`, `index.html`, `app.mjs`, `README.md`, `RELEASE_NOTES_1.0.4.md`, and `public-model.test.mjs` (`16/16` tests passing).

## Vendora Public Website & Auth Redesign: Modern Layout & Visual Elevation (2026-11-02)

- Redesigned and refactored the Vendora public website (`myvendora.co.ke`), `/auth`, and all subpages (`VendoraWeb/policy/index.html`, `VendoraWeb/terms/index.html`, `VendoraWeb/privacy.html`), adhering to modern executive landing page architecture inspired by `home.bingwastore.com` while maintaining Vendora's signature brand blue palette (`#2563eb`, `#1d4ed8`, `#060b17`, `#0b1329`).
- Scope of improvements:
  1. *Cohesive Executive Royal Navy Dark Theme (`styles.css`)*:
     - Eliminated jarring contrast between hero and body by transitioning the entire site to a unified, luxurious dark royal navy palette (`--color-background-primary: #060b17`, `--color-background-secondary: #0b1329`, `--color-surface-card: #0d162f`, `--color-border-tertiary: #182649`).
     - Modern fintech typography with Google Fonts `DM Sans` (primary UI) and `IBM Plex Mono` (USSD execution logs & telemetry badges), matching `home.bingwastore.com`.
     - Preserves full optional `data-theme="light"` capabilities.
  2. *Sticky Header & Navigation (`styles.css`, `index.html`)*:
     - Frosted glass sticky header (`backdrop-filter: blur(16px)`), crisp brand mark, desktop navigation links, direct "Get Vendora" CTA button, and responsive mobile hamburger drawer with smooth open/close transitions.
  3. *Hero Section & Live Telemetry (`styles.css`, `index.html`)*:
     - High-impact dark royal navy background with ambient blue radial gradient orb (`radial-gradient(ellipse at 50% -15%, rgba(37, 99, 235, 0.38)...)`).
     - Pill eyebrow badge: `"✦ BUILT FOR KENYAN AIRTIME MERCHANTS"`.
     - Bold headline with italic gradient emphasis on `Automation` (`linear-gradient(135deg, #60a5fa 10%, #3b82f6 60%, #93c5fd 100%)`).
     - Dual CTA buttons (`Download Vendora` + `How it works`), telemetry pills, and 4-column live telemetry stat strip (`< 1s` SMS Intake, `Dual SIM` Safaricom/Airtel/Telkom, `100% On-Device`, `5 Profiles`).
  4. *Quick Navigation Category Cards (`.quick-links`)*:
     - 6 tactile squircle cards strictly preserving the test regex `assert.match(styles,/\.quick-links a\{[^}]*border-radius:13px/)` and destination targets (`#how-it-works`, `#features`, `#help`, `#download`, `#contact`, `/policy`).
  5. *How It Works & Interactive Real-Time USSD Terminal (`#how-it-works`, `app.mjs`)*:
     - Numbered 4-step walkthrough with blue circular badges.
     - Interactive 2-column split layout featuring real-time terminal simulation with live tabs (`Till to Till`, `Number to Till`, `Number to PayBill`, `Quick Dial`), terminal console output, and real-time signature matching status.
  6. *Interactive Execution Modes Showcase (`#modes`, `app.mjs`, `styles.css`)*:
     - Segmented tab bar (`Till to Till`, `Number to Till`, `Number to PayBill`, `Manual Quick Dial`).
     - Tab panels with execution details, SIM slot routing, and monospace flow code boxes.
  7. *Comprehensive 9-Card Feature Grid (`.feature-grid`)*:
     - 3-column responsive grid (2-col on tablet <=1000px, 1-col on mobile <=700px) strictly preserving `public-model.test.mjs` assertions.
     - Details: 01 Payments SMS Intake, 02 SIM & USSD Workflows, 03 Customer Records, 04 Business Reporting, 05 Dual-SIM Carrier Routing, 06 Scratch Card OCR & Inventory, 07 5 Isolated Merchant Profiles, 08 Runs, Time & Encrypted Unit Backups, 09 Durable Carrier Response History.
  8. *Merchant Personas & Craftsmanship Gallery (`#gallery`, `assets/images/`)*:
     - 4-card merchant audience grid (`.audience-grid`).
     - Added 5 compressed images from `LycoTechnologies` (all <200KB, zero 5MB images!): `lyco-development-session.jpg`, `lyco-design-review.jpg`, `lyco-product-planning.jpg`, `lyco-team-meeting.jpg`, `lyco-workshop.jpg`.
     - Displays the core automation engineering, UX reviews, offline architecture, and field testing behind Vendora.
  9. *Merchant Websites & Official Releases (`#websites`, `#download`)*:
     - Clear custom domain steps (Own domain, Request connection, Renewals).
     - Premium release card with app logo, version label `Vendora 1.0.3`, detail text, direct download button `id="apk-download"` with `?build=fa97752e018097eb`, file size `94.8 MB · Android APK`, retry button `id="retry-release"`, and release highlights.
  10. *FAQ Accordion (`#help`) & Schema.org Discovery*:
      - Upgraded FAQ container from generic `div` to `<section id="help">` so `scripts/build-discovery.mjs` cleanly recognizes the section.
      - Categorized into 4 groups with 28 static `<details><summary>` cards. `npm run build:discovery` successfully synchronized all 28 visible FAQs into the JSON-LD FAQPage schema.
  11. *Contact & Support (`#contact`)*:
      - WhatsApp Support (+254 748 008 585), Direct Email (support@myvendora.co.ke), and Parent Company (Lyco Technologies).
  12. *Modern Executive `/auth` & `/wdhh/` Screens (`wdhh/auth-action.css`, `auth/index.html`, `wdhh/index.html`)*:
      - Refactored with dark navy glassmorphism (`#070c18` / `#0d1527`), subtle borders, glowing spinner, accessible eye password toggles, and responsive cards. Preserves all 13 DOM IDs and event listeners required by `auth-action.mjs` and `auth-action-controller.test.mjs`.
  13. *Subpages Polish (`policy/index.html`, `terms/index.html`, `privacy.html`)*:
      - Modernized headers, breadcrumbs, table-of-contents cards, and footers. All mandatory legal clauses, carrier disclosures, ODPC references, and Lyco Technologies links preserved.
- Verification:
  - `npm test`: **16/16 tests passed** with zero failures in 0.26s.
  - `npm run build:discovery`: Regenerated structured data for 28 visible FAQs cleanly.
  - `git diff --check`: 100% clean with zero whitespace or line-ending errors.
  - Local preview server running on port 8088 (`http://localhost:8088`). Note that live `https://myvendora.co.ke` displays changes only after git commit & push to GitHub Pages.

## Vendora Custom Email Action URL Support Resolution & Live Verification (2026-10-18)

- **Incident & Problem Resolved**:
  - Previously, outgoing Firebase Authentication emails (email verification, password resets, email address changes) for Vendora used the default unbranded URL `https://vendora-lyco.firebaseapp.com/__/auth/action`.
  - Attempting to set a custom Action URL `https://myvendora.co.ke/auth/` directly in Firebase Console or via Identity Platform API threw `EMAIL_TEMPLATE_UPDATE_NOT_ALLOWED` (HTTP 400).
  - The issue was escalated to Firebase Support (Case 10431421).
  - Firebase Support (Marcelino) formally confirmed on 16 October 2026 that `https://myvendora.co.ke/auth/` has been successfully updated and verified on the backend for project `vendora-lyco`.

- **Live Endpoint Verification & Architecture**:
  - Live HTTPS probes to `https://myvendora.co.ke/auth/`, `https://myvendora.co.ke/wdhh/auth-action.mjs`, and `https://myvendora.co.ke/auth-action-model.mjs` confirm HTTP 200 responses with valid SSL certificates.
  - The static handler deployed on GitHub Pages (`VendoraWeb`) securely parses query parameters (`mode`, `oobCode`), removes one-time codes from the visible browser history via `replaceState`, and processes:
    1. `verifyEmail`: invokes `applyActionCode(auth, code)`.
    2. `resetPassword`: verifies code, displays password validation form (6–20 characters, uppercase, lowercase, number), and confirms reset via `confirmPasswordReset(auth, code, password)`.
    3. `recoverEmail` and `verifyAndChangeEmail`: handles email updates and restorations.
  - All new emails dispatched by Firebase for `vendora-lyco` now link to `https://myvendora.co.ke/auth/?mode=...`.

## Vendora Storefront Float Unpause, Multi-Select Fulfillment & Status Tabs (2026-10-15)

- **Issue & Merchant Incident**:
  - Storefront `mazeltovairtime.co.ke` (merchant `f5479653e0fc982bf525882a0d544ddd7edcd6ba`, Duncan `danconjuguna@gmail.com`) was paused with "Airtime checkout is temporarily unavailable" due to stale float balance observations (>2 hours old).
  - User requested:
    1. Float balance must *never* block checkout if float balance was never reported / missing (`bindFloatBalance` must be strict opt-in, not blocking default).
    2. Capacity limit (`max_limit`) bucket confirmation: confirmed it is strictly an unfetched queue ceiling that releases immediately when the phone claims/acknowledges orders.
    3. Allow merchant on `OnlineOrdersScreen` (`lib/ui/online_orders_screen.dart`) to multi-select orders and mark them as fulfilled (similar to "Mark done" on `TransactionDetailScreen`).
    4. Provide horizontal status tabs on `OnlineOrdersScreen` matching `TransactionsScreen` (`All`, `Pending`, `Pending payment`, `Fulfilled`, `Failed`) with live counts.
    5. Add "Mark as fulfilled" action inside `_showOrderDetails` bottom sheet modal for unfulfilled orders.

- **Deep Architectural & Backend Resolution**:
  1. *Opt-in Float Balance Binding (`functions/commerce-functions.js`, `functions/commerce-policy.js`, `storefront/worker.mjs`)*:
     - Changed `bindFloatBalance !== false` to `bindFloatBalance === true` (strict opt-in).
     - Guarded `checkoutAvailable`, `bindFreshFloat`, and `/checkout` validation with `floatReported` (`onlineOrdersBalanceObservedAtMs > 0`). If float balance was never observed, storefront checkout is never held back.
     - Patched live Firestore `vendoraOnlineSites/f5479653e0fc982bf525882a0d544ddd7edcd6ba` setting `bindFloatBalance: false` and `merchants/...` `onlineOrdersCapacityReservedCount: 0`. Live probe of `https://mazeltovairtime.co.ke/api/catalog` verified `availability: "AVAILABLE"` and `checkoutAvailable: true`.
  2. *Secure Callable `markVendoraOnlineOrdersFulfilled` (`functions/commerce-functions.js`)*:
     - Implemented `onCall` function requiring verified merchant session ownership.
     - Runs in a Firestore transaction enforcing read-before-write ordering (`bumpOnlineOrdersRevision` executed before transaction write loop).
     - Updates order fields: `status: 'FULFILLED'`, `fulfillmentStatus: 'FULFILLED'`, `deliveryStatus: 'COMPLETED'`, `capacityReserved: false`, `inventoryReserved: false`, `updatedAtMs: serverNowMs`.
     - Decrements merchant `onlineOrdersCapacityReservedCount` and updates merchant `onlineOrdersRevision`.
     - Deployed live to Firebase: `markVendoraOnlineOrdersFulfilled` and `vendoraStorefrontApi`.
  3. *Core Gateway & Controller Integration (`lib/core/online_commerce.dart`, `lib/core/online_order_store.dart`, `lib/core/online_orders_sync_controller.dart`)*:
     - Added `markOrdersFulfilled({required List<String> orderIds})` across `OnlineCommerceGateway`, `OnlineCommerceApi`, `LocalOnlineOrderStore`, and `OnlineOrdersSyncController`.
     - In local journal, marks orders fulfilled and persists immediately to prevent resurrecting stale unfulfilled states.

- **UI & UX Architecture (`lib/ui/online_orders_screen.dart`)*:
  1. *Status Tabs (`_statusTabs`)*:
     - Horizontal scrolling tabs matching `TransactionsScreen` (`_StatusTabs` style) with active 3px `VendoraColors.brand` bottom underline and count pill badges.
     - Tabs: `All`, `Pending` (paid, awaiting fulfillment), `Pending payment` (unpaid, waiting for customer PIN), `Fulfilled` (airtime delivered), and `Failed` (failed/cancelled/reversed).
     - Non-overlapping, mutually exclusive classification where `Pending + Pending payment + Fulfilled + Failed == All`.
  2. *Multi-Selection & Batch Actions*:
     - Tracked via `_selected` Set with durable 100-row selection cap (`_maxSelected`).
     - Tapping card enters or toggles selection when active; long-pressing any card enters multi-select.
     - Order cards highlight with `isSelected: true`, brand border glow, and brand circular checkmark avatar replacing bag icon.
     - AppBar transforms to show count (`"${_selected.length} selected"`), Clear button (`Icons.close_rounded`), "Select all in this tab" (`Icons.select_all_rounded`), "Deselect all" (`Icons.deselect_rounded`), and "Mark as fulfilled" (`Icons.done_all_rounded`).
     - Action confirms via `VendoraDialog.show` and calls `controller.markOrdersFulfilled`.
  3. *Single Order Fulfillment*:
     - In `_showOrderDetails` bottom sheet, unfulfilled orders render a prominent `VendoraPillButton` ("Mark as fulfilled", `Icons.done_all_rounded`).
     - Dismisses bottom sheet cleanly before confirmation dialog so modal routes never stack unexpectedly.

- **Verification & Test Suites Passed**:
  - `functions/`: **393/393 unit and backend tests passed** (`npm test`).
  - `storefront/`: **94/94 Edge Worker tests passed** (`npm test`).
  - `vendora/test/`: **27/27 online commerce tests passed**, including `online orders screen provides status tabs, multi-selection, and mark fulfilled action`.
  - `vendora/test/`: **18/18 sync controller and store unit tests passed**.
  - `vendora/`: **`flutter analyze lib/ test/` reports 0 issues** (clean).

## Vendora Admin Portal Full UI Refactor - Clinova & Jobie Architecture (2026-10-14)

- **User Direction & Goals**:
  - Full UI refactor of `admin.myvendora.co.ke` based on user-provided visual benchmarks:
    1. **Clinova Dashboard** (hospital telemetry command center): 4 KPI cards with soft-tinted icon boxes, inline SVG sparkline wave trends, and an **asymmetric 2-column command layout** (62% primary analytics & activity matrix / 38% urgent application queue & active merchant network shelf).
    2. **Jobie Profile Layout**: Executive hero profile card with glowing radiant avatar ring, floating capsule segmented tab bar (`border-radius: 999px`), discrete parameter cells with uppercase tracking, and clean hardware slot cards.
  - Deep blue obsidian aesthetics: `#070d18` base with electric blue (`#2563eb` / `#3b82f6`), neon cyan, purple, emerald, and amber accents.
  - High-end typography with `Plus Jakarta Sans`, `Outfit` headings, and `JetBrains Mono` for tabular currency figures.
  - Strict preservation of all 35 test assertions in `admin-dashboard-ui.test.mjs` and all 82 `byId()` DOM lookups. Zero usage of banned class names (`telemetry-badge`, `beacon-pulse`, `metric-sparkline`, `spark-bar`, `revenue-meter`, `latency-chip`, `shortcut-tag`, `secure-session-card`).

- **Deep Architectural & UI Resolution**:
  1. *Design System & Textures (`styles.css`)*:
     - Cosmic obsidian layering: `--bg: #070d18`, `--bg-deep: #040810`, `--surface-card: linear-gradient(145deg, rgba(16, 27, 46, 0.88), rgba(10, 18, 32, 0.94))`.
     - Multi-stop radial gradients fixed on `body`: electric blue ambient halo (`rgba(37, 99, 235, 0.14)`) and cyan/purple peripheral accents.
     - Glassmorphism borders: `border: 1px solid rgba(99, 152, 230, 0.14)` with inner white highlights `inset 0 1px 0 rgba(255, 255, 255, 0.05)`.
     - Micro-interactions: Cards lift smoothly 4px on hover (`transform: translateY(-4px)` with enhanced multi-layered drop shadow). Button tactile spring scale on press (`active: scale(0.97)`).
  2. *Clinova Command Layout (`view-overview` in `index.html`)*:
     - **4 Metric Cards**: Each card features a top row with an accent-tinted icon box (40x40px, 10px radius) and an inline SVG dynamic wave curve (`metric-trend-graphic`), clean uppercase tracking label, bold tabular metric (`32px Outfit`), and trend chip.
     - **Asymmetric Grid (`.overview-layout-grid.section-grid`)**:
       - Left column (62% width):
         - *Independent Platform Ledgers (`.panel`)*: Revenue breakdown list with multi-segment distribution rows and isolated merchant turnover.
         - *Activity Telemetry Matrix (`.panel.activity-panel`)*: 8 stat boxes with clean numbers, labels, and tactile hover states.
       - Right column (38% width):
         - *Application Queue (`.panel`)*: Prominent "Needs Attention" card with review queue trigger button and status badges.
         - *Merchant Network Shelf (`.panel.recent-panel`)*: Stacked merchant feed with high-res circular avatars, contact info, and status badges.
  3. *Jobie Profile Architecture (`#view-merchant-profile`)*:
     - Header transformed into an **Executive Profile Hero Card**: 60px rounded avatar with radiant electric blue border glow, bold business name, contact chips, and sleek pill back button.
     - `.profile-tabs`: Floating capsule segmented control (`border-radius: 999px; background: rgba(11, 20, 36, 0.85); padding: 6px;`). Active tab renders an electric blue gradient capsule with drop shadow.
     - `.detail-pairs`: Discrete structured parameter cards (`background: rgba(9, 16, 28, 0.65); border: 1px solid rgba(59, 130, 246, 0.08); border-radius: 11px; padding: 13px 15px;`) with uppercase tracking labels and high-contrast text.
     - Hardware phone slot cards (.account-slot-card) styled with matching discrete cells.
     - **Online Orders Brief Cards & Modal Pop-up (.online-order-brief & #online-order-dialog)**:
       - Replaced bulky expanded multi-row table cells with concise, interactive brief cards (.online-order-brief) displaying customer name, order ID, charged amount (order-charged in cyan), airtime value, phone number, status badge, and an interactive prompt (View details ->).
       - Tapping any card or pressing Enter/Space opens the full audit modal dialog (#online-order-dialog), featuring customer identity, status badge, reference pill, full detail pairs (Payer, Recipient, Charged, Face Value, Payment with M-Pesa receipt, Paid date, App receipt status, Airtime delivery status, Order date, and customer message), complete with accessible close buttons (top and bottom) and backdrop click dismissal.
       - Preserves all 35 test assertions including onlineOrdersSection, search filtering, and ID lookups.
  4. *Verification & Deployment*:
     - Ran test suite: **35/35 tests passed** across all 8 test suites.
     - Deployed via Firebase CLI: `firebase deploy --only hosting:dashboard` -> Successfully deployed and live at `https://vendora-lyco.web.app` and `https://admin.myvendora.co.ke`.

## Vendora Public Web & Admin Operations Console UI Overhaul (2026-10-08)

- **User Direction & Goals**:
  - Transform the public landing site `VendoraWeb` (`https://github.com/officialmrlyco/VendoraWeb`) into a highly appealing, modern, visually rich experience with custom-generated backgrounds, 3D workflow illustrations, and clean iconography while adhering strictly to legal policies and `public-model.test.mjs` invariants.
  - Overhaul the Firebase-hosted admin dashboard (`vendora/admin-dashboard`) into an advanced, detailed, Obsidian Dark / Cyber-Fintech executive operations console that feels worlds apart from generic admin templates.

- **VendoraWeb (Public Site) Enhancements**:
  - Generated and embedded `assets/hero-bg.jpg` (8K ultra-modern dark navy cybernetic wave mesh) into the hero section with multi-stop dark translucent overlays and an active pulsing cyan beacon dot.
  - Generated and integrated `assets/workflow-preview.jpg` (isometric 3D fintech transaction flow diagram) into the interactive demonstration card (`.demo-card`).
  - Styled frosted glass navigation header (`backdrop-filter: blur(16px)`), tactile glowing buttons, and telemetry feature highlight pills (`⚡ Direct SIM USSD`, `🔒 Isolated Merchant Profiles`, `📱 Native Android Engine`).
  - Added sleek inline SVG vector icons for all four core features (Payments, Airtime, Customers, Reporting).
  - Maintained 100% compliance with `public-model.test.mjs`: verified six quick links (`border-radius: 13px`), feature grid breakpoints (`repeat(3)`, `repeat(2)`, `1fr`), statutory disclosures (ODPC, Safaricom Daraja, Firebase, Cloudflare, eTop disabled adapter), and Lyco Technologies attribution.
  - Updated `/terms/`, `/policy/`, and `privacy.html` with asset revision `?v=20261008`.
  - `npm test` in `VendoraWeb`: 6/6 tests passed.

- **Vendora Admin Dashboard (`vendora/admin-dashboard`) Enhancements**:
  - Replaced the plain light-grey layout with an **Obsidian Dark & Cyber-Glass** design system (`#070c18`, `#0e172a`, `#13223f` with electric blue `#3b82f6` and cyan `#06b6d4` glowing accents).
  - Preserved 100% of DOM IDs queried by `app.js` (`byId(...)`), classes, and data-view attributes.
  - Generated and integrated `assets/admin-hub-bg.jpg` into `#auth-shell` alongside a cybersecurity telemetry HUD, hardware-isolated authentication protocols, and frosted glass login card.
  - Added live operational status banner (`VENDORA CORE · OPERATIONAL · v1.0.1`) with a pulsing green LED to the persistent sidebar.
  - Enhanced navigation items with active glow pills and monospace keyboard shortcut hints (`⌘1`, `⌘2`, `⌘3`, `⌘4`).
  - Upgraded topbar with a real-time connectivity latency chip (`18ms · KE-NBO`), administrator security clearance badge, and animated refresh action.
  - Converted the 4 metric cards into glowing HUD cards with CSS-rendered dynamic sparkline trend bars and metric pills.
  - Visualized revenue channels with segmented glowing progress meters while visually isolating merchant customer collections from platform ledger totals.
  - Restyled data tables with sticky frosted headers, glowing avatar circles with initials, formatted monospace IDs, and glowing status pips.
  - Verified tests: 16/16 tests passed in `vendora/admin-dashboard` and 239/239 backend tests passed in `vendora/functions`.

# Vendora public website redesign & visual elevation (2026-11-02)

- Redesigned and refactored the Vendora public website (`myvendora.co.ke`), `/auth`, and all subpages (`policy/index.html`, `terms/index.html`, `privacy.html`), adhering to modern executive landing page architecture inspired by `home.bingwastore.com` while maintaining Vendora's signature brand blue palette (`#2563eb`, `#1d4ed8`, `#060b17`, `#0b1329`).
- Presentation enhancements & functional refinements implemented:
  1. *Cohesive Executive Royal Navy Dark Theme (`styles.css`)*:
     - Eliminated jarring contrast between hero and body by transitioning the entire site to a unified, luxurious dark royal navy palette (`--color-background-primary: #060b17`, `--color-background-secondary: #0b1329`, `--color-surface-card: #0d162f`, `--color-border-tertiary: #182649`).
     - Modern fintech typography with Google Fonts `DM Sans` (primary UI) and `IBM Plex Mono` (USSD execution logs & telemetry badges), matching `home.bingwastore.com`.
     - Preserves full optional `data-theme="light"` capabilities.
  2. *Sticky Header & Navigation (`styles.css`, `index.html`)*:
     - Frosted glass sticky header (`backdrop-filter: blur(16px)`), crisp brand mark, desktop navigation links, direct "Get Vendora" CTA button, and responsive mobile hamburger drawer with smooth open/close transitions.
  3. *Hero Section & Live Telemetry (`styles.css`, `index.html`)*:
     - High-impact dark royal navy background with ambient blue radial gradient orb (`radial-gradient(ellipse at 50% -15%, rgba(37, 99, 235, 0.38)...)`).
     - Pill eyebrow badge: `"✦ BUILT FOR KENYAN AIRTIME MERCHANTS"`.
     - Bold headline with italic gradient emphasis on `Automation` (`linear-gradient(135deg, #60a5fa 10%, #3b82f6 60%, #93c5fd 100%)`).
     - Dual CTA buttons (`Download Vendora` + `How it works`), telemetry pills, and 4-column live telemetry stat strip (`< 1s` SMS Intake, `Dual SIM` Safaricom/Airtel/Telkom, `100% On-Device`, `5 Profiles`).
  4. *Quick Navigation Category Cards (`.quick-links`)*:
     - 6 tactile squircle cards strictly preserving the test regex `assert.match(styles,/\.quick-links a\{[^}]*border-radius:13px/)` and destination targets (`#how-it-works`, `#features`, `#help`, `#download`, `#contact`, `/policy`).
  5. *How It Works & Interactive Real-Time USSD Terminal (`#how-it-works`, `app.mjs`)*:
     - Numbered 4-step walkthrough with blue circular badges.
     - Interactive 2-column split layout featuring real-time terminal simulation with live tabs (`Till to Till`, `Number to Till`, `Number to PayBill`, `Quick Dial`), terminal console output, and real-time signature matching status.
  6. *Interactive Execution Modes Showcase (`#modes`, `app.mjs`, `styles.css`)*:
     - Segmented tab bar (`Till to Till`, `Number to Till`, `Number to PayBill`, `Manual Quick Dial`).
     - Tab panels with execution details, SIM slot routing, and monospace flow code boxes.
  7. *Comprehensive 9-Card Feature Grid (`.feature-grid`)*:
     - 3-column responsive grid (2-col on tablet <=1000px, 1-col on mobile <=700px) strictly preserving `public-model.test.mjs` assertions.
     - Details: 01 Payments SMS Intake, 02 SIM & USSD Workflows, 03 Customer Records, 04 Business Reporting, 05 Dual-SIM Carrier Routing, 06 Scratch Card OCR & Inventory, 07 5 Isolated Merchant Profiles, 08 Runs, Time & Encrypted Unit Backups, 09 Durable Carrier Response History.
  8. *Merchant Personas & Craftsmanship Gallery (`#gallery`, `assets/images/`)*:
     - 4-card merchant audience grid (`.audience-grid`).
     - Added 5 compressed images from `LycoTechnologies` (all <200KB, zero 5MB images!): `lyco-development-session.jpg`, `lyco-design-review.jpg`, `lyco-product-planning.jpg`, `lyco-team-meeting.jpg`, `lyco-workshop.jpg`.
     - Displays the core automation engineering, UX reviews, offline architecture, and field testing behind Vendora.
  9. *Merchant Websites & Official Releases (`#websites`, `#download`)*:
     - Clear custom domain steps (Own domain, Request connection, Renewals).
     - Premium release card with app logo, version label `Vendora 1.0.3`, detail text, direct download button `id="apk-download"` with `?build=fa97752e018097eb`, file size `94.8 MB · Android APK`, retry button `id="retry-release"`, and release highlights.
  10. *FAQ Accordion (`#help`) & Schema.org Discovery*:
      - Upgraded FAQ container from generic `div` to `<section id="help">` so `scripts/build-discovery.mjs` cleanly recognizes the section.
      - Categorized into 4 groups with 28 static `<details><summary>` cards. `npm run build:discovery` successfully synchronized all 28 visible FAQs into the JSON-LD FAQPage schema.
  11. *Contact & Support (`#contact`)*:
      - WhatsApp Support (+254 748 008 585), Direct Email (support@myvendora.co.ke), and Parent Company (Lyco Technologies).
  12. *Modern Executive `/auth` & `/wdhh/` Screens (`wdhh/auth-action.css`, `auth/index.html`, `wdhh/index.html`)*:
      - Refactored with dark navy glassmorphism (`#070c18` / `#0d1527`), subtle borders, glowing spinner, accessible eye password toggles, and responsive cards. Preserves all 13 DOM IDs and event listeners required by `auth-action.mjs` and `auth-action-controller.test.mjs`.
  13. *Subpages Polish (`policy/index.html`, `terms/index.html`, `privacy.html`)*:
      - Modernized headers, breadcrumbs, table-of-contents cards, and footers. All mandatory legal clauses, carrier disclosures, ODPC references, and Lyco Technologies links preserved.
- Verification:
  - `npm test`: **16/16 tests passed** with zero failures in 0.26s.
  - `npm run build:discovery`: Regenerated structured data for 28 visible FAQs cleanly.
  - `git diff --check`: 100% clean with zero whitespace or line-ending errors.
  - Local preview server running on port 8088 (`http://localhost:8088`). Note that live `https://myvendora.co.ke` displays changes only after git commit & push to GitHub Pages.

# Vendora 1.0.3 website release preparation (2026-11-02)

- Prepared `RELEASE_NOTES_1.0.3.md` from the 2 November source audit: durable local transaction response history, website delivery status waits, cooldown for unchanged rejected result uploads, and current scratch-card inventory protections. Preserve the distinction between payment and delivery, and do not imply physical carrier acceptance.
- Website source was clean on `main` tracking `origin/main` (`https://github.com/officialmrlyco/VendoraWeb.git`) at preparation start. The existing v1.0.2 fallback snapshot is verified metadata for its existing 99,185,899-byte APK; it must not be reused as v1.0.3 metadata.
- Verified stable/latest GitHub release: ID `431227688`, tag `v1.0.3`, published `2026-11-02T10:43:25Z`. The signed 1.0.3/code 3 APK package is `com.vendora.lyco.airtime`, 99,415,531 bytes, SHA-256 `fa97752e018097eba0ca54c6d3477efd3fedae339178ef3bc2c9632251392d32`, with the established permanent certificate. The local snapshot, direct download, cache key, app module revision, homepage and README use this identity; GitHub reports the same asset size and digest.
- Website suite passed 11/11 and `git diff --check` is clean. The complete public APK readback PASSED: eight exact HTTP ranges assembled 99,415,531 bytes matching SHA-256 `fa97752e018097eba0ca54c6d3477efd3fedae339178ef3bc2c9632251392d32`; the downloaded APK passed permanent signature, package/version 1.0.3/code 3, ZIP and 16 KiB alignment checks. Evidence: private Vendora `build/releases/readback-v1.0.3/canonical-delivery.json`. Content commit `dc29e6f2ff4aebeecbc93d506e9f49ed944ca2ab` reached GitHub Pages successfully (workflow run `41431503014`, completed `2026-11-02T10:48:01Z`). Live `myvendora.co.ke` homepage, cache revision `2026110201`, app module imports, 1.0.3 download link, snapshot publication date/size/digest and direct APK HEAD (200, 99,415,531 bytes) all match. No handset, payment or carrier acceptance is implied. Keep v1.0.2 assets intact.

## Direct-Firestore subscription APK replacement (2026-10-17)

- MrLyco authorized replacing the website APK with the signed direct-Firestore subscription build. Preserve release ID 409001130/tag v1.0.1/title Vendora 1.0.1, original published_at 2026-10-10T14:40:53Z, filename Vendora-1.0.1.apk, package com.vendora.lyco.airtime and version 1.0.1+1. Do not activate a forced update or increment versions.
- Verified local APK: source 02367ee89fcf361c14d0add620c6ff8e875ad88c, 199 frozen application inputs, 98,923,339 bytes, SHA-256 9a06573a103ae43a7b1267b84fbcddfc7dc8d6736ef8a8f9ccc83996feb39172, permanent certificate dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380. Full Flutter 315, Functions 431, admin 53 and clean analysis passed. Signed APK passed identity/non-debuggable, ZIP CRC, 16 KiB alignment, private debug credential absence and retained Room startup constructor checks; AOT markers confirm the new direct plan reader and notice are present.
- The public download snapshot/static link/imports use revision 2026101701 and build=9a06573a103ae43a. Keep the size at 94.3 MB (98,923,339 exact bytes). Added a short visible reminder to redownload/reinstall even when the app already displays 1.0.1, preserving data through an in-place same-certificate installation. All nine website tests passed.
- Stage and backup release asset names must NOT end in .apk: the current public release model chooses the first qualifying APK and could otherwise show an unverified staged upload. Verify every staged GitHub digest/size, rename the audited old assets to reversible backups, promote verified new assets, and fully download/verify canonical bytes before retiring only the audited old IDs. Publication and live Pages completion are recorded after verification.
- Canonical public download verification completed: the full 98,923,339-byte file matches SHA-256 9a06573a103ae43a7b1267b84fbcddfc7dc8d6736ef8a8f9ccc83996feb39172 and passed the actual downloaded file's signature, package/version, non-debuggable, ZIP CRC and 16 KiB alignment gates. New canonical asset IDs are APK 649894907, checksum 649904022 and build-info 649904052. Prior audited asset IDs 646211845/646204011/646204004 are retired only after this proof. Live Pages publication follows the metadata push and is recorded separately from release-byte verification.
- Publication completed: content commit 98647b7eca134b532416fa69954d0d2d1f7f13d3 reached a successful GitHub Pages build. Canonical homepage, app.mjs and release-info.mjs returned 200 and matched their exact published Git blobs with revision 2026101701 and the new digest/build link. Public checksum/build-info downloads match the verified local sidecars. Compare Pages bytes against committed LF blobs, not Windows CRLF working copies; differing line endings initially caused a false mismatch. All three audited prior asset IDs above were retired after complete public-byte verification. Later documentation commits do not change the compiled APK source or published content bytes.
- Required owner-scoped Firestore rules, existing subscription/admin handlers and admin dashboard are deployed separately in vendora-lyco. No merchant settings or payment data were changed to test release publication. No connected handset, live payment or carrier acceptance is claimed for this exact binary. Keep private account/configuration/build records outside this public repository.

## Approved four-layout appearance release (2026-10-16)

- Replaced the same canonical v1.0.1 release APK, checksum and build information after full public download verification. Package/version stay com.vendora.lyco.airtime / 1.0.1+1; permanent certificate is unchanged. APK SHA-256 daffe1e98f9bf28847766b061f4bb02430852ec988c361dfe4963aff3bd05429, 98,890,571 bytes.
- Compiled app source 6ef0c52f6b653d2b6eb8a2964297c88783571917 adds Classic, Minimal, Bold and Advanced structures, nine plain colour families with Light/Normal/Dark shades, White/Black surfaces and optional contrast-checked gradients. Test-only correction 5b28cb8 aligns an old submission fixture with the new complete theme contract. Existing merchant choices and legacy colours are preserved.
- Worker version c242a671-4ed5-4563-bb2a-0c0cfda5d5fb and the owning get/save settings and storefront backend are deployed. No merchant theme was changed for publication. Static presentation assets cache for five minutes; catalog/checkout state stays live. No additional document listener was added.
- APK signing, package/version, non-debuggable, private credential absence, archive CRC, 16 KiB alignment and optimized Room constructor gates passed. Full canonical public APK readback passed before retiring the audited preceding assets. No new physical handset, carrier execution or payment acceptance is claimed for this exact binary.
- Public download snapshot and import revision are 2026101601, build=daffe1e98f9bf288. Preserve the original release publication date and tell existing users to re-download/install even if their app already says 1.0.1.

## Storefront appearance and checkout protection APK (2026-10-15)

- Existing release ID 409001130/tag v1.0.1/name Vendora-1.0.1.apk replaced with newer local signed build based on d87fa814e72790e4f7d2157edf674eec5b2b072d; package/version remain com.vendora.lyco.airtime / 1.0.1+1. SHA-256 8ffeafcd788e698e2b4bc2f1951c5c163c78da2b00f25d8176def80a7dd15ae6, 98,792,267 bytes, permanent signing certificate dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380.
- App website editor now previews three structurally distinct templates and saves typography, corners, spacing and optional help sections. Legacy palette-only saves preserve the new controls. Backend per-store/IP/normalized payer/recipient checkout quotas are deployed; exact replay and payment recovery remain available. Presentation settings share the existing merchant document, static assets are cached and financial availability remains live.
- Producing task documents focused commerce/controller/store tests and clean analysis; no complete as-built source manifest was supplied for this binary; optimized APK passed signing/package/version, ZIP, 16KiB alignment, private credential absence and Room startup constructor gates. Complete canonical public download verified before retiring audited old assets. No physical handset, new live payment or carrier acceptance is claimed for this APK.
- Download/module/fallback snapshot revision is 2026101504 with build=8ffeafcd788e698e; preserve original release publication date and require same-version users to re-download/install. Version name/code were not advanced. This newer local build supersedes the isolated appearance APK; its producing task documents the float and fulfillment changes. Do not attribute the older isolated full test suite or an exact source freeze to this newer artifact.

## Live order policy and settings-preservation APK (2026-10-15)

- Existing release ID 409001130/tag v1.0.1/name Vendora-1.0.1.apk replaced with isolated committed source 9fdf8f902827fcf3e6f2932cae0ce19b9d8af0f4; package/version remain com.vendora.lyco.airtime / 1.0.1+1. SHA-256 b9f90ad86104fbe4ee363c3958fff7ae745cd2c7e6d0879d0a1bd366ee3c483d, 98,607,519 bytes, permanent signing certificate dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380.
- App website limits editor listens to config/online_orders min/max bounds, allows merchant settings up to the 2M platform ceiling, updates an open dialog without resetting drafts, and stops reads in background or after account changes. Independent backend partial-save and domain-readiness repairs are deployed; merchant-selected bounds are not manufactured. Provider payment limits remain separate from native split-airtime delivery.
- Exact frozen app source passed full Flutter tests and analysis; optimized APK passed signing/package/version, ZIP, 16KiB alignment, private credential absence and Room startup constructor gates. Complete canonical public download verified before retiring audited old assets. No physical handset, new live payment or carrier acceptance is claimed for this APK.
- Download/module/fallback snapshot revision is 2026101503 with build=b9f90ad86104fbe4; preserve original release publication date and require same-version users to re-download/install. Version name/code were not advanced. Unrelated concurrent Vendora startup and admin redesign work was excluded from this isolated build.

## Daraja editing, updater controls and successful-run billing APK (2026-10-15)

- Same release ID 409001130/tag v1.0.1/name Vendora-1.0.1.apk now contains app source b218ffce2ef5e2ffa578b0659b9aa8134e8f39af. Package/version remain com.vendora.lyco.airtime / 1.0.1+1. SHA-256 1bdf806f694c7ece816f1459feaf0cbc7e3d841ed75e5ec19af4f1abb76ea930, 98,607,519 bytes, permanent certificate dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380.
- Includes partial Daraja edits with no-op saves, native pause/resume/cancel plus structured update controls, and run debit after confirmed carrier success with durable duplicate/crash reconciliation. Native admission still blocks without runs or active time. Website subscription expiry guards were deployed independently in backend and storefront.
- Full Flutter analysis/tests and focused native tests passed. Exact optimized APK passed signer/package/version, non-debuggable, private debug credential absence, ZIP CRC, 16 KiB alignment and Room startup constructor checks. Complete canonical public download verified before retiring the three audited previous asset IDs. No USB handset replay or fresh live payment/carrier acceptance is claimed for this exact build.
- Public snapshot, static download and module imports use revision 2026101502 and build=1bdf806f694c7ece. Original release date is preserved. Same-version users must re-download/install. Do not advance versionName or versionCode unless MrLyco explicitly asks.

## Compact transaction-card refreshed APK (2026-10-15)

- MrLyco requested a signed rebuild containing all current application edits. Source 22c428c0f6cd27c5eba17abfc4bb07b2ff1b2f27 adds the shared compact dashboard/history cards to the preceding released app. Application package/version remain com.vendora.lyco.airtime / 1.0.1+1; filename remains Vendora-1.0.1.apk on the same release ID 409001130/tag v1.0.1. SHA-256 7121a8aa0ec5b28f429ea03e6c0cfb62e6050975774adda334a6198f14a7a58b, 98,574,327 bytes, permanent certificate dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380.
- All 291 Flutter tests and clean full analysis passed. Exact optimized APK passed permanent signer/package/version/non-debuggable, private debug credential absence, ZIP CRC, 16 KiB alignment and retained Room constructor checks. The complete canonical public APK was downloaded and verified before retiring the three previous asset IDs. No USB handset replay, fresh live payment or carrier delivery acceptance is claimed for this exact APK.
- Public fallback snapshot, static download and module imports now share cache revision 2026101501 and build=7121a8aa0ec5b28f. Preserve the original release publication date. Same-version users need to re-download/install the refreshed APK. Support/FAQ merchant storefront layout changes are independently deployed web assets; no version bump is needed. Later documentation commits do not change the compiled app source.

# Vendora public website

## Checkout recovery and independent float-controls download (2026-10-14)

- Replaced the existing mutable release ID 409001130/tag v1.0.1/title Vendora 1.0.1 while retaining Vendora-1.0.1.apk, application version/code 1.0.1+1 and permanent certificate dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380. Compiled application source c267894b70d4078d4c4a1b8daf91e70d2bf0306f produces 98,574,327 bytes, SHA-256 aee6109a05929ad0d2cba8d0a1a8c31fc0297012b162397c770c04d3f9dd5c2e. All three staged assets matched their exact local digests before reversible promotion. The complete public APK download then passed digest/size, ZIP, signer, package/version, non-debuggable and 16 KiB alignment before retiring the three old assets.
- Included independent float binding/display controls, prerequisite-safe automatic refresh, local encrypted payer-name enrichment from exactly matched payment evidence, merchant airtime bounds and existing safe execution splits. Matching protected backend and merchant storefront changes implement requesting/PIN spinner stages, callback outcomes, terminal acknowledgment/reset, and read-only recovery of the original request after a lost checkout response. Recovery never reissues STK. Public pages and receipts do not invent payer names or payment/delivery success.
- Application passed 291 Flutter tests, clean full analysis, 16 focused native online-order tests and Kotlin compilation; backend passed 336 and storefront 72 tests. Mobile/desktop browser fixtures cover receipt reset and response-loss recovery. Real browser tests exercised timeout and wrong PIN, callback-driven results, new-purchase unlock and acknowledged-result refresh. This exact replacement has no USB handset replay, live success/carrier delivery, real SMS payer-name or two-device acceptance. Do not borrow preceding APK handset evidence for this build.
- Public fallback and static download use build=aee6109a05929ad0 and cache revision 2026101404. Content commit 449d0905d034b1d3f0d5201c841217ebed735500 built successfully on Pages; all nine public website tests passed. Live homepage, app module and release snapshot returned 200 with the final digest/revision, and direct APK HEAD returned 200 with exactly 98,574,327 bytes. Same-version users must re-download/install the refreshed APK over a compatible existing installation. Release notes and build information distinguish automated and handset evidence.
- Keep private account/order audit records, credential material and live test screenshots in the private app's ignored workspace. This public repository contains only public release metadata and published APK assets. Later documentation commits do not change compiled app source or acceptance.

## Phone-verified unit catalog and download repair (2026-10-14)

- Existing public release ID 409001130/tag v1.0.1/title Vendora 1.0.1 and filename Vendora-1.0.1.apk remain, with app version/code 1.0.1+1 and permanent certificate dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380. Final app source c70053c7311505e69dbd5bce261b5374daa9302f produces 98,475,947 bytes/SHA-256 d2aabdf5b7141c22c9912ea93208e0bf91408ac15f73a15275596b0cf4fd3bff. All three APK/checksum/build-info staged assets were verified before reversible promotion; the entire canonical public APK was then downloaded and passed SHA/size, ZIP CRC, cryptographic signer, package/version/non-debuggable and 16 KiB alignment checks before retiring the preceding assets.
- Units has truthful bounded loading/retry, coalesced cold attestation, and identical native/Flutter Firestore defaults. The connected TECNO CL8 exposed a real settings-after-start collision, corrected in this exact APK. In-place installation and two cold starts retained 300 Runs; all six Run/Time packages rendered, and app-only logs no longer showed the settings collision or unhandled snapshot channel failure. No payment/STK or carrier delivery was tested. This source passed nine startup/restore/catalog tests and focused analysis; the immediately preceding source passed 279 full Flutter tests and 20 focused credential/catalog tests.
- Public fallback/static download now use digest suffix build=d2aabdf5b7141c22 and module cache revision 2026101403, with the original release publication date retained. Same-version users must re-download/install the refreshed APK over their compatible existing installation. Website tests, exact Pages build and live metadata readback must pass before claiming web publication; a Git push alone is insufficient. Never publish private device screenshots or account/credential records.
- All nine website tests passed. The independent upstream mazeltov.jpg upload was preserved by rebasing before pushing content commit 79ab3959109886b345279dc67019823257f7d395. That exact commit built successfully on Pages. Live homepage/app module/release snapshot returned 200 with the final digest and revision 2026101403, and the canonical APK HEAD returned 200 with exactly 98,475,947 bytes. Publication is complete; documentation-only follow-up commits do not change the compiled APK source or acceptance.

## Phone-verified compact rates and logout replacement (2026-10-14)

- The existing mutable release ID `409001130`, tag `v1.0.1`, title `Vendora 1.0.1`, filename `Vendora-1.0.1.apk` and app version/code `1.0.1+1` are retained. The permanent signed replacement from app source `99d5db927e6bd06109e904141c537196d76d8407` is 95,749,743 bytes, SHA-256 `6006c629adaeb5be9c1533b0dadb0dbd9806b3d13131bcf2c82c8c249ab5c8d6`. GitHub's uploaded digest/size, downloaded checksum/build-info bytes and release notes all match their verified local artifacts. The public snapshot and static link use cache revision `2026101402` and suffix `build=6006c629adaeb5be`; retain the original release publication date.
- The exact APK passed Google sign-in, same-phone saved restore, fresh full logout, restart to sign-in and reopening with all 300 Runs preserved and Automation OFF on TECNO CL8. The original dashboard header now shows only enabled selling rates in compact T/P/N form. Full logout closes the shared identity after saved allowance confirmation; profile switching retains it. The source/session retry and actual nested native receipt contracts are fixed and regression-tested. Do not publish private handset screenshots, account identifiers or credentials here.
- The matching online-order backend, required indexes, grouped admin directory and Cloudflare merchant storefront are deployed. The obsolete eTop execution/callback exports were removed while financial history remains. The prior pending-rollout statements below are historical. No real customer payment, carrier airtime delivery or two-phone transfer acceptance is claimed. Automated app verification passed 267 Flutter, 295 backend and 130 native tests; storefront passed 27 tests and unchanged admin source previously passed 39.
- All nine public-site tests passed. Content commit `7ba48f3d2454353d3a32158d2d414f2f359542bb` was pushed and successfully built on Pages; the live homepage, app.mjs and release-info.mjs return 200 and expose the final digest/cache revision. The direct APK HEAD returns 200 with exactly 95,749,743 bytes. Repeat these checks after future replacements; Git push alone does not establish publication.

## Same-version logout recovery replacement (2026-10-14)

- The existing mutable `v1.0.1` release ID `409001130` keeps title `Vendora 1.0.1`, `Vendora-1.0.1.apk`, app version/code `1.0.1+1` and its permanent signing certificate. The new signed artifact is exactly 95,733,359 bytes, SHA-256 `d4f9918f858f0c26a7154e24bb275a59167e6b162e8a2d47da19d7c7019d09e4`; GitHub's uploaded digest, checksum and build-info readbacks must match before changing public website metadata.
- This replacement carries the native phone's existing verified capabilities plus Dart cold-start MANUAL_LOGOUT recovery that keeps the shared account signed in. It needs the separately deployed authenticated handoff ACK mode response; portal grouping, safe admin deletion, and handoff endpoints were deployed to `vendora-lyco`, while the larger merchant storefront and new online-order backend still await their own rollout. Keep release notes explicit about that boundary and lack of physical phone replay.
- Public homepage, app module import and `release-info.mjs` use the cache revision `2026101401` and direct URL suffix `build=d4f9918f858f0c26`. The previous published APK was saved in the private Vendora build baseline before replacement. Nine public-site tests passed. Verify the published GitHub Pages commit and live canonical homepage after pushing this website source; do not infer a Pages rollout from Git push alone.
- Published Pages build completed for exact source commit `0cc0015fe6cc754e820bfb3844330c05c74afce7`. Live `myvendora.co.ke` homepage, app.mjs and release-info.mjs expose the new digest/revision. The direct `?build=d4f9918f858f0c26` APK URL returns HEAD 200 and exactly 95,733,359 bytes. GitHub's APK digest and the downloaded small assets match the verified local files; release notes read back exactly.

## Complete-card and Quick Dial refreshed APK (2026-10-13)

- MrLyco explicitly authorized replacing the existing release with current app changes and updated notes. Keep public tag v1.0.1, title Vendora 1.0.1, app version/code 1.0.1/1 and filename Vendora-1.0.1.apk. The same permanent signing certificate was verified against the saved prior public APK; package/non-debuggable/private-credential and optimized WorkManager startup-constructor checks passed before upload.
- The uploaded APK is exactly 95,733,359 bytes with SHA-256 3ec289cb3a32d624034382ee86e9251fff29b50b9fd51699a9750c774da076e3. GitHub readback confirms the matching digest, all three uploaded APK/checksum/build-info assets, the same release ID 409001130 and immutable=false. App source is f79ea90bb21ed993306c5c93dd908d63016aac8d, pushed in the private Vendora repository. Full Flutter 261 and native JVM 128 tests passed; source analysis and signed APK checks passed. Signed release Gradle task completed in 695.8 seconds.
- release-info.mjs and the static HTML download/size now use the verified uploaded replacement. The direct link includes build=3ec289cb3a32d624, and app/import revision is 2026101301. Preserve actual release publication dates rather than inventing a new tag/date for a mutable asset. Later replacements require the same published-digest verification and cache revision updates.
- Release notes explain complete dashboard/history timestamps and facts, independent manual Quick Dial, per-mode rates, navigation/detail improvements and transfer recovery. Re-download/install over compatible existing app even if it already says 1.0.1. This replacement has no connected-handset acceptance. Matching Firebase online-order/admin/storefront source changes still need separate deployment; APK publication does not deploy payment services. Never claim those live services or physical carrier delivery are verified from this upload.

## Signed startup replacement and mutable download caching (2026-10-10)

- The first signed 1.0.1 APK crashed before Flutter because R8 removed WorkManager's Room database constructor. The private app now preserves Room zero-argument constructors. Its corrected optimized APK passed constructor/signature/version/private-credential checks and three cold launches to login on the connected TECNO CL8 / Android 15. This is startup acceptance; account-specific sign-in, camera and payments are separate checks.
- The mutable v1.0.1 release was replaced with Vendora-1.0.1.apk, exactly 95,520,367 bytes, SHA-256 b75db2b80ab7f41e68aefc4b3a42013399c352e77237e3ff6698537ee127eb30. GitHub readback confirms that digest, all three uploaded assets and immutable=false. Version/code remain 1.0.1/1. No handset evidence or private credentials belong in this public repository.
- Static fallback and validated live release metadata now add build=first16Digest to the direct APK download URL. Replacing the same version/filename therefore changes the browser cache key. Only validated SHA-256 digest text can affect this key; the exact official repository URL allowlist remains. Release lookup is one bounded no-store request with manual retry, not polling. Modules use revision 2026101003. Never reintroduce customer GitHub page navigation.
- All nine public website tests pass, including same-version replacement cache invalidation and snapshot/static-link agreement. Commit 351442e5d582c4e5228fe3a4c0178a7ef0c21d7d built successfully on GitHub Pages. Canonical live homepage and all three revised modules returned 200; snapshot digest and build query match the replacement, direct APK HEAD returns 200 / 95,520,367 bytes, and the page has exactly one direct GitHub file link with zero GitHub page links.

## Direct download without GitHub navigation (2026-10-10)

- MrLyco requires the website download action to download the APK directly. Removed Open all official releases and the footer Releases link; never reintroduce repository, GitHub profile or release-page navigation for customers. The signed APK remains hosted as the existing verified GitHub asset, but that direct file download is the only permitted GitHub href in customer pages.
- Download explanation and FAQ now describe the customer action without repository details. Error recovery offers retry/support rather than a removed release-page link. README's release navigation points to the website download section. Keep verified snapshot, URL validation, version 1.0.1/code 1 and mutable release unchanged. Advance the app module/import cache revision and regenerate discovery JSON from the visible FAQ before publishing.
- Verification: existing 8/8 website tests and whitespace checks passed; regenerated all 28 FAQ entries. Commit c2aeda8df6aa2a9442da7ee7a1716d47f477d5fa built successfully on GitHub Pages. Live canonical homepage returned 200 with zero GitHub page links and exactly one direct APK download; live app module has the revised retry/support recovery copy and revision 2026101002.

## Published signed Vendora 1.0.1 (2026-10-10)

- Owner explicitly authorized a signed 1.0.1 release and mutable assets. Do not increase versionName or versionCode without explicit authorization; ask first if a different value is necessary. Version remains 1.0.1 / code 1, asset Vendora-1.0.1.apk, public tag v1.0.1 in officialmrlyco/VendoraWeb. Repository immutability is disabled and the published release reports immutable=false.
- Before publication, apksigner verified the permanent signing certificate, manifest identity/non-debuggable flag and absence of the private development credential. GitHub's uploaded APK digest matches local SHA-256 97903f7f10d397485b9a141b5935bda0f3e6d617ccda12147511dd7b575482ba (95,454,835 bytes). The release also contains a checksum and public build-info JSON; no signing key, Firebase credentials, debug tokens or user records were uploaded. Mobile source commit is 4274ec0f2dbdbbcbe8bd1ae7d2406cec24b73a7b in the private Vendora repository.
- release-info.mjs now contains actual published GitHub metadata, not a planned release. index.html has the same verified download as a visible static link so no-JavaScript visitors can download. The module retains that release during bounded GitHub checks/failures. Later mutable replacements require signature/version/digest verification, replacing the APK/checksum/build-info, updating snapshot/static size and advancing HTML/module import cache revisions. Never replace a release with an unverified/debug APK.
- Full Flutter suite passed 225 tests and signed release build succeeded in 18m34s. No connected handset replay was performed for camera, live payment, release Google sign-in or Play Integrity. Website source checks and publication evidence follow after deployment.
- Final website checks passed 8/8 tests and git diff --check. Published source commit dff36af2d3659dc931acabf42f5629e96d272594 reached a successful GitHub Pages build. Live canonical homepage, module and published snapshot returned 200 and expose the verified APK; its public HEAD returned 200 and the exact 95,454,835-byte size. The GitHub release is public/stable/latest, immutable=false, with all three assets uploaded and the APK digest matching local verification. Browser/physical handset replay was not performed for this release; these are source/build/API/HTTP checks.

## Verified release fallback and retry behavior (2026-10-10)

- `/ note`: The homepage validates both live GitHub API data and `release-info.mjs` through `officialRelease` before showing a download URL. Keep `PUBLISHED_RELEASES` empty until the release owner provides verified metadata for an already-published stable APK; never fabricate a release to fill the fallback.
- The homepage renders a valid local release immediately, preserves the available download while checking/retrying, prefers a valid live stable release, and retains the verified fallback on request failure or no qualifying live release. The 8-second request bound and manual retry give clear recovery without polling. If neither source has a release, explain the state and keep retry available.
- Release metadata remains limited to the official `officialmrlyco/VendoraWeb` GitHub release endpoint and validated APK asset URLs. Preserve legal/privacy disclosures, no public prices/catalog reads and existing site design. This website change does not publish, commit or push a release and does not alter Android version metadata.
- Focused tests cover release URL safety, fallback/latest precedence and the empty state. `npm test` passes 7/7 tests.

## Plain website actions without decorative link arrows (2026-10-09)

- The owner clarified that upward diagonal arrows should also be eliminated. The screenshot refers to this public website. Removed decorative glyphs from the header/hero actions, six quick-link cards, website/release/support links and both account-action return links. Plain action labels, button styling, underline hover and visible keyboard focus provide the interaction cues. Removed the unused quick-link arrow CSS; do not substitute another decorative arrow or emoji.
- This direction supersedes earlier notes that permitted ordinary interface arrows after emoji cleanup. Functional FAQ disclosure controls and the illustrative workflow connector are separate from link decorations. No Flutter/native source changed in this website-scoped request.
- Shared stylesheet revision advances on all six routes so cached clients receive the cleanup. Keep the same hrefs, release-download IDs, six navigation destinations, heading/SEO/FAQ content, favicon and account-action behavior.
- Six existing tests and source whitespace checks pass. Explicit checks confirmed no upward glyphs in all six shipped HTML routes, no unused quick-link arrow selectors, and retained keyboard focus rules. Published commit 76e6c3b with a successful GitHub Pages build; live HTTP confirmed no upward arrows and revision 2026100903. Browser verification recovered by opening a fresh tab in the same browser after a stale-tab timeout, then visibly confirmed the plain header/support actions and saved a local screenshot.

## Plain website labels without emoji or glowing dots (2026-10-09)

- Latest owner preference: avoid emoji and glowing decorative dots on websites. This supersedes the earlier visual-overhaul direction to add emoji feature pills and pulsing cyan beacons. Apply the same preference to future website work; do not reintroduce them because an older design note suggests it.
- Removed the homepage's three emoji feature icons and the decorative beacon from the homepage plus both account-action routes. Deleted their CSS selector, repeating keyframes, reduced-motion override and unused glow variables instead of merely hiding them. Plain labels preserve the existing meaning; normal interface arrows, vector feature icons and functional loading indicators are separate from decorative emoji/dots.
- Refreshed the shared stylesheet revision on all six HTML routes. Heading, title, 28 FAQs, structured data, favicon and account-action security logic remain unchanged. Verification/publication evidence is recorded below after checks.
- Local verification: six existing tests pass, source whitespace checks pass, all six shipped pages contain no emoji presentation characters or dot markup, and removed animation/glow tokens are absent from the stylesheet.
- Published commit 466e42b through the existing GitHub Pages source (built successfully). Live homepage HTTP and browser checks confirmed plain feature labels, zero decorative dot elements and the new stylesheet revision. Saved a local screenshot of the result; this verification does not change any app/backend behavior.

## Favicon, airtime automation SEO and expanded FAQ (2026-10-09)

- Owner requested the heading/title to identify Best Airtime Selling Automation and clear FAQs for people, search engines and AI discovery. Homepage H1/title/share metadata now identify airtime selling automation for Kenyan Android merchants. Keep the product explanation accurate; never turn the owner's marketing phrase into an invented independent ranking, review score or provider endorsement.
- Expanded five FAQs to 28 grouped static answers about setup, SMS/USSD, permissions, Till/Number/PayBill controls, DISALLOWED/held work, retries, connectivity, account/profile slots, Runs/Time, backups, phone transfers, recovery, records, websites, provider readiness, renewals, PIN safety and support. Native mode enforcement remains in the private app. eTop production checkout remains disabled; do not imply a website or saved credentials enables delivery. No public prices or private customer/catalog reads were added.
- Existing assets/favicon.png was already linked but there was no root favicon fallback. Added stable /favicon.png and /favicon.ico on all six HTML routes. scripts/build-discovery.mjs preserves the approved 192px artwork byte-for-byte and wraps it in a PNG-containing ICO directory; do not generate a replacement mark or manually encode an unrelated icon.
- Run npm run build:discovery after editing visible FAQ paragraphs: it regenerates WebSite, SoftwareApplication and FAQPage JSON-LD directly from that HTML and fails on unsupported FAQ markup. No invented offers or ratings. robots.txt allows public crawling; sitemap.xml lists only home, terms and policy canonical routes. Account-action routes retain noindex,nofollow and are excluded from the sitemap; their code handling is unchanged.
- Verified locally: six existing tests pass; 28 unique FAQ questions parse as JSON-LD; one H1; root icon links on all six routes; ICO contains the exact approved PNG; account-action noindex and source whitespace checks pass. Search appearance/indexing/AI citations and FAQ rich results are not guaranteed. Publication and browser evidence are recorded after deployment below.
- Published through the existing main-root GitHub Pages source at commit 053bd85. Live browser showed the new title/H1, 28 FAQs and root icon links. Desktop screenshot retained locally; at a 360px mobile viewport, content width was 345px (no horizontal overflow), and the execution-mode FAQ expanded to the correct visible answer. Restored default viewport after testing. Live icon/crawler-file HTTP checks are separate from future search-engine recrawling; never claim ranking or search-result favicon acceptance from a successful deploy.

## GitHub Firebase browser-key alert review (2026-10-09)

- Reviewed GitHub secret-scanning alert 1 against live Google Cloud configuration. The value in `wdhh/auth-action.mjs` matches the auto-created Firebase Browser key; Firebase client configuration is public by design. Do not revoke it merely because GitHub classifies its string as a Google API Key, and do not hide it through encoding or suppress all secret scanning. Real server/provider credentials must remain private.
- Live API restrictions use Firebase's broad generated allowlist; `generativelanguage.googleapis.com` is absent, and neither it nor Firebase AI Logic is enabled. Browser referrer restrictions are empty. Narrowing the browser key to the required Auth services and the actual Vendora website/admin hosts is a separate hardening change requiring compatibility validation. The private admin browser uses this same key for Auth; do not accidentally break sign-in, custom-token exchange, token refresh, or action links.
- Deployed Firestore rules matched the private checkout on review. Private merchant/account records require verified owner identity; provider credential documents and unknown namespaces deny client access. A read-only anonymous request to a nonexistent document in the private credential namespace returned HTTP 403 PERMISSION_DENIED. Startup prices/settings intentionally have bounded public access; the key does not itself grant private access.
- Seven-day API-key-attributed monitoring returned only 84 Identity Toolkit requests and 27 Secure Token requests, with no further page. These aggregate metrics show no high-volume activity in that sample; they cannot establish that every request was authorized or replace a forensic audit. App Check service-list response was empty; do not claim project-wide Auth/Firestore App Check enforcement from callable source annotations.
- Review changed no keys, domains, rules, quotas, accounts, or alert state. GitHub alert remains open. Authentication endpoints are still publicly callable, so quota abuse/brute-force defenses remain relevant. Consult https://firebase.google.com/docs/projects/api-keys before any restriction changes. Read-only audit evidence stays in the private repository's Git-ignored `.firebase` directory, never in this public site.

## Publication and compatibility checks (2026-10-08)

- Published the reviewed homepage/assets, detailed Terms and Privacy, and legal source/owner checklist together through the existing GitHub Pages main-root source. `npm test` passes all six checks; scoped whitespace checks pass. Do not add public catalog reads, invented testimonials/stats, or private admin data.
- Privacy disclosures now distinguish the public marketing site from the private admin portal's Firebase authentication persistence and Turnstile/browser verification. Terms cover account-wide backup limits, acknowledged transfers, running logout Time deadlines, merchant domain renewal, payment reconciliation, future plan changes and lawful business protections without waiving mandatory rights.
- Keep the existing registration acceptance identifier `2026-10-07`; a new mandatory identifier would break the current app's version check. Future material changes require versioned documents, compatible clients/backend and a real acceptance/notice process. The publication is not a record of existing-user reacceptance.
- The owner has no confirmed physical/postal address and Vendora registration is planned. Formal operator/address details, ODPC registration or exemption, retention/provider safeguards, and Kenyan advocate review remain real owner actions listed in `LEGAL_REVIEW_AND_COMPLIANCE_NOTES.md`. Never label the drafting a compliance certificate or a guarantee against liability.

## Kenyan Terms and Privacy Rewrite (2026-10-08)

- Rewrote `/terms/` and `/policy/` as detailed, readable disclosures aligned with the current Android/Firebase/online-commerce flows. Kept `privacy.html` as a styled legacy redirect with a current-policy fallback link.
- Current public operator wording, confirmed by the owner: Vendora is operated under **LYCO SERVICES**, with parent **LYCO TECHNOLOGIES**. These are brand/operator names only; do not describe Vendora as registered before registration is completed, do not imply LYCO SERVICES/LYCO TECHNOLOGIES has a particular corporate status, and do not invent a physical/postal address. The owner still needs to confirm the formal operator identity/status and address.
- The terms distinguish on-device SMS/USSD and local records from selected Firebase records; identify one Firebase account with up to five merchant profile slots; warn that local histories are not a guaranteed cloud backup; distinguish offline merchant payments, Vendora platform subscription payments, and merchant customer orders. Unit backups require source clearing and acknowledgement, pause remaining Time, use fixed redemption expiry, and are account-bound/single-use. Normal logout/handover keeps the original Time deadline. State eTop is disabled, avoid promises of checkout/fulfillment, preserve statutory rights and provide a proportionate liability clause with non-excludable-rights carve-outs.
- The privacy page separates controller/processor roles by purpose, lists actual data categories/purposes/providers, describes server-only Daraja credentials and no M-PESA PIN, avoids claiming Kenya data residency or fixed deletion guarantees, lists rights/ODPC complaint route and breach response, and explains current website behavior: no Vendora analytics/cookie storage/Turnstile, with a GitHub release metadata request and a Firebase email-action route.
- Legal research and an owner/counsel checklist are in `LEGAL_REVIEW_AND_COMPLIANCE_NOTES.md`. Its statutory duties section is separate from proposed contract terms. Confirm provider regions/transfers, ODPC registration/exemption, actual operator details, retention schedule, merchant processor terms, rights request handling, breach response and transaction consumer disclosures before treating these drafts as final legal advice or certification.
- This legal refresh is published with the reviewed public-site visual refresh; deployment evidence is recorded below. The private admin authentication repair is committed separately in `vendora`. Public pages must never contain private merchant or authentication data.

- This repository contains only the public marketing/help/download website. The private app, admin panel, customer records and API credentials belong in officialmrlyco/Vendora and Firebase, never here.
- GitHub Pages serves the main branch root at myvendora.co.ke. CNAME binds the domain; www points to officialmrlyco.github.io. No wildcard DNS. Cloudflare holds DNS; the registrar/customer owns renewal.
- Brand: Vendora blue #2563EB, dark navy/slate header and hero, light body, clean readable mobile/desktop layouts. Use the owner's actual assets from the private app: assets/vendora-symbol.png is the approved outlined blue symbol; assets/vendora-app-logo.png is the approved app logo; assets/favicon.png is the existing Android launcher icon. Never substitute a typed V or invented mark. Keep public copy honest: merchant websites/checkout availability depends on service readiness and connected providers; don't claim a launch date or provider status that has not been confirmed.
- Download links come only from public stable GitHub releases in officialmrlyco/VendoraWeb. Do not upload a debug APK, fabricate a latest version or bump app versions from this repository. Publishing an APK requires the user's release direction and the private app's signing/build checks.
- The public marketing site displays no package numbers or prices and must not read vendora-lyco/vendora_prices or other Firestore catalog documents. Purchase information is handled in the app. Preserve only the official stable GitHub release check on the public page.
- Release descriptions and remote config are untrusted text: use textContent, allowlist GitHub URLs, and validate APK assets. Keep requests bounded; no polling. No APK release is published per the owner's 2026-10-07 direction; prepare downloads for later.
- Approved public contact: support@myvendora.co.ke and WhatsApp +254748008585. Owner will connect the support mailbox themselves; do not change MX records or enable forwarding. Owner administrative login email is private, not a public support address.
- Firebase email actions use /wdhh/ with a real GitHub Pages directory handler, pinned vendora-lyco config, query code removed from history, no analytics or arbitrary continuation redirects, and clear expired/invalid/network failure states. Custom register@myvendora.co.ke sender requires Firebase-verified domain DNS and template configuration. Firebase SPF is merged into the single existing SPF record; never add a second SPF record or alter existing MX delivery.
- Add comments for changed code blocks, preserve graceful failures and accessibility, and update these notes with deployment/testing evidence. No credentials, private build configuration or merchant/customer data may be committed.

## Public Homepage and Legal Routes Refresh (2026-10-07)

- Removed all public app package and website-service price reads/rendering from `app.mjs`; no Firestore package catalog requests belong on this marketing site. Official stable APK release lookup remains, with no APK published or fabricated.
- Homepage uses Vendora blue, a navy header, centered slate hero with blue emphasis and centered download/how-it-works actions, a light body, six separate quick-link cards, an illustrative workflow in the How it works section, actual feature descriptions, website setup information, FAQ, official release section and approved support contacts. Keep the hero free of split-column art; do not add fabricated balances, stats, free offers, or features from BingwaFlash.
- Terms and Privacy Policy are served from `/terms/` and `/policy/`; GitHub Pages directory index files resolve clean paths. Legacy `privacy.html` redirects to `/policy` and retains the public stylesheet as a fallback. Each legal page uses the shared Vendora copyright footer and linked Lyco attribution. Policy details should stay aligned with current code: Firebase Auth name/email; merchant phone/email; locally processed SMS and transaction records; payer/recipient contact details; device installation/session/version/activity metadata; server-only merchant payment credentials; Firebase/Google, GitHub Pages, Cloudflare DNS/connected-site delivery, Safaricom SMS/USSD/M-PESA and Daraja payment processing. eTop production integration remains disabled/pending. Do not add guessed retention deadlines, deletion guarantees, refund promises, or legal-compliance claims.
- Footer attribution is © Vendora; “Lyco Technologies” links to `https://lycotechnologies.co.ke`. Approved support remains `support@myvendora.co.ke` and WhatsApp `+254748008585`.
- Read ODPC Kenya's data-subject-rights page and Data Protection Act/General Regulations while drafting. These are general informational documents; review with counsel before representing them as legal advice or certification.
- Checks requested for this change: `npm test`; inspect static requests/routes/copy and, where available, browser preview. No deployment, APK release, private Vendora repository mutation, DNS/config mutation, or commit in this task.

## Public Marketing, Interactive UI and Visual Assets Overhaul (2026-10-08)

- **Requirements & User Direction**:
  - The user requested an overhaul of the public website (`https://github.com/officialmrlyco/VendoraWeb`) to make it significantly more appealing, modern, and engaging.
  - Requested rich visual textures, generated hero backgrounds, workflow isometric preview illustrations, and upgraded iconography across features and legal pages (Privacy and Terms of Service).
  - All test invariants in `public-model.test.mjs` must be preserved (zero price reads, six quick links, strict CSS grid breakpoints, legal disclosures, and Lyco Technologies attribution).

- **Visual Assets Generated & Deployed**:
  - `assets/hero-bg.jpg`: 8K ultra-modern dark navy digital abstract background texture with glowing electric blue cybernetic waves, sleek mesh gradients, and geometric light vectors. Blended seamlessly into `.hero` under a multi-stop translucent dark navy gradient.
  - `assets/workflow-preview.jpg`: Isometric 3D glassmorphic fintech transaction flow art connecting mobile payment intake to an automated dashboard hub card. Embedded directly inside the interactive demonstration card (`.demo-card`) above transaction checkpoints.

- **Architectural UI & CSS Enhancements (`styles.css` & `index.html`)**:
  - **Site Header**: Upgraded to frosted glass sticky navigation with `backdrop-filter: blur(16px)`, translucent border `rgba(255, 255, 255, 0.08)`, and interactive glowing underlines on hover.
  - **Hero Section**: Integrated cybernetic background texture, animated pulsing cyan beacon dot (`.blue-dot`), gradient text fill on emphasis (`em`), glowing tactile CTA buttons, and telemetry feature pills (`⚡ Direct SIM USSD`, `🔒 Isolated Merchant Profiles`, `📱 Native Android Engine`).
  - **Quick Links (`.quick-links`)**: Preserved the six required destination cards (`#how-it-works`, `#features`, `#help`, `#download`, `#contact`, `/policy`) with `border-radius: 13px`, elevated hover lift (`translateY(-3px)`), and crisp monospace counter badges.
  - **Interactive Workflow (`#how-it-works`)**: Combined the 3-step numbered flow with the newly generated 3D pipeline banner, mock payment SMS alert, arrow connector, and verified transaction result.
  - **Feature Grid (`#features`)**: Preserved 3-column desktop, 2-column tablet, and 1-column mobile layouts. Equipped each feature card with custom inline SVG icons (Card/Shield, Cellular Antenna, CRM Silhouette, Analytics Chart) and subtle card hover sheen.
  - **Websites & Downloads (`#websites`, `#download`)**: Cleaned up structured onboarding steps, availability pill, official app logo card, and live GitHub release status checkers.
  - **Legal Routes (`/terms/`, `/policy/`, `privacy.html`)**: Bumped asset revisions to `?v=20261008`. Preserved all required statutory phrasing (ODPC, Safaricom, Daraja, Firebase, Cloudflare, eTop disabled state) while improving reading contrast and typographic hierarchy.

- **Verification Results**:
  - `npm test` passed 6/6 tests with 0 failures in 162ms.
  - Static HTML/CSS validation confirmed clean markup with zero Mojibake and strict adherence to responsive breakpoints.

## Branded account-action route (2026-10-08)

- Owner requested the account email link to use myvendora.co.ke/auth rather than the Firebase hostname. auth/index.html serves the existing pinned Vendora handler directly, sharing /wdhh/auth-action.mjs and /wdhh/auth-action.css. /wdhh/ stays available for older links. Never redirect one-time codes through another provider or trust query apiKey/continueUrl values.
- The route supports verifyEmail, resetPassword, recoverEmail and verifyAndChangeEmail with the same validated password form, expired-link recovery and code removal from browser history. Only this route and these notes belong to this change; preserve the concurrent homepage/legal/asset redesign.
- Six existing public/action-model tests pass. Publication uses the repository's existing main-root GitHub Pages workflow. The intended Firebase callback is https://myvendora.co.ke/auth/; publishing the page alone does not change generated email links.
- The live vendora-lyco configuration still rejects notification.sendEmail.callbackUri with HTTP 400 EMAIL_TEMPLATE_UPDATE_NOT_ALLOWED. myvendora.co.ke is already authorized. Sender metadata saves independently: Vendora display name and support@myvendora.co.ke reply-to on verification, reset and email-change templates; register local part for verification, noreply for security emails. Only Firebase Support can diagnose/remove the remaining provider restriction. Do not invent an SMTP requirement, change MX/DNS, or call the callback live until persisted config is re-read successfully.

- Browser verification found the action page inherited light marketing colors: --bg and --text were absent, leaving dark headings on a dark card. The shared auth stylesheet now owns its dark background/text/muted/divider palette, explicit heading/help colors and readable input text. Both /auth/ and /wdhh/ version the shared stylesheet to refresh browser caches. This fixes the security page independently of concurrent marketing redesigns; do not move these local colors back to the marketing :root. Six tests pass after this repair; no real account action was redeemed.

## Signed Vendora 1.0.1 Quick Dial refresh (2026-10-18)

- The existing mutable `v1.0.1` release retains its tag, published date, package, version code 1, and canonical `Vendora-1.0.1.apk` asset name. Its refreshed signed APK is 99,071,147 bytes with SHA-256 `7205f43d5b94a95d809d27a1ce55e14d7f08f37f02c723e45c81003e9ca168b7`; the permanent certificate remains `dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380`.
- Candidate APK, checksum, and build-info assets were verified by GitHub digest and size before canonical promotion. The exact public APK was fully downloaded and passed signature, package/version, non-debuggable, ZIP, and 16 KiB alignment checks before prior assets were retired. The page's static link and fallback snapshot use `build=7205f43d5b94a95d` with module revision `2026101801`.
- The visible same-version reminder tells merchants to redownload and install over the compatible existing app without clearing data. This release includes compact home Quick Dial and Automation controls, a dedicated first-use Quick Dial rate, 100-line pasted scratch card review, and client/transaction copy actions. No physical carrier acceptance is claimed.
- Final publication readback: GitHub Pages built commit `5abfb02fd61a7f126f7ee4ba1bdd7ee7de5df519`. Live homepage, `app.mjs`, and `release-info.mjs` returned HTTP 200 with exact committed bytes; the canonical APK HEAD returned 200 and 99,071,147 bytes. Public checksum and build-info files matched local bytes. The old release assets were retired only after a full verified CDN download of the signed APK.

## Store-only Till recovery refresh (2026-10-19)

- Vendora source commit `17fd3f55fa31d011272b934cbe9449c953bc7286` repairs store-only Till receipt admission and adds per-run execution attempt labels. The signed package remains `com.vendora.lyco.airtime` version `1.0.1+1`; do not infer new bytes from the unchanged version label.
- Canonical v1.0.1 asset `Vendora-1.0.1.apk` now has SHA-256 `d1836c54d11e6fdd97236ec900b69e8fca7f5a69a08b56aad74e042586b3a3f6`, size 99,136,743 bytes, and the permanent signing certificate `dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380`. GitHub asset ID `656340645` was uploaded as a candidate, CDN-downloaded and verified, then promoted. The prior APK is retained as `Vendora-1.0.1-rollback-7205f43d.apk` (asset ID `652991471`).
- The public snapshot `release-info.mjs`, static download cache key in `index.html`, and `app.mjs` import revision must advance together. Check `npm test`, GitHub Pages live bytes, and a complete canonical CDN download after every mutable asset replacement. The release sidecars are `Vendora-1.0.1.apk.sha256` and `Vendora-1.0.1-build-info.json`.
- No connected handset or live M-PESA/carrier execution was available for physical acceptance. Existing users should redownload and install over the current app without clearing data.

## Vendora 1.0.2 new stable release (2026-10-19)

- MrLyco explicitly requested version `1.0.2`, Android code `2`, and a new release. `Vendora` source commit `00e07692c1a145a0b2baf03e9a2f9b11e3162260` produced the signed `Vendora-1.0.2.apk` (99,136,747 bytes, SHA-256 `4033b933131ec8a3091079621c7dedd0e15468503dd6bcb49fff95f9b66f1da3`) with the established permanent certificate. The new stable GitHub release is ID `417505133`, tag `v1.0.2`, published `2026-10-19T16:47:27Z`; v1.0.1 remains intact for history.
- The canonical APK and checksum/build-info sidecars are all `uploaded` with exact local size and digest matches. A complete public CDN download passed the release delivery script's digest, signer, package/version, non-debuggable, ZIP and 16 KiB alignment checks. Public sidecars matched byte for byte.
- `release-info.mjs`, the visible static APK link, homepage summary, `app.mjs` import revision `2026101902`, README and `RELEASE_NOTES_1.0.2.md` now describe the new release. `npm test` passed 9/9. Keep these fields synchronized on future releases and verify the Pages build/live blobs after pushing.
- Store-only Till recovery and per-run execution labels are included from the preceding 1.0.1 feature commit. No connected handset or live carrier acceptance was performed for this 1.0.2 binary; install over 1.0.1 without clearing data.
- Website content commit `91fe344612999a03ae640a0f4bb5891db8b5aa5a` reached Pages status `built` at `2026-10-19T16:51:27Z`; live `index.html`, `app.mjs`, and `release-info.mjs` returned HTTP 200 with bytes exactly matching committed blobs. The public Markdown release notes returned HTTP 200 and contained the store-only Till changes.

## Public 1.0.2 offline Till repair replacement (2026-10-24)

- MrLyco requested replacing the website APK with the signed offline Till repair. Keep `v1.0.2`, release ID `417505133`, title `Vendora 1.0.2`, original publication date `2026-10-19T16:47:27Z`, package `com.vendora.lyco.airtime` and version/code `1.0.2+2`. The canonical filename is `Vendora-1.0.2.apk`; the repaired binary is 99,136,747 bytes with SHA-256 `3c7f93da3134d348a8b94067a2ba2d85258ded51158686b15d03ce033a36c87a`, source `808c60fdf5406dd2b60f93aeab060264476dd13e`, and the established permanent certificate.
- APK asset `671331345`, checksum `671340757`, and build-info `671340814` were uploaded under candidate suffixes and verified before canonical promotion. Complete staged and canonical public CDN APK downloads passed digest, certificate, 1.0.2/code 2, non-debuggable, ZIP and 16 KiB alignment checks. Public sidecars matched local bytes, and GitHub release notes matched `RELEASE_NOTES_1.0.2.md`.
- Prior assets `656809981`, `656822229`, and `656822227` remain recoverable under canonical-name-plus-`.rollback-4033b933`. Backup and candidate filenames must not end in `.apk`, because `officialRelease` selects APK suffixes. The live release metadata was tested through `officialRelease` and selected only the repaired canonical download with `build=3c7f93da3134d348`.
- Release snapshot, static download/cache key, README, homepage changes/reinstall reminder, release notes and module revision `2026102401` advance together. All 9 site tests passed. Verify GitHub Pages and compare live content to committed Git blobs after pushing; Windows working-copy CRLF bytes are not the comparison source.
- This binary includes offline Till-to-Till native routing and recovery, saved-mobile reuse and missing-number review; ambiguous mobile-wallet/PayBill receipts retain website ownership checks. Native full suite 196/196 and final database suite 27/27 passed before signing; no connected handset or live SMS/carrier acceptance is claimed. Tell existing 1.0.2 users to redownload and install over the existing app without clearing data.
- Final live verification: Pages built content commit `aee76e5e1e93be85437f674036843b486f691111` at `2026-10-24T05:18:18Z`. Canonical homepage, `app.mjs?v=2026102401`, `release-info.mjs?v=2026102401` and `RELEASE_NOTES_1.0.2.md` returned HTTP 200 with exact committed Git blob bytes. Public canonical APK/sidecars and release-note readback were verified before this website promotion.

## Public 1.0.2 scratch-card architecture repair (2026-10-24)

- MrLyco authorized pushing and publishing the signed scratch-card repair. Preserve stable release `v1.0.2`/ID `417505133`, title, original publication time, package `com.vendora.lyco.airtime` and version/code `1.0.2+2`. Source `93477bae1e2be519e984ba463f002b836749b9d8` includes independent scratch Till/PayBill/Number prices and allowed switches, Home's delivery identity, and separate Airtime/Scratch cards Quick Dial forms. A manual scratch run reserves exactly one matching card, records no customer payment and retains its PIN on failed retries.
- New canonical `Vendora-1.0.2.apk`: 99,185,899 bytes, SHA-256 `35178a341790d6f042b473494da2bba34c331e6157ca6b1010af5c2b5c2a28b1`, established permanent certificate `dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380`. Assets: APK `672441133`, checksum `672457018`, build-info `672457052`. GitHub uploaded sizes/digests match local files. Complete staged CDN readback passed hash, signature, package/version, non-debuggable, ZIP and 16 KiB alignment before canonical promotion. The prior canonical files remain under suffix `.rollback-3c7f93da`; no backup filename ends in `.apk`.
- Local signed-file checks also passed optimized WorkDatabase startup constructor and absent private debug App Check resource. Source verification passed 340 Flutter tests, 203 native tests and clean analysis. No handset, real SMS or carrier acceptance was available; preserve this distinction in release notes. The existing offline Till repair and website order ownership checks remain included.
- Snapshot, static download link, size, visible summary, README/release notes and module imports advance together to revision `2026102402`, download key `build=35178a341790d6f0`. Nine site tests passed. Existing 1.0.2 users must redownload and install over the current app without clearing data. Canonical public sidecars match local bytes and GitHub release notes match the Markdown source. Record final canonical APK and Pages/live-blob evidence below after verification.
- A very slow CDN connection required bounded eight-range full readback: exact HTTP 206 Content-Range/total lengths, ordered assembly and full local hash/signature checks. All downloaded bytes remain mandatory; parallel sections do not weaken validation. Keep the upload scripts, private build logs and rollback binaries in the private app's ignored build folder, outside this public repository.
- Final canonical APK readback passed: all 99,185,899 public bytes match the local hash and permanent certificate, with correct package/version, non-debuggable flags, valid ZIP and 16 KiB alignment. The actual release model selects only the new canonical APK and its expected digest cache key. Website content is ready for Pages publication; record the exact built commit and live blob comparison after pushing.
- Publication completed: Pages built content commit `f8fe0b375bcb478ec544328643bfc51880c6fa54` at `2026-10-24T14:36:41Z`. Live homepage, `app.mjs?v=2026102402`, `release-info.mjs?v=2026102402` and `RELEASE_NOTES_1.0.2.md` returned HTTP 200 and matched their exact committed Git blobs. Both complete staged and canonical public APK readbacks passed before this website promotion. Later notes-only commits do not change these published content bytes or the compiled app source.

## Password reset reveal controls (2026-11-02)

- `/auth/` and `/wdhh/` are duplicate static entry points; keep their password forms in sync. Both load `/wdhh/auth-action.mjs` and the shared `/wdhh/auth-action.css`.
- New-password and confirmation reveal buttons are independent, `type="button"`, and expose current state through `aria-pressed` plus an updated accessible label. The shared helper is `auth-password-visibility.mjs`.
- Auth pending/error/success transitions and link retries conceal both fields. Submission is guarded against duplicate events and requires a live in-memory reset code. Preserve the existing 6–20 character uppercase/lowercase/digit policy and matching confirmation, Firebase reset flow, and no-secret-logging boundary.
- Coverage: `npm test` includes helper state tests and the existing password-policy regressions. This change is source-only; no auth account or one-time link was used.


## Website image payload optimization (2026-11-02)

- Optimized only the existing public logo and photography assets. Transparent PNG logos retain their full pixel dimensions and paths using indexed 256-color palettes; the two JPEGs retain dimensions and paths using progressive quality 84. No auth HTML/JS/CSS or branding was changed.
- Before/after bytes and dimensions:

| Asset | Before | After | Dimensions |
|---|---:|---:|---:|
| `assets/vendora-app-logo.png` | 641,971 B | 34,395 B | 1254 x 1254 |
| `assets/vendora-symbol.png` | 436,741 B | 33,157 B | 1254 x 1254 |
| `assets/hero-bg.jpg` | 781,804 B | 150,298 B | 1376 x 768 |
| `assets/workflow-preview.jpg` | 760,024 B | 181,937 B | 1376 x 768 |

### Auth controller acceptance tests (2026-11-02)

- `auth-action-controller.test.mjs` strips only static imports from the real `wdhh/auth-action.mjs`, then runs that controller in a Node VM with fake DOM nodes and Firebase SDK boundaries. The fake reset code and email are local test values; no Firebase account, one-time link, or email is contacted.
- Coverage drives the actual eye listeners independently, real password and confirmation checks, weak/mismatched rejection before `confirmPasswordReset`, valid submit plus duplicate-event fencing, and field concealment/clearing after reset failure, success, and link retry.
- Run `node --test auth-action-controller.test.mjs` for focused checks and `npm test` for the full public-site suite.

## Release v1.0.5 (2026-12-13)

- Published signed `Vendora-1.0.5.apk` (build 5): `100,203,349` bytes, SHA-256 `20047c7f2bcd21e6588d7f2a1300a45eb45624f55217c5d9d90c0943823a31f9`, cert `dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380`, as release `v1.0.5` on `officialmrlyco/VendoraWeb` (published `2026-12-13T15:01:32Z`) and `officialmrlyco/Vendora`.
- Updated `index.html` (cache key `?build=20047c7f2bcd21e6`, `app.mjs?v=2026121301`), `app.mjs`, `release-info.mjs`, `README.md`, `RELEASE_NOTES_1.0.5.md` and `public-model.test.mjs`; `npm test` passed 16/16.
- Public release notes must stay in plain language for shop owners, with no developer terms and no internal verification caveats.

## Release v1.0.5 Refreshed Signed APK (2026-12-18)

- Replaced `Vendora-1.0.5.apk` on `officialmrlyco/VendoraWeb` and `officialmrlyco/Vendora` release `v1.0.5` (preserving tag `v1.0.5`, published date `2026-12-13T15:01:32Z`, filename `Vendora-1.0.5.apk`, version `1.0.5+5`, and download URL) with the newly signed build (`100,203,349` bytes, SHA-256 `bc70920340f0306ada3116fad83b8d31ec9c55d9b85d481042d83a58afe7eceb`, cert `dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380`).
- Renamed prior GitHub release assets to `.bak-20261213` (non-`.apk` suffix so `public-model.mjs` selects only the new `Vendora-1.0.5.apk`).
- Updated `release-info.mjs`, `index.html` (`?build=bc70920340f0306a`, `app.mjs?v=2026121801`), `app.mjs`, `README.md`, `RELEASE_NOTES_1.0.5.md`, and `public-model.test.mjs`; `npm test` passed 16/16.

## Release v1.0.5 Refreshed Signed APK (2026-12-27)

- Replaced `Vendora-1.0.5.apk` on `officialmrlyco/VendoraWeb` (release `480517167`) and `officialmrlyco/Vendora` (release `480521640`) release `v1.0.5` (preserving tag `v1.0.5`, published dates, filename `Vendora-1.0.5.apk`, version `1.0.5+5`, and download URL) with the `2026-12-23` signed build from commit `832289a` (`100,465,541` bytes / `95.8 MB`, SHA-256 `e98aff909a4af4c7f1d4bc18f8bdf54fe61c10dda728eae82ae58557f2777007`, cert `dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380`).
- Staged all three files under `.candidate-e98aff909a4af4c7`, verified GitHub digests, renamed prior `2026-12-18` assets to `.bak-20261218` (leaving `.bak-20261213` untouched), promoted canonical names, and updated release bodies on both repos.
- Updated `release-info.mjs`, `index.html` (`?build=e98aff909a4af4c7`, `95.8 MB · Android APK`, `app.mjs?v=2026122701`), `app.mjs`, `README.md`, `RELEASE_NOTES_1.0.5.md`, and `public-model.test.mjs`; `npm test` passed 16/16.

## Vendora 1.0.6 (build 6) Public Release & Website Update (2026-12-29)

- Published new signed release `v1.0.6` (`Vendora 1.0.6`, `published_at: 2026-12-29T17:14:02Z`) on `officialmrlyco/VendoraWeb` and `officialmrlyco/Vendora`:
  - `Vendora-1.0.6.apk` (`100,662,201` bytes / `96.0 MB`, SHA-256 `3a47022efe637f2408efe5e6189f6adde4e921006f79c6a391721bf2fedbb498`, cert `dcbc65a13a6615c6405a5e29bb80fdaf1f9885f820668d041a974109e389e380`).
  - `Vendora-1.0.6.apk.sha256` and `Vendora-1.0.6-build-info.json`.
- Created `RELEASE_NOTES_1.0.6.md` and updated `release-info.mjs`, `index.html` (`?build=3a47022efe637f24`, `96.0 MB · Android APK`, `app.mjs?v=2026122901`), `app.mjs`, `README.md`, and `public-model.test.mjs` (`16/16` tests passed).
- Kept `vendora_settings/version_update` in Firestore untouched per owner request.
