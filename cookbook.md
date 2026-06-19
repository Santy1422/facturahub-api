# Cookbook — recetas reales con la API de FacturaHub

Recetas **end-to-end** para resolver tareas concretas con la API REST y el servidor MCP de FacturaHub. Cada una trae el **problema**, la **solución con código real** (cURL o JavaScript) y el **resultado** que esperas.

- **Base URL:** `https://api.facturahub.com`
- **Auth:** una de estas cabeceras en cada petición —
  ```
  x-api-key: TU_API_KEY            # Ajustes → Integraciones
  Authorization: Bearer TU_JWT     # de POST /auth/login
  ```
- **Spec:** todos los endpoints/campos usados aquí están en [`openapi.json`](./openapi.json) (OpenAPI 3.1). Más ejemplos por lenguaje en [`examples/`](./examples/).

> Convención de los snippets JS: `API` y `headers` están definidos como en [`examples/javascript.md`](./examples/javascript.md):
> ```js
> const API = 'https://api.facturahub.com';
> const headers = { 'x-api-key': process.env.FACTURAHUB_API_KEY, 'Content-Type': 'application/json' };
> ```

---

## 1. Auto-facturar un pedido desde tu app / e-commerce

**Problema:** entra un pedido en tu tienda o SaaS y quieres emitir y enviar la factura sin tocar nada a mano.

**Solución:** crea el cliente si no existe → crea la factura → envíala por email. Tres llamadas.

```js
// 1) ¿Existe el cliente? Búscalo por nombre/email/NIF
async function findOrCreateClient({ name, taxId, email, country = 'ES' }) {
  const found = await fetch(`${API}/api/clients?search=${encodeURIComponent(taxId || email || name)}`, { headers })
    .then(r => r.json());
  if (Array.isArray(found) && found.length) return found[0];

  return fetch(`${API}/api/clients`, {
    method: 'POST', headers,
    body: JSON.stringify({ name, taxId, email, country }),
  }).then(r => r.json());
}

// 2) Crea la factura (IVA 21% calculado por línea; IRPF opcional con retentionRate)
async function createInvoice(clientId, items) {
  return fetch(`${API}/api/invoices`, {
    method: 'POST', headers,
    body: JSON.stringify({ clientId, items, status: 'sent' }),
  }).then(r => r.json());
}

// 3) Orquesta el pedido completo
async function fulfillOrder(order) {
  const client = await findOrCreateClient(order.customer);
  const invoice = await createInvoice(client._id, [
    { description: 'Pedido #' + order.id, quantity: 1, unitPrice: order.subtotal, taxRate: 21 },
  ]);
  // 4) Envíala por email al cliente
  await fetch(`${API}/api/invoices/${invoice._id}/send`, { method: 'PATCH', headers });
  return invoice;
}
```

> **Nota:** al crear factura, `status` solo admite `"draft"` o `"sent"`. El `PATCH /send` es el que dispara el email; úsalo aunque la crees ya como `sent`. También puedes pasar `client` (objeto inline) en vez de `clientId` si prefieres no crear el cliente por separado.

**Resultado:** un objeto `Invoice` con `_id`, `number`, `subtotal`, `taxTotal`, `total` y `status` — y el cliente recibe la factura por correo. Para descargarla en PDF: `GET /api/invoices/{id}/pdf`.

---

## 2. Sincronizar gastos con OCR (foto de ticket → gasto)

**Problema:** tienes una foto de un ticket o factura de proveedor y no quieres teclear importe, IVA y fecha a mano.

**Solución:** `POST /api/expenses/scan-receipt` extrae los datos con IA (consume **1 acción de IA**). Revisas y confirmas con `POST /api/expenses`.

