
### Pay By Card
---

### ExpressCardPay
> **`ExpressCardPay` class allows you to implement payment via CREDIT/DEBIT CARD by following easy steps:**


**Step 1:  Create an instance of `ExpressCardPay`**
```dart
final expressCardPay = ExpressCardPay()
```


**Step 2:  Create an instance of `ExpressPaySaleOrder`**
```dart
 /* Required */
final order = ExpresspaySaleOrder(
    id:  ExpresspaySdk.instance.HELPER.generateUUID(),
    amount: 0.10,
    currency: "SAR",
    description: "Test Order"
)
```


**Step 3:  Create an instance of `ExpressPayPayerOptions` (Optional)**
```dart
/*
Optional
[if you don't want to pass these detail keep it nil ]
*/
final payerOptions = ExpresspayPayerOption( // Options
    middleName: "Muhammad Iqbal",
    birthdate: DateTime.parse("1987-03-30"),
    address2: "King Fahad Road",
    state: "Olaya"
)
```


**Step 4:  Create an instance of `ExpressPayPayer`**
```dart
/* Required (all fields are mandatory except `options`)*/
final payer = ExpresspayPayer(
    ip: "66.249.64.248"
    firstName: "Zohaib",
    lastName: "Kambrani",
    address: "Riyadh Olaya KSA",
    country: "SA",
    city: "Riyadh",
    zip: "12271",
    email: "a2zzuhaib@gmail.com",
    phone: "+966500409598",
    ip: "188.54.52.147", // Plugin to fetch your public IP -> https://pub.dev/packages/dart_ipify
    options: payerOptions // Optional
)
```


**Step 5: Set order, payer, payerOptions details** to the `ExpressCardPay` instance.
```dart
expressCardPay
    .setOrder(order)
    .setPayer(payer)
```

**Step 6: Set the callbacks** to the `ExpressCardPay` instance to notify you of the different statuses.
> `.onTransactionFailure(Function(ExpresspayTransactionDetailsSuccess response) callback)`
_This will be called when the process receives any type of failure during processing payment_  **(must inspect the 'response' before proceeding)**
```dart
expressCardPay
    .onTransactionFailure((response){
        print("onTransactionFailure.response ===> ${response.toString()}");
    })
```

> `.onTransactionSuccess(Function(ExpresspayTransactionDetailsSuccess response) callback)`
_This will be called when the process receives any type of failure during processing payment_  **(must inspect the 'response' before proceeding)**
```dart
expressCardPay
    .onTransactionSuccess((response){
        print("onTransactionSuccess.response ===> ${response.toString()}");
    })
```

> `.onError(Function(dynamic response) callback)`
_This will be called when the process receives any type of failure during processing payment_  **(must inspect the 'response' before proceeding)**
Facing Issue? [Call/Message](https://wa.me/966500409598) | [Email](mailto:a2zzuhaib@gmail.com)
```dart
expressCardPay
    .onError((error){
        print("onError.response ===> ${error.toString()}");
    })
```

**Step 7.1: Initialize/Start the Card Payment**
> `.initialize(BuildContext context)`
Facing Issue? [Call/Message](https://wa.me/966500409598) | [Email](mailto:a2zzuhaib@gmail.com)
```dart
expressCardPay
    .initialize(context)
```


