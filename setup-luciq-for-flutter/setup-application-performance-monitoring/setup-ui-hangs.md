---
description: >-
  This page helps you get started with Luciq's UI hangs monitoring on Flutter,
  understand its definition, apdex calculation, and customize your UI traces.
icon: pause
---

# Setup UI Hangs

Luciq automatically captures any UI hangs happening in your app. A hang is when the app isn't responding to the user's input for more than **250 ms**.

The SDK automatically groups and aggregates data based on the screen name, which is the name you set for your Screen Widget when navigating. A visit starts whenever a navigation call is triggered. Screen visits are referred to as Auto UI Traces. You can create Custom UI Traces as explained below or via the link to custom traces section.

For every screen visit, the SDK reports the duration percentage during which the user encountered UI hangs. Example:

* A user visits your home screen and stays there for 10000 ms.
* During this screen visit, they encountered three hang incidents. The first one lasted 250 ms, the second one lasted 300 ms, and the last one lasted 400 ms. The accumulative hang duration for this screen visit is `250 + 300 + 400 = 950 ms`. That means the hang % is `950 / 10000 = 9.5%`.

{% hint style="warning" %}
🚧 Enabling UI Hangs to be Tracked

In order to allow UI Hangs to be tracked, you'll need to follow the steps mentioned in the Repro Steps page: [flutter-repro-steps#setting-up-repro-steps](/broken/pages/fcad1ba911205b4de6bbdbe29b5bdcfa6d06d86c#setting-up-repro-steps).
{% endhint %}

### Custom UI Traces

If you need more control over how occurrences are grouped, you can create your own groups with custom names by using the start and stop APIs.

Notes:

* You can run only **one** custom UI trace at a time; a trace must be ended before a new one can be started.
* The SDK will end any occurrence that wasn't explicitly ended via the end API.

{% hint style="info" %}
Please note that Custom UI Traces do not interfere with Automatic UI Traces; both can run in parallel.
{% endhint %}

#### Start Custom UI Trace

Use this API to mark the start of a UI trace occurrence. It takes a trace name that is used to aggregate data for related occurrences.

Important constraints:

* Trace **name** can be up to **150 characters**. Any extra characters are truncated.
* Trace name can't be nil or an empty string.
* Avoid adding any of these special characters: \[, (, ), =, {, }, <, >, /, , ] (commas not included). They will be replaced with `_`.
* Starting a new trace must be done after initializing the SDK.

{% code title="Dart" %}
```dart
APM.startUITrace('trace_name');
```
{% endcode %}

#### End Custom UI Trace

Use this API to end the trace occurrence that you previously started:

{% code title="Dart" %}
```dart
APM.endUITrace();
```
{% endcode %}

### Disabling/Enabling Automatic UI Traces

When APM is enabled in your account, Luciq collects UI hangs out of the box. If needed, you can disable or enable automatic UI traces by calling the following API after initializing the SDK.

{% code title="Dart" %}
```dart
// Enable Auto UI Traces
APM.setAutoUITraceEnabled(true);

// Disable Auto UI Traces
APM.setAutoUITraceEnabled(false);
```
{% endcode %}

{% hint style="info" %}
Please note that this API does **not** control Custom UI Traces that you have created; it only toggles Automatic UI Traces on/off.
{% endhint %}
