---
### ApplePay
---

> **`ApplePay Configuration`**
Before starting, the ApplePay implementation makes sure you have enabled the ApplePay capability to your project and configured the ApplePay to your developer account.
- Request the `ExpressPay` or `LogIn to your bank merchant account` and download the CSR  to generate **`ApplePay Processing Certificate`** on your developer account by following [Instructions](https://developer.apple.com/library/archive/ApplePay_Guide/Configuration.html)
- Download and send the generated Certificate to ExpressPay
- Important: Use the same developer account and merchant id.

### ExpressApplePay
> **`ExpressApplePay` class allows you to implement payment via Apple Pay by following easy steps:**


**Step 1:  Create an instance of `ExpressApplePay`**
```dart
final expressApplePay = ExpressApplePay()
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


**Step 4:  ApplePay merchant identifier**
The merchant identifier should be configured to the apple developer account and into your project [Guide](https://developer.apple.com/library/archive/ApplePay_Guide/Configuration.html)

- [ ] Important: Request the ExpressPay to provide the bank-provided CSR to generate the `ApplePay Processing Certificate` on the above guide
- [ ] Important: Use the same developer account and merchant id.

```
final APPLEPAY_MERCHANT_ID = "<your configured merchant it at apple developer account>"
```


**Step 5: Set order, payer, payerOptions, merchant identifier details** to the `ExpressApplePay` instance.
```dart
expressCardPay
    .setOrder(order)
    .setPayer(payer)
    .setApplePayMerchantID(APPLE_PAY_MERCHANT_ID)
```

**Step 6: Set the callbacks** to the `ExpressApplePay` instance to notify you of the different statuses.

> `.onAuthentication(Function(Map response) callback)`
_This will be called when the ApplePay verifies the user authentication by FaceID, TouchID or Passcode_
```
expressApplePay
    .onAuthentication((response){
        print("onAuthentication.response ===> ${response.toString()}");    
    })
```


> `onTransactionFailure(Function(Map response) callback)`
_This will be called when the process receive any type of failure during processing payment_  **(must inspect the 'response' before proceed)**
```
expressApplePay
    .onTransactionFailure((response){
        print("onTransactionSuccess.response ===> ${response.toString()}");
    })
```

> `.onTransactionSuccess(Function(Map response) callback)`
_This will be called when the process is completed with success status_ **(must inspect the 'response' before proceed)**
```
expressApplePay
    .onTransactionSuccess((response){
        print("onTransactionSuccess.response ===> ${response.toString()}");
    })
```

> `.onError(Function(Map response) callback)`
_This will be called when the process is completed with success status_ **(must inspect the 'response' before proceed)**
```
expressApplePay
    .onError((error){
      print("onError.response ===> ${error.toString()}");
    })
```

**Step 7: Initialize/Start the ApplePay Payment**
> `.initialize(target:UIViewController, onError:@escaping ((Any) -> Void), onPresent:(() ->Void)?)`
_This will present the ApplePay authentication sheet from bottom_  
Facing Issue? [Call/Message](https://wa.me/966500409598) | [Email](mailto:a2zzuhaib@gmail.com)
```
expressApplePay.initialize(
    target: self, // UIViewController
    onError: { errors in
        <#code#>
    },
    onPresent: {
        <#code#>
    }
)
```

[//]: # (`Optional` **Set Shipping Address**)

[//]: # (>`.set&#40;shippingAddress:ExpressPayShippingAddress&#41;`)

[//]: # (_This will allow you to pass shipping address_)

[//]: # (```)

[//]: # (expressApplePay.set&#40;)

[//]: # (    shippingAddress: ExpressPayShippingAddress&#40;)

[//]: # (        name: "Zohaib Kambrani",)

[//]: # (        address: "Riyadh Saudi Arabia",)

[//]: # (        email: "zikambrani@gmail.com",)

[//]: # (        phone: "+966500409598")

[//]: # (    &#41;)

[//]: # (&#41;)

[//]: # (```)

[//]: # ()
[//]: # ()
[//]: # (`Optional` **Set Merchant Capability**)

[//]: # (>`.set&#40;merchantCapability:PKMerchantCapability&#41;`)

[//]: # (_This will allow you to set merchantCapability to ApplePay PKPaymentRequest_)

[//]: # (```)

[//]: # (expressApplePay.set&#40;)

[//]: # (    merchantCapability: .capability3DS)

[//]: # (&#41;)

[//]: # (```)

[//]: # ()
[//]: # (`Optional` **Add Purchase Item**)

[//]: # (>`.addPurchaseItem&#40;label:String, amount:Double, type:PKPaymentSummaryItemType&#41;`)

[//]: # (_This will allow you to add purchase item to ApplePay PKPaymentRequest_ `.final or .pending`)

[//]: # (```)

[//]: # (expressApplePay.addPurchaseItem&#40;)

[//]: # (    label: "Item Name",)

[//]: # (    amount: 0.10,)

[//]: # (    type: .final)

[//]: # (&#41;)

[//]: # (```)

---