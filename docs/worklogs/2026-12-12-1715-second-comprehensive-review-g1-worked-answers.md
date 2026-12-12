# Second comprehensive review and G.1 worked answers

**Started:** 2026-12-12 17:15 +03:30
**Status:** completed (assistant-led consolidation; personal transfer and practice open)
**Continues:** [G.1 integration](2026-12-09-1623-integrated-cryptography-workflow.md), [practical learning policy](2026-12-12-1707-practical-learning-ownership-policy.md)
**Scope:** Ali explicitly requested a second comprehensive review and answers to pending G.1 questions before the next topic.

## Review

Reconnected Linux process/kernel/FD/resource/permissions and journal/socket evidence; network layering, addresses, prefixes, TCP/UDP and transport vs application authentication; Stage B parsing, validation, normalization, provenance, sliding/fixed windows, group keys, deduplication, findings vs independent truth; R1 Sigma description/conversion/execution; Stage C HTTP reachability/inference, bounded context, generation budget, schema vs semantic grounding, fallback and evaluation. Reconnected cryptography A–F (bytes and encodings, raw vs derived identities, hashing and trusted references, AEAD key/nonce/AAD/tag, RSA-OAEP hybrid wrapping, key custody and fingerprints, Ed25519/HMAC and trust, X25519 agreement, signed transcript, HKDF purpose/direction separation, conditional forward secrecy and key lifetime). Used the actual Dec 9 G.1 demonstration and its replay, cross-session duplicate, state loss, rejection, fabricated claim and compromise results. No fresh experiment or learner answer.

## Worked G.1 answers (assistant; not learner assessment)

1. Genuine unchanged signed event in a fresh authenticated session: transcript authentication, AEAD under correct new session key and event signature can pass; session+sequence is new, so record replay protection alone will not stop it. Retain the trusted sensor identity + stable authenticated source-event ID across sessions, and persist accepted-event state across restarts. Different IDs are not proof of different real-world actions. Do not count the record twice merely because it was re-encrypted; detect conflicting content if the same identity is reused under a different claim in later design. No durable-state/transaction implementation claim.
2. Later Ed25519 identity signing key compromise alone cannot derive historical independent ephemeral X25519 secrets or traffic keys, assuming proper authenticated exchange, independent ephemeral generation, no session-key retention/exposure and cryptographic assumptions; it can enable future impersonation until trust is corrected. Compromise of actual session-1 raw shared secret plus public derivation parameters enables recovery of session-1 derived traffic keys and corresponding recorded ciphertext, including both directions if their context is known. Fresh independent session 2 is not automatically exposed. Prior retained-key experiment is not secure-erasure proof.
3. Valid cryptography establishes the received bytes and signature under the provisioned trusted key and protected session, not that an SSH login occurred. Report the sensor's authenticated claim and the lack of independent corroboration, not confirmed login/compromise. Seek matching scoped server auth logs/session/identity/timing and other relevant evidence; absent logs may mean incomplete visibility. In G.1 fabricated success passed despite known no login.

## Handoff

Proceed to R2.3G.2 KEM/classical-post-quantum hybrid conceptual teaching at Ali's request. F.3/G.1 learner-owned transfer stays open; integrate a changed case naturally in G.2/SSH rather than treating assistant answers as a pass or repeating the same worksheet. P1–P3 consolidated learner-owned practical labs queued for suitable restored access. Existing learner debt and product gates unchanged. No product, environment, code or authorization change.
