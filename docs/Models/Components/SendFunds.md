# SendFunds

Underwriting data for the send-funds capabilities, grouped by payment method.


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `Ach`                                                                   | [SendFundsAch](../../Models/Components/SendFundsAch.md)                 | :heavy_minus_sign:                                                      | Underwriting data for the `send-funds.ach` capability.                  |
| `PushToCard`                                                            | [SendFundsPushToCard](../../Models/Components/SendFundsPushToCard.md)   | :heavy_minus_sign:                                                      | Underwriting data for the `send-funds.push-to-card` capability.         |
| `Rtp`                                                                   | [SendFundsRtp](../../Models/Components/SendFundsRtp.md)                 | :heavy_minus_sign:                                                      | Underwriting data for the `send-funds.rtp` capability.                  |
| `InstantBank`                                                           | [SendFundsInstantBank](../../Models/Components/SendFundsInstantBank.md) | :heavy_minus_sign:                                                      | Underwriting data for the `send-funds.instant-bank` capability.         |
| `Wire`                                                                  | [SendFundsWire](../../Models/Components/SendFundsWire.md)               | :heavy_minus_sign:                                                      | Underwriting data for the `send-funds.wire` capability.                 |