# RTAMessageType

Identifies the kind of real-time authorization (RTA) message, which determines how to interpret the rest of the message.

## Example Usage

```csharp
using Moov.Sdk.Models.Components;

var value = RTAMessageType.AuthorizationRequest;
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `AuthorizationRequest`  | authorization-request   |
| `AuthorizationOutcome`  | authorization-outcome   |
| `AuthorizationAdvice`   | authorization-advice    |
| `AuthorizationReversal` | authorization-reversal  |
| `AuthorizationExpired`  | authorization-expired   |
| `Clearing`              | clearing                |
| `ClearingForcePost`     | clearing-force-post     |