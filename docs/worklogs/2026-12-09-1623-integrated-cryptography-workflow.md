# R2.3G.1 — integrated cryptography and evidence workflow

**Started:** 2026-12-09 16:23 +03:30
**Status:** completed AI-operated teaching demonstration; learner transfer pending
**Continues:** [Comprehensive review](2026-12-08-2039-comprehensive-review-and-forward-secrecy-worked-answers.md)
**Role/posture:** teacher, direct disposable demonstration on Ali's previously delegated basis; guided transfer follows.
**Scope:** fabricated in-memory sensor/receiver, no real login, network, credentials, deployment or application implementation. Python cryptography 50.0.0, installed in temporary execution environment.

## Operator question and predictions

Can a receiver distinguish exchange-key substitution, altered protected records, wrong key direction, record replay, repeated source event and semantic falsity? Both parties independently compute X25519 secrets after verifying the supplied transcript signatures against pre-provisioned identities. Include protocol/roles, both exchange public keys and salt in the serialized transcript; use domain-separated signing labels, transcript hash and distinct directional HKDF labels. AES-GCM encrypts the signed event; authenticated header includes session ID, sender and sequence. Counter nonce unique per direction/session key in this bounded run. Receiver authenticates first, then checks record and source-event identities. Expect modified data and wrong keys to fail authentication, exact replay to remain cryptographically authentic but be rejected by application state, and a valid signed fabricated claim to be admitted cryptographically without proving truth.

## Actual demonstration

Command: `python /tmp/aegislab-g1-$(id -u)/demo.py` (temporary file, no secret values in output). Exit success; every assertion passed.

```text
SESSION 1
Alice identity signature: True
Bob identity signature: True
Substituted public key accepted: False
Eve signing as Bob accepted: False
Both computed same shared secret: True
Matching direction keys agree: True
Opposite direction keys differ: True
Original event: ACCEPT_EVENT
Exact replay: REJECT_RECORD_REPLAY
Changed authenticated sequence: REJECT_AEAD
Changed ciphertext: REJECT_AEAD
Wrong direction key: REJECT_AEAD
Valid second event after rejected wrong-key attempt: ACCEPT_EVENT
Wrong event signer inside valid channel: REJECT_EVENT_SIGNATURE
Same event freshly encrypted, new sequence: REJECT_DUPLICATE_EVENT
Signed fabricated success claim: ACCEPT_EVENT
Independent truth: no SSH login was performed (all claims fabricated).
SESSION 2
Alice identity signature: True
Bob identity signature: True
Substituted public key accepted: False
Eve signing as Bob accepted: False
Both computed same shared secret: True
Matching direction keys agree: True
Opposite direction keys differ: True
Independent session shared secrets differ: True
Independent session traffic keys differ: True
Old envelope in new session: REJECT_SESSION_OR_SENDER
Old event in authentic new session: REJECT_DUPLICATE_EVENT
Same envelope after loss of application state: ACCEPT_EVENT
Compromised session-1 secret derives its traffic key: True
Session-1 derived key opens session-2 envelope: REJECT_AEAD
All assertions passed; no network, real credentials or secret bytes printed.
```

Record replay scope is session+sequence; event uniqueness scope is trusted sensor+event ID across sessions. A fresh encryption of the same event at a new sequence is not an exact record replay, but remains a duplicate for application purposes. A newly constructed receiver models loss of RAM-only state; not a process restart or durable-storage qualification. Valid channel traffic can contain an invalid event signature; a signed fabricated success claim passes integrity/identity checks despite independent experiment truth that no SSH login occurred. Compromising one raw shared secret exposes corresponding derived keys, not independent session keys. No secure erasure established. Minimal deterministic JSON only for controlled fields, no general wire encoding/parser, schema, negotiation, Finished/key confirmation, nonce persistence/rekey, transactional concurrent replay storage, authorization, real transport or production security proof. No source or runtime product changes.

## Reproduction (teaching-only, no deployment)

