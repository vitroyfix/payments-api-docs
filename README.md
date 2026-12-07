# Payments API: integration guide

Accept card and mobile-money payments from your own app or website. Everything happens over HTTPS with JSON, so you need no SDK and no library: any language that can make a web request works.

Replace `https://pay.example.com` in the examples with the address you were given.

You were given an **API key** (starts with `pgk_`) and, if you asked for callbacks, a **callback secret**. Keep both on your **server**. Never put them in a web page, a mobile app or a public repository.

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

Optional field `"mode": "test"` makes this a test payment (see [Test before going live](#test-before-going-live)). If you leave it out you get the server's default mode, which the response reports.

`item` is one of the items set up for your account; the price is fixed on our side. If your account was set up for custom amounts, send `amount` (a whole number in the smallest unit, so 5000 NGN is `500000`) and `currency` instead of `item`. Amounts above your limit are refused.

Starting a payment twice creates two payments. Keep the `reference` with your own order so you can match it later.

## 2. Find out whether they paid

When the customer returns to your site, **your server** asks for the verified status. We re-check with the payment provider, so this is the answer to trust. Call it from your server, not from the customer's browser: browsers are only allowed to call this API from origins we have approved for the gateway itself.

```bash
curl https://pay.example.com/v1/transactions/ps_3f9c…
```

```json
{ "reference": "ps_3f9c…", "status": "success", "item": "gold", "amount": 9900, "currency": "GHS", "mode": "live" }
```

`status` is `pending`, `success` or `failed`. Deliver the goods only on `success`. Do not rely on the customer's browser returning to your site: a customer can pay and close the tab, which is why callbacks (next) exist.

## 3. Get told when a payment succeeds (callbacks)

If a callback address was set for you, we send a signed request to it as soon as a payment succeeds:

```
POST <your callback address>
X-Gateway-Timestamp: 1765148400
X-Gateway-Signature: 9b1e…   (hex)
Content-Type: application/json

{"event":"payment.success","data":{"reference":"ps_3f9c…","item":"gold","email":"…","amount":9900,"currency":"GHS","mode":"live"}}
```

**Always check the signature** before trusting a callback. The signature is the hex HMAC-SHA256, using your callback secret, of the timestamp, a dot, and the exact raw body. Reject callbacks older than 5 minutes. Reply with any `2xx` status. If your server does not, we try again up to 5 times over about 30 seconds (and not at all after a `4xx` other than `429`), then give up. The same event can also arrive more than once, so make your handler safe to repeat (look up the `reference` and ignore it if already fulfilled).

**A callback is a fast notification, not a guarantee.** If your server is down for more than about half a minute you will miss it. So also check any order that is still `pending` using the status call from step 2, for example every few minutes. Callbacks are sent only for successful payments; a `failed` payment is visible only through the status call.

**Node.js**

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verify(rawBody, headers, secret) {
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
    ts, sig = headers.get("X-Gateway-Timestamp", ""), headers.get("X-Gateway-Signature", "")
    if not ts.isdigit() or abs(time.time() - int(ts)) > 300:
        return False
    want = hmac.new(secret.encode(), ts.encode() + b"." + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(want, sig)
```

**PHP**

```php
function verify(string $raw, array $h, string $secret): bool {
    $ts = $h['X-Gateway-Timestamp'] ?? ''; $sig = $h['X-Gateway-Signature'] ?? '';
    return ctype_digit($ts) && abs(time() - (int)$ts) <= 300
        && hash_equals(hash_hmac('sha256', "$ts.$raw", $secret), $sig);
}
```

Use the **raw** body bytes exactly as received. Re-encoding the JSON changes the bytes and the check will fail. Go, Ruby, Java and C# versions are in [callbacks-other-languages.md](callbacks-other-languages.md).

## Test before going live

Send `"mode": "test"` with a payment to make it a **test payment**: you pay with the provider's test cards and phone numbers, and no real money moves. Test mode keeps working when the server is live, as long as the gateway owner has kept test mode set up (if not, you get a clear "not set up" message), so you can keep testing after you launch. Make a full test payment end to end (start, pay, status, callback) before you take real ones.

Real payments need the server to be in live mode, which the gateway owner controls: if it is not live yet, a request with `"mode": "live"` is refused with a clear message. If you send no `mode`, you get the server's default. Every response includes `"mode": "test"` or `"live"`, so you always know which one you got. Do not hard-code `"mode": "test"` in production code.

## Errors

Every error is a plain sentence plus a stable `code`:

```json
{ "error": "Enter a valid email address.", "code": "invalid_email" }
```

| Status | When |
|---|---|
| 400 | Something in your request is missing or invalid (the message says what) |
| 401 | Missing or invalid API key |
| 403 | Not allowed for your account (for example a custom amount when only fixed items are enabled) |
| 404 | No payment with that reference |
| 429 | Too many requests. The message and the `Retry-After` header say how long to wait |
| 502 | The payment provider could not be reached. Safe to retry |

Limits: about 120 payment starts per minute per key. Repeated requests with a bad key are blocked for a few minutes.

## Keep it safe

- Make the "start a payment" call from your server, not from the browser.
- Store the API key and callback secret in environment variables or a secret manager.
- Verify every callback signature and confirm `status` with `GET /v1/transactions/{reference}` before delivering anything of value.
- If a key may have leaked, tell us. We replace it immediately and the old one stops working at once.

---

© All rights reserved. This documentation is provided for customers integrating with the Payments API.
