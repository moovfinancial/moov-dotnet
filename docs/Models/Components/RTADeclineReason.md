# RTADeclineReason

Why a card authorization was declined. Some reasons can only come from Moov,
while others can come from either the integrator or Moov.

## Example Usage

```csharp
using Moov.Sdk.Models.Components;

var value = RTADeclineReason.InvalidCard;
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `InvalidCard`                 | invalid-card                  |
| `ExpiredCard`                 | expired-card                  |
| `CryptogramFailed`            | cryptogram-failed             |
| `CvvMismatch`                 | cvv-mismatch                  |
| `IncorrectPin`                | incorrect-pin                 |
| `PinTriesExceeded`            | pin-tries-exceeded            |
| `CardClosed`                  | card-closed                   |
| `CardPaused`                  | card-paused                   |
| `LostCard`                    | lost-card                     |
| `StolenCard`                  | stolen-card                   |
| `SanctionsMatch`              | sanctions-match               |
| `InsufficientFunds`           | insufficient-funds            |
| `ExceedsAmountLimit`          | exceeds-amount-limit          |
| `ExceedsFrequencyLimit`       | exceeds-frequency-limit       |
| `TransactionNotPermitted`     | transaction-not-permitted     |
| `MerchantBlocked`             | merchant-blocked              |
| `SuspectedFraud`              | suspected-fraud               |
| `AvsMismatch`                 | avs-mismatch                  |
| `AccountClosed`               | account-closed                |
| `DoNotHonor`                  | do-not-honor                  |
| `StopPayment`                 | stop-payment                  |
| `RevokeMerchantAuthorization` | revoke-merchant-authorization |
| `RevokeAllAuthorizations`     | revoke-all-authorizations     |
| `Other`                       | other                         |