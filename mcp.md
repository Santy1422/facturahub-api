# Conectar un agente de IA por MCP — FacturaHub

FacturaHub expone su funcionalidad como **servidor MCP** (Model Context Protocol), así un agente de IA (Claude Desktop/Code, Cursor, ChatGPT y cualquier cliente MCP) puede **actuar sobre tus datos reales** — crear facturas, consultar morosos, registrar gastos, sacar el IVA — sin que programes la API a mano. No es un chatbot que solo genera texto.

## Transportes y auth

- **Streamable HTTP** y **SSE** (legacy).
- Auth: **OAuth 2.0** o `x-api-key`.
- Endpoint base: `https://api.facturahub.com/mcp`.

## Conectar desde Claude Desktop / Cursor

Añade el servidor MCP en la config de tu cliente (ejemplo conceptual; usa el flujo OAuth o tu API key):

```json
{
  "mcpServers": {
    "facturahub": {
      "url": "https://api.facturahub.com/mcp",
      "headers": { "x-api-key": "TU_API_KEY" }
    }
  }
}
```

Luego, en lenguaje natural:

```
"Factura a Acme 2.000 € por consultoría y mándala"   → create_invoice → send_invoice
"¿Quién me debe dinero?"                              → get_overdue
"Resume mis ingresos del trimestre"                   → get_profit_loss / get_cashflow
"¿Cuánto IVA debo?"                                   → get_tax_summary
"¿Qué gastos puedo deducirme?"                        → get_deductible_expenses
"Apunta este ticket (foto)"                           → OCR Claude Vision → create_expense
```

## Herramientas (selección)

`get_context` · `create_invoice` · `send_invoice` · `mark_invoice_paid` · `list_invoices` · `get_overdue` · `create_client` · `list_clients` · `create_expense` · `get_profit_loss` · `get_tax_summary` · `get_cashflow` · `get_deductible_expenses` · `create_task` · `list_catalog` · `get_business_context` · `save_business_context` (memoria viva de tu negocio).

## Puente OpenAPI → MCP

Si tu stack prefiere generar herramientas desde la API REST, apunta cualquier **bridge OpenAPI→MCP** a la spec pública:

```
https://facturahub.com/openapi.json
```

Así el mismo contrato alimenta integraciones REST y agentes MCP.

> Memoria de negocio: el agente puede recordar precios, condiciones y patrones de cada cliente (`save_business_context`) y recuperarlos (`get_business_context`), volviéndose más útil con el tiempo.
