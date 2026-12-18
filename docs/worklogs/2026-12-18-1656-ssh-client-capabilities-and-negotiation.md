# 2026-12-18 — SSH client capabilities and negotiation

- **Started:** 2026-12-18 16:56 +03:30
- **Status:** completed (guided correction and AI-run read-only inspection; learner transfer pending)
- **Continues:** [G.2 assessment and SSH entry](2026-12-17-1730-g2-assessment-ssh-entry.md)
- **Starting revision:** d05834374806cc651612173904cd3d14c31a1b41
- **Role:** Teacher / assessor. Local disposable execution, not a connection.

## Learner checkpoint and correction

Ali answered that rejection of user authentication meant no successful connection. Correct about failed login; ambiguous conflation of established encrypted/authenticated transport and user authentication. Explained that if user authentication is reached and rejected after successful key establishment/host verification, the protected transport has existed, but account authentication and subsequent shell access have not succeeded. No learner reassessment yet.

## Read-only experiment

Operator question: which KEX/key/cipher algorithms does the installed client implement, and which are configured in a clean client context? Expected: capability and effective preference lists can differ; neither establishes negotiation. AI executed the following in a disposable cloud shell (not Ali's machine), no remote connection or server and no personal key reads/config edits. `-V` reports version; `-Q` queries client-supported items; `-G` prints evaluated configuration and exits; `-F /dev/null` supplies an empty alternate config and avoids usual configuration files; `-l labuser` selects a fictional account and `lab.invalid` is a reserved fictional hostname. `grep -E` selects relevant output.

```bash
ssh -V 2>&1
ssh -Q kex
ssh -Q key | grep -E '^(ssh-ed25519|ssh-rsa|ecdsa-sha2-nistp256)$'
ssh -Q cipher | grep -E '^(aes128-gcm@openssh.com|aes256-gcm@openssh.com|chacha20-poly1305@openssh.com)$'
ssh -F /dev/null -G -l labuser lab.invalid 2>/dev/null | grep -E '^(user|hostname|port|kexalgorithms|hostkeyalgorithms|ciphers|preferredauthentications) '
```

Actual combined output (exit code 0; commands executed with set -eu and section labels):

```text
--- client version ---
OpenSSH_10.0p2 Debian-7+deb13u4, OpenSSL 3.5.10 1 Dec 2026
--- implemented key exchange (all) ---
diffie-hellman-group1-sha1
diffie-hellman-group14-sha1
diffie-hellman-group14-sha256
diffie-hellman-group16-sha512
diffie-hellman-group18-sha512
diffie-hellman-group-exchange-sha1
diffie-hellman-group-exchange-sha256
ecdh-sha2-nistp256
ecdh-sha2-nistp384
ecdh-sha2-nistp521
curve25519-sha256
curve25519-sha256@libssh.org
sntrup761x25519-sha512
sntrup761x25519-sha512@openssh.com
mlkem768x25519-sha256
--- implemented public key types (selected) ---
ssh-ed25519
ecdsa-sha2-nistp256
ssh-rsa
--- implemented ciphers (selected) ---
aes128-gcm@openssh.com
aes256-gcm@openssh.com
chacha20-poly1305@openssh.com
--- effective config with empty config and fictional hostname (selected) ---
user labuser
hostname lab.invalid
port 22
ciphers chacha20-poly1305@openssh.com,aes128-gcm@openssh.com,aes256-gcm@openssh.com,aes128-ctr,aes192-ctr,aes256-ctr
hostkeyalgorithms ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256
kexalgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group14-sha256
```

Client implements ML-KEM+X25519 and has it first in its clean effective KEX preference list. A legacy group1 entry appears in capabilities but not this configured list. This says nothing about actual remote peers, effective configuration on Ali's PC, or negotiated cryptography. `preferredauthentications` was not emitted by this filtered run; no claim about methods. Source: [OpenSSH ssh(1)](https://man.openbsd.org/ssh), [OpenSSH PQ guidance](https://www.openssh.org/pq.html).

## Documented exchange (not captured traffic)

[RFC 4253](https://www.rfc-editor.org/rfc/rfc4253.html): after identification, peers exchange ordered algorithm proposals; a compatible KEX and host key algorithm are selected, the server proves possession of a trusted host identity key by signing exchange information, peers activate derived transport keys, then user authentication and channels. Negotiation normally selects first client-listed compatible algorithm with applicable host-key conditions. The [RFC 10042](https://www.rfc-editor.org/rfc/rfc10042.html) mlkem768x25519-sha256 example is particularly useful: client generates ephemeral ML-KEM key pair and submits public key with its X25519 public key; server encapsulates to client's ML-KEM key and sends resulting ciphertext, server X25519 public key and host key/signature; client decapsulates using its ephemeral private KEM key. Roles reversed compared with R2.3 toy Alice-as-encapsulator/Bob-as-decapsulator; key ownership, not client/server label, determines role. Server host key separate from ephemeral KEM key. Protocol-defined secret combination and SSH KDF, not our toy HKDF. The client must authenticate host key via expected trusted binding as well as verify signature. No live negotiation evidence.

## Next learner-owned transfer

1. Client preference list is ML-KEM+X25519 then X25519; server offers X25519 only. Assuming other necessary algorithms compatible, what is selected? What can a capability/config listing alone establish about actual session?
2. In documented ML-KEM hybrid SSH, client sends ephemeral ML-KEM public key and server returns KEM ciphertext plus signed exchange. Who encapsulates and decapsulates? If received host identity key differs from independently trusted fingerprint, should client proceed to user authentication even if the derived keys match?

Next B host and user identity/key custody and paths once the short reasoning check is addressed. Semantic-truth transfer remains open for C evidence and P1/P3. No new learner personal operation, authorized connection, engineering change, installation, or gate closure. No assumption PC access restored.
