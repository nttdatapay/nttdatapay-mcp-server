# Transaction API — Integration Flow

> This guide specifies the transaction flows currently defined for this integration: order
> creation + checkout + the gateway return callback, Transaction Status lookup, Refund Initiate,
> and Refund Status lookup. It is written as an implementation-agnostic guide for building a new
> kit (in any language/framework) that reproduces these flows — it is not tied to any particular
> reference project. All four operations share one OAuth step and one encryption scheme; do not
> add any operation beyond these four.

### 🌐 **Observed endpoint values**

| Placeholder | Observed UAT URL | Production URL |
|---|---|---|
| `{OAUTH_URL}` | `https://paynetzuat.atomtech.in/otsv2/staging/oauth` | `https://payment.atomtech.in/otsv2/payment/oauth` |
| `{ORDER_URL}` | `https://paynetzuat.atomtech.in/otsv2/payment/order` | `https://payment.atomtech.in/otsv2/payment/order` |
| `{STATUS_URL}` | `https://paynetzuat.atomtech.in/otsv2/payment/status` | `https://payment.atomtech.in/otsv2/payment/status` |
| `{REFUND_URL}` | `https://paynetzuat.atomtech.in/otsv2/payment/refund` | `https://payment.atomtech.in/otsv2/payment/refund` |

These must stay configurable per environment (UAT vs. production), not hardcoded — see
`payment://docs/api-spec` for the full per-operation detail.

## 🔄 **Transaction Flow**

```mermaid
sequenceDiagram
    participant User as 👤 Customer
    participant Frontend as 🖥️ Checkout Page
    participant Backend as ⚙️ Order Service
    participant OAuth as 🔑 OAuth Server
    participant Gateway as 🏦 Order API
    participant SDK as 📱 Checkout SDK

    User->>Frontend: 1. Enter amount, submit
    Frontend->>Backend: 2. Request order creation { amount }

    Backend->>OAuth: 3. Request access token (Basic auth: merchId:clientSecret)
    OAuth-->>Backend: 4. { access_token, token_type, expires_in }

    Backend->>Backend: 5. Build merchant transaction ID + order payload
    Backend->>Backend: 6. Encrypt payload with the request encryption key
    Backend->>Gateway: 7. Submit order (encData, merchId), Authorization: Bearer <token>

    alt Success
        Gateway-->>Backend: 8. atomTokenId (plain JSON, or an encData= string to decrypt)
        Backend-->>Frontend: 9. { success, atomTokenId, merchTxnId, amount, merchId, custEmail, custMobile, returnUrl }
        Frontend->>SDK: 10. Launch checkout with the returned token
        SDK->>User: 11. Payment page opens, user completes payment
        SDK->>Backend: 12. Gateway posts back to the configured return endpoint with encData
        Backend->>Backend: 13. Decrypt encData with the response encryption key
        Backend->>Backend: 14. Extract transaction fields + evaluate success
        Backend-->>User: 15. Redirect to a receipt page with the extracted fields
    else Failure
        Backend-->>Frontend: 8b. { error, errorCode, response }
    end
```

---

## 📝 **Required components**

A kit implementing this Transaction API needs, at minimum:

1. **An order-initiation endpoint** that accepts an amount from the frontend and returns either
   a success payload (token + checkout details) or an error payload.
2. **An OAuth token step** that runs before every order call (see "OAuth access token" below).
3. **An encryption module** implementing the algorithm in `payment://docs/encryption` — used both
   to encrypt the outgoing order payload and to decrypt gateway responses.
4. **A return/callback endpoint** that the gateway posts back to after the customer completes
   payment, which decrypts the callback body and extracts the transaction result.
5. **A checkout page** that calls the gateway's own checkout SDK with the token returned from
   step 1, and a **receipt page** that renders the fields extracted in step 4.

## 🔑 **1. OAuth access token**

Obtain a bearer token before calling the order endpoint:
```yaml
Method: POST
URL: {OAUTH_URL}?merchId={merchId}
Headers:
  Authorization: "Basic " + base64(merchId + ":" + clientSecret)
```
A successful response contains `{ access_token, token_type, expires_in }`. If no token is
returned, the order flow must stop immediately and surface the failure — do not attempt the order
call without a token (see `payment://docs/error-codes`).

## 🧾 **2. Build the order payload**

Construct the `payInstrument` payload described in full in `payment://docs/api-spec`. Observed,
non-negotiable characteristics of this payload shape:
- A unique merchant transaction ID per request (the reference pattern uses a millisecond
  timestamp prefixed with a fixed string, e.g. `TXN<timestamp>` — any sufficiently unique string
  is acceptable).
- `txnCurrency` fixed to `"INR"`.
- A single-entry `prodDetails` array that duplicates the top-level `product`/`amount` values —
  there is no multi-product support in this flow.
- A `custAccNo` field sent unconditionally (not gated behind a transaction type).
- An `extras` block of five user-defined fields (`udf1`–`udf5`), left empty unless the integration
  has a specific use for them.

## 🔐 **3. Encrypt and submit the order**

Encrypt the serialized payload with the request encryption key (see `payment://docs/encryption`),
then submit it:
```yaml
Method: POST
URL: {ORDER_URL}
Content-Type: application/x-www-form-urlencoded
Headers:
  Authorization: "Bearer <access_token>"
Body: encData={Encrypted payload}&merchId={merchId}
```

