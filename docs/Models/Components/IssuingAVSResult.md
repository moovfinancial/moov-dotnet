# IssuingAVSResult

The result of Moov's address verification (AVS) check.

## Example Usage

```csharp
using Moov.Sdk.Models.Components;

var value = IssuingAVSResult.FullMatch;
```


## Values

| Name               | Value              |
| ------------------ | ------------------ |
| `FullMatch`        | full-match         |
| `AddressMatchOnly` | address-match-only |
| `PostalMatchOnly`  | postal-match-only  |
| `NoMatch`          | no-match           |
| `NotRequested`     | not-requested      |
| `Unavailable`      | unavailable        |
| `NotChecked`       | not-checked        |