# Transaction API Specification

> This is the specification for the four gateway operations currently defined for this
> integration: Order creation, Transaction Status, Refund Initiate, and Refund Status. It is
> implementation-agnostic — intended for building a new kit in any language/framework. All four
> operations share the same OAuth access-token step and the same AES-256-GCM encryption scheme
> (see `payment://docs/encryption`); they differ only in endpoint URL, `payInstrument` payload
> shape, and response shape, as specified in each numbered section below. Do not add any
> operation beyond these four.

### **Observed endpoint values**

The placeholders below are resolved to these hosts per environment (UAT observed in
`API-v2-ots.xlsx`; production as supplied separately). A kit must keep these configurable per
environment, not hardcoded:

| Placeholder | Observed UAT URL | Production URL |
|---|---|---|
| `{OAUTH_URL}` | `https://paynetzuat.atomtech.in/otsv2/staging/oauth` | `https://payment.atomtech.in/otsv2/payment/oauth` |
| `{ORDER_URL}` | `https://paynetzuat.atomtech.in/otsv2/payment/order` | `https://payment.atomtech.in/otsv2/payment/order` |
| `{STATUS_URL}` | `https://paynetzuat.atomtech.in/otsv2/payment/status` | `https://payment.atomtech.in/otsv2/payment/status` |
| `{REFUND_URL}` | `https://paynetzuat.atomtech.in/otsv2/payment/refund` | `https://payment.atomtech.in/otsv2/payment/refund` |

## **0. Prerequisite: OAuth Access Token**

The order call must be preceded by an OAuth2-style token request:

```yaml
Purpose: Obtain a bearer access token for the order call
Method: POST
URL: {OAUTH_URL}?merchId={merchId}
Headers:
  Authorization: "Basic " + base64(merchId + ":" + clientSecret)
```

#### **Success Response**
```typescript
interface OAuthTokenResponse {
  access_token: string;
  token_type: string;   // default to "Bearer" if the gateway omits it
  expires_in: number | null;
}
```

A response is only treated as successful if it returns HTTP 200 **and** includes `access_token`.
Otherwise, the failure must be surfaced as:
- `{ success: false, error: "Access token not found in response", response: <body> }` if the
  request succeeded but no token was present, or
- `{ success: false, error: "HTTP Error <status>: <body>" }` (request-level error) or
  `{ success: false, error: <message> }` (network/timeout error) otherwise.

A missing or failed token must stop the flow before the order call is attempted.

---

## **1. Order/Transaction API**

```yaml
Purpose: Create a payment order and obtain an atomTokenId for checkout
Method: POST
URL: {ORDER_URL}
Content-Type: application/x-www-form-urlencoded
Headers:
  Authorization: "Bearer <access_token>"
Timeout: 30000 ms (reference value — adjust as needed, but set an explicit timeout)
```

### **Request Body**
```
encData={Encrypted payInstrument JSON}&merchId={merchId}
```

### **`payInstrument` payload shape**
```json
{
  "payInstrument": {
    "headDetails": {
      "version": "OTSv1.1",
      "api": "ORDER_API",
      "platform": "FLASH"
    },
    "merchDetails": {
      "merchId": "<merchant ID>",
      "merchTxnId": "<unique transaction ID>",
      "merchTxnDate": "YYYY-MM-DD HH:mm:ss"
    },
    "payDetails": {
      "amount": 100.00,
      "product": "<product identifier>",
      "custAccNo": "<customer account number>",
      "txnCurrency": "INR",
      "prodDetails": [
        { "prodName": "<product identifier>", "prodAmount": 100.00 }
      ]
    },
    "custDetails": {
      "custEmail": "<customer email>",
      "custMobile": "<customer mobile number>"
    },
    "extras": { "udf1": "", "udf2": "", "udf3": "", "udf4": "", "udf5": "" }
  }
}
```

#### **TypeScript Type Definition**
```typescript
interface OrderApiPayload {
  payInstrument: {
    headDetails: {
      version: "OTSv1.1";
      api: "ORDER_API";
      platform: "FLASH";
    };
    merchDetails: {
      merchId: string;
      merchTxnId: string;       // must be unique per request
      merchTxnDate: string;     // formatted "YYYY-MM-DD HH:mm:ss"
    };
    payDetails: {
      amount: number;
      product: string;
      custAccNo: string;        // sent unconditionally
      txnCurrency: "INR";       // fixed value
      prodDetails: [{ prodName: string; prodAmount: number }]; // exactly one entry, mirrors product/amount
    };
    custDetails: {
      custEmail: string;
      custMobile: string;
    };
    extras: {
      udf1: string; udf2: string; udf3: string; udf4: string; udf5: string; // user-defined, empty by default
    };
  };
}
```

