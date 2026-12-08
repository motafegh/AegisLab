# Comprehensive post-return learning review and forward-secrecy worked answers

**Started:** 2026-12-08 20:39 +03:30
**Status:** completed (assistant-led recap; learner transfer open)
**Continues:** [F.3 forward secrecy](2026-12-07-2030-forward-secrecy.md)
**Scope:** review actual post-return learning and answer pending questions at Ali's explicit request; no new lab, product changes or practical acceptance.

## Live snapshot

Ali requested one comprehensive review across the roadmap, followed by assistant-worked answers, to maintain momentum. Reviewed root memory, state, ledger, foundational rebuild, R2.3 plan and preferences. Covered:

- Stage B: raw records, parsing vs validation, normalization, source/snapshot/record/event provenance, sliding versus fixed windows and inclusive boundary, composite grouping, distinct observations/duplicate delivery, quarantine, absent evidence and detection versus semantic truth.
- Stage C: bounded contexts and evidence references, catalog vs inference, generation limits, structured output vs support, hypotheses, independent validation and fallback, baseline and evaluation. Provisional only.
- R1: Sigma logsource/selection/condition/correlation, pySigma conversion vs execution, controlled native comparison; personal practice open.
- R2.1–2.2: processes/PID/PPID, kernel, FD scope, services, permissions, logs and missing ownership evidence, TCP/UDP, socket lifecycle, IP/prefix/route/next hop, loopback and transport vs application authentication; packet capture/practical isolation still open.
- R2.3A–F: actual bytes, UTF-8, Base64, SHA-256, trusted digest, incremental hash, Git/derived identity, AES-GCM key/nonce/AAD/tag/replay, RSA-OAEP hybrid encryption and PEM/fingerprint trust, Ed25519/HMAC and compromise/rotation, persistent replay state, X25519 agreement vs authentication, HKDF extraction/expansion and labels, ephemeral lifetime and conditional forward secrecy.

## F.3 worked answers (assistant, not Ali's assessment)

1. Later theft of the long-term static RSA decryption key allows recovery of recorded RSA-wrapped AES keys and corresponding recorded traffic, if required envelope data was retained. Later theft of an Ed25519 identity signing key alone does not reconstruct past independent authenticated ephemeral X25519 secrets, assuming correct protocol, no relevant secret retention or compromise, and computational assumptions. It can enable future impersonation until trust is corrected.
2. Actual session-1 raw X25519 secret plus known salt and info permits derivation of session-1 traffic keys; forward secrecy is not protection against exposure of that session's own secret. Independent session 2 is not automatically exposed.
3. Deleting a Python key variable does not prove secure erasure; a retained derived traffic key in diagnostics permits decryption of corresponding recorded traffic with the necessary metadata. Secret lifecycle includes raw/derived keys, storage, copies and diagnostic output.

## Boundary and handoff

No fresh experiment or individual learner responses occurred; prior actual observations remain at their recorded depth. No learner competence promoted and F.3 learner-owned transfer remains open. Next teaching session G.1 integrated exchange/evidence workflow: use a short changed case that tests the F.3 reasoning during integration rather than another stand-alone worksheet; G.2 KEM/hybrid bridge, then SSH. No claim that R2.3 or any product/personal gate closed. Personal practice resumes when PC access permits.
