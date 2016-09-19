[go to branch](https://github.com/BrockleyJohn/Responsive-osCommerce/tree/worldpay_payments_extended)
##Current status#
Live and in addons area.
[go to support thread](http://forums.oscommerce.com/topic/410211-worldpay-hosted-payments-extended/)
##Description#
This is a small enhancement to the official osC Worldpay Hosted Payments Module.

The differences lie in the processing of shopper response and payment messages, to improve shopper experience and reduce admin overhead:
- when the transaction is cancelled in Worldpay, the shopper is transferred back to the checkout payment page in osc
- when the transaction is authorised, the payment message is decoded and fraud checking results are added to the order status. This saves logging into Worldpay to check each transaction before fulfilling the order.

Example of fraud checking info:

    CVV: Matched
    Postcode: Matched
    Address: Matched
    Country match: Matched
    3D secure: Authenticated 

##Contents#
Changes to 2 files: extra processing in the callback file, and additional language definitions to support it.