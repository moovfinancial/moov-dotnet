# RTAResponseStatus

Identifies what happened to the integrator's response to a request for an authorization decision.

## Example Usage

```csharp
using Moov.Sdk.Models.Components;

var value = RTAResponseStatus.Received;
```


## Values

| Name           | Value          |
| -------------- | -------------- |
| `Received`     | received       |
| `Late`         | late           |
| `Timeout`      | timeout        |
| `Invalid`      | invalid        |
| `NotRequested` | not-requested  |