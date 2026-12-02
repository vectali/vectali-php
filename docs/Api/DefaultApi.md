# Vectali\DefaultApi



All URIs are relative to https://api.vectali.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**convertImage()**](DefaultApi.md#convertImage) | **POST** /api/v1/vectorize | Convert a PNG, JPG, GIF, BMP or WebP into SVG |
| [**getAllowance()**](DefaultApi.md#getAllowance) | **GET** /api/v1/billing | Read current account allowance |
| [**getVector()**](DefaultApi.md#getVector) | **GET** /api/v1/files/{conversion_id}/{format} | Download an owned vector as SVG, PDF, EPS or DXF |
| [**health()**](DefaultApi.md#health) | **GET** /health | Check service availability |


## `convertImage()`

```php
convertImage($image, $idempotency_key): \Vectali\Model\Conversion
```

Convert a PNG, JPG, GIF, BMP or WebP into SVG

Use for user-requested vectorization. Maximum 10 MiB and 4000000 pixels (4096 per side). Requires remaining monthly API allowance or granted API credits. One successful request consumes one conversion. Reuse the same Idempotency-Key and image when retrying. Processing can take up to 240 seconds. Plan-based limits are shared across API keys, browser sessions, legacy routes and MCP. Starter permits 60 requests/minute, 6 conversion/export attempts/minute and one concurrent engine job; larger plans permit 120–300 requests/minute, 12–60 engine attempts/minute and two concurrent engine jobs. See x-vectali-plan-limits and https://vectali.com/docs/api-lifecycle/#rate-limits. PDF/EPS/DXF exports share the engine budget; saved SVG downloads do not. Attempts, including invalid requests and completed retries, count toward the minute budget. RateLimit-Limit, RateLimit-Remaining, RateLimit-Reset and RateLimit-Scope identify the applicable window; Retry-After accompanies 429. Concurrency limits return concurrency_limited and X-Concurrency-Limit. Photos and tiny details may need manual cleanup.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (Vectali API key) authorization: ApiKey
$config = Vectali\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Vectali\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$image = '/path/to/file.txt'; // \SplFileObject | PNG, JPG, GIF, BMP or WebP, up to 10485760 bytes and 4000000 pixels (4096 per side).
$idempotency_key = 'idempotency_key_example'; // string | Recommended: reuse the same key with identical image bytes when retrying. Different bytes with a completed key return 409 idempotency_conflict. Omission creates a fresh key per call.

try {
    $result = $apiInstance->convertImage($image, $idempotency_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->convertImage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **image** | **\SplFileObject****\SplFileObject**| PNG, JPG, GIF, BMP or WebP, up to 10485760 bytes and 4000000 pixels (4096 per side). | |
| **idempotency_key** | **string**| Recommended: reuse the same key with identical image bytes when retrying. Different bytes with a completed key return 409 idempotency_conflict. Omission creates a fresh key per call. | [optional] |

### Return type

[**\Vectali\Model\Conversion**](../Model/Conversion.md)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: `multipart/form-data`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getAllowance()`

```php
getAllowance(): \Vectali\Model\BillingSummary
```

Read current account allowance

Read monthly API allowance (apiStarter.remaining), free lifetime API trial conversions (freeApiConversions.remaining), and total non-subscription API credits (apiCredits.available, which combines free trial conversions and apiCredits.granted). Total available conversions is apiStarter.remaining + apiCredits.available; free trials and granted credits work without a subscription. No purchases or changes. Account request limits depend on the active API plan and are shared with legacy routes and MCP; see x-vectali-plan-limits.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (Vectali API key) authorization: ApiKey
$config = Vectali\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Vectali\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAllowance();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getAllowance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Vectali\Model\BillingSummary**](../Model/BillingSummary.md)

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getVector()`

```php
getVector($conversion_id, $format): \SplFileObject
```

Download an owned vector as SVG, PDF, EPS or DXF

Export the saved SVG after validating account ownership. Native PDF/EPS/DXF generation also shares the account engine-attempt and concurrency limits; saved SVG downloads need no engine slot. PDF preserves vector paint; EPS uses a white matte and simplifies mesh paint. DXF exports outlines in millimeters at 96 px/inch. Does not consume another conversion. Account request limits depend on the active API plan and are shared with legacy routes and MCP; see x-vectali-plan-limits.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (Vectali API key) authorization: ApiKey
$config = Vectali\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Vectali\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$conversion_id = 'conversion_id_example'; // string
$format = 'format_example'; // string

try {
    $result = $apiInstance->getVector($conversion_id, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->getVector: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **conversion_id** | **string**|  | |
| **format** | **string**|  | |

### Return type

**\SplFileObject**

### Authorization

[ApiKey](../../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `image/svg+xml`, `application/pdf`, `application/postscript`, `image/vnd.dxf`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `health()`

```php
health(): \Vectali\Model\Health200Response
```

Check service availability

Public service availability probe. Does not expose account information or run a conversion.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Vectali\Api\DefaultApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->health();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->health: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\Vectali\Model\Health200Response**](../Model/Health200Response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
