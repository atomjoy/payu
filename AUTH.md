# Payu Autoryzacja

- Do autoryzacji z bearer token wymagany jest **oAuth client_id** i **oAuth client_secret** więcej poniżej.

## Payu errors

Po zmianie wersji PHP trzeba pobrać cacert.pem ze strony curla i dodać w php.ini dla curl.cainfo i openssl.cafile inaczej błędy weryfikacji ssl self-signed.

```sh
Php:
60: SSL certificate problem: self signed certificate in certificate chain

Payu:
invalid_client - gdy brak podanego client_secret dla OAuth (ten drugi) dlatego zapewne nie można pobrać tokena
i wyskakują błędy autoryzacji (a w dokumentacja coś innego nasmarowane).

{"code":400,"response":"{"status":{"statusCode":"ERROR_SYNTAX",
"code":"103","codeLiteral":"ERROR_SYNTAX","statusDesc":"Bad syntax"}}"}
- a to gdy nie ma json_encode($data) a ustawione jest http_build_query($data,'','&') przy tworzeniu zamówienia.

OpenPayu-Signature (error 103) - Invalid signature do tworzenia orderów nie wymagane, 
potrzebna chyba dla www-x-url-encoded lub dla formularzy z hidden="OpenPayu-Signature".
```

## Autoryzacja

Autoryzacja z **BearerToken** działa tylko z **oAuth client_id** i **oAuth client_secret**.  
Z **PosId client_secret** można tworzyć tylko zamówienia z linkami do płatności z **BasicAuth**.

```php
// Tu wyskakują blędy autoryzacji gdy nie jest podany oAuth client_secret w openpayu.
protected function authorizeUrl()
{
    if (env('PAYU_SANDBOX', true) == true) {        
        return 'https://secure.snd.payu.com/pl/standard/user/oauth/authorize';
    } else {        
        return 'https://secure.payu.com/pl/standard/user/oauth/authorize';
    }
}

$data = [
    'grant_type' => 'client_credentials',
    'client_id' => env('PAYU_CLIENT_ID', ''),
    'client_secret' => env('PAYU_CLIENT_OAUTH_SECRET', ''),
];

// Pobierz bearer token z oAuth clien_id i client_secret
$res = Http::asForm()->withoutRedirecting()->connectTimeout(10)->timeout(60)
    ->acceptJson()->post($this->authorizeUrl(), $data);

dd($res->json());

// Dla takiego zapisu
// $res = Http::withHeaders([
// 	'Content-Type' => 'application/x-www-form-urlencoded',
// 	'Accept' => '*/*',
// ])
// Trzeba dodać
// http_build_query($data, '', '&')
```

## Pobieranie linku do płatności (działa bez podpisywania)

Gdy nie ma podanago OAuth client_id to działa tylko **Basic Auth** w openpayu 
(dlatego nie można pobrać bearer tokena ale można pobrać link do płatności) !!!

