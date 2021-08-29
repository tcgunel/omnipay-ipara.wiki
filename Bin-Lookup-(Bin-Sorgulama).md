Create Ipara Gateway, set your public and private keys.

Build your options, send with the method. getData method will return an object with all possible values.

```php
$gateway = \Omnipay\Omnipay::create("Ipara");

$gateway->setPublicKey("PUBLIC_KEY");

$gateway->setPrivateKey("PRIVATE_KEY");

$gateway->setTestMode(true);

$options = [
    "amount" => 1, // Required.
    "secure" => true, // Required.
    "card" => [
        "number" => "5456165456165454", // Required.
    ],
];

/** @var \Omnipay\Ipara\Message\BinLookupResponse $response */
$response = $gateway->binLookup($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\BinLookupResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```