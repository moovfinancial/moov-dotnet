# CardPaymentRefundProcessingDetails


## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `NetworkTransactionID`                                                              | *string*                                                                            | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `FailureCode`                                                                       | [CardTransactionFailureCode](../../Models/Components/CardTransactionFailureCode.md) | :heavy_minus_sign:                                                                  | N/A                                                                                 |
| `FailureDescription`                                                                | *string*                                                                            | :heavy_minus_sign:                                                                  | A user-friendly description about the failure. Present only if failureCode is set.  |