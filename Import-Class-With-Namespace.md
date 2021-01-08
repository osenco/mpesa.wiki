Import the class namespace into your class or app to make it available for use. Replace C2B with your API of choice. We will be using C2B here. 

The C2B API enables Paybill and Buy Goods merchants to integrate to M-Pesa and receive real time payments notifications. A user pays through the traditional payment process (i.e goes to M-Pesa menu on their phone and makes the payment to your shortcode). The transaction details are then sent to your app.

This could come in handy and work as a backup to STK push, should the prompt fail, either because the user has not enabled their SIM, or it timed out before they saw it. In this case you should display appropriate instructions for the user to make this payment, making sure to supply your shortcode, and account number (for Paybills).

See how to set up [B2C here](B2C.md) and [B2B here](B2B.md).

```php
use Osen\Mpesa\C2B;
```