```python
"""In-memory teaching example ONLY. Not a deployable protocol."""
import json, hashlib, os, copy, base64
from cryptography.exceptions import InvalidSignature, InvalidTag
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ed25519, x25519
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

def encode(obj):
    return json.dumps(obj, sort_keys=True, separators=(",", ":")).encode("utf-8")

def pub(key):
    return key.public_key().public_bytes(serialization.Encoding.Raw, serialization.PublicFormat.Raw)

def check(label, observed, expected):
    print(f"{label}: {observed}")
    assert observed == expected, label

def verifies(key, sig, data):
    try:
        key.verify(sig, data)
        return True
    except InvalidSignature:
        return False

alice = ed25519.Ed25519PrivateKey.generate()
bob = ed25519.Ed25519PrivateKey.generate()
eve = ed25519.Ed25519PrivateKey.generate()
# Trust provisioning is assumed to have happened independently before the exchange.
trusted = {"sensor-A": alice.public_key(), "receiver-B": bob.public_key()}
def derive(secret, salt, transcript, label):
    return HKDF(algorithm=hashes.SHA256(), length=32, salt=salt,
                info=b"AegisLab teaching / " + label + b"/" + hashlib.sha256(transcript).digest()).derive(secret)

def session():
    a, b = x25519.X25519PrivateKey.generate(), x25519.X25519PrivateKey.generate()
    salt = os.urandom(32)
    fields = {"version": "teaching-1", "initiator": "sensor-A",
              "responder": "receiver-B", "a_ephemeral": pub(a).hex(),
              "b_ephemeral": pub(b).hex(), "salt": salt.hex()}
    transcript = encode(fields)
    a_sig = alice.sign(b"initiator/" + transcript)
    b_sig = bob.sign(b"responder/" + transcript)
    check("Alice identity signature", verifies(trusted["sensor-A"], a_sig, b"initiator/" + transcript), True)
    check("Bob identity signature", verifies(trusted["receiver-B"], b_sig, b"responder/" + transcript), True)
    changed = dict(fields, b_ephemeral=pub(x25519.X25519PrivateKey.generate()).hex())
    check("Substituted public key accepted", verifies(trusted["receiver-B"], b_sig, b"responder/" + encode(changed)), False)
    check("Eve signing as Bob accepted", verifies(trusted["receiver-B"], eve.sign(b"responder/" + transcript), b"responder/" + transcript), False)
    az = a.exchange(x25519.X25519PublicKey.from_public_bytes(bytes.fromhex(fields["b_ephemeral"])))
    bz = b.exchange(x25519.X25519PublicKey.from_public_bytes(bytes.fromhex(fields["a_ephemeral"])))
    check("Both computed same shared secret", az == bz, True)
    ak = derive(az, salt, transcript, b"A-to-B")
    bk = derive(bz, salt, transcript, b"A-to-B")
    reverse = derive(bz, salt, transcript, b"B-to-A")
    check("Matching direction keys agree", ak == bk, True)
    check("Opposite direction keys differ", ak != reverse, True)
    return hashlib.sha256(transcript).hexdigest(), ak, bk, reverse, az, salt, transcript

def seal(sid, key, seq, event, signer=alice):
    event_bytes = encode(event)
    payload = encode({"event": event, "signature": base64.b64encode(signer.sign(event_bytes)).decode("ascii")})
    header = {"session": sid, "sender": "sensor-A", "sequence": seq}
    # One encryption per sequence per directional key in this exercise.
    nonce = seq.to_bytes(12, "big")
    encrypted = AESGCM(key).encrypt(nonce, payload, encode(header))
    return {"header": header, "ciphertext": base64.b64encode(encrypted).decode("ascii")}

class Receiver:
    def __init__(self):
        self.seen_events = set()
        self.seen_records = set()

    def receive(self, envelope, sid, key):
        header = envelope["header"]
        if header["session"] != sid or header["sender"] != "sensor-A":
            return "REJECT_SESSION_OR_SENDER"
        sequence = header["sequence"]
        try:
            plaintext = AESGCM(key).decrypt(sequence.to_bytes(12, "big"),
                        base64.b64decode(envelope["ciphertext"]), encode(header))
        except InvalidTag:
            return "REJECT_AEAD"
        payload = json.loads(plaintext)
        event = payload["event"]
        sig = base64.b64decode(payload["signature"])
        if not verifies(trusted["sensor-A"], sig, encode(event)):
            return "REJECT_EVENT_SIGNATURE"
        record_id = (sid, sequence)
        if record_id in self.seen_records:
            return "REJECT_RECORD_REPLAY"
        event_id = ("sensor-A", event["event_id"])
        if event_id in self.seen_events:
            return "REJECT_DUPLICATE_EVENT"
        self.seen_records.add(record_id)
        self.seen_events.add(event_id)
        return "ACCEPT_EVENT"

print("SESSION 1")
sid, send, recv, reverse, shared, salt, transcript = session()
receiver = Receiver()
event = {"event_id": "evt-001", "type": "ssh_failed_login", "user": "demo"}
packet = seal(sid, send, 1, event)
check("Original event", receiver.receive(packet, sid, recv), "ACCEPT_EVENT")
check("Exact replay", receiver.receive(packet, sid, recv), "REJECT_RECORD_REPLAY")
changed_header = copy.deepcopy(packet)
changed_header["header"]["sequence"] = 99
check("Changed authenticated sequence", receiver.receive(changed_header, sid, recv), "REJECT_AEAD")
changed_bytes = copy.deepcopy(packet)
buffer = bytearray(base64.b64decode(changed_bytes["ciphertext"]))
buffer[0] ^= 1
changed_bytes["ciphertext"] = base64.b64encode(buffer).decode("ascii")
check("Changed ciphertext", receiver.receive(changed_bytes, sid, recv), "REJECT_AEAD")
second = seal(sid, send, 2, {"event_id": "evt-002", "type": "ssh_failed_login", "user": "demo"})
check("Wrong direction key", receiver.receive(second, sid, reverse), "REJECT_AEAD")
check("Valid second event after rejected wrong-key attempt", receiver.receive(second, sid, recv), "ACCEPT_EVENT")
# The legitimate session sender can present a bad signature: AEAD passes, event signature fails.
bad_sig = seal(sid, send, 3, {"event_id": "evt-003", "type": "ssh_failed_login"}, signer=eve)
check("Wrong event signer inside valid channel", receiver.receive(bad_sig, sid, recv), "REJECT_EVENT_SIGNATURE")
duplicate = seal(sid, send, 4, event)
check("Same event freshly encrypted, new sequence", receiver.receive(duplicate, sid, recv), "REJECT_DUPLICATE_EVENT")
# Synthetic independent ground truth: no login was performed anywhere.
false_claim = seal(sid, send, 5, {"event_id": "evt-004", "type": "ssh_success", "user": "demo"})
check("Signed fabricated success claim", receiver.receive(false_claim, sid, recv), "ACCEPT_EVENT")
print("Independent truth: no SSH login was performed (all claims fabricated).")
print("SESSION 2")
sid2, send2, recv2, reverse2, shared2, salt2, transcript2 = session()
check("Independent session shared secrets differ", shared != shared2, True)
check("Independent session traffic keys differ", recv != recv2, True)
check("Old envelope in new session", receiver.receive(packet, sid2, recv2), "REJECT_SESSION_OR_SENDER")
new_envelope = seal(sid2, send2, 1, event)
check("Old event in authentic new session", receiver.receive(new_envelope, sid2, recv2), "REJECT_DUPLICATE_EVENT")
check("Same envelope after loss of application state", Receiver().receive(new_envelope, sid2, recv2), "ACCEPT_EVENT")
# Explicit session-secret exposure, not identity-key exposure.
recovered = derive(shared, salt, transcript, b"A-to-B")
check("Compromised session-1 secret derives its traffic key", recovered == recv, True)
check("Session-1 derived key opens session-2 envelope", Receiver().receive(new_envelope, sid2, recovered), "REJECT_AEAD")
print("All assertions passed; no network, real credentials or secret bytes printed.")
```

## Next learner-owned transfer

1. A previously accepted signed event is sent in a new authenticated session under a fresh key and sequence. Which cryptographic checks pass, and what application state prevents counting it again?
2. Eve later obtains only Bob's identity signing key vs the session-1 raw shared secret. Which stored ciphertext becomes recoverable, and what happens to independent session 2?
3. A cryptographically valid event claims SSH login success, but independent log/telemetry evidence is absent. What has been established, and what conclusion must remain unproven?

F.3 and G.1 personal reasoning remain open. No user operation or independent mastery claimed. After short changed-case transfer, G.2 KEM/hybrid bridge, then R2.4 SSH.
