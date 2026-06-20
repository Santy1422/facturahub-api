<div align="center">

# FacturaHub API — facturación con IA para España

**Parte del ecosistema [FacturaHub](https://facturahub.com?utm_source=github&utm_medium=referral&utm_campaign=api)** — facturación en España, **Verifactu**, **IVA**, **Modelo 303** y automatización fiscal con IA.

**API REST + servidor MCP** para crear y gestionar facturas, gastos, clientes, catálogo y tareas — con **IVA/IRPF**, **Verifactu**, **factura electrónica** y **Modelo 303**. Gratis para empezar, sin tarjeta.

[Documentación interactiva (Swagger)](https://facturahub.com/api-docs/) · [openapi.json](https://facturahub.com/openapi.json) · [Guía y MCP](https://facturahub.com/es/spain/docs) · [Empieza gratis](https://facturahub.com/register)

</div>

---

## Qué es

FacturaHub es un **ERP ligero AI-native** para autónomos y pymes en España: la IA hace tu administración (facturas, gastos, IVA, Modelo 303) y tú recuperas horas y dinero. Esta API te deja **automatizar todo eso desde tu código** — y, como bonus, la misma funcionalidad está expuesta como **servidor MCP** para que agentes de IA (Claude, Cursor, ChatGPT) actúen sobre tus datos directamente.

- **Categoría:** API de facturación con IA / Verifactu / factura electrónica (España).
- **Auth:** API key (`x-api-key`) o JWT (`Authorization: Bearer`).
- **Formato:** JSON. Spec **OpenAPI 3.1** → [`openapi.json`](./openapi.json).
- **Precio:** plan único gratis, todo ilimitado; lo único medido es el uso de IA (25 acciones/mes gratis, packs de tokens de pago único desde 4,99 €).

> ¿Buscas "API de facturación en España", "API Verifactu", "factura electrónica por API" o "MCP para facturación"? Estás en el sitio correcto.

## Autenticación

Manda una de estas cabeceras en cada petición:

```
x-api-key: TU_API_KEY            # Ajustes → Integraciones
Authorization: Bearer TU_JWT     # de POST /auth/login
```

## Empezar en 60 segundos

```bash
# 1) Inicia sesión (o POST /auth/register)
curl -s https://api.facturahub.com/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"tu@email.com","password":"••••••••"}'
# → { "token": "...", "apiKey": "...", "user": { ... } }

# 2) Crea una factura (IVA 21% calculado)
curl -s https://api.facturahub.com/api/invoices \
  -H 'x-api-key: TU_API_KEY' -H 'Content-Type: application/json' \
  -d '{"clientId":"...","items":[{"description":"Consultoría junio","quantity":1,"unitPrice":1250,"taxRate":21}]}'

# 3) ¿Quién me debe dinero?
curl -s 'https://api.facturahub.com/api/invoices?status=overdue' -H 'x-api-key: TU_API_KEY'
```

Más en **[examples/](./examples/)**: [cURL](./examples/curl.md) · [JavaScript / Node](./examples/javascript.md) · [Python](./examples/python.md) · [PHP](./examples/php.md).

Recetas end-to-end: **[cookbook.md](./cookbook.md)**.

Automatización n8n (workflow importable): [`recipes/n8n-woocommerce.json`](./recipes/n8n-woocommerce.json).

## Recursos

| Recurso | Para qué |
|---|---|
| **Auth** | Registro, login, cuenta + saldo de acciones de IA |
| **Invoices** | Crear, enviar, marcar pagada, PDF, Verifactu |
| **Clients** | CRM de clientes (lo usa también el POS) |
| **Expenses** | Gastos, **OCR de tickets con IA**, P&L, IVA/Modelo 303, cashflow |
| **Catalog** | Productos/servicios con stock (POS + WooCommerce) |
| **Tasks** | Tareas Kanban con vencimientos |

Referencia completa e interactiva: **[facturahub.com/api-docs](https://facturahub.com/api-docs/)**.

## Conectar un agente de IA (MCP)

La misma API es un **servidor MCP** (SSE + Streamable HTTP) con **OAuth 2.0** o `x-api-key`. Claude Desktop/Code, Cursor o ChatGPT se conectan y **ejecutan acciones sobre tus datos** — no es un chatbot que solo genera texto. También puedes apuntar cualquier puente **OpenAPI→MCP** a [`openapi.json`](./openapi.json) para autogenerar herramientas. Guía: **[mcp.md](./mcp.md)**.

```
"Factura a Acme 2.000 € por consultoría y mándala"   → create_invoice → send_invoice
"¿Quién me debe dinero?"                              → get_overdue
"¿Cuánto IVA debo este trimestre?"                    → get_tax_summary
"¿Qué gastos puedo deducirme?"                        → get_deductible_expenses
```

## Verifactu y factura electrónica

FacturaHub genera registros de facturación **encadenados/inalterables** y los envía a la **AEAT** (vía Verifacti). Obligatorio en **enero 2027 (sociedades) / julio 2027 (autónomos)**; disponible hoy y gratis, se activa sin migrar datos. Detalle técnico: [facturahub.com/es/spain/compliance](https://facturahub.com/es/spain/compliance).

## Notas honestas

- Esta documentación cubre los recursos públicos principales. Admin, billing, proveedores de e-factura y webhooks de integración quedan fuera.
- **Roadmap (todavía no disponible):** sandbox público, webhooks salientes (`invoice.paid`…), base path versionada. No anunciamos lo que no está enviado.
- Borrados son *soft delete*: los listados excluyen registros borrados.

## Quién está detrás

Servicio operado por **Santiago García Soberón** (empresario individual / eenmanszaak, Países Bajos; NIF-IVA **NL005389259B40**, Haarlem). Datos cifrados, servidores en la UE, RGPD. Exportación CSV+PDF cuando quieras.

---

<div align="center">

**[Empieza gratis →](https://facturahub.com/register)** · Sin tarjeta · Sin muros de pago · Sin llamadas de ventas

</div>

## Ecosistema FacturaHub
- 🌐 [FacturaHub](https://facturahub.com?utm_source=github&utm_medium=referral&utm_campaign=api) — la app (gratis, Verifactu incluido)
- 🔌 [facturahub-api](https://github.com/FacturaHub-com/facturahub-api) — API REST + OpenAPI 3.1
- 🤖 [facturahub-mcp](https://github.com/FacturaHub-com/facturahub-mcp) — servidor MCP (Claude, Cursor, ChatGPT)
- 🧾 [facturahub-verifactu](https://github.com/FacturaHub-com/facturahub-verifactu) — Verifactu por API
- 🧮 Librerías: nif-validator · iva · iban-es · factura-number · verifactu-qr · verifactu-hash · modelo-303
- ⚙️ Automatización: facturahub-n8n · n8n-nodes-facturahub · facturahub-woocommerce · facturahub-shopify

Temas: Verifactu · Facturación electrónica · IVA · Modelo 303 · AEAT · NIF/CIF · Autónomos · MCP · IA · España
