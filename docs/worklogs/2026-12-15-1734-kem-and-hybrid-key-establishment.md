# 2026-12-15 — KEM and hybrid key establishment

## Session metadata

- **Started:** 2026-12-15 17:34 +03:30
- **Ended:** 2026-12-15 (teaching/demo delivered; learner response pending)
- **Status:** completed (AI demonstration only)
- **Objective:** R2.3G.2 migration bridge before SSH.
- **Primary role:** Teacher
- **Working posture:** AI-operated disposable demonstration under owner-approved access constraint.
- **Starting revision:** a0ebf97364a8f9e4067d0ca025af2f881e93fcff
- **Continues:** [Second review and G.1 worked answers](2026-12-12-1715-second-comprehensive-review-g1-worked-answers.md).
- **Project state impact:** Learning handoff only; no product behavior changed.

## Live snapshot

Ali added [his second comprehensive review notes](../../LearningNotes/Second_comprehensive_learning_review.md) on main. Preserve these unchanged. G.2 teaches KEM keygen/encap/decap, classical vs PQ assumptions, protocol-defined hybrid key establishment, authenticity, ephemeral lifetime and failure boundaries. Next: short learner-owned changed-case reasoning (below), repair if needed, then R2.4 SSH foundations. Personal P1–P3, R1/B and delayed recall remain open; no evidence of restored PC access.

## Scope and evidence

Question: can ML-KEM establish shared secret bytes without encrypting an arbitrary payload, and can two separate key-establishment results feed a toy KDF and protected record? Expected: correct matching parties agree; wrong key or modified ciphertext produces a different secret (same-length implicit rejection); malformed length is rejected; signed offer substitution fails; differing KDF inputs prevent AEAD acceptance in test. No network, installations, real credentials or secret logging. No production protocol, security proof, mutual authentication, implementation audit or secure erasure claim.