### **Response handling**

The response may arrive in either of two shapes; an implementation must handle both:
1. A string containing `"encData="` → parse as a URL-encoded query string, decrypt the `encData`
   value with the response encryption key, then parse the decrypted text as JSON (if parsing
   fails, surface the raw decrypted text rather than discarding it).
2. An already-JSON object → use it directly.

#### **Success condition**
`orderId` or `atomTokenId` is present in the parsed response, **or**
`responseDetails?.txnStatusCode === 'OTS0000'`.

```typescript
interface OrderSuccessResult {
  success: true;
  atomTokenId: string | number;
  merchTxnId: string;
  amount: number;
  merchId: string;
  custEmail: string;
  custMobile: string;
  returnUrl: string;
}
```

#### **Failure condition**
```typescript
interface OrderFailureResult {
  error: string;      // responseDetails?.message, or "Transaction failed" if absent
  errorCode: string;  // responseDetails?.txnStatusCode, or "UNKNOWN" if absent
  response: unknown;  // the full parsed response, for debugging
}
```

#### **Request-level error (no usable response)**
```typescript
interface OrderRequestError {
  error: string;        // "HTTP Error <status>" if a response was received, else the raw error message
  response?: unknown;   // the error response body, if present
}
```

---

## **2. Transaction Status API**

```yaml
Purpose: Look up the current status of a previously created transaction
Method: POST
URL: {STATUS_URL}
Content-Type: application/x-www-form-urlencoded
Headers:
  Authorization: "Bearer <access_token>"
Timeout: 30000 ms (reference value — adjust as needed, but set an explicit timeout)
```

### **Request Body**
```
encData={Encrypted payInstrument JSON}&merchId={merchId}
```

### **`payInstrument` payload shape**
```json
{
  "payInstrument": {
    "headDetails": { "api": "TXNVERIFICATION", "source": "OTSV2" },
    "merchDetails": {
      "merchId": "<merchant ID>",
      "merchTxnId": "<merchant transaction ID being queried>",
      "merchTxnDate": "YYYY-MM-DD"
    },
    "payDetails": {
      "amount": 100.00,
      "txnCurrency": "INR"
    }
  }
}
```

#### **TypeScript Type Definition**
```typescript
interface StatusApiPayload {
  payInstrument: {
    headDetails: { api: "TXNVERIFICATION"; source: "OTSV2" }; // no version/platform keys here
    merchDetails: {
      merchId: string;
      merchTxnId: string;
      merchTxnDate: string;    // date only, "YYYY-MM-DD" (no time component)
    };
    payDetails: {
      amount: number;
      txnCurrency: "INR";
    };
  };
}
```

### **Response handling**

Decrypted the same way as the Order API (parse `encData=` query string or use the JSON object
directly — see `payment://docs/encryption`). **The response shape differs from the Order API:
`payInstrument` is an array, not an object** — a kit must index into element `[0]` (or iterate)
rather than treat it as a single record.

```typescript
interface StatusApiResponseItem {
  settlementDetails: { reconStatus: string };
  merchDetails: { merchId: string | number; merchTxnId: string; merchTxnDate: string };
  payDetails: {
    atomTxnId: number;
    product: string;
    amount: number;
    surchargeAmount: number;
    totalAmount: number;
  };
  payModeSpecificData: {
    subChannel: string;
    bankDetails: { bankTxnId: string; otsBankName: string };
  };
  responseDetails: { statusCode: string; message: string; description: string };
}

type StatusApiResponse = StatusApiResponseItem[]; // payInstrument is an array
```

#### **Success condition**
`responseDetails.statusCode === 'OTS0000'` on the (first) array element — same literal as the
Order API. On failure, use the same `{ error, errorCode, response }` shape described in section
1, reading `responseDetails` from the array element rather than a top-level object.

---

## **3. Refund Initiate API**

```yaml
Purpose: Initiate a refund (full or partial, per product line) against a completed transaction
Method: POST
URL: {REFUND_URL}
Content-Type: application/x-www-form-urlencoded
Headers:
  Authorization: "Bearer <access_token>"
Timeout: 30000 ms (reference value — adjust as needed, but set an explicit timeout)
```

### **Request Body**
```
encData={Encrypted payInstrument JSON}&merchId={merchId}
```

