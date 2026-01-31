# Simple Calculator

```php
$simpleCalculatorApi = $client->getSimpleCalculatorApi();
```

## Class Name

`SimpleCalculatorApi`


# Calculate

Calculates the expression using the specified operation.

```php
function calculate(string $operation, float $x, float $y): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `operation` | [`string(OperationType)`](../../doc/models/operation-type.md) | Template, Required | The operator to apply on the variables |
| `x` | `float` | Query, Required | The LHS value |
| `y` | `float` | Query, Required | The RHS value |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type `float`.

## Example Usage

```php
$operation = OperationType::SUM;

$x = 222.14;

$y = 165.14;

$simpleCalculatorApi = $client->getSimpleCalculatorApi();
$apiResponse = $simpleCalculatorApi->calculate(
    $operation,
    $x,
    $y
);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'float:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

