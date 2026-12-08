# Payments API: integration guide

Accept card and mobile-money payments from your own app or website. Everything happens over HTTPS with JSON, so you need no SDK and no library: any language that can make a web request works.

Replace `https://pay.example.com` in the examples with the address you were given.

You are given your **own** API keys. They are issued to you alone and are never anyone else's keys:

- a **test key** (starts with `pgk_test_`) you can use right away: it only ever starts **test payments**, where no real money moves;
- a **live key** (starts with `pgk_live_`), which you get once you have finished testing and the gateway owner has approved you. It only ever starts **live payments**.

If you asked for callbacks you also get a **callback secret**. Keep all of these on your **server**. Never put them in a web page, a mobile app or a public repository.

Machine-readable spec: [openapi.yaml](openapi.yaml) (generate a client in any language with OpenAPI Generator).

## 1. Start a payment

From your server:

```bash
curl https://pay.example.com/v1/transactions \
  -H "Authorization: Bearer $PAYMENTS_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item": "gold", "email": "customer@example.com"}'
```

```json
{
  "reference": "ps_3f9c…",
  "mode": "test",
  "authorization_url": "https://checkout.paystack.com/…",
  "access_code": "…"
}
```

Send your customer to `authorization_url`. They choose how to pay (card, or mobile money with their phone number where available) on the secure payment page, so you never handle card or phone details.

