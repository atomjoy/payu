# Payu autoryzacja

Bez oauth client_id wpisanego nie zautoryzujesz przez bearer token openpayu (client_secret już może nie być). Straszne to lepiej użyć tego ich openpayu bo się zamęczyć można tymi dziwactwami z dokumentacji api.

## Payu errors

```sh
invalid_client - gdy brak podanego client_secret dla OAuth (ten drugi) dlatego zapewne
nie można pobrać tokena i wyskakują błędy autoryzacji (a w dokumentacja coś innego nasmarowane).

{"code":400,"response":"{"status":{"statusCode":"ERROR_SYNTAX","code":"103","codeLiteral":"ERROR_SYNTAX","statusDesc":"Bad syntax"}}"}
- a to gdy nie ma json_encode($data) a ustawione jest http_build_query($data,'','&')

OpenPayu-Signature (error 103) - Invalid signature do tworzenia orderów chyba nie potrzebne (czasami potrzebna chyba dla www-x-url-encoded lub dla formularzy z hidden="OpenPayu-Signature").
```

## Pobieranie linku do płatności

Gdy nie ma podanago OAuth client_secret to działa tylko **Basic Auth** w openpayu (dlatego nie można pobrać bearer tokena ale można pobrać link do płatności) !!!

```php

// Tu wyskakują blędy autoryzacji gdy nie jest podany drugi client_secret w openpayu (prawdopodobnie).
protected function authorizeUrl()
{
    if (env('PAYU_SANDBOX', true) == true) {        
        return 'https://secure.snd.payu.com/pl/standard/user/oauth/authorize';
    } else {        
        return 'https://secure.payu.com/pl/standard/user/oauth/authorize';
    }
}

// Tu działa bez drugiego secret_id z json i basic auth i nie trzeba podpisywać sygnatury
protected function ordersUrl()
{
    if (env('PAYU_SANDBOX', true) == true) {
        return 'https://secure.snd.payu.com/api/v2_1/orders';
    } else {
        return 'https://secure.payu.com/api/v2_1/orders';
    }
}

// Laravel
public function pay($order) {
    $res = Http::withHeaders([
      'Content-Type' => 'application/json',
      'Accept' => 'application/json',
      'Authorization' =>  'Basic ' . base64_encode(env('PAYU_CLIENT_ID') . ':' . env('PAYU_CLIENT_SECRET'))
    ])->withOptions([
      // To nie potrzebne w sumie
      // 'curl.options' => [
      // 	CURLOPT_ENCODING => 'gzip',
      // 	CURLOPT_FOLLOWLOCATION => false,
      // 	CURLOPT_HEADER => false,
      // 	CURLOPT_RETURNTRANSFER => true,
      // 	CURLOPT_SSLVERSION => CURL_SSLVERSION_TLSv1_2,
      // 	CURLOPT_HEADERFUNCTION => 'Payu::readHeader',
      // ]
    ])->withoutRedirecting()->connectTimeout(10)->timeout(60)->post($this->ordersUrl(), $order);
    
    return $res->json();
}

// Curl laravel
/**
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
