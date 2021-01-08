To reverse a transaction, call the `reverse` method at your endpoint.

```php
C2B::reverse($transaction, $amount, $receiver, $receiver_type = 3, $remarks = "Transaction Reversal", $occassion = "Transaction Reversal");
```

You can pass an optional seventh argument that is a callback for processing the response from the request and returning true.

```php
C2B::reverse($transaction, $amount, $receiver, $receiver_type = 3, $remarks = "Transaction Reversal", $occassion = "", function ($response){
    // Do something with $response
    return true;
});
```