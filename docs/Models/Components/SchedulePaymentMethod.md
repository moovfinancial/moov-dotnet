# SchedulePaymentMethod


## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            | Example                                                |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `PaymentMethodID`                                      | *string*                                               | :heavy_check_mark:                                     | N/A                                                    | c520f1b9-0ba7-42f5-b977-248cdbe41c69                   |
| `AchDetails`                                           | [AchDetails](../../Models/Components/AchDetails.md)    | :heavy_minus_sign:                                     | ACH-specific options to apply to scheduled transfers.  |                                                        |
| `CardDetails`                                          | [CardDetails](../../Models/Components/CardDetails.md)  | :heavy_minus_sign:                                     | Card-specific options to apply to scheduled transfers. |                                                        |