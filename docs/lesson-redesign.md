# Lesson redesign: audit and tracker

The 24 `modules/**/index.html` pages are the authored source of truth. Only the landing page is generated from `guide.content.html`. The handbook owns profile setup, progress storage and mock scorecards. The three working YAML fixtures remain separate from the chapters. The redesign uses the site's existing chapter, diagram, table and disclosure styles and does not require a build for lesson changes.

In this matrix, “gap → treatment” includes missing mechanisms, causal evidence, operational limits and lab bridges. Earlier lesson numbers are prerequisites; later numbers are consumers, not requirements to read ahead. Use `web` (nginx, initially stateless), `client` (BusyBox) and an isolated namespace; retain the HTTP contract across placement and routing examples. Module 17 changes the semantics behind that contract to transactional ingestion. Security modules protect the same boundaries. Use fresh resources when a later profile does not have earlier lab state.

| Lesson | Existing model | Gap → treatment and lab requirements | Prior → later |
|---|---|---|---|
| 01 | Pod, namespaces, image pull vs exit | Unpack launch from manifest to process, kernel/driver boundary, PID 1 and socket basics; map process evidence and lifecycle faults | Shell → 02, 03, 07, 09, 20 |
| 02 | Desired state, owners, simple Service fault | Component chain, API addressing, queues, concurrent writes, deletion; show ownership, strict dry-run and independent status | 01 → 03–08, 13–16 |
| 03 | Shared volume, init, config refresh | Sandbox and per-container state, startup and shutdown sequence, file projection versus process environment; diagnose failed init and stale reads | 01–02 → 04–05, 12, 20–21 |
| 04 | Revisions, surge and probes | Full readiness incident with budget math, transport evidence, rollback and capacity planning; compare probe actions | 02–03 → 06–07, 09, 16–18 |
| 05 | Completion, retries and overlap | Index accounting, deadlines, schedules, duplicate effects and eligible node coverage; generate and compare Job/CronJob specs | 02–04 → 16–17 |
| 06 | Filter/score, spread, drain | Node decision table, competing constraints, priority and eviction actors; budget-blocked maintenance and safe inventory | 02, 04 → 07, 12, 14 |
| 07 | Three enforcement layers and HPA ratio | Allocatable math, quota/defaulting, CPU/memory mechanisms, HPA measurement/timing; distinguish admission, Pending and OOM | 01, 02, 06 → 16–18 |
| 08 | Auth chain, Roles, subresources | API request trace and scope/binding lattice; impersonation evidence and token projection/absence | 02–03 → 19, 21, 23 |
| 09 | VIP/DNS/backend distinction | Routes through local/remote nodes, NAT, Service variants, slices and search suffixes; discriminate bad target port and missing selector | 01–04 → 10–12, 16–17 |
| 10 | CNI, additive selection | Directional peer math, DNS and NAT caveats, working vs denied controls; define a paired tenant traffic matrix | 08–09 → 11, 19, 21, 23 |
| 11 | Route controller and conditions | Full TLS/HTTP stack, trust, listener and attachment checks; repair by inspecting the correct actor | 09–10 → 17, 19, 24 |
| 12 | Claim persistence, ordinal names | CSI phase trace, binding/topology, reclaim/backup boundaries; verify replacement and distinguish pending claims | 03, 06, 09 → 15–17 |
| 13 | Renderers vs operator | Concrete overlays and release semantics, CRD and conditions/finalizers; track a failing certificate reference | 02, 04, 11 → 17–18, 22 |
| 14 | kubeadm lifecycle | Static Pods, trust/discovery, runtime failure, minor/version rules and pre/postflight; distinguish Minikube ownership | 01–02, 06, 08 → 15–16, 19 |
| 15 | Quorum, snapshots | Majority/election and endpoint failure, validated isolated restore and measured loss/time; avoid live destructive recovery | 02, 12, 14 → 16–17 |
| 16 | First failed boundary | Competing hypotheses across API, placement, runtime, app, networking and storage; evidence and bounded kubelet recovery | 02–15 → 17–18, 23 |
| 17 | Idempotent pipeline | HTTP retries, transactions, commit ambiguity, failure domains, rollout and measured recovery; staged build without full lab solution | 04–16 → 18, 19–23 |
| 18 | Translate, verify, retest | Timed independent examples, docs navigation, live evidence and recovery prioritization | 02–17 → 24 |
| 19 | Assets, benchmark, narrow access | Threat-to-control mapping, applicable findings, checksums and node/API evidence; preserve positive paths | 08, 10–11, 14, 17 → 20–24 |
| 20 | Kernel controls and admission | Explain enforcement, compliant complete Pod, failed runtime/permission differential; prove scratch write and continued restriction | 01, 03, 19 → 21–24 |
| 21 | Rotation, mTLS and at-rest boundary | Fresh connections vs stale delivery, key-provider lifecycle and paired reachability tests; isolate trust and authorization | 03, 08, 10–12, 17, 19 → 23–24 |
| 22 | Supply chain stages | Build/runtime comparison, scanner evidence, artifact verification and admission scope; staged tests without trust conflation | 01–02, 13, 19 → 23–24 |
| 23 | Audit/runtime correlation | Evidence protection, explicit audit scope, competing attribution, containment and restoration of service | 08, 10, 16–22 → 24 |
| 24 | Paired control checks | Worked timed denial differential, scoring and follow-up; preserve service and report unavailable controls | 18–23 → operational practice |

