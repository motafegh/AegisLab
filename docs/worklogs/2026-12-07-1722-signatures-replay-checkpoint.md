# 2026-12-07 — R2.3E guided conceptual checkpoint and R2.3F introduction

## Session metadata

- **Recorded:** 2026-12-07 17:22 +03:30
- **Status:** completed conceptual checkpoint; R2.3F assessment pending
- **Starting revision:** `3055c4fce00447a251b94a4ddfee35b435813d66`
- **Continues:** [R2.3D guided RSA-OAEP checkpoint](2026-12-06-1445-rsa-oaep-guided-checkpoint.md)

## Learner evidence

On December 6, the learner correctly rejected a key/fingerprint pair from the same untrusted source as identity evidence and identified that the intermediary can compute its own fingerprint. Independent identity binding mechanisms required teaching. Signature message/key mismatch reasoning was largely correct; accepting an attacker-supplied key versus an independently trusted key needed clarification. Learner distinguished cryptographic validity from semantic truth; correctly reasoned shared HMAC-secret compromise, while rotation, replay protection and choice of independent signature verification required guidance.

On December 7, after focused teaching, the learner correctly predicted duplicate detection should reject repeated deliveries (signature-level verification remains valid; clarified explicitly), that a compromised public-key-only verifier cannot forge a trusted sensor signature but can lie about the event, and that RAM-only duplicate state is lost on restart, requiring persistent state for this case. Guided conceptual depth sufficient to advance to F; independent transfer, authorization/provisioning detail, file-backed key custody, personal execution and delayed recall remain open.

## AI-operated evidence (not learner execution)

December 6 disposable in-memory Ed25519, HMAC-SHA256 and key authorization/rotation demonstrations: original verifies; changed message/signature and unrelated trusted key reject; self-supplied attacker key can verify its fabricated signature; shared-secret holder can create valid HMAC; replay verifies; old/new key authorization depends on provisioned allowlist, distinct from mathematical validity. Replay experiment: original and replay HMAC True; first delivery accepted, duplicate rejected by receiver state; changed event ID with original tag rejected; original and replay Ed25519 True.

December 7 disposable in-memory Python cryptography X25519/HKDF-SHA256/AES-GCM exercise actually returned:

```text
Shared secrets equal: True
Shared secret size: 32 bytes
Public key size: 32 bytes
New session differs: True
Derived keys equal: True
Different purpose gives different key: True
Bob decrypts correctly: True
Wrong purpose key rejected: True
```

No actual network exchange, key custody, identity authentication or external target tested; no product changes. This is not a complete secure protocol. Learner has no available PC and explicitly requested AI-operated practical demonstrations; personal operation remains pending.

## Handoff

R2.3F: explain the separate private/public inputs, raw shared secret vs HKDF output and purpose separation; assess passive observation vs active substitution and authenticated agreement. Then R2.3G integration, conditional forward secrecy and migration at the plan's required depth, followed by R2.4 SSH. Keep personal execution, delayed recall and prior B/R1 gates open. No capability acceptance or runtime changes.
