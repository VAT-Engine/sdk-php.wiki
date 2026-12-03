# Quickstart

Use the installed Direct package to make an anonymous health call from the qualified PHP runtime.


```php
<?php

declare(strict_types=1);

use VatEngine\Sdk\VatClient;

require __DIR__ . '/vendor/autoload.php';

$response = (new VatClient())->system()->health();
echo $response->status, ' ', $response->data->getStatus(), PHP_EOL;
```

[Canonical repository guide](https://github.com/VAT-Engine/sdk-php/tree/main/examples)