## Tracker

- [x] Audit lesson, lab, assessment and reference wiring; establish dependencies and working conventions.
- [x] Phase 1: rewrite 02, 04, 07, 09 first; separately test the baseline API, rollout, quota and Service examples.
- [x] Phases 2–6: rewrite remaining chapters and keep the reference application and lab boundaries.
- [x] Phase 7: check links and lesson-facing contracts; record per-lesson rubric and remaining depth gaps.
- [x] Phase 8: static, browser and representative Minikube validation; record scope and gaps.
- [ ] Final editorial acceptance: not all lessons meet the requested score and category floors. Prioritize the remaining investigations and configuration walkthroughs listed in the [validation report](lesson-validation.md), then rescore actual content.
- [ ] Finish the unrun add-on, multi-node, stateful, capstone and timed mock scenarios before claiming full practical verification.

## Phases 9–13 continuation

- [x] Phase 9: all 24 lessons read by separate beginner, technical and senior reviewers. See the [pre-edit audit](lesson-depth-audit.md) for findings and the primary reconciliation.
- [x] Phase 10: [concept-level depth and evidence matrix](concept-coverage.md) across all 24 lessons. Individual gaps remain in that matrix.
- [x] Phase 11, Wave 1 (14, 18, 19): clean-host init/join trace, discovery-to-placement assessment drill and kubelet authentication review. Remaining: mixed-version interruption, full independent timed attempts and edition-specific/live hardening evidence.
- [x] Phase 11, Wave 2 first pass (11–13, 21–24): edge failure ladder, storage handoffs, same-app chart and operator lifecycle, mesh identity and credential ordering, artifact/audit evidence, CKS timed transfer drill. Remaining: live add-on chains, release/certificate coupling and independent mock scoring.
- [x] Phase 11, Wave 3 first pass (01, 05–06, 15–17, 20): process tree, runtime evidence, controller timing/placement cases, quorum/restoration, eight fault categories and a transaction trace. Remaining: end-to-end pipeline, execution/telemetry of all incidents, and scheduler/privilege variants.
- [x] Phase 11, Wave 4 first pass (03, 08, 10): container identity and shutdown timing, impersonation fidelity, and fresh-flow policy evidence. Remaining: live sidecar termination, group/token comparisons and alternate CNI enforcement.
- [x] Phase 11, Wave 5 first pass (02, 04, 07, 09): write and field-ownership conflicts, Ready versus Available, conservative HPA arithmetic, and named-port/handshake evidence. Remaining: runtime conflict, server-side apply handoff, additional probe variants and alternative dataplanes.
- [x] Phase 12 campaign: [recorded scenario results, setup failures and remaining gaps](practical-validation.md) on a dedicated profile.
- [ ] Phase 12 completion: finish remaining add-on/control-plane/security scenarios, full capstone and independent timed mocks.
- [x] Phase 13 reassessment: [independent category scores, final corrections and separate gates](lesson-validation.md#phases-913-reassessment). Added interpretation/understanding checks without changing assignments; rechecked the 02 and 09 prerequisite repairs.
- [ ] Phase 13 completion: close each withheld chapter’s required concept and prerequisite gaps, repeat the rubric, and observe real learners. Do not infer completion from added text or cluster checks.
