# Payment

A payment gateway is a mechanism that reads and transfers payment information from a customer to a merchant’s bank account. Its job is to capture the data, ensure funds are available, and get a merchant paid.

# Payment Process

1. Payment authorization: When a customer uses credit card to pay for an order, the payment gateway provider checks with the issuer to make sure that the credit card is valid. If the card is valid and has enough funds, the issuer of the credit card authorizes the payment.

2. Payment capturing: Payment capturing is the process to complete a credit card purchase by capturing/settling the funds for the transaction. Once the payment is authorized, the capturing request can be sent by the payment gateway provider to the issuing bank.

# Payment life cycle

* Customer (The Cardholder initiates a purchase)

* Merchant (The Merchant process the credit card information and request authorization)

* Payment Gateway (The payment gateway routes information to the processer)

* Processor (The processor submits the authorization request to the card network)

* Card Network (The card Network submits the authorization request to the issuer)

* Issuer (The issuer approved the transaction)

* Card Network (The card network forwards the authorization response to the acquiring)

* Acquire (The acquiring bank forwards authorization response to the merchant)

* Merchent (the merchant accepts the tranction)

* Customer (the cardholder receives the purchased items or services)

# Payment Gateways

Payment is an important process in eCommerce. By payment we mean online transactions and it can be through credit cards, debit cards, PayPal, and digital wallets as well.

A payment gateway as a merchant service that processes credit card payments for eCommerce sites and traditional brick-and-mortar stores.

Payment gateways specifically enable your customers to enter their information in a secure way, while also communicating with your bank to ensure the payment is legit.

Here are some popular payment gateways:

* Stripe
* Braintree
* PayPal
* Square
* Apple Pay
* Amazon Pay
* Adyen