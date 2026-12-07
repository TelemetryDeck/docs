---
title: User Agent Parameters
tags:
- web analytics
- user agent
---

## Introduction

Web analytics have their own sets of parameters that are usually determined by the web ingest api when you send events from the Web SDK. However, you can send these with any SDK and they will show up in the web analytics dashboard.
By default the web SDK will send events of type pageView.

Following are parameters with data extracted from user agent string. Each parameter has an old name without a namespace. Most parameters also have a namespaced name. The server sends both names with every web event. Use the namespaced names for new insights. See [Namespaced Names](../../ingest/default-parameters.md#namespaced-names) for the differences between the old and the new values.

Web SDK 3.0 and later read some values from the browser itself, for example the real system version. For these values the namespaced parameter holds the value from the browser, and the old name holds the value from the user agent string. See [Client Data](../../ingest/default-parameters.md#client-data) for the list.

## Parameters

**Name**: `systemVersion`</br>
**Type**: String</br>
**Description**: The version of the operating system.</br>
**Namespaced name**: `TelemetryDeck.Device.systemVersion`

**Name**: `majorSystemVersion`</br>
**Type**: String</br>
**Description**: The major version of the operating system.</br>
**Namespaced name**: `TelemetryDeck.Device.systemMajorVersion`

**Name**: `majorMinorSystemVersion`</br>
**Type**: String</br>
**Description**: The major and minor version of the operating system.</br>
**Namespaced name**: `TelemetryDeck.Device.systemMajorMinorVersion`

**Name**: `platform`</br>
**Type**: String</br>
**Description**: The platform of the device (macOS, iOS, Windows, etc.).</br>
**Namespaced name**: `TelemetryDeck.Device.platform` and `TelemetryDeck.Device.operatingSystem`

**Name**: `modelName`</br>
**Type**: String</br>
**Description**: The model name of the device.</br>
**Namespaced name**: `TelemetryDeck.Device.brand` and `TelemetryDeck.Device.modelName`

**Name**: `browser`</br>
**Type**: String</br>
**Description**: The browser family.</br>
**Namespaced name**: `TelemetryDeck.Web.Browser.name`

**Name**: `browserVersion`</br>
**Type**: String</br>
**Description**: The browser version.</br>
**Namespaced name**: `TelemetryDeck.Web.Browser.Version.full`, `TelemetryDeck.Web.Browser.Version.major` and `TelemetryDeck.Web.Browser.Version.majorMinor`

**Name**: `device`</br>
**Type**: String</br>
**Description**: The type of device.

**Name**: `isMobile`</br>
**Type**: Bool</br>
**Description**: Information whether the device is a mobile device.</br>
**Namespaced name**: `TelemetryDeck.Device.formFactor` with the value `phone`

**Name**: `isTablet`</br>
**Type**: Bool</br>
**Description**: Information whether the device is a tablet.</br>
**Namespaced name**: `TelemetryDeck.Device.formFactor` with the value `tablet`

**Name**: `isTouchCapable`</br>
**Type**: Bool</br>
**Description**: Information whether the device is touch capable.</br>
**Namespaced name**: `TelemetryDeck.Device.isTouchCapable`

**Name**: `isDesktop`</br>
**Type**: Bool</br>
**Description**: Information whether the device is a desktop.</br>
**Namespaced name**: `TelemetryDeck.Device.formFactor` with the value `desktop`

**Name**: `isBot`</br>
**Type**: Bool</br>
**Description**: Information whether the device is a bot, extracted from the user agent string and additional heuristics.</br>
**Namespaced name**: `TelemetryDeck.Web.Bot.isBot`