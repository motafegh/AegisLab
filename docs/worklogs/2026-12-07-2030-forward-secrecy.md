# R2.3F.2 checkpoint and F.3 forward secrecy

- Date: 2026-12-07 20:30 +03:30
- Status: paused (learner transfer pending)
- Continues: [agreement and HKDF](2026-12-07-1837-key-agreement-hkdf.md)
- Scope: disposable in-memory cryptography only; no product or user PC changes.

## Assessment and teaching

Learner correctly explained different HKDF info through T1, public salt/info without IKM/PRK being insufficient, and agreement alone not authenticating identity. Clarified raw shared-secret compromise versus one derived key, and signed transcript verification under independently trusted identity rather than a handshake alone. F.2 guided conceptual checkpoint met. F.3 taught: long-term RSA-OAEP key transport versus authenticated fresh X25519, key lifetimes, conditional forward secrecy, later identity compromise vs session key exposure. AI disposable demonstration verified old RSA-wrapped AES recovery, same Ed25519 identity verifying two fresh agreements, distinct secrets/keys, wrong-session AES-GCM rejection, retained old key decryption. No secure erasure, production handshake proof or learner operation established. F.3 learner transfer pending.

Reference: RFC 8446 Appendix E.1, RFC 9325 §7.3. Distinction between later long-term key compromise and live session-secret exposure, carefully conditional on secure protocol and erasure. Python variable deletion is not proof of erasure.

## Actual AI experiment

Python cryptography 50.0.0; RSA 2048 OAEP SHA256 wraps AES-256 key, random 12-byte AES-GCM nonce; fresh X25519 pairs twice, fixed role-tagged transcript signed with same Ed25519 identity and verified against trusted public key; HKDF SHA256 random salt and direction label; AES-GCM authenticates transcript as AAD. Actual output:

```text
RSA: later private key recovers archived AES key: True
RSA: archived message decrypted: True
Both sessions authenticated with same trusted Ed25519 identity: True
Peers agreed and decrypted within each session: True
Fresh X25519 session shared secrets differ: True
Derived traffic keys differ: True
Session 2 traffic key rejected for session 1 recording: True
Retained session 1 traffic key decrypts session 1 recording: True
Secure erasure tested: False
```

Old keys retained intentionally for positive control. This illustrates key dependency, not a complete protocol, independent security proof, actual secure erasure, or learner operation. No keys printed and no network endpoints contacted.

## Next learner-owned checkpoint

1. Eve records Alice and Bob's encrypted conversations. A month later she steals Bob's long-term RSA private key used for RSA key transport. In a different case she steals Bob's long-term Ed25519 signing key used with fresh authenticated ephemeral X25519. Which past conversations can she decrypt, and why?
2. In the second architecture, Eve obtains the actual shared X25519 secret from session 1 and knows the salt and info labels. Can forward secrecy protect session 1? Does this automatically expose session 2?
3. Bob deletes his temporary X25519 private-key variable in Python but keeps the derived AES traffic key in a diagnostic log. Would that be sufficient to protect recorded session traffic? Explain.

Continue G after guided transfer. Personal operation and delayed recall remain separate gates.
