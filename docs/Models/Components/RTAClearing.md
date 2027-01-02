# RTAClearing

Details of a clearing.


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `CaptureSequence`                                                                       | *int*                                                                                   | :heavy_minus_sign:                                                                      | The position of this clearing among the clearings for the authorization, starting at 1. |
| `IsFinalCapture`                                                                        | *bool*                                                                                  | :heavy_minus_sign:                                                                      | Whether this is the last clearing for the authorization.                                |
| `OriginalAuthorizationAmount`                                                           | [AmountDecimal](../../Models/Components/AmountDecimal.md)                               | :heavy_minus_sign:                                                                      | The amount of the original authorization.                                               |
| `RemainingHoldAmount`                                                                   | [AmountDecimal](../../Models/Components/AmountDecimal.md)                               | :heavy_minus_sign:                                                                      | The amount still held on the authorization after this clearing.                         |