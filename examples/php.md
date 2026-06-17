# Ejemplos en PHP — FacturaHub API

```php
<?php
$API = 'https://api.facturahub.com';
$KEY = getenv('FACTURAHUB_API_KEY');

function fh($method, $path, $body = null) {
    global $API, $KEY;
    $ch = curl_init("$API$path");
    curl_setopt_array($ch, [
        CURLOPT_CUSTOMREQUEST => $method,
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_HTTPHEADER => ["x-api-key: $KEY", 'Content-Type: application/json'],
        CURLOPT_POSTFIELDS => $body ? json_encode($body) : null,
    ]);
    $res = curl_exec($ch);
    $code = curl_getinfo($ch, CURLINFO_HTTP_CODE);
    curl_close($ch);
    if ($code >= 400) throw new Exception("HTTP $code: $res");
    return json_decode($res, true);
}

// Crear un cliente
$client = fh('POST', '/api/clients', [
    'name' => 'Acme S.L.', 'taxId' => 'B12345678', 'email' => 'hola@acme.es', 'country' => 'ES',
]);

// Crear y enviar una factura (IVA 21% + IRPF 15%)
$invoice = fh('POST', '/api/invoices', [
    'clientId' => $client['_id'],
    'items' => [['description' => 'Consultoría junio', 'quantity' => 1, 'unitPrice' => 1250, 'taxRate' => 21]],
    'retentionRate' => 15,
    'status' => 'sent',
]);
fh('PATCH', "/api/invoices/{$invoice['_id']}/send");

// ¿Quién me debe dinero?
$overdue = fh('GET', '/api/invoices?status=overdue');
print_r($overdue);
```
