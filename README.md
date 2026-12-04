# Revenew iOS SDK

Revenew runs your app's monetization from remote configuration: interstitials, ad pop-ups and native offers from AdMob, AppLovin MAX and LevelPlay, paywalls from RevenueCat or Purchasely, and the analytics and attribution behind them.

## Requirements

- iOS 15.0 or later
- Swift Package Manager (Swift tools 5.9 or later)
- A `GoogleService-Info.plist` from your Firebase project, added to your app target. The SDK starts Firebase with it and reports analytics through it.

## Installation

1. In Xcode, choose **File → Add Package Dependencies…** and enter:

   ```
   https://github.com/apprevenew-com/revenew-sdk-ios
   ```

   Pick the version rule **Exact Version** and the latest release. In a `Package.swift`:

   ```swift
   .package(url: "https://github.com/apprevenew-com/revenew-sdk-ios", exact: "3.13.6")
   ```

2. Add the products you need to your app target:

   | Product | Add it when |
   | --- | --- |
   | `Revenew` | Always. The SDK itself: ads, the offers engine, analytics, attribution. |
   | `RevenewRevenueCat` | Your paywalls come from RevenueCat. |
   | `RevenewPurchasely` | Your paywalls come from Purchasely. |
   | `RevenewFirebaseRemoteConfig` | The offers engine should read its configuration from your Firebase Remote Config. |

3. Add `-ObjC` to **Other Linker Flags** in your app target's build settings. The ad networks register their adapters through Objective-C categories, which the linker drops without it.

## Start the SDK

Start it once, from `application(_:didFinishLaunchingWithOptions:)`:

```swift
import Revenew
import RevenewRevenueCat // only with the RevenewRevenueCat product

RevenewSDK.Builder()
    .setRevenewKit(key: "your_revenewkit_key")
    .setRudderstack(RudderstackConfiguration(key: "your_rudderstack_key", dataplaneURL: "https://your-dataplane.com"))
    .setAppsFlyer(AppsFlyerConfiguration(key: "your_appsflyer_key", appId: "your_app_id", isDebug: false))
    .setAdmob(AdmobConfiguration(isEnabled: true))
    .setMixpanel(MixpanelConfiguration(token: "your_mixpanel_token", flushInterval: 10))
    .setRevenueCat(key: "your_revenuecat_key") // or .setPurchasely(key:) with RevenewPurchasely
    .build()
```

The RevenewKit key turns on Revenew's remote configuration, which runs the offers engine; without it, and without the `RevenewFirebaseRemoteConfig` product, the engine has no configuration. Set every key your Revenew account manager gave you, and leave out the services you don't use. Each ad network you serve still needs its own setup in `Info.plist`, as its documentation describes: `GADApplicationIdentifier` for AdMob, and the `SKAdNetworkItems` of every network.

If your app uses the UIScene lifecycle, forward the scene events from your scene delegate, so deep links and push opens reach the SDK:

```swift
func scene(_ scene: UIScene, willConnectTo session: UISceneSession, options connectionOptions: UIScene.ConnectionOptions) {
    RevenewSDK.scene(scene, willConnectTo: session, options: connectionOptions)
}

func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    RevenewSDK.scene(scene, openURLContexts: URLContexts)
}

func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
    RevenewSDK.handleUniversalLink(userActivity: userActivity)
}
```

## Usage

Everything below is a static member of `RevenewSDK`.

### Knowing when the SDK is ready

At launch the SDK loads its configuration and the user's segment. To hold a splash screen until then, set `onConfigFinished` before `build()`. It fires once, on the main queue, within 10 seconds; every result means the SDK is ready, so release your gate on all of them:

```swift
RevenewSDK.onConfigFinished = { _ in
    showMainScreen()
}
```

### The user

```swift
RevenewSDK.setUserID(uid: "user-123", createdAt: signUpDate)
RevenewSDK.logoutUser()
```

### Screens and events

