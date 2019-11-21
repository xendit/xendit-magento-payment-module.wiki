# OVO Payment Flow
OVO is one of the only two payment method we have on Magento that uses direct form on checkout page. For this, we request to Xendit API with the inputted phone number.

Parameter provided by end customer:
- phone_number

Parameter provided by module:
- external_id -> prefix + order_id
- amount -> order amount
- ewallet_type -> for now we only support OVO

## Timeout Case
In case of timeout or improper response from Xendit API, the module will attempt to get the payment status and change the order based on the result. This should reduce 