# AegisLab Project State

**Updated:** 2026-12-18 | **Authority:** non-normative handoff; current Git/runtime and active normative documents control.
**Active authority:** [Project Definition](<docs/AegisLab — Project Definition v1.0.md>), [Core Charter v2](<docs/plans/AegisLab — Core Charter v2.0.md>), [Capability Execution Map v2](<docs/plans/AegisLab — Capability Execution Map v2.md>).
**Prior route:** [Charter v1](<docs/plans/AegisLab — Core Charter v1.0.md>), [M0–M17 Map](<docs/plans/AegisLab — Core Execution Map.md>) and [M5 Docker planning](<docs/plans/AegisLab — M5 Docker Learning and Execution Plan.md>) are preserved history, **not active next steps**.

**Start here:** [MEMORY.md](MEMORY.md) routes to the active milestone plan and working memory; this file remains the engineering handoff owner.

## New-conversation handoff — 2026-12-09

Resume from **R2.4A → B SSH foundations (read-only demo and protocol trace delivered; transfer pending)**, not the historical July route or a new project plan. Read AGENTS.md, LEARNING-PREFERENCES.md, this state, the [foundations rebuild](docs/learning/FOUNDATION-REBUILD.md), [current learning state](docs/learning/CURRENT_LEARNING_STATE.md) and [ledger](docs/learning/LEARNING_LEDGER.md); consult the active Charter/map, Stage C plan and industry register for scope. Review relevant source/evidence before teaching or editing. Latest R2.2 learner assessment and Windows host findings: [readiness worklog](docs/worklogs/2026-11-27-2056-host-readiness-and-network-assessment.md).

- Current developer environment: WSL repository /home/motafeq/projects/AegisLab, local-first LM Studio API previously verified at 127.0.0.1:18080. Remote Desktop Commander has separate Windows and WSL devices; rediscover availability and verify the intended OS before commands. Work on main; inspect status and remote before changes. Do not assume earlier connectivity/model availability persists.
- Follow the owner-approved expanded R2.3A–G sequence in the foundations rebuild: bytes/representation, hashes, symmetric encryption, asymmetric keys, signatures/trust, key agreement and integration; then F4 SSH. Use small learner-owned prediction/action/changed-case loops; batch only demonstrated prerequisites. The earlier AI demo and assessment are retained, not completion evidence. All pre-November 22 learning unavailable for prerequisites. F.1/F.2 guided assessments recorded; F.3 taught, assistant-worked answers, learner transfer pending; personal execution, B and R1 gates still open.
- Hyper-V is preferred based on read-only host evidence, not an approved deployment. F: candidate storage, exact topology and disk suitability pending; preserve existing WSL/LM Studio/switches. No privilege escalation, host configuration changes, external targeting or VM deployment without applicable approval.
- After F3/F4, proceed R3 focused investigator work and R4 evaluation per active map; no semantic usefulness acceptance yet. Last regression run 55/55 passed in R2.3; no new product capability claimed.

This handoff indexes the governing records, not a second roadmap or transcript.

## Decision

Owner authorized the [2026-11-22 AI-first evolution](docs/proposals/2026-11-22-ai-first-aegislab-evolution-plan.md): retain AegisLab's evidence-centered network-defense mission; build a working SSH incident workflow before mandatory Docker/VM parity; introduce useful, evaluated local AI and later safe agent authorization; preserve human control and independent truth.

## Owner-approved learning reset and roadmap refinement (2026-11-26)

Treat every skill or concept learned/practiced before the November 22 return as unavailable for prerequisites until personally re-established. Preserve historical engineering evidence and software; retain post-return learner demonstrations at their actual depth only. The [foundations rebuild](docs/learning/FOUNDATION-REBUILD.md) schedules connected security/systems, AI/software and industry-tool tracks: native Sigma first, then first-principles SSH/Linux/networking/cryptography, focused C2–C5, C6–C8 evaluation, and D operational lab. Elasticsearch/Kibana in F, Elastic Security/OpenSearch and bounded Splunk/SPL exposure in G, deeper Elasticsearch post-Core. No prior guided lab completion counts as current competence; no change to A–G capability acceptance or authorization boundaries.

## Historical evidence and actual runtime

