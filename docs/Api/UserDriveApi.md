# OpenAPI\Client\UserDriveApi

All URIs are relative to https://localhost:9200/graph, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getUserDrive()**](UserDriveApi.md#getUserDrive) | **GET** /v1.0/users/{user-id}/drive | Get a user&#39;s drive. |


## `getUserDrive()`

```php
getUserDrive($user_id): \OpenAPI\Client\Model\Drive
```

Get a user's drive.

Get the personal Drive of the user identified by `user-id`.  Modeled on the MS Graph get drive endpoint (https://learn.microsoft.com/en-us/graph/api/drive-get).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure HTTP basic authorization: basicAuth
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');


$apiInstance = new OpenAPI\Client\Api\UserDriveApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$user_id = 'user_id_example'; // string | key: id or name of user

try {
    $result = $apiInstance->getUserDrive($user_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling UserDriveApi->getUserDrive: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **user_id** | **string**| key: id or name of user | |

### Return type

[**\OpenAPI\Client\Model\Drive**](../Model/Drive.md)

### Authorization

[openId](../../README.md#openId), [basicAuth](../../README.md#basicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
