# Transaction API Signature Guide

## ⚠️ **No signature step is part of this specification**

The Transaction API (order creation + return callback, Transaction Status, Refund Initiate,
Refund Status — see `payment://docs/flow` and `payment://docs/api-spec`) does **not** define a
request or response signature step for any of these four operations. A new kit implementing
this Transaction API must not:
- build or send a `signature` field on any request,
- expect or verify a `signature` field on any response or the return callback,
- introduce an HMAC key, hash key, or any signing algorithm for any of these flows.

Message integrity for these flows is provided entirely by the AES-256-GCM authentication tag
described in `payment://docs/encryption` — decryption itself fails if the ciphertext or tag has
been tampered with. No separate signing step is layered on top of that.

**Passthrough field, not a signature step:** the decrypted gateway return-callback payload may
itself contain a `signature` field (an opaque, gateway-origin value inside the payment details).
This is not something a kit computes, sends, or verifies — it must be treated purely as an
informational field to pass through if present, never as a required field or as the basis for
any new signing/verification logic.

If a future integration requires request/response signing, that would be a different API and
must be specified separately — do not assume any signature field, hash key, or HMAC algorithm
applies to the Transaction API documented here.
