# RTAReplay

Request body to replay messages: Moov delivers them to the endpoint again.

Send exactly one of `messageIDs`, `authorizationID`, or a time range (`startDateTime` and `endDateTime`).
`statuses` can only be combined with a time range.


## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `MessageIDs`                                                                          | List<*string*>                                                                        | :heavy_minus_sign:                                                                    | The IDs of the messages to replay.                                                    |
| `AuthorizationID`                                                                     | *string*                                                                              | :heavy_minus_sign:                                                                    | Replay every message about this authorization.                                        |
| `StartDateTime`                                                                       | [DateTime](https://learn.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0) | :heavy_minus_sign:                                                                    | Inclusive start of the time range of messages to replay. Requires `endDateTime`.      |
| `EndDateTime`                                                                         | [DateTime](https://learn.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0) | :heavy_minus_sign:                                                                    | Exclusive end of the time range of messages to replay. Requires `startDateTime`.      |
| `Statuses`                                                                            | List<[RTADeliveryStatus](../../Models/Components/RTADeliveryStatus.md)>               | :heavy_minus_sign:                                                                    | Only replay messages with these delivery statuses. Defaults to all statuses.          |