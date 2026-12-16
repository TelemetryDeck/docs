---
title: Migrating from SwiftSDK 2.x to 3.0
tags:
  - Swift
  - SDK
  - migration
testedOn: SwiftSDK 3.0.0
description: What changed in TelemetryDeck SwiftSDK 3.0 and how to update your code.
lead: SwiftSDK 3.0 replaces signal enrichers with processors, requires a namespace, and makes the API async. Here's how to migrate.
order: 200
---

## Platform requirements

SwiftSDK 3.0 raises minimum deployment targets:

| Platform | V2 | V3 |
|---|---|---|
| iOS | 12 | 15 |
| macOS | 10.13 | 12 |
| watchOS | 5 | 8 |
| tvOS | 13 | 15 |
| visionOS | 1 | 1 |

Swift 6.2 and Xcode 26 are required.

## Breaking changes

### Namespace is required

`TelemetryDeck.Config` now requires a `namespace` parameter. You'll find your namespace in the TelemetryDeck Dashboard alongside your app ID.

=== "Before (V2)"

    ```swift
    let config = TelemetryDeck.Config(appID: "YOUR-APP-ID")
    TelemetryDeck.initialize(config: config)
    ```

=== "After (V3)"

    ```swift
    try await TelemetryDeck.initialize(
        appID: "YOUR-APP-ID",
        namespace: "YOUR-NAMESPACE"
    )
    ```

### Initialization is async

`initialize` is now `async throws`. Wrap it in a `Task` when calling from synchronous contexts like `init()`:

```swift
init() {
    Task {
        try? await TelemetryDeck.initialize(
            appID: "YOUR-APP-ID",
            namespace: "YOUR-NAMESPACE"
        )
    }
}
```

Events sent before initialization completes are buffered and delivered automatically.

### signal() → event()

The `signal` function is deprecated. Replace it with `event`:

=== "Before (V2)"

    ```swift
    TelemetryDeck.signal("buttonTapped")
    TelemetryDeck.signal("purchase", parameters: ["item": "widget"])
    ```

=== "After (V3)"

    ```swift
    await TelemetryDeck.event("buttonTapped")
    await TelemetryDeck.event("purchase", parameters: ["item": "widget"])
    ```

### Event methods are async

Event-sending methods are now `async`:

```swift
await TelemetryDeck.event("myEvent")
await TelemetryDeck.navigationPathChanged(from: "home", to: "settings")
await TelemetryDeck.errorOccurred(id: "ParseError")
await TelemetryDeck.setUserIdentifier("user@example.com")
```

`event()` also has a non-async version for synchronous code like button actions. It sends the event in the background:

```swift
Button("Tap") {
    TelemetryDeck.event("buttonTapped")
}
```

For the other methods, wrap the call in a `Task`.

### Configuration properties moved to initialize parameters

Properties that were set on `TelemetryDeck.Config` in V2 are now parameters of the `initialize` function:

=== "Before (V2)"

    ```swift
    let config = TelemetryDeck.Config(appID: "YOUR-APP-ID")
    config.defaultSignalPrefix = "App."
    config.defaultParameterPrefix = "MyApp."
    config.defaultParameters = {["theme": "dark"]}
    TelemetryDeck.initialize(config: config)
    ```

=== "After (V3)"

    ```swift
    try await TelemetryDeck.initialize(
        appID: "YOUR-APP-ID",
        namespace: "YOUR-NAMESPACE",
        eventPrefix: "App.",
        parameterPrefix: "MyApp.",
        defaultParameters: ["theme": "dark"]
    )
    ```

`sendNewSessionBeganSignal` is now `sendSessionStartedEvent`. `defaultParameters` is a fixed value set at startup instead of a closure. For values that change while the app runs, use a [custom processor](swift-custom-processors.md).

### Typed parameters

Parameters are no longer `[String: String]`. The new `EventParameters` type accepts `String`, `Bool`, `Int`, `Double`, `UUID`, and `Date` values, as well as arrays of these:

=== "Before (V2)"

    ```swift
    TelemetryDeck.signal("event", parameters: [
        "count": "\(items.count)",
        "premium": isPremium ? "true" : "false"
    ])
    ```

=== "After (V3)"

    ```swift
    await TelemetryDeck.event("event", parameters: [
        "count": items.count,
        "premium": isPremium
    ])
    ```

The deprecated `signal()` still accepts `[String: String]`. To pass an existing `[String: String]` dictionary to `event()`, wrap it in `EventParameters(dictionary)`.

### Duration methods renamed

=== "Before (V2)"

    ```swift
    TelemetryDeck.startDurationSignal("loading")
    TelemetryDeck.stopAndSendDurationSignal("loading")
    TelemetryDeck.cancelDurationSignal("loading")
    ```

=== "After (V3)"

    ```swift
    await TelemetryDeck.startDurationEvent("loading")
    await TelemetryDeck.stopAndSendDurationEvent("loading")
    await TelemetryDeck.cancelDurationEvent("loading")
    ```

### updateDefaultUserID → setUserIdentifier

=== "Before (V2)"

    ```swift
    TelemetryDeck.updateDefaultUserID(to: "user@example.com")
    ```

=== "After (V3)"

    ```swift
    await TelemetryDeck.setUserIdentifier("user@example.com")
    ```

### Purchases no longer take a StoreKit transaction

The purchase presets now take the product details directly. The SDK also no longer detects trial conversions on its own, so call `freeTrialStarted` and `convertedFromTrial` yourself.

=== "Before (V2)"

    ```swift
    TelemetryDeck.purchaseCompleted(transaction: transaction)
    ```

=== "After (V3)"

    ```swift
    await TelemetryDeck.purchaseCompleted(
        productID: product.id,
        type: .subscription,
        price: product.price,
        currencyCode: product.priceFormatStyle.currencyCode
    )
    ```

## Removed APIs

| Removed | Replacement |
|---|---|
| `TelemetryManager.shared` | Use static methods on `TelemetryDeck` |
| `TelemetryClient` (typealias) | `TelemetryDeck` |
| `TelemetryManagerConfiguration` | `TelemetryDeck.Config` or `initialize(appID:namespace:...)` |
| `SignalEnricher` protocol, `metadataEnrichers` | `EventProcessor` protocol |
| `configuration.telemetryAllowDebugBuilds` | `testMode` parameter in `initialize` |
| `configuration.analyticsDisabled` | `setAnalyticsDisabled(_:)` |
| `configuration.logHandler` | `logger` parameter in `initialize(configuration:...)` |
| `configuration.urlSession` | `DefaultEventTransmitter(urlSession:)` |
| `requestImmediateSync()` | `flush()` |
| `generateNewSession()` | `newSession()` |
| `TelemetryClient` library (Objective-C) | None |
| CocoaPods | Swift Package Manager |

## Enrichers → Processors

The V2 `SignalEnricher` protocol (set via `metadataEnrichers`) is replaced by the `EventProcessor` protocol. The new model is a middleware chain where each processor calls `next` to pass control downstream.

If you wrote custom enrichers, see [Writing Custom Processors](swift-custom-processors.md) for the new approach.

## Data migration

The SDK includes an automatic `V2DataMigrator` that converts V2 session data (stored in UserDefaults) to the V3 format on first launch. No action needed — your users' session continuity and retention metrics are preserved.

## Payload format

Event payloads are now typed JSON. Values are sent as native `bool`, `int`, `double`, `string`, or arrays of these. V2 sent everything as strings. If you have server-side code parsing payloads, update it to handle typed values.
