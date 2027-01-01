# FulfillmentDetails

Details about how the business fulfills orders.


## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `HasPhysicalGoods`                                              | *bool*                                                          | :heavy_check_mark:                                              | Whether the business sells physical goods.                      |
| `IsShippingProduct`                                             | *bool*                                                          | :heavy_check_mark:                                              | Whether the business ships products to its customers.           |
| `ShipmentDurationDays`                                          | *long*                                                          | :heavy_check_mark:                                              | The typical number of days it takes to ship an order.           |
| `ReturnPolicy`                                                  | [ReturnPolicyType](../../Models/Components/ReturnPolicyType.md) | :heavy_check_mark:                                              | The business's return policy.                                   |