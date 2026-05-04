# Account, Balance & Billing

All account endpoints use Bearer token auth (`Authorization: Bearer <api_key>`).

## Balance

```bash
curl https://api.dancehorse.ai/api/v1/balance \
  -H "Authorization: Bearer dh-xxx"
```

Response: `{"customer_id": 1, "name": "...", "balance": 123.45}`

## Billing history

```bash
# Recent bills
curl "https://api.dancehorse.ai/api/v1/bills?page=1&page_size=20" \
  -H "Authorization: Bearer dh-xxx"

# Filter by modality
curl "https://api.dancehorse.ai/api/v1/bills?modality=video&page=1&page_size=20" \
  -H "Authorization: Bearer dh-xxx"

# Filter by date range
curl "https://api.dancehorse.ai/api/v1/bills?start=2024-01-01&end=2024-01-31" \
  -H "Authorization: Bearer dh-xxx"

# Single bill detail
curl "https://api.dancehorse.ai/api/v1/bills/{order_id}" \
  -H "Authorization: Bearer dh-xxx"
```

Query params: `page`, `page_size`, `bill_type`, `model_id`, `modality`, `start`, `end`

Each bill record includes: `order_id`, `amount`, `balance_before`, `balance_after`, `model_id`, `channel_id`, `modality`, `status`, `latency_ms`, `created_at`

## Recharge history

```bash
curl "https://api.dancehorse.ai/api/v1/recharge-logs?page=1&page_size=20" \
  -H "Authorization: Bearer dh-xxx"
```

## Video task history

```bash
# List tasks
curl "https://api.dancehorse.ai/api/v1/video/tasks?page=1&page_size=20" \
  -H "Authorization: Bearer dh-xxx"

# Single task
curl "https://api.dancehorse.ai/api/v1/video/tasks/{task_id}" \
  -H "Authorization: Bearer dh-xxx"
```

## List available models

```bash
# All models
curl "https://api.dancehorse.ai/api/v1/models" \
  -H "Authorization: Bearer dh-xxx"

# Filter by modality
curl "https://api.dancehorse.ai/api/v1/models?modality=video" \
  -H "Authorization: Bearer dh-xxx"

# Single model detail (includes channel pricing)
curl "https://api.dancehorse.ai/api/v1/models/{model_id}" \
  -H "Authorization: Bearer dh-xxx"
```

## Recharge (Stripe)

```bash
# Get available packages
curl "https://api.dancehorse.ai/api/v1/stripe/packages" \
  -H "Authorization: Bearer dh-xxx"

# Create checkout session
curl -X POST "https://api.dancehorse.ai/api/v1/stripe/create-checkout-session" \
  -H "Authorization: Bearer dh-xxx" \
  -H "Content-Type: application/json" \
  -d '{"package_id": "pkg_xxx"}'
```

## API key management

API keys are managed via the web console at https://console.dancehorse.ai/. OAuth login (GitHub/Google) auto-generates a key.

## Python example: check balance and recent spend

```python
import httpx

API_BASE = "https://api.dancehorse.ai/api/v1"
HEADERS = {"Authorization": "Bearer dh-xxx"}

# Check balance
balance = httpx.get(f"{API_BASE}/balance", headers=HEADERS).json()
print(f"Balance: ¥{balance['balance']:.2f}")

# Recent video spend
bills = httpx.get(f"{API_BASE}/bills", headers=HEADERS,
    params={"modality": "video", "page_size": 10}).json()
for bill in bills["data"]:
    print(f"{bill['created_at']}: {bill['model_id']} ¥{bill['amount']:.4f}")
```