ML-KEM is standardized in [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final); for hybrid terminology see [RFC 9794](https://www.rfc-editor.org/rfc/rfc9794.html). See [NIST PQC background](https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography) and [pyca ML-KEM API](https://cryptography.io/en/51.0.0/hazmat/primitives/asymmetric/mlkem/) (actual run used 50.0.0). Classical public-key schemes face future sufficiently capable quantum computers, not presumed broken now. KEM internally establishes random shared material; encapsulation ciphertext is not an arbitrary message; KDF and AEAD remain separate. Sender identity is not proven by a publicly available encapsulation key. Implicit rejection is not an explicit integrity verdict; a later confirmation/AEAD check may reject. The illustrative offer binds both ephemeral X25519 public keys and Bob's KEM public key to a simulated trusted Ed25519 identity; it is not a full signed and mutually authenticated handshake. Combining two results appropriately aims to hedge one component's compromise under the specified construction's assumptions; this toy derivation does not establish that guarantee. Ed25519 remains classical; forward secrecy requires suitable ephemeral key lifetimes and non-retention of secrets. Actual SSH negotiation/protocol-specific KDF, PQ signatures, downgrade protection, standards/migration inventory and compatibility revisit at SSH and D/F/G.

## Checkpoint timeline

### 17:34 — API and negative-control demonstration

- **Action:** Checked installed cryptography and ML-KEM API; executed `python /tmp/aegislab-g2/kem_demo.py` in disposable cloud scratch using cryptography 50.0.0. The Python interpreter ran the script; no flags or installation. Key bytes were never printed.
- **Evidence:** Actual output, exit 0:

```text
cryptography 50.0.0
ML-KEM-768 public=1184 B ciphertext=1088 B secret=32 B
PASS: valid encapsulation agrees
PASS: fresh encapsulation differs
PASS: wrong private key returns different secret
PASS: same-size changed ciphertext returns different secret
PASS: truncated ciphertext rejected on length
PASS: trusted Bob signature verifies offer
PASS: substituted KEM public key rejected by signature
PASS: hybrid derived keys match
PASS: AEAD accepts honest hybrid key
PASS: different PQ input rejects protected record
PASS: different classical input rejects protected record
All assertions passed; no key bytes printed.
```

- **Interpretation:** Agrees for honest test; wrong-key and changed-input controls separate KEM implicit rejection from later AEAD acceptance; signature rejects substituted offered public key. No runtime proof of adversarial hardness, hybrid robustness, or secure destruction.

### Reproduce (only disposable teaching inputs)

Save as `kem_demo.py` in a disposable environment with ML-KEM-capable pyca cryptography, run `python kem_demo.py`. Output checks are deterministic assertions; generated material is random, never print or retain secrets. This code is intentionally teaching-only, not a standardized protocol.

```python
"""Disposable teaching experiment; NOT an interoperable or production protocol."""
import hashlib
import os
import cryptography
from cryptography.exceptions import InvalidSignature, InvalidTag
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import ed25519, x25519, mlkem
from cryptography.hazmat.primitives.ciphers.aead import AESGCM
from cryptography.hazmat.primitives.kdf.hkdf import HKDF


def check(label, condition):
    assert condition, label
    print(f"PASS: {label}")


def rejects(exc, action):
    try:
        action()
    except exc:
        return True
    return False


def derive(classical, pq, context):
    # Fixed-length inputs; toy combiner, not a standardized handshake.
    return HKDF(algorithm=hashes.SHA256(), length=32,
                salt=context, info=b"aegislab-g2/demo/A-to-B").derive(classical + pq)


print("cryptography", cryptography.__version__)
bob_kem = mlkem.MLKEM768PrivateKey.generate()
bob_pub = bob_kem.public_key()
alice_pq, kem_ct = bob_pub.encapsulate()
bob_pq = bob_kem.decapsulate(kem_ct)
print(f"ML-KEM-768 public={len(bob_pub.public_bytes_raw())} B ciphertext={len(kem_ct)} B secret={len(alice_pq)} B")
check("valid encapsulation agrees", alice_pq == bob_pq)
second_pq, second_ct = bob_pub.encapsulate()
check("fresh encapsulation differs", second_pq != alice_pq and second_ct != kem_ct)
wrong_pq = mlkem.MLKEM768PrivateKey.generate().decapsulate(kem_ct)
check("wrong private key returns different secret", wrong_pq != alice_pq)
changed_ct = bytes([kem_ct[0] ^ 1]) + kem_ct[1:]
changed_pq = bob_kem.decapsulate(changed_ct)
check("same-size changed ciphertext returns different secret", len(changed_pq) == 32 and changed_pq != alice_pq)
check("truncated ciphertext rejected on length", rejects(ValueError, lambda: bob_kem.decapsulate(kem_ct[:-1])))

alice_x = x25519.X25519PrivateKey.generate()
bob_x = x25519.X25519PrivateKey.generate()
a_x = alice_x.public_key().public_bytes_raw()
b_x = bob_x.public_key().public_bytes_raw()
# Independently trusted public identity key (simulated provisioning).
bob_identity = ed25519.Ed25519PrivateKey.generate()
trusted_bob = bob_identity.public_key()
# A toy signed offer; not a full mutual authentication transcript.
offer = b"aegislab-g2/v1" + a_x + b_x + bob_pub.public_bytes_raw()
sig = bob_identity.sign(offer)
trusted_bob.verify(sig, offer)
check("trusted Bob signature verifies offer", True)
substitute = mlkem.MLKEM768PrivateKey.generate().public_key().public_bytes_raw()
check("substituted KEM public key rejected by signature", rejects(InvalidSignature, lambda: trusted_bob.verify(sig, b"aegislab-g2/v1" + a_x + b_x + substitute)))

alice_classical = alice_x.exchange(bob_x.public_key())
bob_classical = bob_x.exchange(alice_x.public_key())
context = hashlib.sha256(offer + kem_ct).digest()
a_key = derive(alice_classical, alice_pq, context)
b_key = derive(bob_classical, bob_pq, context)
check("hybrid derived keys match", a_key == b_key)
nonce = os.urandom(12)
message = b"synthetic security event"
record = AESGCM(a_key).encrypt(nonce, message, context)
check("AEAD accepts honest hybrid key", AESGCM(b_key).decrypt(nonce, record, context) == message)
bad_pq_key = derive(bob_classical, changed_pq, context)
check("different PQ input rejects protected record", rejects(InvalidTag, lambda: AESGCM(bad_pq_key).decrypt(nonce, record, context)))
bad_classical = x25519.X25519PrivateKey.generate().exchange(alice_x.public_key())
bad_x_key = derive(bad_classical, bob_pq, context)
check("different classical input rejects protected record", rejects(InvalidTag, lambda: AESGCM(bad_x_key).decrypt(nonce, record, context)))
print("All assertions passed; no key bytes printed.")
```

## Learning and ownership

AI ran and interpreted all tests. Ali has not supplied a new prediction/changed-case explanation or personally run this demo. No independent practical competence, assessment or gate closure. The reviewed notes are Ali's saved reference, not additional assessment. Next two learner questions:
1. Bob offers a fresh ML-KEM public key plus his X25519 public key, signed using his trusted Ed25519 identity. Eve substitutes her own ML-KEM public key but forwards the old signature. Who encapsulates/decapsulates, can KEM alone identify Bob, and which check should fail?
2. Eve records an honest hybrid session and later obtains Bob's long-term signing private key. Both ephemeral key-establishment private keys and session material are no longer available. Can that identity key alone recreate old traffic keys? Contrast exposure of the actual combined key material or a traffic key. If a valid signed and encrypted event claims login success, is that proof the login happened?

## Final handoff

G.2 demonstration complete, learner check pending. Then R2.4 SSH foundations: host versus user identity, negotiated key establishment and symmetric session protection; use real protocol evidence at appropriate later scope. Preserve owner-approved personal practice in existing consolidated P1–P3 (no redundant new practice lab); later D/F/G covers migration and actual algorithm configuration. No new environment changes, product behavior, live connection, privileges or gates.
