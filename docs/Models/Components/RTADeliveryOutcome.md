# RTADeliveryOutcome

The result of a delivery attempt.

## Example Usage

```csharp
using Moov.Sdk.Models.Components;

var value = RTADeliveryOutcome.Delivered;
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `Delivered`       | delivered         |
| `Throttled`       | throttled         |
| `SetupError`      | setup-error       |
| `Rejected`        | rejected          |
| `ServerError`     | server-error      |
| `Timeout`         | timeout           |
| `TlsError`        | tls-error         |
| `ConnectionError` | connection-error  |