Screens and events feed your analytics and are what remote configuration uses to decide when an offer shows. The SDK reports `UIViewController` screens on its own; report the rest, such as SwiftUI views:

```swift
RevenewSDK.screenView(name: "home")
RevenewSDK.logEvent(name: "level_completed", properties: ["level": 3])
```

### User properties

```swift
RevenewSDK.setUserProperty(key: "favorite_genre", value: "puzzle")
let genre = RevenewSDK.getUserProperty(key: "favorite_genre")
```

### Paywalls

Show the paywall configured for a placement, with RevenueCat or Purchasely set on the builder:

```swift
RevenewSDK.showPaywall(for: "onboarding", onEvent: { _, _ in }, onResult: { result in
    switch result {
    case .purchased, .restored: unlockPremium()
    case .cancelled: break
    case .error(let message): print(message)
    }
})
```

`onPurchaseCompletion` is called when a purchase made on a paywall completes, with the plan bought:

```swift
RevenewSDK.onPurchaseCompletion = { purchase in
    unlockPremium()
}
```

### Purchases without a paywall

Your own purchase screen can use the same paywall provider:

```swift
RevenewSDK.getProducts { result in
    guard case .success(let products) = result, let product = products.first else { return }
    RevenewSDK.purchase(product: product) { _ in }
}

RevenewSDK.getPurchases { result in /* what the user owns */ }
RevenewSDK.restorePurchases { result in /* what was restored */ }
```

### Native offers

A single offer for a fixed slot, such as a banner on the home screen:

```swift
RevenewSDK.loadStaticOffer(for: "home_banner", viewController: self, onOfferLoaded: { offer in
    container.addSubview(offer.view)
    heightConstraint.constant = offer.height
})
```

Offers placed between the items of a feed. Pass how many content items the page has; call `loadNextRepeatingOffers` for each next page:

```swift
RevenewSDK.loadRepeatingOffers(for: "feed", contentItemCount: items.count, viewController: self, onOffersLoaded: { offers in
    insertIntoFeed(offers)
})
```

### Remote configuration

Read your own keys from the same configuration. It answers from Revenew's remote configuration when the RevenewKit key is set, or from Firebase with the `RevenewFirebaseRemoteConfig` product:

```swift
let showSale = RevenewSDK.remoteConfig.bool(forKey: "show_sale").value
```

### Store review

When remote configuration decides to ask for a rating, the SDK shows the App Store prompt. To show your own pre-prompt first, set `onPresentReview` and call `presentStoreReview()` when the person agrees:

```swift
RevenewSDK.onPresentReview = { _ in
    showEnjoyingTheAppPrompt(onYes: { RevenewSDK.presentStoreReview() })
}
```

### Deep links

With the AppDelegate lifecycle, forward links the app opens; with scenes, the scene calls in [Start the SDK](#start-the-sdk) do this:

```swift
RevenewSDK.handleDeepLink(url: url)
RevenewSDK.handleUniversalLink(userActivity: userActivity)
```

### Analytics consent

Collection is on by default. Record the person's choice from your consent flow, and read it back with `analyticsConsent`:

```swift
RevenewSDK.optOutAnalytics()
RevenewSDK.optInAnalytics()
```

### Logging

Turn on the SDK's logs while you integrate, with `setLoggingEnabled(true)` on the builder.

## Privacy

The package ships a privacy manifest for what the SDK sends to Revenew's servers, and Xcode folds it into your app's privacy report (**Product → Archive**, then **Generate Privacy Report**). Events and user properties your app logs through the SDK are yours to declare, as are the ad networks and analytics SDKs, which ship manifests of their own.

## App size

`Revenew` brings the SDKs of every supported ad network and analytics service, so expect your app to grow. A network serves ads only after you enable it in its dashboard.

## Versions

Each release is a tag of this repository, with its notes in [CHANGELOG.md](CHANGELOG.md) and on the Releases page. The binary has the same version number as the Revenew iOS SDK it is built from.

## Support

Contact your Revenew account manager.
