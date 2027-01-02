# RTAReversal

Details of an authorization reversal.


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `Type`                                                               | [RTAReversalType](../../Models/Components/RTAReversalType.md)        | :heavy_check_mark:                                                   | Indicates whether a reversal undoes all or part of an authorization. |
| `Amount`                                                             | [AmountDecimal](../../Models/Components/AmountDecimal.md)            | :heavy_minus_sign:                                                   | The amount reversed.                                                 |