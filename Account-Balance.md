To check your account balance, call the `balance` method at your endpoint.

```php
C2B::balance($command, $remarks = "Balance Query", $occassion = "");
```

You can pass an optional callback for processing the response from the request and returning true.

```php
C2B::balance($command, $remarks = "Balance Query", function ($response){
    // Do something with $response
    return true;
});
```