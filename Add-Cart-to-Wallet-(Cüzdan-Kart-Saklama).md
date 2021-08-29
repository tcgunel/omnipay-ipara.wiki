Create Ipara Gateway, set your public and private keys.

Build your options, send with the method. getData method will return an object with all possible values.

```php
$gateway = \Omnipay\Omnipay::create("Ipara");

$gateway->setPublicKey("PUBLIC_KEY");

$gateway->setPrivateKey("PRIVATE_KEY");

$gateway->setTestMode(true);

$options = [
  // All fields are required.
 
  'clientIp' => '127.0.0.1',
  'cardAlias' => 'Test Card Alias',
  'userReference' => "612416047be0c612416047be0e",
  'card' => [
    'firstName' => 'Example',
    'lastName' => 'User',
    'number' => '5456165456165454',
    'expiryMonth' => '12',
    'expiryYear' => '2024',
  ],
];

/** @var \Omnipay\Ipara\Message\CreateCardResponse $response */
$response = $gateway->createCard($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\CreateCardResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```