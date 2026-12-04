# Changelog

## [3.14.0] - Dec 4, 2026

### Breaking changes

- `PaywallResult` gains `.alreadyOwned(plan:)` and `PaywallOutcome` gains `.purchaseAlreadyOwned`. A `switch` without a `default` must handle them. With Purchasely, buying a plan the user already owns used to end as `.cancelled` and now ends as `.alreadyOwned`; the store charged nothing, but the user is entitled to the plan, so treat it like a purchase. With Purchasely, `.restored(plan:)` now names the restored plan. RevenueCat paywalls don't report `.alreadyOwned` or a restored plan yet.
- With RevenueCat, products and purchases read the same as on Android. An owned item is described by RevenueCat's record: its display name, the price the user paid and the store it was bought in. A one-time purchase's type comes from StoreKit, the offerings or a lifetime entitlement, otherwise consumable. A Google Play subscription's `id` is its product id (`pro_1`), with the base plan only in `storeProductId` (`pro_1:monthly`).
- A small native offer is 150pt tall, up from 100pt, to fit a 120×120 media view. Size the slot from the container's `height`; a hardcoded 100 clips the card. Size small in-app creatives for 150pt.
- `PaywallProvider` gains `setIdentityChangeHandler(_:)`, with a default implementation, so a provider of your own still compiles.

### Added

- `RevenewSDK.onPaywallOutcome` reports how every purchase and restore on a paywall ended: succeeded, failed, cancelled or, with Purchasely, already owned, with the paywall, plan and price. It covers paywalls opened by `showPaywall`, by triggers and by native offers.
- A cancelled `purchase(product:)` sends `rvn_purchase_request_cancelled` instead of `rvn_purchase_request_failed`, so `rvn_purchase_request_failed` counts only real failures and drops sharply. `rvn_paywall_show_error` reports a paywall that loaded but could not be shown.
- Revenew Events carry the Firebase app instance ID and the AppsFlyer ID.
- `rvn_paywall_purchase_failed` and `rvn_paywall_restore_failed` carry RevenueCat's error code and message.

### Fixed

- Startup events carry the session again in apps on the UIScene lifecycle.
- Events are sent before the app is suspended, also before the config has loaded and on launches in the background, and fewer are lost in transport.
- With RevenueCat, reading purchases right after `setUserID(uid:)` answers for the new user.
- `rvn_paywall_purchase_failed` is sent only for purchases started on a paywall, and a direct purchase is no longer credited to a paywall that opened during it.
- A native feed offer that fails to load no longer pushes the rest of the feed down, and feed pages arrive in the order they were requested.
- A `null` in a Remote Config offer value turns off only the part that needs it, not every offer in the key.
- Small AdMob native offers show Meta Audience Network and InMobi ads and count their impressions.

## [3.13.6] - Dec 3, 2026

First release of the Revenew iOS SDK as a binary Swift package.

- Install it from `https://github.com/apprevenew-com/revenew-sdk-ios` with no GitHub credentials, and add only the products you need: `Revenew`, plus `RevenewRevenueCat`, `RevenewPurchasely` or `RevenewFirebaseRemoteConfig`.
- Add `-ObjC` to Other Linker Flags.
