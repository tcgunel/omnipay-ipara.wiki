Create Ipara Gateway, set your public and private keys.

Build your options, send with the method. getData method will return an object with all possible values.

# Unlike other 3D secure gateways, we do not need to verify 3d secure payment when provider returns to our site. If user successfully completed 3d secure, payment is complete.

```php
$gateway = \Omnipay\Omnipay::create("Ipara");

$gateway->setPublicKey("PUBLIC_KEY");

$gateway->setPrivateKey("PRIVATE_KEY");

$gateway->setTestMode(true);

$options = [
	'transactionId' => '6123ad3b89cf26123ad3b89cf4',
	'amount'        => 600,
	'card'          => [
		// You can supply \Omnipay\Common\CreditCard object here.
		'firstName'        => 'Example',
		'lastName'         => 'User',
		'number'           => '5456165456165454',
		'expiryMonth'      => '12',
		'expiryYear'       => '2024',
		'cvv'              => '000',
		'billingAddress1'  => '123 Billing St',
		'billingAddress2'  => 'Billsville',
		'billingCity'      => 'Billstown',
		'billingPostcode'  => '12345',
		'billingState'     => 'CA',
		'billingCountry'   => 'TR',
		'billingPhone'     => '5554443322',
		'shippingAddress1' => '123 Shipping St',
		'shippingAddress2' => 'Shipsville',
		'shippingCity'     => 'Shipstown',
		'shippingPostcode' => '54321',
		'shippingState'    => 'NY',
		'shippingCountry'  => 'TR',
		'shippingPhone'    => '5554443322',
	],

	'clientIp' => '127.0.0.1',
	'items'    => [
		// You can supply \Omnipay\Common\ItemBag here.
		[
			'name'        => 'Perspiciatis et facilis tempore facilis.',
			'description' => 'My notion was that she was talking. \'How CAN I have done that?\' she thought. \'I must be a LITTLE larger, sir, if you like,\' said the King and Queen of Hearts, carrying the King\'s crown on a.',
			'quantity'    => 6,
			'price'       => 100,
		],
	],
	
	'secure'    => true,
	'returnUrl' => 'https://iparatest.com/omnipay/ipara/usage/3d-success.php',
	'cancelUrl' => 'https://iparatest.com/omnipay/ipara/usage/3d-failure.php',
];

/** @var \Omnipay\Ipara\Message\EnrolmentResponse $response */
$response = $gateway->purchase($options)->send();

if ($response->isRedirect()) {

    // Does form submit to provider. Will return to returnUrl or cancelUrl.
    $response->redirect();

}else {

    echo $response->getMessage();

}
```