Create Ipara Gateway, set your public and private keys.

Build your options, send with the method. getData method will return an object with all possible values.

```php
$gateway = \Omnipay\Omnipay::create("Ipara");

$gateway->setPublicKey("PUBLIC_KEY");

$gateway->setPrivateKey("PRIVATE_KEY");

$gateway->setTestMode(true);
```

# Authorization

```php
$options = [
  'transactionId' => '6123ad8ba9cb76123ad8ba9cb9',
  'amount' => 600,
  'card' => [
    'firstName' => 'Example',
    'lastName' => 'User',
    'number' => '5456165456165454',
    'expiryMonth' => '12',
    'expiryYear' => '2024',
    'cvv' => '000',
    'email' => 'mail@example.com',
    'billingAddress1' => '123 Billing St',
    'billingAddress2' => 'Billsville',
    'billingCity' => 'Billstown',
    'billingPostcode' => '12345',
    'billingState' => 'CA',
    'billingCountry' => 'TR',
    'billingPhone' => '5554443322',
    'shippingAddress1' => '123 Shipping St',
    'shippingAddress2' => 'Shipsville',
    'shippingCity' => 'Shipstown',
    'shippingPostcode' => '54321',
    'shippingState' => 'NY',
    'shippingCountry' => 'TR',
    'shippingPhone' => '5554443322',
  ],
  'clientIp' => '127.0.0.1',
  'items' => [ // Itembag or array.
    [
      'name' => 'Perspiciatis et facilis tempore facilis.',
      'description' => 'My notion was that she was talking. \'How CAN I have done that?\' she thought. \'I must be a LITTLE larger, sir, if you like,\' said the King and Queen of Hearts, carrying the King\'s crown on a.',
      'quantity' => 6,
      'price' => 100,
    ],
  ],
];

/** @var \Omnipay\Ipara\Message\ChargeResponse $response */
$response = $gateway->authorize($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\ResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```

# Capture

```php
$options = [
  'testMode' => true,
  'transactionId' => '6123ad8ba9cb76123ad8ba9cb9',
  'amount' => 600,
  'clientIp' => '127.0.0.1',
  'card' => [
    'firstName' => 'Example',
    'lastName' => 'User',
    'email' => 'mail@example.com',
  ],
];

/** @var \Omnipay\Ipara\Message\CaptureResponse $response */
$response = $gateway->capture($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\CaptureResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```