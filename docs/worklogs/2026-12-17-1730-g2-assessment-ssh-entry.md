# 2026-12-17 — G.2 learner assessment and SSH entry

- **Started:** 2026-12-17 17:30 +03:30
- **Status:** completed (guided assessment and orientation; repair recall open)
- **Continues:** [G.2 KEM/hybrid demonstration](2026-12-15-1734-kem-and-hybrid-key-establishment.md)
- **Starting revision:** d18db107145667858c6c44bd4d8731cdb9bd6bdc
- **Role:** Teacher / assessor. Conversation-derived, no new experiment or learner operation.

## Evidence and repair

Ali answered the two G.2 transfer cases in his own words. Q1: proposed Eve encapsulates and sends ciphertext to Bob (role mix-up for stated substitution case); correctly said ML-KEM alone cannot identify Bob, suggested identity check/handshake but was uncertain of concrete mechanism. Repair: Alice normally encapsulates to Bob's public key; Bob decapsulates with corresponding private key. When Eve substitutes her key but retains Bob's signature, verification under the independently trusted Bob identity over the changed offer fails and the client stops. If Alice skipped authentication and encapsulated to Eve's public key, Eve could recover the KEM secret, not Bob. No fresh learner confirmation yet.

Q2: correctly reasoned that old ephemeral keys having been destroyed means later long-term signing key compromise alone does not reconstruct the past session; said possession of the session could decrypt it. Clarified actual traffic key compromise (with ciphertext and appropriate parameters) affects only traffic protected by that key, not unrelated sessions; retention of derived secrets invalidates the relevant erasure assumption. Guided conditional forward-secrecy reasoning demonstrated; exact scope refinement pending recall.

Q2 third part: explicitly did not know whether a valid signed and encrypted login-success claim establishes the actual login. Re-taught signature verification/authenticity and protected content versus independent target evidence and semantic truth. Do not credit learner understanding of this changed case until they explain it. Revisit in SSH evidence mapping and P1/P3. No new assessment of replay/deduplication.

## Handoff

Begin bounded R2.4 conceptual orientation using [F4 foundations](../learning/FOUNDATION-REBUILD.md), [R2.4 plan](../plans/R2.4-SSH-FOUNDATIONS.md) and [working memory](../working-memory/R2.4-ssh.md). Introduce client/server transport, negotiated key establishment and host authentication, user authentication and channel. RFC 4251 architecture [reference](https://www.rfc-editor.org/rfc/rfc4251.html). TCP ESTAB is not authentication; connection does not imply shell; signature alone does not establish trusted host or real event. Do not assume SSH uses the toy HKDF. First transfer: TCP established and host verification passed, user authentication fails; infer only observed stages, not successful login. Revisit specific KEM role and semantic-truth confusion in context rather than block the next lesson. Next: R2.4A read-only client and protocol trace, then identities/config/evidence.

No product implementation or deployment, no real endpoint or credential, no environment change, no gate waived. R2.3 conceptual treatment delivered; partial learner transfer and personal P1–P3, R1/B, recall remain open. No access restoration assumed.
