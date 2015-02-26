A BitPOS _Order_ represents a purchase that your customer wants to make, stored in the BitPOS platform for payment.

## 6.1 Creating an Order

### 6.1.1 Order confirmation

### 6.1.2 Order result JSON

## 6.2 Parameters
| Parameter     | Definition          |
| ------------- |:-------------:|
| currency     | Lorem ipsum dolor sit amet |
| amount      | Lorem ipsum dolor sit amet     |
| reference | Lorem ipsum dolor sit amet      |
| description| Lorem ipsum dolor sit amet     |
| successURL | Lorem ipsum dolor sit amet     |
| failureURL | Lorem ipsum dolor sit amet     |

## 6.3 Example Order (JSON)
The below is the JSON structure to create an order in Australian dollars for $2.50
```
{
"currency" => "AUD",
"amount" => 250,
"reference" => "123456-ab",
"description" => "Widgets - Large",
"successURL" => "http://www.example.com/success",
"failureURL" => "http://www.example.com/failure",
}
```
Example JSON result
```
"{\"id\":328599,\"successURL\":\"https://www.bitcoinbrisbane.com.au/greatsuccess/1\",\"failureURL\":\"https://www.bitcoinbrisbane.com.au/fail/1\",\"transactionSpeed\":\"FAST\",\"reference\":\"BitcoinBrisbane1\",\"description\":\"Test Ticket\",\"encodedOrderId\":\"SldNQkMvelE3WlBuTlplUkk5aXBubzliRUtKQlo0MjZrdUJzS3RYajZGNldJdDh3cnBzZnVadUVTSUpmV3Evcw\",\"invoice\":null,\"merchantName\":\"Test Bitcoin Brisbane\",\"satoshis\":656469,\"status\":null,\"amountFiat\":null,\"address\":null,\"encryptedTransactionId\":\"ekxDcHJoL3o3ZDZ0UG9JUkVEQ3EvWTliRUtKQlo0MjZrdUJzS3RYajZGNldJdDh3cnBzZnVadUVTSUpmV3Evcw\",\"bitcoinUri\":\"bitcoin:muq1uWECsz1oFNUQMEsjKtPAcuhCktjXFA?amount=0.00656469&label=BitPOS\",\"bitcoinQrCode\":\"https://payment.test.bitpos.me/qrcodeforaddress?address=muq1uWECsz1oFNUQMEsjKtPAcuhCktjXFA&amount=0.00656469&label=null&oid=ekxDcHJoL3o3ZDZ0UG9JUkVEQ3EvWTliRUtKQlo0MjZrdUJzS3RYajZGNldJdDh3cnBzZnVadUVTSUpmV3Evcw\",\"bitcoinAddress\":\"muq1uWECsz1oFNUQMEsjKtPAcuhCktjXFA\",\"loadDate\":1424934161195}"
```