```bash
# 1) Extraer datos del ticket (image = data URL base64)
curl -s https://api.facturahub.com/api/expenses/scan-receipt \
  -H 'x-api-key: TU_API_KEY' -H 'Content-Type: application/json' \
  -d '{"image":"data:image/jpeg;base64,/9j/4AAQ..."}'
# → { "description","amount","vendor","date","category","taxRate","currency" }
# 402 si te quedaste sin acciones de IA del mes
```

```js
// 2) Revisar y guardar el gasto con lo que devolvió el OCR
async function importReceipt(dataUrl) {
  const scan = await fetch(`${API}/api/expenses/scan-receipt`, {
    method: 'POST', headers, body: JSON.stringify({ image: dataUrl }),
  });
  if (scan.status === 402) throw new Error('Sin acciones de IA — recarga un pack');
  const data = await scan.json();

  // Aquí puedes mostrar `data` al usuario para revisar antes de confirmar
  return fetch(`${API}/api/expenses`, {
    method: 'POST', headers,
    body: JSON.stringify({
      description: data.description,
      amount: data.amount,
      taxRate: data.taxRate,
      vendor: data.vendor,
      category: data.category,
      date: data.date,
    }),
  }).then(r => r.json());
}
```

**Resultado:** un `Expense` con `subtotal`, `taxAmount` (el **IVA soportado deducible**) y `taxRate` ya calculados, listo para que cuente en tu IVA del trimestre. El paso de OCR es opcional: si ya tienes los datos, llama directo a `POST /api/expenses`.

---

## 3. Cobros: ¿quién me debe? (y marcar pagado)

**Problema:** quieres una lista de facturas vencidas para reclamar, y marcar como pagadas las que vayan entrando.

**Solución:** filtra por `status=overdue` y cierra con `PATCH /api/invoices/{id}/pay`.

```bash
# ¿Quién me debe dinero?
curl -s 'https://api.facturahub.com/api/invoices?status=overdue' -H 'x-api-key: TU_API_KEY'
```

```bash
# Marcar como pagada (paidAt opcional; por defecto, hoy)
curl -s -X PATCH https://api.facturahub.com/api/invoices/INVOICE_ID/pay \
  -H 'x-api-key: TU_API_KEY' -H 'Content-Type: application/json' \
  -d '{"paidAt":"2026-06-15"}'
```

```js
// Total pendiente de cobro y recordatorio por cliente
const overdue = await fetch(`${API}/api/invoices?status=overdue`, { headers }).then(r => r.json());
const pendiente = overdue.reduce((sum, inv) => sum + inv.total, 0);
console.log(`Te deben ${pendiente.toFixed(2)} € en ${overdue.length} facturas`);
```

> Los listados de facturas paginan: usa `?status=overdue&page=2` para la siguiente página. Filtros válidos de `status`: `draft`, `sent`, `paid`, `overdue`.

**Resultado:** un array de `Invoice` vencidas (con `total`, `dueDate`, `client`) para tu panel de cobros, y cada `pay` mueve la factura a `paid`.

---

## 4. Cierre de trimestre (IVA / Modelo 303)

**Problema:** llega el cierre trimestral y necesitas las cifras para el **Modelo 303** y un P&L para ver cómo va el negocio.

**Solución:** `GET /api/expenses/tax-summary` da las entradas del 303; `GET /api/expenses/vat-balance` te da el saldo de IVA (repercutido − soportado deducible); `GET /api/expenses/profit-loss` el P&L por fechas.

```bash
# Entradas del Modelo 303 del 2º trimestre de 2026
curl -s 'https://api.facturahub.com/api/expenses/tax-summary?quarter=2&year=2026' \
  -H 'x-api-key: TU_API_KEY'

# Saldo de IVA: repercutido menos soportado deducible (a pagar / a compensar)
curl -s 'https://api.facturahub.com/api/expenses/vat-balance?quarter=2&year=2026' \
  -H 'x-api-key: TU_API_KEY'

# Pérdidas y ganancias del trimestre (P&L usa rango de fechas from/to)
curl -s 'https://api.facturahub.com/api/expenses/profit-loss?from=2026-04-01&to=2026-06-30' \
  -H 'x-api-key: TU_API_KEY'
```

