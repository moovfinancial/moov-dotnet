# CreateReversalSimulationRequest


## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `AccountID`                                                                     | *string*                                                                        | :heavy_check_mark:                                                              | The Moov business account for which the card was issued.                        |
| `AuthorizationID`                                                               | *string*                                                                        | :heavy_check_mark:                                                              | The ID of the authorization to reverse.                                         |
| `Body`                                                                          | [CreateReversalSimulation](../../Models/Components/CreateReversalSimulation.md) | :heavy_minus_sign:                                                              | N/A                                                                             |