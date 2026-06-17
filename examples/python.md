# Ejemplos en Python — FacturaHub API

```python
import os, requests

API = "https://api.facturahub.com"
HEADERS = {"x-api-key": os.environ["FACTURAHUB_API_KEY"], "Content-Type": "application/json"}

# Crear un cliente
def create_client():
    r = requests.post(f"{API}/api/clients", headers=HEADERS, json={
        "name": "Acme S.L.", "taxId": "B12345678", "email": "hola@acme.es", "country": "ES",
    })
    r.raise_for_status()
    return r.json()

# Crear y enviar una factura (IVA 21% + IRPF 15%)
def create_invoice(client_id):
    r = requests.post(f"{API}/api/invoices", headers=HEADERS, json={
        "clientId": client_id,
        "items": [{"description": "Consultoría junio", "quantity": 1, "unitPrice": 1250, "taxRate": 21}],
        "retentionRate": 15,
        "status": "sent",
    })
    r.raise_for_status()
    inv = r.json()
    requests.patch(f"{API}/api/invoices/{inv['_id']}/send", headers=HEADERS)
    return inv

# ¿Quién me debe dinero?
def overdue():
    return requests.get(f"{API}/api/invoices", headers=HEADERS, params={"status": "overdue"}).json()

# Escanear un ticket (OCR con IA · consume 1 acción de IA)
def scan_receipt(data_url):
    r = requests.post(f"{API}/api/expenses/scan-receipt", headers=HEADERS, json={"image": data_url})
    if r.status_code == 402:
        raise RuntimeError("Sin acciones de IA — recarga un pack")
    return r.json()

if __name__ == "__main__":
    c = create_client()
    print(create_invoice(c["_id"]))
```
