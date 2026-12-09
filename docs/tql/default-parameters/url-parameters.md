---
title: URL Parameters
tags:
- web analytics
- url
---

## Introduction

Web analytics have their own sets of parameters that are usually determined by the web ingest api when you send events from the Web SDK. However, you can send these with any SDK and they will show up in the web analytics dashboard.
By default the web SDK will send events of type pageView.

Following are parameters including the URL and information extracted from the URL. Each parameter has an old name without a namespace. Most parameters also have a namespaced name. The server sends both names with every web event. Use the namespaced names for new insights. See [Namespaced Names](../../ingest/default-parameters.md#namespaced-names) for the differences between the old and the new values.

## Parameters

**Name**: `url`</br>
**Type**: String</br>
**Description**: The URL of the page, e.g. [https://example.com/about](https://example.com/about).</br>
**Namespaced name**: `TelemetryDeck.Web.Page.url`

**Name**: `host`</br>
**Type**: String</br>
**Description**: The host portion of the URL, e.g. example.com.</br>
**Namespaced name**: `TelemetryDeck.Web.Page.host`

**Name**: `path`</br>
**Type**: String</br>
**Description**: The path portion of the URL, e.g. /about or /blog/my-post.</br>
**Namespaced name**: `TelemetryDeck.Web.Page.path`

**Name**: `scheme`</br>
**Type**: String</br>
**Description**: The scheme portion of the URL, e.g. https.</br>
**Namespaced name**: `TelemetryDeck.Web.Page.scheme`

**Name**: `referrer`</br>
**Type**: String</br>
**Description**: The referrer of the page, e.g. [https://example.com](https://example.com/).</br>
**Namespaced name**: `TelemetryDeck.Web.Referrer.url`

**Name**: `TelemetryDeck.Navigation.identifier`</br>
**Type**: String</br>
**Description**: String that uniquely identifies the navigation in the format referrer -> url.

**Name**: `combinedSource`</br>
**Type**: String</br>
**Description**: The value of either ref, source, utm_source or src in that order of preference.</br>
**Namespaced name**: `TelemetryDeck.Web.Campaign.source`

**Name**: `ref`</br>
**Type**: String</br>
**Description**: The value of the ref.

**Name**: `source`</br>
**Type**: String</br>
**Description**: The value of source.

**Name**: `utm_source`</br>
**Type**: String</br>
**Description**: The Urchin Tracking Module – Source.

**Name**: `src`</br>
**Type**: String</br>
**Description**: The value of src.

**Name**: `utm_medium`</br>
**Type**: String</br>
**Description**: The Urchin Tracking Module – Medium.</br>
**Namespaced name**: `TelemetryDeck.Web.Campaign.medium`

**Name**: `utm_campaign`</br>
**Type**: String</br>
**Description**: The Urchin Tracking Module – Campaign.</br>
**Namespaced name**: `TelemetryDeck.Web.Campaign.name`

**Name**: `utm_term`</br>
**Type**: String</br>
**Description**: The Urchin Tracking Module – Term.</br>
**Namespaced name**: `TelemetryDeck.Web.Campaign.term`

**Name**: `utm_content`</br>
**Type**: String</br>
**Description**: The Urchin Tracking Module – Content.</br>
**Namespaced name**: `TelemetryDeck.Web.Campaign.content`

**Name**: `MSCLKID`</br>
**Type**: String</br>
**Description**: The Microsoft Click ID.</br>
**Namespaced name**: `TelemetryDeck.Web.Campaign.microsoftClickID`

**Name**: `GCLID`</br>
**Type**: String</br>
**Description**: The Google Click Identifier.</br>
**Namespaced name**: `TelemetryDeck.Web.Campaign.googleClickID`