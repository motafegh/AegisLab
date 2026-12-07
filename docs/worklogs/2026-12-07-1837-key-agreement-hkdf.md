# 2026-12-07 — R2.3F.1 agreement reassessment and F.2 HKDF

- **Recorded:** 2026-12-07 18:37 +03:30
- **Status:** F.1 guided conceptual checkpoint sufficient; F.2 taught and AI demo completed; learner transfer pending.
- **Starting revision:** `d206ea7769edfe08bdc438a9f5859e212b9d0e8e`
- **Continues:** [R2.3E/F checkpoint](2026-12-07-1722-signatures-replay-checkpoint.md)

Learner correctly rejected Eve's own X25519 secret as the original pair's shared secret, and predicted rejection of a substituted temporary exchange key when Bob's Ed25519 public identity key is trusted. Corrections: Bob does not necessarily detect passive observation; the signature authenticates the transcript, not equality with a previously observed ephemeral key. Guided conceptual threshold to advance, not independent transfer or personal operation.

Taught HKDF extract and expand, salt/IKM/PRK/info/output length, HMAC key/input roles, counter and purpose separation, limits of derivation and compromise, distinction from authentication. Reference RFC 5869. Ran disposable Python in-memory X25519, HMAC-SHA256 extract/first expand block cross-check, library HKDF, AES-GCM; no secret bytes printed or real endpoints involved. Actual output:

```text
Shared secrets match: True
PRK length: 32 bytes
First expand block matches library: True
Alice-to-Bob keys match: True
Opposite-direction keys differ: True
Changed salt changes key: True
Requested 64-byte output length: 64
Bob decrypts with correct derived key: True
Opposite-direction key rejected: True
```

AI-operated evidence only, not learner operation or proof of any complete deployed protocol. No product code/runtime changes. Next learner questions:
1. Alice and Bob have the same X25519 shared secret and salt. Alice uses `info=b"alice-to-bob"` while Bob uses `info=b"bob-to-alice"` for the same message. Will decryption work? Explain the reason.
2. A party learns the public salt and info labels. Is that enough to derive the keys? How does the answer change if the original shared secret is exposed?
3. Does matching derived keys alone prove the identity of the peer? Which separate mechanism and trusted information establish that identity?

Then F.3 ephemeral key lifetime and conditional forward secrecy, G integration. Maintain personal operation and spaced recall debt.