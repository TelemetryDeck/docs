---
title: Deprecated Parameters
tags:
- deprecated parameters
---

## Introduction

Some parameters have been changed compared to earlier SDKs and others have been deleted. The following provides an overview of these two cases.

## Parameters

- These parameters have been replaced by other parameters:
<!-- Start_Parameter -->  
**Name**: `buildNumber`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.AppInfo.buildNumber`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `dartVersion`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.AppInfo.dartVersion`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `appVersion`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.AppInfo.version`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `architecture`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Device.architecture`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `brand`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Device.brand`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `modelName`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Device.modelName`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `operatingSystem`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Device.operatingSystem`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `platform`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Device.platform`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `majorSystemVersion`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Device.systemMajorVersion`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `majorMinorSystemVersion`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Device.systemMajorMinorVersion`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `systemVersion`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Device.systemVersion`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `extensionIdentifier`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.RunContext.extensionIdentifier`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `isAppStore`</br>
**Type**: Bool</br>
**Description**: Has been replaced by `TelemetryDeck.RunContext.isAppStore`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `isDebug`</br>
**Type**: Bool</br>
**Description**: Has been replaced by `TelemetryDeck.RunContext.isDebug`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `isSimulator`</br>
**Type**: Bool</br>
**Description**: Has been replaced by `TelemetryDeck.RunContext.isSimulator`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `isTestFlight`</br>
**Type**: Bool</br>
**Description**: Has been replaced by `TelemetryDeck.RunContext.isTestFlight`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `locale`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.RunContext.locale`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `targetEnvironment`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.RunContext.targetEnvironment`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `telemetryClientVersion`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.SDK.nameAndVersion`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `NewSessionBegan`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Session.started`.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `newSessionBegan`</br>
**Type**: String</br>
**Description**: Has been replaced by `TelemetryDeck.Session.started`.
<!-- End_Parameter -->  

- The following parameters have been deleted as they were sending too many events:
<!-- Start_Parameter -->  
**Name**: ActivityCreated</br>
**Type**: String</br>
**Description**: Has been deleted.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: ActivityDestroyed</br>
**Type**: String</br>
**Description**: Has been deleted.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: ActivityPaused</br>
**Type**: String</br>
**Description**: Has been deleted.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: ActivityResumed</br>
**Type**: String</br>
**Description**: Has been deleted.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: ActivitySaveInstanceState</br>
**Type**: String</br>
**Description**: Has been deleted.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: ActivityStarted</br>
**Type**: String</br>
**Description**: Has been deleted.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: ActivityStopped</br>
**Type**: String</br>
**Description**: Has been deleted.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: AppBackground</br>
**Type**: String</br>
**Description**: Has been deleted.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: AppForeground</br>
**Type**: String</br>
**Description**: Has been deleted.
<!-- End_Parameter -->  