### Handling the response
The gateway's response may arrive in either of two shapes — a kit must handle both:
1. A string containing `encData=` → parse it as a URL-encoded query string, then decrypt the
   `encData` value with the response encryption key, then parse the decrypted text as JSON.
2. An already-JSON object → use it directly.

### Determining success
A response is successful when **either**:
- `orderId` or `atomTokenId` is present in the parsed response, **or**
- `responseDetails.txnStatusCode === "OTS0000"`.

On success, return a checkout payload: `{ success, atomTokenId, merchTxnId, amount, merchId, custEmail, custMobile, returnUrl }`. On failure, return `{ error, errorCode, response }` using the gateway's own `responseDetails.message` / `responseDetails.txnStatusCode` when present (see `payment://docs/error-codes` for the exact fallback values).

## 💳 **4. Launch checkout**

Pass the returned `atomTokenId`, `merchId`, `custEmail`, `custMobile`, and `returnUrl` to the
gateway's checkout SDK on the frontend. The reference environment loads the SDK from
`https://pgtest.atomtech.in/staticdata/ots/js/atomcheckout.js` for UAT; a kit intended for
production use must make the SDK URL and the SDK's environment flag (`'uat'` vs `'prod'`)
configurable rather than hardcoded.

## 📬 **5. Handle the gateway return callback**

The gateway posts back to the merchant's configured return URL with `encData` in the request
body. The return endpoint must:
1. Decrypt `encData` with the response encryption key. If no `encData` is present, or decryption
   or JSON parsing fails, treat this as an error (see `payment://docs/error-codes`).
2. Extract, from the decrypted payload's `payInstrument`, at minimum: a result message, the
   merchant transaction ID, the transaction date, the bank transaction ID, a status code, and the
   amount — each with a safe fallback value if absent.
3. Evaluate success the same way as step 3: a successful result is one where the status code
   includes `"OTS0000"`, or the result message includes `"SUCCESS"`.
4. Redirect (or respond) with the extracted fields so a receipt page can render them.

## 🧾 **6. Receipt page**

Render the fields extracted in step 5 to the customer. The reference pattern deliberately omits
the raw status code from the customer-facing receipt (showing only the human-readable result
message), while still making the full decrypted payload available (e.g. via a collapsible/copy
block) for support and debugging purposes.

---

## 🔎 **7. Transaction Status flow**

Look up a previously created transaction's current status. Reuses the same OAuth step (§1) and
the same encrypt/submit/decrypt mechanics (§3) as order creation, against a different endpoint
and a different `payInstrument` shape:
```yaml
Method: POST
URL: {STATUS_URL}
Content-Type: application/x-www-form-urlencoded
Headers:
  Authorization: "Bearer <access_token>"
Body: encData={Encrypted payInstrument}&merchId={merchId}
```
See `payment://docs/api-spec` section 2 for the exact `headDetails`/`merchDetails`/`payDetails`
fields. The key difference from order creation: **the decrypted response's `payInstrument` is an
array**, not a single object — a kit must read the status fields from an array element.
Determine success the same way: `responseDetails.statusCode === "OTS0000"` on that element.

## 💸 **8. Refund flow (Initiate + Status)**

Both refund operations reuse the same OAuth step (§1) and encrypt/submit/decrypt mechanics (§3),
against the **same `{REFUND_URL}` endpoint** — they are distinguished only by
`payInstrument.headDetails.api`:
- `"REFUNDINIT"` — initiate a refund against a completed transaction's `atomTxnId`, specifying
  `totalRefundAmount` and one or more `prodDetails` entries with the amount to refund per
  product line. See `payment://docs/api-spec` section 3 for the exact payload shape.
- `"REFUNDSTATUS"` — look up the status of a refund already initiated against an `atomTxnId`,
  by product name only (no amount in the request). See `payment://docs/api-spec` section 4.

```yaml
Method: POST
URL: {REFUND_URL}
Content-Type: application/x-www-form-urlencoded
Headers:
  Authorization: "Bearer <access_token>"
Body: encData={Encrypted payInstrument}&merchId={merchId}
```

Both decrypted responses are a single `payInstrument` object (not an array). Determine success
the same way: `responseDetails.statusCode === "OTS0000"`. A request sent to the wrong endpoint
(e.g. `{STATUS_URL}` instead of `{REFUND_URL}` for a refund-status lookup) is a documented
failure mode — see `payment://docs/error-codes` for the observed error shape.

---

## ⚠️ **Points to preserve in a new kit**

- Validate the encryption key length before use and fail fast with a clear error if it is wrong
  (see `payment://docs/encryption`).
- Tolerate `+` characters in Base64 data having been turned into spaces by URL/form decoding —
  normalize before decoding.
- Use a reasonable request timeout (the reference pattern uses 30 seconds) on every call (OAuth,
  order, status, and both refund operations).
- Do not invent a signature/HMAC step for any of these flows — see `payment://docs/signature`.
- Get the per-operation shape differences right: `payInstrument` is an **array** in the
  Transaction Status response but an **object** in every other response; `headDetails` and
  `merchDetails` carry a different field set per operation (see `payment://docs/api-spec`) —
  do not reuse the Order API's `headDetails`/`merchDetails` shape for Status or Refund calls.
- Do not add any operation beyond Order creation, Transaction Status, Refund Initiate, and
  Refund Status.
