---
title: API Parameters
tags:
- app analytics
- web analytics
---

## Introduction

API Parameters provide information about which TelemetryDeck API this signal was sent to.

## Parameters
<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.API.Ingest.version`</br>
**Type**: String</br>
**Description**: The Ingest API Version this signal was sent to. This will get overwritten by the ingest API server.
<!-- End_Parameter -->  

<!-- Start_Parameter -->  
**Name**: `TelemetryDeck.API.namespace`</br>
**Type**: String</br>
**Description**: The namespace in which to store your data. This usually gets set by the ingest API server when you call it via the `/v2/namespace/<namespace>/` or `/v3/<namespace>/` endpoint.
<!-- End_Parameter -->  