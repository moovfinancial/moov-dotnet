# SimulationVerificationData

Address verification (AVS) data that the merchant sends with the authorization.

When provided, at least one of `address` or `postalCode` must be set.

Moov compares this data with the card's billing address, the account's address,
and the authorized user's address if there is one.

The result is in `avsResult` on the corresponding authorization and its activity record.

To get a match, send values that match one of those addresses. You cannot request a specific result directly.


## Fields

| Field                                                                                                                        | Type                                                                                                                         | Required                                                                                                                     | Description                                                                                                                  | Example                                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `Address`                                                                                                                    | *string*                                                                                                                     | :heavy_minus_sign:                                                                                                           | The street address as one line. If there is a second line, such as an apartment or suite number, include it after the first. | 123 Main St, Suite 400                                                                                                       |
| `PostalCode`                                                                                                                 | *string*                                                                                                                     | :heavy_minus_sign:                                                                                                           | The five-digit postal code.                                                                                                  | 94107                                                                                                                        |