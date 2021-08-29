Create Ipara Gateway, set your public and private keys.

Build your options, send with the method. getData method will return an object with all possible values.

```php
$gateway = \Omnipay\Omnipay::create("Ipara");

$gateway->setPublicKey("PUBLIC_KEY");

$gateway->setPrivateKey("PRIVATE_KEY");

$gateway->setTestMode(true);

$options = [
      'testMode' => true, // Required.
      'transactionId' => '6128e5cbf324c6128e5cbf3253', // Required.
      'echo' => '', // Optional.
];

/** @var \Omnipay\Ipara\Message\PaymentInquiryResponse $response */
$response = $gateway->paymentInquiry($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\PaymentInquiryResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```