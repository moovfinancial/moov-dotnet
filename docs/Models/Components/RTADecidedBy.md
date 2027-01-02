# RTADecidedBy

Identifies who made the decision on a card authorization.

## Example Usage

```csharp
using Moov.Sdk.Models.Components;

var value = RTADecidedBy.Integrator;
```


## Values

| Name              | Value             |
| ----------------- | ----------------- |
| `Integrator`      | integrator        |
| `MoovPreliminary` | moov-preliminary  |
| `MoovFallback`    | moov-fallback     |
| `MoovStip`        | moov-stip         |
| `MoovHardCheck`   | moov-hard-check   |