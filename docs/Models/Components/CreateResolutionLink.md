# CreateResolutionLink

Request body for creating a resolution link.


## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `Recipient`                                                                                                  | [ResolutionLinkRecipient](../../Models/Components/ResolutionLinkRecipient.md)                                | :heavy_check_mark:                                                                                           | Contact information for the recipient of a resolution link. Provide either `email` or `phone`, but not both. |