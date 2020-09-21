We have a **Test Server**, running the same version of _webpay_ which is running in our **Production Server**. This Test Server is accessible at [testwebpay.bahamta.com](https://testwebpay.bahamta.com), and is used by developers to simulate _webpay_ as their payment gateway.

To use the **Test Server**, just follow these few easy steps:

* Sign in the panel of **Test Server**: [testwebpay.bahamta.com](https://testwebpay.bahamta.com)
* Create a merchant and keep its API Key.
* In all requests you send to _webpay_:
   - Use `testwebpay.bahamta.com` address instead of `webpay.bahamta.com`.
   - Use the API Key of the merchant you created in **Test Server**.

The **Test Server** behaves exactly like the production server, except that for the payment page, user will
be redirected to a simulating page which let user simulates either a successful payment, or a failed one.

REMEMBER that when you want to release the main version of code, use the production server address
`webpay.bahamta.com` as the target, and also use the API Key of the merchant you created on production server.