- July: namespace networking, authorized-key SSH success, unauthorized-key rejection, process/socket/log/packet observation and teardown **demonstrated with guidance historically**, not current learner competence (reset). See [SSH closure worklog](docs/worklogs/2026-07-18-namespace-ssh-auth-lifecycle-closure.md) and [reconstruction runbook](docs/runbooks/namespace-ssh-lab-reconstruction.md).
- Formal old M4 repeated-failure scenario contract: **deferred**, not passed.
- Old M5: planning and Docker object inventory only. No Docker SSH adapter, Compose implementation, VM parity or pipeline proof.
- Initial 2026-11-22 local WSL worktree was clean at `b5f0234`; remote `main` had one proposal commit `939225a`. Local was safely fast-forwarded to that commit.
- At inspection, `/tmp/aegislab-namespace-ssh` was **absent**. July worklog preserves summarized observations, **not importable raw sshd log lines**. There is no attested retained source suitable for claiming a live raw-log detection. Begin Stage B with labeled public-safe **synthetic** fixtures; fresh authorized sensor evidence belongs to Stage D.
- No privileged SSH or Docker operations were authorized or performed in this evolution work.
- **Stage C transport readiness (read-only):** local model catalog responded at `http://127.0.0.1:18080/v1/models` from Windows and WSL. WSL's existing `http_proxy=http://127.0.0.1:8080` intercepted the default request and produced an empty reply; a direct WSL `curl --noproxy 127.0.0.1` request succeeded. This confirms only model-list endpoint connectivity, **not** a loaded model, successful inference or AI evaluation. Future local client must bypass ambient HTTP proxy explicitly without broadening listener/network exposure.

## Recent verified experiments (November 23–24; reconstructed session record)

See the [learning and experiment reconciliation worklog](docs/worklogs/2026-11-24-1953-learning-reconciliation-and-stage-c2.md). WSL reruns of the CLI and 15 tests passed. Additional synthetic variations verified inclusive 120/121-second boundaries, sliding windows, separate source/account grouping, duplicate retention versus counting, invalid port quarantine and incomplete/empty inputs. The learner correctly predicted several changed cases after guidance; the AI executed the later tests remotely. No fresh SSH sensor collection.

Local Gemma E2B inference succeeded in bounded experiments at the loopback API. A 256-token completion truncated; 512 permitted a complete answer. A first investigation returned Markdown-fenced JSON and failed strict parsing. A later schema-constrained trial passed mechanical checks but human adjudication found weak hypotheses and an insufficiently scoped next check. These are exploratory results, not integrated Stage C functionality or proof of usefulness. C1's experimental foundation is established; availability must be rechecked when used. Exact model/prompt/budgets and known limitations are recorded to the extent retained.

## Current capability and next execution

1. **A — adopted:** v2 Charter and stage map govern the new route; old plans marked historical. Verify consistent links and worktree.
2. **B — executable software verified, learner gate open:** lightweight stdlib Python CLI, bounded imported authentication envelopes, explicit source/record/event identities, raw line SHA-256, quarantine, one repeated-failure rule and positive/negative/boundary/missing tests. The final 15-test suite and synthetic positive/normal CLI demos ran successfully in WSL. Evidence is **synthetic**, not real retained sensor data; learner demonstrated changed-case reasoning with corrections, but personal modification/run/diagnosis and delayed recall remain pending.
3. **C — active, C1 exploratory foundation demonstrated; C2 candidate design under evaluation:** use the [Stage C execution plan](docs/plans/STAGE-C-EXECUTION.md) (C1–C8). An opt-in experimental local AI CLI probe now exists; no accepted product-level AI workflow yet. C2 defines advisory hypotheses and proposed evidence needs with explicit abstention and deterministic scope. The [two-case design probe](docs/worklogs/evidence/2026-11-24-stage-c2-probe.json) admitted 1/2 mechanically (empty case correct; positive case contradictory abstention rejected); useful investigation not established; C3–C8 implement, verify and evaluate these boundaries. Do not assume current endpoint/model readiness or semantic acceptance.
4. **D–G:** fresh safe operation, read-only agent-policy tests, recovery, second scenario and credible comparative usefulness evidence.

## C2 paired comparison (2026-11-25)