```php
// Tu działa bez oAuth secret_id z json i basic auth i nie trzeba podpisywać sygnatury
protected function ordersUrl()
{
    if (env('PAYU_SANDBOX', true) == true) {
        return 'https://secure.snd.payu.com/api/v2_1/orders';
    } else {
        return 'https://secure.payu.com/api/v2_1/orders';
    }
}

// Laravel
public function pay($order)
{
    //  Wystarczy PosId client_secret działa bez oAuth client_secret
    $res = Http::withBasicAuth(env('PAYU_CLIENT_ID'), env('PAYU_CLIENT_SECRET'))
        ->withoutRedirecting()->connectTimeout(10)->timeout(60)
        ->acceptJson()->post($this->ordersUrl(), $order);

    return $res->json();

    // A to dłuższy przyklad
    // $res = Http::withHeaders([
    // 	'Content-Type' => 'application/json',
    // 	'Accept' => 'application/json',
    // 	'Authorization' =>  'Basic ' . base64_encode(env('PAYU_CLIENT_ID') . ':' . env('PAYU_CLIENT_SECRET'))
    // ])->withoutRedirecting()->connectTimeout(10)->timeout(60)->post($this->ordersUrl(), $order);
}

/**
 * Curl z openpayu z json dla tworzenia płatności.
 * Dla autoryzacji trzeba usunąć cześć z json i odkomentować tą
 * z application/x-www-form-urlencoded proxy nie jest potrzebne.
 *
 * @param $requestType
 * @param $pathUrl
 * @param $data Array
 * @return array 
 */
public static function curlOrders($url, $data = null)
{
    if (empty($url)) {
        throw new Exception('The endpoint is empty');
    }
    $ch = curl_init($url);
    curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'POST');
    curl_setopt($ch, CURLOPT_ENCODING, 'gzip');
    curl_setopt($ch, CURLOPT_FOLLOWLOCATION, false);
    curl_setopt($ch, CURLOPT_HEADER, false);

    // Json request
    curl_setopt($ch, CURLOPT_HTTPHEADER, [
        'Content-Type: application/json',
        'Accept: application/json',
        'Authorization: Basic ' . base64_encode(env('PAYU_CLIENT_ID') . ':' . env('PAYU_CLIENT_SECRET'))
    ]);

    // Form request bearer token for authorization
    //curl_setopt($ch, CURLOPT_HTTPHEADER, [
    //    'Content-Type: application/x-www-form-urlencoded',
    //    'Accept: */*'
    //]);

    curl_setopt($ch, CURLOPT_HEADERFUNCTION, function ($ch, $header) {
        return strlen($header);
    });
    
    if ($data) {
        // Json request
        curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($data));

        // Form request bearer token for authorization
        // curl_setopt($ch, CURLOPT_POSTFIELDS, http_build_query($data, '', '&'));
    }

    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_CONNECTTIMEOUT, 10);
    curl_setopt($ch, CURLOPT_TIMEOUT, 60);
    curl_setopt($ch, CURLOPT_SSLVERSION, 6);

    // if ($proxy = self::getProxy()) {
    // 	curl_setopt($ch, CURLOPT_PROXY, $proxy);
    // 	if ($proxyAuth = self::getProxyAuth()) {
    // 		curl_setopt($ch, CURLOPT_PROXYUSERPWD, $proxyAuth);
    // 	}
    // }

    $response = curl_exec($ch);
    $httpStatus = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    if ($response === false) {
        throw new Exception(curl_error($ch));
    }
    curl_close($ch);

    return array('code' => $httpStatus, 'response' => trim($response));
}
```

## Dane zamówienia

```php
$order['continueUrl'] = 'http://localhost/success'; // customer will be redirected to this page after successfull payment
$order['notifyUrl'] = 'http://localhost/payu';
$order['customerIp'] = '127.0.0.1';
$order['merchantPosId'] = env('PAYU_CLIENT_ID');
$order['description'] = 'New order';
$order['currencyCode'] = 'PLN';
$order['totalAmount'] = 3200;
$order['extOrderId'] = uniqid(); // must be unique!

$order['products'][0]['name'] = 'Product1';
$order['products'][0]['unitPrice'] = 1000;
$order['products'][0]['quantity'] = 1;

$order['products'][1]['name'] = 'Product2';
$order['products'][1]['unitPrice'] = 2200;
$order['products'][1]['quantity'] = 1;

//optional section buyer
$order['buyer']['email'] = 'aha@example.com';
$order['buyer']['phone'] = '100100100';
$order['buyer']['firstName'] = 'Hal';
$order['buyer']['lastName'] = 'Morek';
```

## Http client options

To niepotrzebne i nie wiem czy działa.

```php
->withOptions([    
    'curl.options' => [
        CURLOPT_ENCODING => 'gzip',
        CURLOPT_FOLLOWLOCATION => false,
        CURLOPT_HEADER => false,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_SSLVERSION => 6,
        CURLOPT_HEADERFUNCTION => function ($ch, $header) {
            return strlen($header);
        }
    ]
])
```
