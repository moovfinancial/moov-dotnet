# RTAAdvice

Details of a decision the card network made without asking Moov.


## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `NetworkResponseCode`                                                           | *string*                                                                        | :heavy_minus_sign:                                                              | The raw response code the card network returned.                                |
| `StandIn`                                                                       | *bool*                                                                          | :heavy_check_mark:                                                              | Indicates whether the card network decided through its own stand-in processing. |