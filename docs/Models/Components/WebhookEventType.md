# WebhookEventType

The type of event that occurred.

## Example Usage

```csharp
using Moov.Sdk.Models.Components;

var value = WebhookEventType.Wildcard;
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `Wildcard`                   | *                            |
| `AccountCreated`             | account.created              |
| `AccountUpdated`             | account.updated              |
| `AccountDisconnected`        | account.disconnected         |
| `BalanceUpdated`             | balance.updated              |
| `BankAccountCreated`         | bankAccount.created          |
| `BankAccountUpdated`         | bankAccount.updated          |
| `BankAccountDeleted`         | bankAccount.deleted          |
| `CaptureUpdated`             | capture.updated              |
| `CancellationCreated`        | cancellation.created         |
| `CancellationUpdated`        | cancellation.updated         |
| `CardAutoUpdated`            | card.autoUpdated             |
| `CapabilityRequested`        | capability.requested         |
| `CapabilityUpdated`          | capability.updated           |
| `DisputeCreated`             | dispute.created              |
| `DisputeUpdated`             | dispute.updated              |
| `InvoiceCreated`             | invoice.created              |
| `InvoiceUpdated`             | invoice.updated              |
| `NetworkIDUpdated`           | networkID.updated            |
| `PaymentLinkCreated`         | paymentLink.created          |
| `PaymentLinkUpdated`         | paymentLink.updated          |
| `PaymentMethodEnabled`       | paymentMethod.enabled        |
| `PaymentMethodDisabled`      | paymentMethod.disabled       |
| `RefundCreated`              | refund.created               |
| `RefundUpdated`              | refund.updated               |
| `RepresentativeCreated`      | representative.created       |
| `RepresentativeUpdated`      | representative.updated       |
| `RepresentativeDeleted`      | representative.deleted       |
| `SweepCreated`               | sweep.created                |
| `SweepUpdated`               | sweep.updated                |
| `TerminalApplicationCreated` | terminalApplication.created  |
| `TerminalApplicationUpdated` | terminalApplication.updated  |
| `TicketCreated`              | ticket.created               |
| `TicketUpdated`              | ticket.updated               |
| `TicketMessageAdded`         | ticket.messageAdded          |
| `TransferCreated`            | transfer.created             |
| `TransferUpdated`            | transfer.updated             |
| `WalletCreated`              | wallet.created               |
| `WalletUpdated`              | wallet.updated               |
| `WalletTransactionUpdated`   | walletTransaction.updated    |
| `BillingStatementCreated`    | billingStatement.created     |
| `AuthorizationExpiring`      | authorization.expiring       |
| `EventTest`                  | event.test                   |