The [comparison worklog](docs/worklogs/2026-11-25-1511-c2-contract-context-comparison.md) and [12-trial artifact](docs/worklogs/evidence/2026-11-25-stage-c2-comparison.jsonl) compare the original disposition contract, simplified contract and structured quality context on the same four synthetic cases. All requests completed; mechanical admission 2/4, 3/4 and 4/4 respectively. None of the six missing/discrepancy outputs adequately handled the network quality condition; usefulness not established. Structured output and quality fields alone are insufficient. No live sensor evidence, new integrated client or finalized contract.

## C2 prompt/context ablation (2026-11-25, later session)

The [prompt ablation worklog](docs/worklogs/2026-11-25-1724-c2-prompt-ablation.md) records nine synthetic trials: fresh control, improved prompt, and improved prompt without the existing recommendation in model context; normal/empty and partial coverage checks. All nine mechanically admitted but none of seven burst responses adequately handled its network quality condition; one partially acknowledged missing correlation. Explicit contradiction and unsupported interpretations observed; correct empty abstention. No useful integrated investigator established. Preserve the full baseline and keep C2 open for learner review and a bounded task-specific refinement/decision, rather than indefinite generic prompt tuning.

## Provisional C3 implementation (2026-11-25)

[Context builder increment](docs/worklogs/2026-11-25-1824-provisional-context-builder.md): reusable deterministic context selection, eligibility, omissions/limitations, explicit bounds, baseline preservation and CLI --prepare-context now implemented. All 27 tests pass (12 new); burst, empty, unknown-finding and flag behavior verified. At that increment no inference was integrated. C2 decision remains open; C3 is partially implemented, not accepted. Learner requested batched teaching/quiz and more building progress.

## Provisional C4/C5 integration (2026-11-25)

[Local inference and validation increment](docs/worklogs/2026-11-25-2013-local-inference-and-validation.md): direct loopback HTTP client, optional jsonschema validator, dynamic context reference checks, deterministic eligibility and unchanged baseline integrated under --probe-investigator. 49/49 tests pass (22 new); actual local inference completed and admitted as unadjudicated; model confused source IP with target, so semantic usefulness not established. Empty input did not invoke model. C2/C3/C4/C5 remain open; At that increment whole-request deadline, final contract, token budgeting and evaluation remained pending; caller supervision was added subsequently.

## Sigma semantics and inference supervision (2026-11-26)

[Increment and evidence](docs/worklogs/2026-11-26-1539-sigma-and-inference-deadline.md): candidate Sigma YAML and seven-case offline handwritten SQL semantics comparison (not native conversion); three fixed-bucket/raw-count mismatches, seven sliding/distinct subject matches. pySigma was unavailable at that increment; native execution subsequently verified in R1 below; learner practical gate remains open. Integrated inference supervisor with caller deadline, controlled slow loopback and fallback tests; 55/55 tests passed, real local probe admitted unadjudicated, baseline unchanged, prior source/target error remains. Caller worker termination does not guarantee server cancellation; token budgeting and C2–C5 acceptance remain open.

## R1 native Sigma exercise (2026-11-26)

[Native worklog](docs/worklogs/2026-11-26-2023-native-sigma-practice.md): isolated temporary venv, strict native rule validation 0 issues after UUID additions, CLI/API query equality, 10 synthetic SQLite cases. Raw subject agreement 8/10, reference-style dedup 9/10; case normalization and multiple alert windows differ. 55/55 regression tests passed. No permanent application dependency; R1 learner practical gate remains open; R2 foundational sequence next.

## R2.1 Linux process foundations (2026-11-27)

[Worklog](docs/worklogs/2026-11-27-1627-linux-process-foundations.md): AI executed a disposable nonprivileged loopback client/server and permissions experiment; process/FD ownership, two established endpoints, application exchange, permission denial, cleanup and scoped journal query observed; 55/55 existing tests passed. No product source changes. F1 conceptual assessment subsequently recorded; personal operation open; R1 personal Sigma operation deferred due to reported PC access limit. R2 continues to networking, then cryptography and SSH.

## R2.2 networking foundations (2026-11-27)

[Worklog](docs/worklogs/2026-11-27-1751-network-foundations.md): route lookups, subnet exercise, TCP refusal/listen/established exchange and UDP datagrams verified; tcpdump permission denied, no packets retained. Windows readiness was initially partial; subsequent Windows connector inspection confirmed functioning Hyper-V and F: storage candidate (see readiness worklog above). No VM deployment or network configuration change. F2 conceptual assessment subsequently recorded; personal operation and packet capture open; F3 cryptography next.

