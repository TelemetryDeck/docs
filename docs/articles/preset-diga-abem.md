---
title: DiGA AbEM Performance Metrics
---

If your app qualifies as a DiGA (Digitale Gesundheits App), you are required to perform application-accompanying performance measurements ("anwendungsbegleitende Erfolgsmessung", or AbEM).

To use TelemetryDeck for AbEM, first contact support to buy the DiGA AbEM feature for your organization, then send the correct events via the SDK.

=== "Swift SDK 3"

    ```swift
    // Patient has signed up for treatment
    await TelemetryDeck.event(
        "TelemetryDeck.DIGA.Treatment.started",
        parameters: ["TelemetryDeck.DIGA.Treatment.payer": "statutoryInsurance"]
    )

    // Patient has entirely finished treatment successfully
    await TelemetryDeck.event("TelemetryDeck.DIGA.Treatment.finished")

    // Patient has started a therapeutic session
    await TelemetryDeck.startHeartbeatEvents(.minute)

    // Patient has finished a therapeutic session
    await TelemetryDeck.stopHeartbeatEvents()
    ```

=== "Kotlin SDK 7.4"

    ```kotlin
    // Patient has signed up for treatment
    TelemetryDeck.signal(
        "TelemetryDeck.DIGA.Treatment.started",
        params = mapOf("TelemetryDeck.DIGA.Treatment.payer" to "statutoryInsurance")
    )

    // Patient has entirely finished treatment successfully
    TelemetryDeck.signal("TelemetryDeck.DIGA.Treatment.finished")

    // Patient has started a therapeutic session
    TelemetryDeck.startHeartbeatEvents(HeartbeatFrequency.MINUTE)

    // Patient has finished a therapeutic session
    TelemetryDeck.stopHeartbeatEvents()
    ```

=== "Flutter SDK 5.1"

    ```dart
    // Patient has signed up for treatment
    Telemetrydecksdk.send(
      "TelemetryDeck.DIGA.Treatment.started",
      additionalPayload: {"TelemetryDeck.DIGA.Treatment.payer": "statutoryInsurance"},
    );

    // Patient has entirely finished treatment successfully
    Telemetrydecksdk.send("TelemetryDeck.DIGA.Treatment.finished");

    // Patient has started a therapeutic session
    Telemetrydecksdk.startHeartbeatEvents(HeartbeatFrequency.minute);

    // Patient has finished a therapeutic session
    Telemetrydecksdk.stopHeartbeatEvents();
    ```

=== "JavaScript SDK 3"

    ```javascript
    // Patient has signed up for treatment
    await td.event('TelemetryDeck.DIGA.Treatment.started', {
      'TelemetryDeck.DIGA.Treatment.payer': 'statutoryInsurance',
    });

    // Patient has entirely finished treatment successfully
    await td.event('TelemetryDeck.DIGA.Treatment.finished');

    // Patient has started a therapeutic session
    td.startHeartbeat('minute');

    // Patient has finished a therapeutic session
    td.stopHeartbeat();
    ```

## Required Events

You'll need to send these types of events to TelemetryDeck to correctly perform the performance measurements:

1. `TelemetryDeck.DIGA.Treatment.started` when a user signs up for treatment
2. `TelemetryDeck.DIGA.Treatment.finished` when a user successfully finishes treatment
3. Heartbeat events for every minute of actual therapeutic sessions

Note that you need to send all three types to perform a good measurement according to the AbEM regulations. Read on for details on how to implement them.

In this context, a treatment is defined as the entire period where the app is paid for by the health provider, not one session. The average user will have one treatment, not multiple.

## Treatment started and finished events

You'll need to let TelemetryDeck know that a user has **started their treatment** by sending a `TelemetryDeck.DIGA.Treatment.started` event once they have entered the treatment. This lets TelemetryDeck categorize users into clear cohorts, and distinguish the rare cases of multiple treatments per user.

If the user **cancels or abandons** their treatment, you don't need to send any more events. TelemetryDeck will notice the absence of events for this user automatically through the absence of heartbeat events.

If the user **successfully** finishes their treatment, send a `TelemetryDeck.DIGA.Treatment.finished` event. This will let TelemetryDeck know to count the user as successfully treated instead of an abandonment.

## Payer parameter

Send the parameter `TelemetryDeck.DIGA.Treatment.payer` with each `TelemetryDeck.DIGA.Treatment.started` event. It tells TelemetryDeck who pays for the treatment.

| Value                | Meaning                                                                                  |
| -------------------- | ---------------------------------------------------------------------------------------- |
| `statutoryInsurance` | A statutory health insurance pays for the treatment ("gesetzliche Krankenversicherung"). |
| `selfPayer`          | The patient pays for the treatment ("Selbstzahler").                                     |

The AbEM regulations ask for results without self-payers. TelemetryDeck therefore leaves treatments with the value `selfPayer` out of the AbEM report, and out of the number of redeemed prescriptions.

A start event without the parameter counts as `statutoryInsurance`. The data quality page of the DiGA AbEM dashboard shows how many patients have a start event without a payer value.

## Follow-up prescriptions

If a patient redeems a follow-up prescription ("Folgeverordnung"), send `TelemetryDeck.DIGA.Treatment.started` again for the same user. TelemetryDeck counts a treatment of a patient who has an earlier start event as a direct follow-up prescription. The AbEM report shows the number of these prescriptions, and leaves them out of its results, as the regulations ask.

## Heartbeat events

DiGA AbEM is based on how many minutes an application is actually used, and to accurately measure this on devices where the application could be forced to quit at any moment, we use individual heartbeat events. These heartbeats need to be sent at the beginning of every minute of actual therapeutic sessions. Use the SDK's convenience methods to send heartbeats.
