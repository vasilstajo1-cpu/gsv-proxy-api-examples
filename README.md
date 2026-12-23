![GSV Static Residential & Mobile Proxy API](./gsv-apimarket-cover.jpg)

# GSV Static Residential & 4G/5G Mobile Proxy API — Examples
[<img src="https://run.pstmn.io/button.svg" alt="Run In Postman" style="width: 128px; height: 32px;">](https://god.gw.postman.com/run-collection/60929296-3581aa6f-3b4b-4b89-b358-9a0a172d9263?action=collection%2Ffork&source=rip_markdown&collection-url=entityId%3D60929296-3581aa6f-3b4b-4b89-b358-9a0a172d9263%26entityType%3Dcollection%26workspaceId%3D5f8d6660-b686-434d-8cc2-545a6121b6a3)
Official public code examples for **GSV Proxy Vault**, operated by **GLOBAL SECURE VAULT LTD** (UK Co. No. 17311063, London).

Route HTTP/HTTPS requests through real residential broadband and 4G/5G mobile ISP lines (`IT: AS1267 WIND TRE`, `AL: AS50616 ONE Albania 4G/5G & AS47394 ASC Fiber`).

## Endpoints
- `GET /api/v1/rapid/nodes` — Live active exit nodes, protocols & online status
- `GET /api/v1/rapid/fetch` — Geo-localized JSON/HTML fetch (`url`, `country`, `portId`, `nodeId`)

## Quick Start (cURL)
```bash
curl "https://proxy.globalsecurevault.io/api/v1/rapid/fetch?url=https://ipinfo.io/json&country=IT" \
  -H "X-GSV-Bridge-Key: YOUR_API_KEY"
```

## Python
```python
import requests

resp = requests.get(
    "https://proxy.globalsecurevault.io/api/v1/rapid/fetch",
    params={"url": "https://ipinfo.io/json", "country": "IT"},
    headers={"X-GSV-Bridge-Key": "YOUR_API_KEY"},
    timeout=30,
)
print(resp.json())
```

## Node.js
```js
const res = await fetch(
  "https://proxy.globalsecurevault.io/api/v1/rapid/fetch?url=https://ipinfo.io/json&country=IT",
  { headers: { "X-GSV-Bridge-Key": "YOUR_API_KEY" } }
);
console.log(await res.json());
```

## Acceptable Use
Public web data collection, SEO/SERP verification, localized QA testing, and brand protection only. No unauthorized access, spam, or abusive traffic.

## Portal & Contact
- Client Portal: https://proxy.globalsecurevault.io/?mode=client
- Email: info@globalsecurevault.io
