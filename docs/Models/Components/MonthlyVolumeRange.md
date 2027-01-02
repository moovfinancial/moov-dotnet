# MonthlyVolumeRange

  The expected total dollar amount of transactions a business will process in a typical month, expressed as a range in US dollars.
  
  Each range includes its lower bound and excludes its upper bound. For example, `10k-50k` covers monthly volume of at least $10,000 and less than $50,000.

## Example Usage

```csharp
using Moov.Sdk.Models.Components;

var value = MonthlyVolumeRange.Under10k;
```


## Values

| Name                      | Value                     |
| ------------------------- | ------------------------- |
| `Under10k`                | under-10k                 |
| `Tenk50k`                 | 10k-50k                   |
| `Fiftyk100k`              | 50k-100k                  |
| `OneHundredk250k`         | 100k-250k                 |
| `TwoHundredAndFiftyk500k` | 250k-500k                 |
| `FiveHundredk1m`          | 500k-1m                   |
| `Onem5m`                  | 1m-5m                     |
| `Over5m`                  | over-5m                   |