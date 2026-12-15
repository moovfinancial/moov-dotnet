# RTASigningSecret

A secret Moov uses to sign real-time authorization messages (`X-Moov-Signature`).

Moov signs each message with the `primary` secret and, when one exists, the `secondary` secret, one signature for each.

A message is valid if any signature matches a non-retired secret you have, so you can deploy a new secret at any time after you generate it.


## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `SigningSecretID`                                                                     | *string*                                                                              | :heavy_check_mark:                                                                    | N/A                                                                                   |
| `Status`                                                                              | [RTASigningSecretStatus](../../Models/Components/RTASigningSecretStatus.md)           | :heavy_check_mark:                                                                    | Where a signing secret is in its rotation.                                            |
| `CreatedOn`                                                                           | [DateTime](https://learn.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0) | :heavy_check_mark:                                                                    | N/A                                                                                   |
| `RetiredOn`                                                                           | [DateTime](https://learn.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0) | :heavy_minus_sign:                                                                    | N/A                                                                                   |