# R2.3B — Guided integrity practice and identity preparation (November 30)

Starting WSL main/origin/main at feb59da1b6da76f0681240e69cc9e883f46b7279, clean. Both remote devices reported online; AI execution in WSL only.

## Learner evidence (conversation-derived, self-reported terminal output)
- Q1 correctly stated fixed SHA-256 digest length across differing input lengths; distinct inputs expected, not guaranteed, to give distinct digests. Q2 correctly predicted modified file mismatch and avalanche. Q3 described comparison against the retained original, not the stipulated replacement reference; explicitly corrected. Q4 acknowledged theoretical collisions and computational infeasibility but prevention wording needed correction (cannot eliminate collisions). Q5 correctly recalled Base64 does not protect a private key.
- Learner reports personally running the supplied temporary-directory shell experiment. Reported original sha256sum 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824, artifact.txt OK/status 0; after appending LF xxd 68 65 6c 6c 6f 0a, artifact.txt FAILED/checksum warning/status 1. This is learner-reported guided execution, not independently witnessed operation or independent design/diagnosis. Record xxd and sha256sum guided practical exposure; personal base64 CLI not reported. Stage B detector ownership remains open.

## AI-operated complementary observations
- Disposable artifact hello changed to hello + LF. Retained original manifest verification FAILED/status 1; newly generated replacement manifest OK/status 0 on same modified bytes. No collision or break of SHA-256. Trust of reference is independent of comparison result.
- One-shot and incremental hashlib SHA-256 agreed: 5891b5b522d5df086d0ff0b110fbd9d21bb4fc7163af34d08286a2e846f6be03; digest length 32 bytes / 64 hex characters. Temporary directory removed.
- Repo object format sha1. git hash-object --stdin (without -w) on hello + LF yielded ce013625030ba8dba906f756967f9e9ca394464a; hashlib.sha1 of blob header (blob 6 followed by NUL) plus data agreed; raw SHA-1 f572d396fae9206628714fb2ce00f72e94f2258f differed. No object written.
- Inspected current src/aegislab/ssh_incident.py: bounded binary read, full-file SHA-256, line hash after splitlines (line separator excluded), record ID from source ID + file digest + line number, event ID from record ID + parser version; ID helper retains first 20 hex characters (80 bits). Earlier changed-copy observations retained in November 29 identity worklog; no new claim of source attestation or unique real activity.

Next: finish R2.3B learner transfer checkpoint on replacement trust, incremental hashing, Git and evidence identities, preferably personal changed-case practice. Do not mark B complete or advance to encryption until assessed. No product code, dependencies, deployment or new regression run; prior 55/55 historical.