### **`payInstrument` payload shape**
```json
{
  "payInstrument": {
    "headDetails": { "api": "REFUNDINIT", "source": "OTSV2" },
    "merchDetails": {
      "merchId": "<merchant ID>",
      "merchTxnId": "<merchant transaction ID>"
    },
    "payDetails": {
      "atomTxnId": "<gateway transaction ID from the order/status response>",
      "txnCurrency": "INR",
      "totalRefundAmount": 100.00,
      "prodDetails": [
        { "prodName": "<product identifier>", "prodRefundId": "<unique refund reference>", "prodRefundAmount": 100.00 }
      ]
    }
  }
}
```

#### **TypeScript Type Definition**
```typescript
interface RefundInitiateApiPayload {
  payInstrument: {
    headDetails: { api: "REFUNDINIT"; source: "OTSV2" };
    merchDetails: { merchId: string; merchTxnId: string }; // no merchTxnDate for this operation
    payDetails: {
      atomTxnId: string | number;
      txnCurrency: "INR";
      totalRefundAmount: number;
      prodDetails: [{ prodName: string; prodRefundId: string; prodRefundAmount: number }];
    };
  };
}
```

### **Response handling**
Decrypted the same way as the Order API. `payInstrument` is an object (not an array).

```typescript
interface RefundInitiateApiResponse {
  payInstrument: {
    executionDetails: Record<string, unknown>;
    payDetails: {
      atomTxnId: string | number;
      prodDetails: [{
        prodName: string;
        prodRefundAmount: number;
        prodRefundId: string;
        refundTxnId: number;
        prodDescription: string;
        prodStatusCode: string;   // per-product-line status, same code space as responseDetails.statusCode
      }];
      totalRefundAmount: number;
      txnCurrency: "INR";
    };
    responseDetails: { statusCode: string; message: string; description: string };
  };
}
```

#### **Success condition**
`responseDetails.statusCode === 'OTS0000'` — same literal as the Order API. On failure, use the
same `{ error, errorCode, response }` shape described in section 1.

---

## **4. Refund Status API**

```yaml
Purpose: Look up the status of a previously initiated refund
Method: POST
URL: {REFUND_URL}   # same endpoint as Refund Initiate — the two are differentiated only by headDetails.api
Content-Type: application/x-www-form-urlencoded
Headers:
  Authorization: "Bearer <access_token>"
Timeout: 30000 ms (reference value — adjust as needed, but set an explicit timeout)
```

### **Request Body**
```
encData={Encrypted payInstrument JSON}&merchId={merchId}
```

### **`payInstrument` payload shape**
```json
{
  "payInstrument": {
    "headDetails": { "api": "REFUNDSTATUS", "source": "OTSV2" },
    "merchDetails": { "merchId": "<merchant ID>" },
    "payDetails": {
      "atomTxnId": "<gateway transaction ID>",
      "prodDetails": [ { "prodName": "<product identifier>" } ]
    }
  }
}
```

#### **TypeScript Type Definition**
```typescript
interface RefundStatusApiPayload {
  payInstrument: {
    headDetails: { api: "REFUNDSTATUS"; source: "OTSV2" };
    merchDetails: { merchId: string };   // merchId only — no merchTxnId/merchTxnDate
    payDetails: {
      atomTxnId: string | number;
      prodDetails: [{ prodName: string }]; // name only — no amount/refund-id fields on the request
    };
  };
}
```

### **Response handling**
Decrypted the same way as the Order API. `payInstrument` is an object (not an array).

```typescript
interface RefundStatusApiResponse {
  payInstrument: {
    refundStatusDetails: {
      refundDetails: [{
        prodName: string;
        refundStatus: [{
          refundTxnId: number;
          refundAmt: number;
          refundInitiatedDate: string;
          remarks: string;
          prodRefundId: string;
        }];
      }];
    };
    payDetails: { atomTxnId: string | number };
    responseDetails: { statusCode: string; message: string; description: string };
  };
}
```

#### **Success condition**
`responseDetails.statusCode === 'OTS0000'` — same literal as the Order API. On failure
(including a malformed or misrouted request), use the same `{ error, errorCode, response }`
shape described in section 1 — see `payment://docs/error-codes` for an observed example.

---

## **5. Gateway Return Callback**

The gateway posts back to the merchant's configured return URL with `encData` in the request
body once the customer completes (or abandons) payment. This is part of the same Transaction
flow, not a separate API — see `payment://docs/flow` for the full handling sequence and the exact
fields to extract from the decrypted payload.

---

## **Transmission Format**

```
Content-Type: application/x-www-form-urlencoded
Body: encData={Encrypted JSON}&merchId={Merchant ID}
```

### **Encryption**
See `payment://docs/encryption` for the required algorithm (AES-256-GCM with a random IV, Base64
encoded) — do not substitute a different cipher, key derivation step, or encoding.
