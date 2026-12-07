---
title: Country & Region Parameters
tags:
- web analytics
- country and region
---

## Introduction

Web analytics have their own sets of parameters that are usually determined by the web ingest api when you send events from the Web SDK. However, you can send these with any SDK and they will show up in the web analytics dashboard.
By default the web SDK will send events of type pageView.

Following are parameters with information regarding country and / or region of users available for web analytics. Each parameter has an old name without a namespace. Most parameters also have a namespaced name. The server sends both names with every web event. Use the namespaced names for new insights. See [Namespaced Names](../../ingest/default-parameters.md#namespaced-names) for the differences between the old and the new values.

## Parameters

**Name**: `country.isoCode`</br>
**Type**: String</br>
**Description**: The ISO 3166-1 alpha-2 country code of the country, extracted from the origin IP address.</br>
**Namespaced name**: `TelemetryDeck.Location.countryCode`

**Name**: `country.isInEuropeanUnion`</br>
**Type**: Bool</br>
**Description**: Information whether the country is in the European Union, extracted from the origin IP address.</br>
**Namespaced name**: `TelemetryDeck.Location.isInEuropeanUnion`

**Name**: `continent.code`</br>
**Type**: String</br>
**Description**: The code of the continent, extracted from the origin IP address. E.g. EU, NA, SA, AS, AF, AN.</br>
**Namespaced name**: `TelemetryDeck.Location.continentCode`