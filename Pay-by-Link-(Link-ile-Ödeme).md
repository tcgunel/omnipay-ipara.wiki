Create Ipara Gateway, set your public and private keys.

Build your options, send with the method. getData method will return an object with all possible values.

```php
$gateway = \Omnipay\Omnipay::create("Ipara");

$gateway->setPublicKey("PUBLIC_KEY");

$gateway->setPrivateKey("PRIVATE_KEY");

$gateway->setTestMode(true);
```

# Create/Send Link (Link Oluştur/Gönder)

```php
$options = [
  'mode' => "T", // Required.
  'amount' => 1, // Required.
  'card' => [ // Required. As array or Card object.
    'firstName' => 'Müşteri Ad', // Required.
    'lastName' => 'Müşteri Soyad', // Required.
    'phone' => '5881231212', // Required.
    'email' => 'mail@example.com', // Required.
  ],
  'clientIp' => '127.0.0.1', // Required.
  'secure' => true, // Required.
  'expireDate' => '2021-09-25 23:59:59', // Required.
  'installment' => '', // Required.
  'sendEmail' => true, // Required.
  'commissionType' => 1, // Optional. Default 1.
  'nationalId' => "", // Optional.
  'taxNumber' => "", // Optional.
];

/** @var \Omnipay\Ipara\Message\CreateLinkResponse $response */
$response = $gateway->createLink($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\CreateLinkResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```

# List/Inquiry Link (Link Sorgula/Listele)

```php
$options = [
  'clientIp' => '127.0.0.1', // Required.
  'card' => [ // Optional. As array or Card object.
    'phone' => '5881231212', // Optional.
    'email' => 'mail@example.com', // Optional.
  ],
  'linkState' => 2, // Optional. Check \Omnipay\Ipara\Constants\LinkState for possible options.
  'startDate' => '2021-09-25 23:59:59', // Optional. Required if endDate is set.
  'endDate' => '2021-10-24 23:59:59', // Optional. Required if startDate is set.
  'pageSize' => "10", // Optional. Default 10. Max 15.
  'pageIndex' => "1", // Optional. Default 1
];

/** @var \Omnipay\Ipara\Message\ListLinkResponse $response */
$response = $gateway->listLink($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\ListLinkResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```

# Delete Link (Link Sil)

```php
$options = [
  "clientIp": "127.0.0.1", // Required.
  "linkId": "002q8kapDEWx+aD70rmP/FZNg==" // Required.
];

/** @var \Omnipay\Ipara\Message\DeleteLinkResponse $response */
$response = $gateway->deleteLink($options)->send();

if ($response->isSuccessful()) {

    /** @var \Omnipay\Ipara\Models\DeleteLinkResponseModel $data */
    $data = $response->getData();

}else {

    echo $response->getMessage();

}
```