> **Ojo a los parámetros:** `tax-summary` y `vat-balance` van por **`quarter`+`year`**; `profit-loss` va por **rango de fechas `from`/`to`** (formato `YYYY-MM-DD`). Para tesorería tienes además `GET /api/expenses/cashflow`.

**Resultado:** los números que copias al Modelo 303 (IVA repercutido, IVA soportado deducible y saldo) más un P&L con ingresos, gastos y beneficio del periodo. Si quieres ir más allá del cálculo, `GET /api/tax-declarations/supported` y `POST /api/tax-declarations/generate` generan la declaración.

---

## 5. Construir un agente de facturación con MCP

**Problema:** quieres pedirle a Claude, Cursor o ChatGPT cosas como *"factura a Acme 2.000 € y mándala"* y que **actúe sobre tus datos reales**, no que solo redacte texto.

**Solución:** FacturaHub es también un **servidor MCP** (Streamable HTTP + SSE) con OAuth 2.0 o `x-api-key`. Conéctalo en tu cliente MCP:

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

Y pides en lenguaje natural:

```
"Factura a Acme 2.000 € por consultoría y mándala"   → create_invoice → send_invoice
"¿Quién me debe dinero?"                              → get_overdue
"¿Cuánto IVA debo este trimestre?"                    → get_tax_summary
"¿Qué gastos puedo deducirme?"                        → get_deductible_expenses
"Apunta este ticket (foto)"                           → OCR Claude Vision → create_expense
```

**Tools MCP disponibles (selección real):** `get_context` · `create_invoice` · `send_invoice` · `mark_invoice_paid` · `list_invoices` · `get_overdue` · `create_client` · `list_clients` · `create_expense` · `get_profit_loss` · `get_tax_summary` · `get_cashflow` · `get_deductible_expenses` · `create_task` · `list_catalog` · `get_business_context` · `save_business_context`.

**Alternativa — puente OpenAPI → MCP:** si tu stack prefiere autogenerar tools desde la API REST, apunta cualquier bridge **OpenAPI→MCP** a la spec pública y tendrás las herramientas sin escribirlas:

```
https://facturahub.com/openapi.json
```

**Resultado:** un agente que crea facturas, consulta morosos y saca el IVA ejecutando tools reales. Memoria de negocio incluida: con `save_business_context`/`get_business_context` recuerda precios y condiciones por cliente. Guía completa en [`mcp.md`](./mcp.md).

---

## 6. Deducciones: "¿qué puedo deducirme?"

**Problema:** quieres saber cuánto IVA soportado puedes deducir y qué gastos lo componen.

**Solución (REST):** en cada `Expense`, el campo `taxAmount` es el **IVA soportado deducible**. Lista tus gastos y súmalo; usa `GET /api/expenses/vat-balance` para el agregado del trimestre.

```js
// IVA deducible del periodo, desglosado por gasto
async function deducibles() {
  const expenses = await fetch(`${API}/api/expenses`, { headers }).then(r => r.json());
  const total = expenses.reduce((sum, e) => sum + (e.taxAmount || 0), 0);
  console.log(`IVA soportado deducible acumulado: ${total.toFixed(2)} €`);
  return expenses.map(e => ({ vendor: e.vendor, base: e.subtotal, ivaDeducible: e.taxAmount }));
}
```

```bash
# Filtrar por categoría y paginar
curl -s 'https://api.facturahub.com/api/expenses?category=software&page=1' -H 'x-api-key: TU_API_KEY'

# Saldo de IVA del trimestre (incluye el soportado deducible)
curl -s 'https://api.facturahub.com/api/expenses/vat-balance?quarter=2&year=2026' -H 'x-api-key: TU_API_KEY'
```

