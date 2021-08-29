Create Ipara Gateway, set your public and private keys.

Build your options, send with the method. getData method will return an object with all possible values.

```php
$gateway = \Omnipay\Omnipay::create("Ipara");

$gateway->setPublicKey("PUBLIC_KEY");

$gateway->setPrivateKey("PRIVATE_KEY");

$gateway->setTestMode(true);

$options = [
  'userReference' => '612416047be0c612416047be0e', // Required.
  'cardReference' => '', // Optional.
  'clientIp' => '127.0.0.1', // Required.
];

/** @var \Omnipay\Ipara\Message\CardInquiryResponse $response */
$response = $gateway->listCard($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\CardInquiryResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```