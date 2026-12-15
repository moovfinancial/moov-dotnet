# TicketPaymentReport

A payment report that a ticket was created from.


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `Reason`                                                                                | *string*                                                                                | :heavy_check_mark:                                                                      | Why the payment was reported, such as `sent-by-mistake` or `suspected-scam`.            |
| `Subreason`                                                                             | *string*                                                                                | :heavy_minus_sign:                                                                      | A more specific reason, such as `wrong-person` or `wrong-amount` for `sent-by-mistake`. |
| `PaymentID`                                                                             | *string*                                                                                | :heavy_check_mark:                                                                      | ID of the reported payment.                                                             |
| `PaymentType`                                                                           | [TicketPaymentType](../../Models/Components/TicketPaymentType.md)                       | :heavy_check_mark:                                                                      | Whether the reported payment is a payout or a request.                                  |