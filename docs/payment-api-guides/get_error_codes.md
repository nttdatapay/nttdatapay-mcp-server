# Transaction API Error Reference

> This lists the error conditions and response shapes a kit implementing the Transaction API
> (order creation + return callback, Transaction Status, Refund Initiate, Refund Status) must
> handle. It defines no status-code dictionary beyond the success literal and the one observed
> failure code below — the gateway's own error fields are passed through, not reinterpreted.

## ✅ **Success check**

- **Order creation**: success if the parsed response contains `orderId` or `atomTokenId`, **or**
  `responseDetails?.txnStatusCode === 'OTS0000'`.
- **Return callback**: success if the extracted status code (case-insensitive) includes
  `"OTS0000"`, **or** the extracted result message (case-insensitive) includes `"SUCCESS"`.
- **Transaction Status**: success if `responseDetails?.statusCode === 'OTS0000'` on the (first)
  element of the response's `payInstrument` array.
- **Refund Initiate** / **Refund Status**: success if `responseDetails?.statusCode === 'OTS0000'`
  on the response's `payInstrument` object.

No other success status code should be hardcoded or special-cased by the kit.

## ❌ **Observed failure status code**

| Code | Message | Description | Cause |
|---|---|---|---|
| `OTS0951` | `FAILED` | `Please Check The Request` | Generic gateway rejection observed when a request was sent with a malformed payload or to the wrong endpoint for the operation (e.g. a Refund Status lookup sent to `{STATUS_URL}` instead of `{REFUND_URL}`) — treat as a non-recoverable failure for that call, not a retryable error. |

No other failure status code is part of this specification; do not hardcode a dictionary beyond
this one observed entry.

---

## 🔑 **OAuth token errors**

| Condition | Required response shape |
|---|---|
| Request succeeds but no `access_token` in the body | `{ success: false, error: "Access token not found in response", response: <body> }` |
| Request fails with an HTTP error response | `{ success: false, error: "HTTP Error <status>: <body>" }` |
| Request fails with no HTTP response (network/timeout) | `{ success: false, error: <message> }` |

A failed token request must short-circuit the flow before the order call, surfaced as:
```json
{ "error": "Failed to obtain access token: <detail above>" }
```

---

## 🔐 **Encryption errors**

| Message | Cause |
|---|---|
| `String to encrypt and Key are required.` | encryption called with missing plaintext or key |
| `Invalid key length: expected 32 bytes, got N bytes` | key does not Base64-decode to exactly 32 bytes |
| `Encrypted String to decrypt and Key are required.` | decryption called with missing data or key |
| `Invalid encrypted data length` | decoded data shorter than IV + auth tag (28 bytes) |
| `No ciphertext found in encrypted data` | decoded data contains only IV + tag, no ciphertext |
| (GCM authentication failure) | ciphertext/tag/key mismatch — tampered data or wrong key |

A failed encryption step during order creation must surface as:
```json
{ "error": "Encryption failed: <message above>" }
```

---

## 🏦 **Order API errors**

| Condition | Required response shape |
|---|---|
| Gateway responds, but not with a recognized success | `{ "error": responseDetails?.message \|\| "Transaction failed", "errorCode": responseDetails?.txnStatusCode \|\| "UNKNOWN", "response": <full parsed response> }` |
| HTTP error calling the Order API | `{ "error": "HTTP Error <status>", "response": <error body, if any> }` |
| Network/timeout error calling the Order API (no HTTP response) | `{ "error": <message> }` |

---

## 🔎 **Transaction Status API errors**

| Condition | Required response shape |
|---|---|
| Gateway responds, but not with a recognized success | `{ "error": responseDetails?.message \|\| "Transaction failed", "errorCode": responseDetails?.statusCode \|\| "UNKNOWN", "response": <full parsed response> }` (read `responseDetails` from the response's `payInstrument` array element) |
| HTTP error calling the Status API | `{ "error": "HTTP Error <status>", "response": <error body, if any> }` |
| Network/timeout error calling the Status API (no HTTP response) | `{ "error": <message> }` |

---

## 💸 **Refund Initiate API errors**

| Condition | Required response shape |
|---|---|
| Gateway responds, but not with a recognized success | `{ "error": responseDetails?.message \|\| "Transaction failed", "errorCode": responseDetails?.statusCode \|\| "UNKNOWN", "response": <full parsed response> }` |
| HTTP error calling the Refund API | `{ "error": "HTTP Error <status>", "response": <error body, if any> }` |
| Network/timeout error calling the Refund API (no HTTP response) | `{ "error": <message> }` |

---

## 💰 **Refund Status API errors**

| Condition | Required response shape |
|---|---|
| Gateway responds, but not with a recognized success (see `OTS0951` example above) | `{ "error": responseDetails?.message \|\| "Transaction failed", "errorCode": responseDetails?.statusCode \|\| "UNKNOWN", "response": <full parsed response> }` |
| HTTP error calling the Refund API | `{ "error": "HTTP Error <status>", "response": <error body, if any> }` |
| Network/timeout error calling the Refund API (no HTTP response) | `{ "error": <message> }` |

---

## 📥 **Return-callback errors**

| Condition | Required response shape |
|---|---|
| No `encData` provided | `{ "error": "No encrypted data received" }` |
| Decryption succeeds but the result is not valid JSON | `{ "error": "Failed to parse JSON response" }` |
| Any other exception during decryption/parsing | `{ "error": "Exception during response processing: <message>" }` |

---

## 🌐 **HTTP-layer errors**

| Scenario | Required behavior |
|---|---|
| Uncaught exception in the order-initiation endpoint | Respond with an error status and `{ "success": false, "error": "Internal server error: <message>" }` |
| Callback processing failed | Route to the receipt page with `error=<processed error, or "Failed to process payment response" if none>` |
| Uncaught exception while handling the return callback | Route to the receipt page with `error=Exception handling response: <message>` |

No other error codes, HTTP status mappings, or validation rules are part of this specification.
