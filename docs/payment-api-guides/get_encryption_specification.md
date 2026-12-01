# Transaction API Encryption Specification

> This specifies the encryption scheme required by the Transaction API. It is implementation
> agnostic — follow the algorithm parameters exactly in whatever language a new kit is built in.
> It is **AES-256-GCM with a random IV**, not AES-256-CBC and not a PBKDF2-derived key.

## 🔐 **Encryption Algorithm**

### **Basic Specifications**
```yaml
Encryption Method: AES-256-GCM
Key Derivation: None — the key is used directly, with no KDF/PBKDF2 step
IV: Random, generated fresh for every encryption operation
Auth Tag: 16 bytes (GCM default), appended after the ciphertext
Output Encoding: Base64
```

### **Parameter Details**
```yaml
Algorithm: AES-256-GCM
IV_LENGTH: 12   # bytes, randomly generated per encryption call
GCM_TAG_LENGTH: 16   # bytes

Key:
  - Format: Base64 string
  - Must decode to exactly 32 bytes (256 bits); reject anything else before attempting to encrypt/decrypt
  - Two separate keys are required:
    - A request encryption key — encrypts the outgoing order payload
    - A response encryption key — decrypts gateway responses (both the order response and the
      return callback)
  - Keys must come from configuration/environment, never hardcoded in source
```

### **Wire format**
```
Base64( IV (12 bytes) ‖ Ciphertext ‖ Auth Tag (16 bytes) )
```
The IV and auth tag travel alongside the ciphertext in a single Base64 string — there is no
separate transport for them.

---

## 💻 **Reference Algorithm (pseudocode)**

```javascript
// encrypt(plainText, base64Key) -> Base64(IV + Ciphertext + AuthTag)
function encrypt(plainText, base64Key) {
  if (!plainText || !base64Key) throw new Error('String to encrypt and Key are required.');

  const key = base64Decode(base64Key);
  if (key.length !== 32) throw new Error(`Invalid key length: expected 32 bytes, got ${key.length} bytes`);

  const iv = randomBytes(12);
  const { ciphertext, authTag } = aes256GcmEncrypt(key, iv, utf8Bytes(plainText));

  return base64Encode(concat(iv, ciphertext, authTag));
}

// decrypt(encData, base64Key) -> plaintext string
function decrypt(encData, base64Key) {
  if (!encData || !base64Key) throw new Error('Encrypted String to decrypt and Key are required.');

  const key = base64Decode(base64Key);
  if (key.length !== 32) throw new Error(`Invalid key length: expected 32 bytes, got ${key.length} bytes`);

  // Tolerate '+' having been turned into a space by URL/form decoding
  const sanitized = encData.trim().replace(/ /g, '+');
  const combined = base64Decode(sanitized);

  if (combined.length < 12 + 16) throw new Error('Invalid encrypted data length');

  const iv = combined.slice(0, 12);
  const authTag = combined.slice(combined.length - 16);
  const ciphertext = combined.slice(12, combined.length - 16);

  if (ciphertext.length === 0) throw new Error('No ciphertext found in encrypted data');

  const plaintext = aes256GcmDecrypt(key, iv, ciphertext, authTag); // throws if authTag doesn't verify
  return utf8Decode(plaintext);
}
```

---

## ⚠️ **Requirements a new kit must preserve**

1. **Validate key length before use.** A key that does not Base64-decode to exactly 32 bytes must
   raise a clear error (e.g. `Invalid key length: expected 32 bytes, got N bytes`) before any
   cryptographic call is attempted.
2. **Generate a fresh, random IV for every encryption call.** Do not reuse or fix the IV.
3. **Encode the combined IV + ciphertext + auth tag as a single Base64 string** — not hex, and not
   separate fields.
4. **Normalize `+`/space corruption before decoding.** Base64 data that has passed through a
   URL-decoding step may have had `+` turned into a space; replace spaces with `+` before
   decoding, after trimming.
5. **Validate minimum length and non-empty ciphertext** before attempting to decrypt, to fail with
   a clear error instead of an opaque crypto exception.
6. **Rely on the GCM auth tag for integrity**, not a separate signature/HMAC — see
   `payment://docs/signature`. A tampered ciphertext or tag must cause decryption to fail.
7. **Source both keys from configuration**, never hardcode them, and never log them.

## **Where these keys are used**

| Key | Used for |
|---|---|
| Request encryption key | Encrypting the outgoing order payload before submitting it to the Order API |
| Response encryption key | Decrypting the Order API's response and the gateway's return callback |

No other encryption algorithm, key-derivation step, or encoding exists in this specification.