You do not choose test or live in the request: **your key decides it** (see [Test before going live](#test-before-going-live)). The response reports which one you got in `mode`.

`item` is one of the items set up for your account; the price is fixed on our side. If your account was set up for custom amounts, send `amount` (a whole number in the smallest unit, so 5000 NGN is `500000`) and `currency` instead of `item`. Amounts above your limit are refused.

### Never charge twice: send an `Idempotency-Key`

If your request times out or you get a `502`, you cannot tell whether the payment was created, and retrying blindly can create a second one. Send an **`Idempotency-Key`** header (8 to 64 letters, digits, `-` or `_`; your order id plus an attempt number works well). A retry with the same key and the same request returns the **same** payment, with the response header `Idempotent-Replayed: true`:

```bash
curl https://pay.example.com/v1/transactions \
  -H "Authorization: Bearer $PAYMENTS_API_KEY" \
  -H "Idempotency-Key: order-1001-attempt-1" \
  -H "Content-Type: application/json" \
  -d '{"item": "gold", "email": "customer@example.com"}'
```

- Keys are remembered for 24 hours and belong to you alone.
- The same key with a **different** request is refused (`422`, `idempotency_key_reused`), so one key means one payment.
- The same key while the first request is still being processed gets `409` (`request_in_progress`): wait a moment and retry.
- If that payment has since expired, the retry gets `409` (`payment_expired`): start a new payment with a **new** key.
- A start that failed with `502` is never counted, and its key is free to reuse.

**Store the `reference` and the `authorization_url` with your order as soon as you receive them.** The status call does not return the link, so if your customer reloads the page, send them to the stored link instead of starting a second payment (and start a fresh one only if the stored payment has expired).

## 2. Find out whether they paid

When the customer returns to your site, **your server** asks for the verified status. We re-check with the payment provider, so this is the answer to trust. Call it from your server, not from the customer's browser: browsers are only allowed to call this API from origins we have approved for the gateway itself.

```bash
curl https://pay.example.com/v1/transactions/ps_3f9c… \
  -H "Authorization: Bearer $PAYMENTS_API_KEY"
```

Send your API key: your payments are private to you, and a request without your key (or with someone else's) is refused.

```json
{ "reference": "ps_3f9c…", "status": "success", "item": "gold", "amount": 9900, "currency": "GHS", "mode": "live" }
```

`status` is one of: `pending` (not paid yet), `success` (paid in time), `failed` (a payment attempt failed; the customer may retry), `expired` (not paid within the time limit, 30 minutes by default) or `paid_late` (paid after the time limit). **Deliver the goods only on `success`.** Treat `expired` as a cancelled order.

| `status` | Meaning | Deliver? |
|---|---|---|
| `success` | Paid inside the time limit | **Yes**. The only status that means deliver |
| `pending` | Not paid yet | No. Keep waiting and check again |
| `failed` | A payment attempt failed | No. The customer may retry |
| `expired` | Not paid within the time limit | No. Cancel the order |
| `paid_late` | Paid after it expired | **No.** Do not deliver; the owner refunds it or contacts you |

`paid_late` means the customer paid an old link after the payment had already expired. **Do not deliver the order.** The gateway owner refunds it or contacts you to agree otherwise, and you receive a `payment.paid_late` callback so you can tell the customer.

The payment link itself cannot be switched off once issued, so an expired link may still be paid by a customer who kept it. That is why `paid_late` exists: such a payment is never reported as a success. Do not rely on the customer's browser returning to your site: a customer can pay and close the tab, which is why callbacks (next) exist.

## 3. Get told when a payment succeeds (callbacks)

If a callback address was set for you, we send a signed request to it as soon as a payment succeeds:

```
POST <your callback address>
X-Gateway-Timestamp: 1765148400
X-Gateway-Signature: 9b1e…   (hex)
Content-Type: application/json

{"event":"payment.success","data":{"reference":"ps_3f9c…","item":"gold","email":"…","amount":9900,"currency":"GHS","mode":"live"}}
```

**Always check the signature** before trusting a callback. The signature is the hex HMAC-SHA256, using your callback secret, of the timestamp, a dot, and the exact raw body. Reject callbacks older than 5 minutes. Reply with any `2xx` status. If your server does not, we try again up to 10 more times over about two days (after 30 seconds, 2 minutes, 10 minutes, 30 minutes, then 1, 2, 4, 8, 12 and 24 hours), whatever the failure was. Retries are stored on our side, so a restart or an outage on our end does not lose them. After that we give up. The same event can also arrive more than once, so make your handler safe to repeat (look up the `reference` and ignore it if already fulfilled).

**A callback is a notification, not a guarantee, so run a reconciliation job.** A callback can arrive late or twice, retries stop after about two days, and your server can be down for longer than that. Every few minutes, look up each of your orders that is still `pending` (and has not passed its time limit) with the status call from step 2. This job is required, not optional: callbacks only make things faster. Callbacks are sent for payments that succeed (`payment.success`) and for payments paid after they expired (`payment.paid_late`, which you must not fulfil). Failed and expired payments are visible only through the status call.

Header names are spelled differently by different frameworks (`X-Gateway-Timestamp`, `x-gateway-timestamp`, or `HTTP_X_GATEWAY_TIMESTAMP` in Django's `request.META` and PHP's `$_SERVER`). The examples below normalise them, so they work with any.

**Node.js**

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verify(rawBody, headers, secret) {
  // Node lower-cases header names, so req.headers works as it is. Pass the RAW body (see below).
  const ts = headers["x-gateway-timestamp"], sig = headers["x-gateway-signature"] ?? "";
  if (!/^\d+$/.test(ts ?? "") || Math.abs(Date.now() / 1000 - Number(ts)) > 300) return false;
  const want = createHmac("sha256", secret).update(`${ts}.${rawBody}`).digest("hex");
  return want.length === sig.length && timingSafeEqual(Buffer.from(want), Buffer.from(sig));
}
```

**Python**

```python
import hashlib, hmac, time

def verify(raw_body: bytes, headers: dict, secret: str) -> bool:
    # Flask/FastAPI headers are case-insensitive; Django's request.META uses HTTP_X_GATEWAY_TIMESTAMP. Normalise both:
    h = {k.lower().replace("_", "-").removeprefix("http-"): v for k, v in headers.items()}
    ts, sig = h.get("x-gateway-timestamp", ""), h.get("x-gateway-signature", "")
    if not ts.isdigit() or abs(time.time() - int(ts)) > 300:
        return False
    want = hmac.new(secret.encode(), ts.encode() + b"." + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(want, sig)
```

**PHP**

```php
function verify(string $raw, array $headers, string $secret): bool {
    // Works with getallheaders() and with $_SERVER (HTTP_X_GATEWAY_TIMESTAMP):
    $h = [];
    foreach ($headers as $k => $v) { $h[strtolower(str_replace('_', '-', preg_replace('/^HTTP_/i', '', (string)$k)))] = $v; }
    $ts = $h['x-gateway-timestamp'] ?? ''; $sig = $h['x-gateway-signature'] ?? '';
    return ctype_digit($ts) && abs(time() - (int)$ts) <= 300
        && hash_equals(hash_hmac('sha256', "$ts.$raw", $secret), $sig);
}
```

### Getting the raw body right

This is where most integrations go wrong. If your framework parses the JSON before your code runs and you verify the re-encoded copy, the bytes differ and the signature check fails. Read the body as **raw bytes or text first**, verify, and only then parse it:

- **Express:** `app.post("/payments/callback", express.raw({ type: "application/json" }), (req, res) => { verify(req.body.toString("utf8"), req.headers, secret); ... })`. Mount this route **before** any global `express.json()`.
- **Next.js (route handler):** `const raw = await req.text(); verify(raw, Object.fromEntries(req.headers), secret);`
- **Django:** `request.body` (bytes) and `request.headers` or `request.META`.
- **Flask:** `request.get_data()`. **FastAPI:** `await request.body()`.
- **Laravel / plain PHP:** `file_get_contents('php://input')` or `$request->getContent()`.
- **Rails:** `request.raw_post`. **Go:** `io.ReadAll(r.Body)`. **Spring:** take the body as `String` or `byte[]`, not a mapped object.

.

## Test before going live

Build and test with your **test key**. Payments it starts are test payments: you pay with the provider's test cards and phone numbers, and no real money moves. A test key can never start a live payment, and it can only read your own test payments. Make a full test payment end to end (start, pay, status, callback) before you ask for live access.

When you are ready, ask the gateway owner for a **live key**. They approve you first, then issue the key. To protect you, a live key is normally **locked to your server's IP address** and has a **daily limit** on how much it can charge, so tell them your server's public address and the volume you expect. A live key starts live payments only, and reads only your own live payments.

Switching to live is just swapping the key in your server's settings. Keep your test key for testing, since both work side by side. If a request sends a `mode` that disagrees with the key you are using, it is refused with a clear message instead of guessing. Every response includes `"mode": "test"` or `"live"`, so you always know which one you got.

## Errors

Every error is a plain sentence plus a stable `code`:

```json
{ "error": "Enter a valid email address.", "code": "invalid_email" }
```

| Status | When |
|---|---|
| 400 | Something in your request is missing or invalid (the message says what) |
| 401 | Missing or invalid API key, including reading one of your payments without your key |
| 403 | Not allowed for your key. The message says why: a test key asked for a live payment (`test_key_only`), a live key asked for a test one (`live_key_only`), the key is used from an address it is not locked to (`ip_not_allowed`), or a custom amount when only fixed items are enabled |
| 404 | No payment with that reference (also returned for another developer's payment) |
| 409 | The `Idempotency-Key` is still being processed (`request_in_progress`), or its payment has expired (`payment_expired`) |
| 422 | That `Idempotency-Key` was already used for a different request (`idempotency_key_reused`) |
| 429 | Too many requests, or your key's daily limit is reached (`daily_limit_reached`, which resets at midnight UTC). The message and the `Retry-After` header say how long to wait |
| 502 | The payment provider could not be reached. Safe to retry |

Limits: about 120 payment starts per minute per key, plus the daily limits set on your key. Repeated requests with a bad key, or with a good key from the wrong address, are blocked for a few minutes.

## Keep it safe

- Make the "start a payment" call from your server, not from the browser.
- Send an `Idempotency-Key` on every start, and store the `reference` and `authorization_url` with your order.
- Run the reconciliation job for orders still `pending`. Treat only `success` as deliverable.
- Store the API key and callback secret in environment variables or a secret manager.
- Verify every callback signature and confirm `status` with `GET /v1/transactions/{reference}` before delivering anything of value.
- Use the test key everywhere except your production server. Only the production server needs the live key.
- Give us your production server's public IP address so your live key can be locked to it. A leaked key then cannot be used from anywhere else.
- If a key may have leaked, tell us. We replace it immediately and the old one stops working at once. You can ask for a new key at any time, so rotate keys when someone who knew them leaves.

---

© All rights reserved. This documentation is provided for customers integrating with the Payments API.