**Solución (MCP):** por lenguaje natural, la tool **`get_deductible_expenses`** responde directamente a *"¿qué gastos puedo deducirme?"* (ver receta 5).

> **Nota honesta:** no existe (todavía) un endpoint REST dedicado tipo `/api/expenses/deductible`. El dato deducible vive en `Expense.taxAmount` y en `vat-balance`; la pregunta en lenguaje natural se resuelve por MCP con `get_deductible_expenses`.

**Resultado:** el total de IVA soportado deducible y el desglose por proveedor/categoría — justo lo que necesitas para tu declaración y para no dejar deducciones sobre la mesa.

---

## 7. Automatizar con n8n (sin código)

**Problema:** usas [n8n](https://n8n.io) y quieres que un pedido de WooCommerce (o cualquier trigger) emita y envíe la factura en FacturaHub sin escribir código.

**Solución:** importa el workflow [`recipes/n8n-woocommerce.json`](./recipes/n8n-woocommerce.json) (menú de n8n → **Import from File**). Como **todavía no hay nodo nativo de FacturaHub**, el workflow usa nodos **HTTP Request** apuntando a `https://api.facturahub.com`. El flujo es exactamente la receta 1, encadenada en n8n:

1. **WooCommerce Trigger** → filtra el pedido a `processing/completed` (pagado).
2. **HTTP Request** `POST /api/clients` → crea el cliente con `name`, `taxId`, `email`, `country`.
3. **HTTP Request** `POST /api/invoices` → factura con `clientId` (del paso 2), `items[{description,quantity,unitPrice,taxRate:21}]`, `retentionRate` y `status:"sent"`.
4. **HTTP Request** `PATCH /api/invoices/{{ $json._id }}/send` → envía la factura por email.

**Auth (una sola vez):** crea una credencial **Header Auth** en n8n con `Name = x-api-key` y `Value = TU_API_KEY` (Ajustes → Integraciones en FacturaHub), y asígnala a los tres nodos HTTP Request (en la plantilla aparece como `FacturaHub API key (x-api-key)`). También vale `Authorization: Bearer TU_JWT`.

Mini-snippet de los nodos clave (cuerpos como expresión n8n):

```js
// Nodo "Crear cliente" — POST /api/clients
={{ JSON.stringify({
  name: ($json.billing.company || ($json.billing.first_name + ' ' + $json.billing.last_name)).trim(),
  taxId: $json.billing.vat_number || '',
  email: $json.billing.email,
  country: $json.billing.country || 'ES'
}) }}

// Nodo "Crear factura" — POST /api/invoices
={{ JSON.stringify({
  clientId: $json._id,                 // _id devuelto por "Crear cliente"
  status: 'sent', retentionRate: 0,
  items: ($('WooCommerce Trigger (pedido)').item.json.line_items || []).map(li => ({
    description: li.name, quantity: li.quantity, unitPrice: Number(li.price), taxRate: 21
  }))
}) }}

// Nodo "Enviar factura" — PATCH /api/invoices/{id}/send
=https://api.facturahub.com/api/invoices/{{ $json._id }}/send
```

> **Honesto:** no existe (todavía) un nodo n8n nativo de FacturaHub ni webhooks salientes; el workflow se construye con HTTP Request sobre los endpoints REST reales (`/api/clients`, `/api/invoices`, `/api/invoices/{id}/send`). Sustituye `REEMPLAZA_CREDENCIAL_ID` por el id de tu credencial Header Auth al importar.

**Resultado:** cada pedido pagado en WooCommerce crea su cliente, emite la factura con IVA 21% y la manda por correo — sin intervención manual. El mismo patrón sirve cambiando el trigger por Webhook, Shopify, Typeform, etc.

---

<div align="center">

¿Falta una receta? Toda la superficie está en [`openapi.json`](./openapi.json) · **[Empieza gratis →](https://facturahub.com/register)**

</div>
