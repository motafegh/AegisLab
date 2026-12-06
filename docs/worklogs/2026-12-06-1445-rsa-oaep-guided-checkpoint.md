# 2026-12-06 — R2.3D Part 10 and guided RSA-OAEP

## Session metadata

- **Recorded:** 2026-12-06 14:45 +03:30
- **Status:** completed checkpoint record
- **Starting revision:** `f5f700434c3878c85f74deefc868e2a285f5e620`
- **Continues:** [Applied cryptography and migration roadmap](2026-12-05-1952-applied-cryptography-roadmap.md)

## Learner evidence

The learner correctly selected the recipient's public key for encryption and matching private key for recovery, predicted unequal ciphertexts from RSA-OAEP, described transporting a fresh AES key with RSA while using AES for bulk protection, distinguished PEM/Base64 from access control and encryption, and correctly identified the consequence of accepting an intermediary's key.

The learner reports personally running the supplied Python cryptography exercise in WSL using two disposable 2048-bit RSA key pairs in memory. Reported output:

```text
Different ciphertexts: True
First recovers original: True
Second recovers original: True
Wrong key: rejected
```

The exercise checks randomized encryption, recovery of the original bytes with the matching private key, and rejection for this unrelated private key. This is learner-reported guided operation. Recipient identity, encrypted file format, file permissions, large-file handling and practical independence were outside the run.

## Handoff

Ask the learner to explain what independent evidence would bind a public key to B when both the key and its matching fingerprint arrived together from an untrusted source. Then proceed to R2.3E signatures and trust. Retain the file-backed format/custody exercise, delayed recall, and independent practical ownership. This record updates documentation and makes no product or lab changes.
