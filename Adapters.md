This page describes the ExpressPay Flutter SDK adapters.

## Adapters

Adapter maps the raw Payment Platform API Action to the native SDK method.

All the adapters listed in the `ExpressPayAdapters` class, and you can reference to this class instance as below.

For example, to acquire the `SALE` adapter, `reference` as:
```dart
ExpresspaySdk.instance.ADAPTER.SALE
```

The acquiring of each Adapter will check the ExpressPaySDK initialization status.

The exception `"ExpressPay SDK is not configured"` will be thrown in case of failed initialization.

This is the list of all possible ExpressPay SDK Adapters:

| Adapter | Description |
|-|-|
| [`ExpressPaySaleAdapter`](https://github.com/a2zZuhaib/expresspay-flutter-sdk/wiki/SALE) | Creates SALE or AUTH transaction |
| [`ExpressPayCaptureAdapter`](https://github.com/a2zZuhaib/expresspay-flutter-sdk/wiki/CAPTURE) | Creates CAPTURE transaction |
| [`ExpressPayCreditVoidAdapter`](https://github.com/a2zZuhaib/expresspay-flutter-sdk/wiki/CREDITVOID) | Creates REVERSAL or REFUND transaction |
| [`ExpressPayGetTransactionStatusAdapter`](https://github.com/a2zZuhaib/expresspay-flutter-sdk/wiki/GET_TRANS_STATUS) | Gets status of the transaction in Payment Platform |
| [`ExpressPayGetTransactionDetailsAdapter`](https://github.com/a2zZuhaib/expresspay-flutter-sdk/wiki/GET_TRANS_DETAILS) | Gets details of the order from Payment platform |
| [`ExpressPayRecurringSaleAdapter`](https://github.com/a2zZuhaib/expresspay-flutter-sdk/wiki/RECURRING_SALE) | Creates SALE or AUTH transaction using previously used cardholder data |

#### [Go to Models](https://github.com/a2zZuhaib/expresspay-flutter-sdk/wiki/Models)