## R2.3 cryptography foundations (2026-11-27)

[Worklog](docs/worklogs/2026-11-27-2109-cryptography-foundations.md): synchronized clean starting main; both connectors available; direct model catalog HTTP 200. AI ran disposable in-memory cryptography exercise with existing library; encoding/hash, authenticated encryption, public-key encryption, signature rejection and unauthenticated agreement verified; 55/55 regression tests passed. No product source changes, installation, live SSH or VM deployment. F3 learner reasoning and practical gates open; R2.4 follows.

## R2.3 assessment (2026-11-29)

[Worklog](docs/worklogs/2026-11-29-2035-cryptography-assessment-and-identity.md): initial learner assessment recorded; networking and detection-window recall correct; cryptography roles, trust and record identity need targeted repair. AI verified changed-file identity on temporary synthetic fixture; no product changes. WSL online, Windows connector offline at this inspection. R2.3 reassessment then R2.4; all practical checkpoints and VM approval remain open.

## Expanded R2.3 learning sequence (2026-11-29, owner-approved)

Learner reported insufficient confidence and practical context after the initial assessment/re-explanation. Adopt the detailed [R2.3A–G sequence](docs/learning/FOUNDATION-REBUILD.md#r23-expanded-practical-cryptography-sequence-owner-approved-2026-11-29) and new tool checkpoints; retain prior engineering and recent demonstrated competence. This replaces the immediate quiz with smaller practical learning loops; no change to A–G or R3–R5. See [decision worklog](docs/worklogs/2026-11-29-2204-expanded-cryptography-learning-plan.md).

## R2.3A representation assessment (2026-11-30)

[Worklog](docs/worklogs/2026-11-30-2018-data-representation-assessment.md): learner correctly predicted byte representation and file lengths, UTF-8 code point/byte counts and binary evidence reading rationale; clarified invalid UTF-8, Base64 transport and no confidentiality, and text newline normalization. Minimum reasoning supports R2.3B with targeted recall; personal operation not reported. Both connectors online at inspection; no product changes.

## R2.3B guided integrity practice (2026-11-30)

[Worklog](docs/worklogs/2026-11-30-2102-hashing-guided-practice.md): learner predicted integrity mismatch and reports personal sha256sum/xxd execution (OK/0 then FAILED/1); correct delayed Base64 security recall. Replacement digest trust and collision wording corrected; AI verified replacement manifest, incremental hashing and Git blob identity. Transfer checkpoint pending; no independent practical promotion or product changes.

## R2.3B transfer assessment (2026-12-02)

[Worklog](docs/worklogs/2026-12-02-2027-hashing-identity-transfer-assessment.md): learner correctly reasoned on fabricated log/digest trust boundary and incremental digest equality; Git filename/contents and derived record ID need targeted repair. AI verified same-content different-name Git blobs and repeated changed-fixture identity case. Short identity transfer checkpoint before R2.3C; no product changes or new personal operation.

## R2.3B closure and R2.3C handoff (2026-12-03)

[Worklog](docs/worklogs/2026-12-03-1635-hashing-checkpoint-and-encryption-handoff.md): targeted Git blob/tree and declared-source record-ID dependency reasoning correct; raw line digest omission clarified. Minimum conceptual/guided depth met; retain spaced recall and independent practical gates. R2.3C next; existing cryptography 41.0.7 available in WSL. No product changes.

## R2.3C guided assessment (2026-12-04)

[Worklog](docs/worklogs/2026-12-04-2108-symmetric-encryption-guided-assessment.md): correct encryption/nonce reasoning and predicted success/rejection; InvalidTag cause ambiguity needs transfer. AI verified distinct nonces, AAD and six rejection cases plus replay acceptance. Learner terminal output not supplied; personal operation and transfer remain open. No product changes.

## R2.3C closure (2026-12-04, later)

[Worklog](docs/worklogs/2026-12-04-2128-symmetric-encryption-closure.md): learner reports successful guided AES-GCM positive/negative/replay exercise; correct AAD, failure ambiguity, freshness and key distribution reasoning. Minimum conceptual/guided depth met; independent operation and later recall remain open. R2.3D next. No product changes.

## Applied cryptography, identity, and migration (2026-12-05)

The owner adopted an [applied cryptography and migration plan](docs/plans/APPLIED-CRYPTOGRAPHY-AND-MIGRATION.md) within the existing journey. After the classical foundations and SSH, use one authorized SSH inventory in D, evidence-bound read-only evaluation in E, and local TLS identity/rotation and a bounded migration rehearsal in F/G. Retain the advanced topics and a separate read-only Bitcoin case for later review. The [planning worklog](docs/worklogs/2026-12-05-1952-applied-cryptography-roadmap.md) records the decision. All Core acceptance, tool and lab approval boundaries continue to apply.

## R2.3D guided checkpoint (2026-12-06)

[Worklog](docs/worklogs/2026-12-06-1445-rsa-oaep-guided-checkpoint.md): all five Part 10 answers meet the taught depth. Learner reports running the supplied WSL RSA-OAEP exercise and shares different ciphertexts, both matching-key recoveries and wrong-key rejection. Public-key fingerprint trust transfer is the next question. File-backed custody practice, delayed recall and independent operation remain open.

## Industry tooling and product direction

The [industry tooling and product strategy](docs/plans/INDUSTRY-TOOLS-AND-PRODUCT-STRATEGY.md) records stage-linked practical exercises, build/integrate/exercise decisions and ecosystem/usefulness comparisons. Near-term: complete learner native Sigma practice after AI-operated comparison; validator and evaluation-runner review in C3/C5/C6; Wazuh comparison before or during D/F. Product positioning remains a hypothesis; native Sigma tools installed only in a temporary exercise environment, not adopted into product runtime. C2 remains open while reversible C3 context work progresses.

## Learning and safety handoff

Software completion and personal mastery are separate. Learner has predicted changed cases and evaluated model output; still needs to personally change/run a case, trace the event/evidence chain and diagnose one failure with reduced prompting. See [learning ledger](docs/learning/LEARNING_LEDGER.md). AI may author the code, but this does not prove transfer. No unapproved sudo, ordinary SSH configuration change, exposure of lab ports, unrelated Docker modification, or external targeting.

## R2.3E checkpoint (2026-12-07)

Learner completed guided conceptual signature/replay checkpoint: recognized shared-secret forgery capability, separate trusted-key binding (mechanisms taught), semantic limits, duplicate detection, compromised public-key verifier's inability to forge a trusted sensor signature but ability to lie, and RAM-state loss/persistence. AI-operated Ed25519/HMAC/rotation/replay and X25519/HKDF/AES-GCM demonstrations recorded; no personal execution or independent mastery. R2.3F introduced; learner transfer on agreement, key derivation and peer authentication pending. File-backed custody and delayed recall remain open. [Worklog](docs/worklogs/2026-12-07-1722-signatures-replay-checkpoint.md).

## R2.3F.1 agreement checkpoint and F.2 HKDF (2026-12-07)

[Worklog](docs/worklogs/2026-12-07-1837-key-agreement-hkdf.md): correct guided agreement and identity conclusions, corrected passive detection and signed transcript vs prior ephemeral key comparison. HKDF extract/expand taught; AI-executed in-memory purpose/salt/length/AES-GCM controls passed. F.2 learner transfer pending; no personal operation or product changes.

## R2.3F.2 checkpoint and F.3 teaching (2026-12-07)

Learner correctly explained different HKDF info through T1, public salt/info without IKM/PRK being insufficient, and agreement alone not authenticating identity. Clarified raw shared-secret compromise versus one derived key, and signed transcript verification under independently trusted identity rather than a handshake alone. F.2 guided conceptual checkpoint met. F.3 taught: long-term RSA-OAEP key transport versus authenticated fresh X25519, key lifetimes, conditional forward secrecy, later identity compromise vs session key exposure. AI disposable demonstration verified old RSA-wrapped AES recovery, same Ed25519 identity verifying two fresh agreements, distinct secrets/keys, wrong-session AES-GCM rejection, retained old key decryption. No secure erasure, production handshake proof or learner operation established. F.3 learner transfer pending. [Worklog](docs/worklogs/2026-12-07-2030-forward-secrecy.md). No product changes.

**Next action:** Follow the [R2.4 SSH plan](docs/plans/R2.4-SSH-FOUNDATIONS.md) and [working memory](docs/working-memory/R2.4-ssh.md): short learner transfer from [A worklog](docs/worklogs/2026-12-18-1656-ssh-client-capabilities-and-negotiation.md), then B host and user identity, C evidence mapping. G.2 role/semantic truth recall and precise traffic-key scope remain open. Conditional F.3 learner reasoning recorded. P1–P3, R1 and Stage B personal work remain open; no restoration assumed, no old competence assumed. Then R3 C2–C5 and R4 C6–C8 under [Stage C plan](docs/plans/STAGE-C-EXECUTION.md); R5/D actual isolated SSH only after scope/approval. See [current learning state](docs/learning/CURRENT_LEARNING_STATE.md) and [ledger](docs/learning/LEARNING_LEDGER.md).

## Comprehensive review and F.3 teaching handoff (2026-12-08)

[Review and worked answers](docs/worklogs/2026-12-08-2039-comprehensive-review-and-forward-secrecy-worked-answers.md): assistant reviewed B/C/R1/R2.1–R2.3F and answered the three pending forward-secrecy questions at Ali's explicit request. No new experiment, student answer, or practical/product acceptance. G.1 next with integrated F.3 changed-case check; all existing gates retained.

## G.1 integrated cryptography demonstration (2026-12-09)

[G.1 integrated workflow](docs/worklogs/2026-12-09-1623-integrated-cryptography-workflow.md): AI operated disposable in-memory Python cryptography experiment. Both authenticated exchanges agreed; key substitution, invalid signer, altered record and wrong direction key rejected; exact replay and cross-session duplicate rejected by separate application state; lost RAM state accepted duplicate; signed fabricated claim admitted cryptographically, not independently established truth; raw secret exposure reproduced corresponding traffic key, rejected by independent session 2. All assertions passed. No product changes, secure erasure, deployment or learner operation. Three integrated learner transfer questions next, then G.2.

## Owner-approved practical learning policy (2026-12-12)

[Decision worklog](docs/worklogs/2026-12-12-1707-practical-learning-ownership-policy.md): standing AI-first practical ownership and three consolidated personal cryptography labs adopted. Continue conceptual milestones when PC access is unavailable, confirm access before personal work and reopen the queued skills at a suitable milestone. No new learner evidence, authorization or engineering capability; existing G.1 questions and gates unchanged.

## Second comprehensive review and G.1 worked-answer handoff (2026-12-12)

[Second review and G.1 worked answers](docs/worklogs/2026-12-12-1715-second-comprehensive-review-g1-worked-answers.md): recap of actual post-return learning across B/C/R1/R2.1–R2.3G.1; worked answers to replay/deduplication, key compromise and semantic evidence questions at Ali's explicit request. No learner assessment, fresh demonstration or product change. G.2 teaching next; personal F.3/G.1 transfer and P1–P3 remain open.

## G.2 KEM/hybrid bridge (2026-12-15)

[G.2 worklog](docs/worklogs/2026-12-15-1734-kem-and-hybrid-key-establishment.md): AI operated in-memory ML-KEM-768 and toy X25519+ML-KEM combination with signed offer, HKDF and AEAD; all expected positive/negative assertions passed. This is not a production handshake, security proof, learner performance or product change. [Ali's second review notes](LearningNotes/Second_comprehensive_learning_review.md) preserved. Short changed-case transfer then R2.4; P1–P3 and all engineering/practical gates retained.

## G.2 assessment and R2.4 entry (2026-12-17)

[Assessment and SSH entry](docs/worklogs/2026-12-17-1730-g2-assessment-ssh-entry.md): learner explained broad identity separation and conditional forward secrecy; KEM role reversal, uncertain concrete trust check and semantic claim/evidence confusion corrected. No new runtime or learner practical evidence. R2.4 conceptual orientation begun; no gate promotion.

## R2.4A local client inspection (2026-12-18)

[Worklog](docs/worklogs/2026-12-18-1656-ssh-client-capabilities-and-negotiation.md): AI operated read-only installed OpenSSH capabilities and clean effective config. ML-KEM+X25519 supported and first clean preference, no remote connection or actual negotiation. Learner's login/transport conflation repaired; transfer pending. No new product change, deployment, personal practice or gate promotion.
