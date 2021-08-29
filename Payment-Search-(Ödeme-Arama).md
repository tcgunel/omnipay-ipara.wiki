Create Ipara Gateway, set your public and private keys.

Build your options, send with the method. getData method will return an object with all possible values.

```php
$gateway = \Omnipay\Omnipay::create("Ipara");

$gateway->setPublicKey("PUBLIC_KEY");

$gateway->setPrivateKey("PRIVATE_KEY");

$gateway->setTestMode(true);

$options = [
      'mode' => 'T', // Required.
      'startDate' => '2021-08-27 23:59:59', // Required.
      'endDate' => '2021-08-26 23:59:59', // Required.
      'echo' => '', // Optional.
];

/** @var \Omnipay\Ipara\Message\PaymentSearchResponse $response */
$response = $gateway->paymentSearch($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\PaymentSearchResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```