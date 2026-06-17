# Ejemplos en JavaScript / Node — FacturaHub API

Sin dependencias (usa `fetch`, nativo en Node 18+ y el navegador).

```js
const API = 'https://api.facturahub.com';
const headers = { 'x-api-key': process.env.FACTURAHUB_API_KEY, 'Content-Type': 'application/json' };

// Crear un cliente
async function createClient() {
  const res = await fetch(`${API}/api/clients`, {
    method: 'POST', headers,
    body: JSON.stringify({ name: 'Acme S.L.', taxId: 'B12345678', email: 'hola@acme.es', country: 'ES' }),
  });
  if (!res.ok) throw new Error((await res.json()).error);
  return res.json();
}

// Crear y enviar una factura
async function invoice(clientId) {
  const res = await fetch(`${API}/api/invoices`, {
    method: 'POST', headers,
    body: JSON.stringify({
      clientId,
      items: [{ description: 'Consultoría junio', quantity: 1, unitPrice: 1250, taxRate: 21 }],
      retentionRate: 15,
      status: 'sent',
    }),
  });
  const inv = await res.json();
  await fetch(`${API}/api/invoices/${inv._id}/send`, { method: 'PATCH', headers });
  return inv;
}

// ¿Quién me debe dinero?
async function overdue() {
  const res = await fetch(`${API}/api/invoices?status=overdue`, { headers });
  return res.json();
}

// Escanear un ticket (OCR con IA · consume 1 acción de IA)
async function scanReceipt(dataUrl) {
  const res = await fetch(`${API}/api/expenses/scan-receipt`, {
    method: 'POST', headers, body: JSON.stringify({ image: dataUrl }),
  });
  if (res.status === 402) throw new Error('Sin acciones de IA — recarga un pack');
  return res.json();
}

const client = await createClient();
console.log(await invoice(client._id));
```
