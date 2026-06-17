# Ejemplos con cURL — FacturaHub API

Auth por `x-api-key` (o `Authorization: Bearer <jwt>`). Base: `https://api.facturahub.com`.

## Login (obtener token + API key)

```bash
curl -s https://api.facturahub.com/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"tu@email.com","password":"tu-password"}'
# → { "token": "<jwt>", "apiKey": "<api-key>", "user": {...} }
```

## Crear un cliente

```bash
curl -s https://api.facturahub.com/api/clients \
  -H 'x-api-key: TU_API_KEY' -H 'Content-Type: application/json' \
  -d '{"name":"Acme S.L.","taxId":"B12345678","email":"hola@acme.es","country":"ES"}'
```

## Crear una factura (IVA 21% + IRPF 15%)

```bash
curl -s https://api.facturahub.com/api/invoices \
  -H 'x-api-key: TU_API_KEY' -H 'Content-Type: application/json' \
  -d '{
    "clientId": "CLIENT_ID",
    "items": [{"description":"Consultoría junio","quantity":1,"unitPrice":1250,"taxRate":21}],
    "retentionRate": 15,
    "status": "sent"
  }'
```

## Enviar la factura por email / marcar pagada

```bash
curl -s -X PATCH https://api.facturahub.com/api/invoices/INVOICE_ID/send -H 'x-api-key: TU_API_KEY'
curl -s -X PATCH https://api.facturahub.com/api/invoices/INVOICE_ID/pay  -H 'x-api-key: TU_API_KEY'
```

## ¿Quién me debe dinero?

```bash
curl -s 'https://api.facturahub.com/api/invoices?status=overdue' -H 'x-api-key: TU_API_KEY'
```

## Escanear un ticket con IA (OCR · consume 1 acción de IA)

```bash
curl -s https://api.facturahub.com/api/expenses/scan-receipt \
  -H 'x-api-key: TU_API_KEY' -H 'Content-Type: application/json' \
  -d '{"image":"data:image/jpeg;base64,/9j/4AAQ..."}'
# → { "description","amount","vendor","date","category","taxRate","currency" }
# 402 si te quedaste sin acciones de IA del mes
```

## IVA del trimestre (entradas del Modelo 303)

```bash
curl -s 'https://api.facturahub.com/api/expenses/tax-summary?quarter=2&year=2026' -H 'x-api-key: TU_API_KEY'
```

## Descargar el PDF de la factura

```bash
curl -s https://api.facturahub.com/api/invoices/INVOICE_ID/pdf -H 'x-api-key: TU_API_KEY' -o factura.pdf
```
