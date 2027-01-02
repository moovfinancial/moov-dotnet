# RTAMetadata

Key-value pairs the integrator has stored on each resource involved in the authorization.


## Fields

| Field                               | Type                                | Required                            | Description                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------- | ----------------------------------- |
| `Account`                           | Dictionary<String, *string*>        | :heavy_minus_sign:                  | Metadata stored on the account.     |
| `Card`                              | Dictionary<String, *string*>        | :heavy_minus_sign:                  | Metadata stored on the card.        |
| `Cardholder`                        | Dictionary<String, *string*>        | :heavy_minus_sign:                  | Metadata stored on the cardholder.  |
| `Transaction`                       | Dictionary<String, *string*>        | :heavy_minus_sign:                  | Metadata stored on the transaction. |