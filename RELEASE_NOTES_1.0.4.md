# Vendora 1.0.4 (build 4)

Vendora 1.0.4 introduces batched 50-item SQLite pagination for smooth scrolling across large transaction and client histories, animated 3-stage STK checkout progress with rotating spinners and one-tap Run purchases, multi-card scratch-card USSD reliability upgrades, animated balance reminders, and diagnostic log sharing. Install the signed update over your existing Vendora installation; do not clear app data. This is version 1.0.4, build code 4, package `com.vendora.lyco.airtime`. The APK is 99,956,977 bytes with SHA-256 `bd2c5229dfe3c48fff24441ca3ff44d0dd9047b8d1d69e3bc624871e94177418` and the established permanent signing certificate.

## What's new

- **Batched 50-item history loading & composite SQLite indexes**: Transactions, Clients, Client Purchase History, Float Balance, M-PESA Messages, and Online Orders now load in smooth 50-item pages on scroll while keeping full database-wide status tab counts and today's dashboard summary instant.
- **Animated 3-stage checkout & simplified Run purchases**: Runs and Online Website checkouts feature rotating dual-arc spinners across `1. Request STK`, `2. Enter PIN`, and `3. Complete`, stage-timed cancel buttons (`15s` / `20s`), automatic close timers, and direct one-tap `Pay KES ...` confirmation without typing `BUY`.
- **Storefront checkout hierarchy & delivery celebration**: Merchant websites highlight the prompted M-PESA payment amount and airtime to receive above the payer and recipient numbers, and display a congratulatory `"Delivered!"` animation when airtime delivery completes.
- **Scratch-card Simple & multi-card batch reliability**: Isolates silent USSD Binder calls onto a dedicated background lane, enforces a 10-second quiet period between multi-card `*141*` voucher dials, dynamically extends execution wake-locks, and broadens carrier confirmation matching.
- **Animated balance reminders, dashboard status & Share Logs**: Adds threshold reminder popups for Runs, Time access, and Website subscriptions, an explicit `"Automation On"` / `"Automation is Off"` dashboard badge, collapsible Unit Backup & Restore controls, full expiry countdowns, multi-tab execution rate saving (`Till`, `Number`, `PayBill`), and a dedicated `Share logs` diagnostic screen.

## Verification

The source verification recorded for this release passed 237 native tests, 484 backend tests, 131 storefront tests, and 409 Flutter tests. The signed artifact passed signature and alignment checks, Room startup constructor checks, and private debug token/resource absence checks. No physical handset, live payment or carrier delivery acceptance is claimed here.

<!-- / note: Keep APK identity and measured artifact metadata here synchronized with the verified release asset. -->
