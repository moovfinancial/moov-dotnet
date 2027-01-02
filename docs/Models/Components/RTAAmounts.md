# RTAAmounts

The amounts involved in an authorization. An amount is omitted when it does not apply.


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `Requested`                                                           | [AmountDecimal](../../Models/Components/AmountDecimal.md)             | :heavy_minus_sign:                                                    | The currency-converted transaction amount to decide on.               |
| `Transaction`                                                         | [AmountDecimal](../../Models/Components/AmountDecimal.md)             | :heavy_minus_sign:                                                    | The amount in the currency the merchant submitted the transaction in. |
| `Billing`                                                             | [AmountDecimal](../../Models/Components/AmountDecimal.md)             | :heavy_minus_sign:                                                    | The amount in the currency the cardholder is billed in.               |
| `Settlement`                                                          | [AmountDecimal](../../Models/Components/AmountDecimal.md)             | :heavy_minus_sign:                                                    | The amount in the currency the transaction settles in.                |
| `Fees`                                                                | [AmountDecimal](../../Models/Components/AmountDecimal.md)             | :heavy_minus_sign:                                                    | Fees charged on the transaction.                                      |
| `Cashback`                                                            | [AmountDecimal](../../Models/Components/AmountDecimal.md)             | :heavy_minus_sign:                                                    | The cashback amount.                                                  |
| `Cumulative`                                                          | [AmountDecimal](../../Models/Components/AmountDecimal.md)             | :heavy_minus_sign:                                                    | The running total of amounts for the authorization so far.            |