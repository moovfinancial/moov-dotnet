# NetworkIdentifierProgram

The card program for a network identifier. `card-present` is returned when a separate enabled card-present assignment exists; once consolidated into a single acquiring assignment, only `acquiring` is returned.

## Example Usage

```csharp
using Moov.Sdk.Models.Components;

var value = NetworkIdentifierProgram.Acquiring;
```


## Values

| Name          | Value         |
| ------------- | ------------- |
| `Acquiring`   | acquiring     |
| `Push`        | push          |
| `Pull`        | pull          |
| `CardPresent` | card-present  |