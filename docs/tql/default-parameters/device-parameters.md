---
title: Device Parameters
tags:
- app analytics
- user devices
---

## Introduction

Device Parameters provide information about the device running the application, such as operating system, model name, or architecture.

## Parameters
<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.architecture`</br>
**Type**: String</br>
**Description**: The architecture of the device.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.modelName`</br>
**Type**: String</br>
**Description**: The model name of the device.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.operatingSystem`</br>
**Type**: String</br>
**Description**: The operating system of the device.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.orientation`</br>
**Type**: String</br>
**Description**: The orientation of the device.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.platform`</br>
**Type**: String</br>
**Description**: The platform of the device.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.screenResolutionHeight`</br>
**Type**: Double</br>
**Description**: The height of the screen in points.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.screenResolutionWidth`</br>
**Type**: Double</br>
**Description**: The width of the screen in points.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.screenScaleFactor`</br>
**Type**: Double</br>
**Description**: The scale factor to calculate pixels from points (e.g. 2.0 for Retina).
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.systemMajorMinorVersion`</br>
**Type**: String</br>
**Description**: The major and minor version of the operating system.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.systemMajorVersion`</br>
**Type**: String</br>
**Description**: The major version of the operating system.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.systemVersion`</br>
**Type**: String</br>
**Description**: The version of the operating system.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.timeZone`</br>
**Type**: String</br>
**Description**: The time zone of the device i.e. for example ‘UTC+1’.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.screenDensity`</br>
**Type**: Double</br>
**Description**: The screen density of the device.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.brand`</br>
**Type**: String</br>
**Description**: The brand of the device (by default included in Kotlin SDK / not included in Swift SDK etc.).
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.Screens.Primary.width`</br>
**Type**: Int</br>
**Description**: The width of the primary screen in pixels.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.Screens.Primary.height`</br>
**Type**: Int</br>
**Description**: The height of the primary screen in pixels.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.Screens.Primary.resolution`</br>
**Type**: String</br>
**Description**: The width and height of the primary screen in pixels, e.g. `1290,2796`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.Screens.All.width`</br>
**Type**: Array of Int</br>
**Description**: The widths of all connected screens in pixels.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.Screens.All.height`</br>
**Type**: Array of Int</br>
**Description**: The heights of all connected screens in pixels.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.Screens.All.resolution`</br>
**Type**: Array of String</br>
**Description**: The resolutions of all connected screens, in the same format as `Primary.resolution`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.Device.Screens.All.count`</br>
**Type**: Int</br>
**Description**: The number of connected screens.
<!-- End_Parameter -->  