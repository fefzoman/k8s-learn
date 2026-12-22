# Concept coverage

Current levels are a post-wave editorial judgment, not a lab or learner result.
See the [independent pre-edit findings](lesson-depth-audit.md), [rubric assessment](lesson-validation.md) and [practical verification](practical-validation.md) separately.

**0** absent; **1** recognition; **2** understanding; **3** application; **4** analysis; **5** engineering judgment.
The unit is a mechanism or close dependency group, not every field in an API. Core concepts target 4–5; smaller prerequisites are embedded in their supporting mechanism or linked from the lesson. “Worked example” and “Evidence” state what is needed to support that depth, not that a test was executed. The rightmost link is the primary external reference for the chapter; exact mechanism references also appear in the chapter and technical audit.

## 01 — Linux, containers and the first cluster

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Process, signals and PID namespace](../modules/control-loop/linux-and-containers/index.html#kernel) | 4/4 | Handler and reaping detailed; forced-stop harness not fully worked | Foreground shell, nginx master and workers | PIDs, PPIDs, exit and final marker | exec-form or minimal init | [Reference](https://opencontainers.org/about/overview/) |
| [Image, writable layer and runtime](../modules/control-loop/linux-and-containers/index.html#image-launch) | 4/4 | Follow one real manifest and runtime identity across architectures | Tag → index → platform digest → actual process | Manifest and runtime image ID | Immutable reference and writable-state boundary | [Reference](https://opencontainers.org/about/overview/) |
| [Host/node/Pod and listener](../modules/control-loop/linux-and-containers/index.html#first-request) | 4/4 | Compare in-container, forwarded and peer sockets | HTTP 404 then no TCP | Marker, node/Pod IPs, exact source | Select exposure, not host reachability by default | [Reference](https://opencontainers.org/about/overview/) |

## 02 — API objects and reconciliation

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [API addressing, admission and validation](../modules/control-loop/api-and-reconciliation/index.html#api-contract) | 4/4 | Distinguish dry-run webhook side effects more explicitly | Wrong group vs unknown field vs admission policy | API reason and unchanged resource | Choose correct served API and scope | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/using-api/api-concepts/) |
| [Watches, queues and convergence](../modules/control-loop/api-and-reconciliation/index.html#state-evidence) | 5/5 | Relist/queue timeline is illustrative rather than an injected watch outage | Duplicate events for one key, watch expiry | ResourceVersion, generation, actual counts | Scope list/watch without assuming event history | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/using-api/api-concepts/) |
| [Concurrent updates and ownership](../modules/control-loop/api-and-reconciliation/index.html#state-evidence) | 5/5 | Standalone ConfigMap check isolates field ownership; no live HPA handoff | 409 stale replacement vs field conflict | Guarded write and managed field keys | Choose one field authority | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/using-api/api-concepts/) |
| [Deletion propagation and finalizers](../modules/control-loop/api-and-reconciliation/index.html#object-lifetimes) | 4/4 | No controller-specific cleanup example in this chapter | Pod replacement versus owner deletion | Deletion timestamp, finalizer, owner UID and replicas | Do not mistake API removal for fencing | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/) |

## 03 — Pod lifecycle and configuration

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Sandbox, mounts and init](../modules/control-loop/pod-lifecycle/index.html#sandbox) | 4/4 | Link missing mount to no process creation | Invalid init input vs FailedMount | Initialized condition, init logs and HTTP | Choose regular init or independent workload | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) |
| [Projection, environment and reload](../modules/control-loop/pod-lifecycle/index.html#configuration) | 4/5 | Compare already-open handle and application last-known-good behavior | Update ConfigMap in same container, then restart | File, env, container ID and app output | Mutable reload or immutable rollout | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) |
| [Native sidecar lifecycle and budget](../modules/control-loop/pod-lifecycle/index.html#ordered-shutdown) | 4/4 | Provide exact independent bounded Pod and Job specs | Startup gate, shared grace and Job completion | Started/Ready, per-container termination | Spend bounded grace or persist/replay work | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/) |

## 04 — Deployments and safe releases

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Revisions and rolling capacity](../modules/control-loop/deployments/index.html#release-model) | 5/5 | Compare budget against a partially lost domain | 5 desired, 2 surge, 1 unavailable | old/new counts, admission and placement | Reserve failure and rollout headroom separately | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/) |
| [Startup/readiness/liveness and termination](../modules/control-loop/deployments/index.html#health-contract) | 4/4 | Add actual startup/liveness contrast for slow initialization | Same startup fault under all three probes | Kubelet reason, restart count, Ready | Set a measured cold-start budget | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/) |
| [Client outcome and rollback](../modules/control-loop/deployments/index.html#safe-window) | 5/5 | More versioned latency and incompatible-data evidence | Readiness passes while canary POST fails | Error threshold and recovered writes | Hold, roll back or fix forward | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/deployment/) |

## 05 — Batch, scheduled and node workloads

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Indexed Job attempts and deadlines](../modules/workload-operations/batch-and-node-workloads/index.html#job) | 4/5 | More per-index failure/duplicate counters | One index fails while others advance | Index, Pod UID, outcome, completion status | Idempotent output and retry budget | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/jobs-run-to-completion/) |
| [CronJob timing and overlap](../modules/workload-operations/batch-and-node-workloads/index.html#schedule) | 4/5 | On-time, missed and resumed timeline with concrete ledger | 80s work on 60s trigger interval | Scheduled annotation, create/start times, output gaps | Forbid/Allow/Replace versus replay | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/jobs-run-to-completion/) |
| [DaemonSet targeting and rollout](../modules/workload-operations/batch-and-node-workloads/index.html#coverage-demo) | 4/4 | Show node-targeted Pod unbound | Distinguish ineligible node from Pending Pod | Desired/Current/Ready, affinity, nodeName | Per-node rollout cost and coverage | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/workloads/controllers/jobs-run-to-completion/) |

## 06 — Placement, eviction and maintenance

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Filtering, preferences and taints](../modules/workload-operations/placement-and-eviction/index.html#placement) | 4/4 | Compare plugin weights to a different scheduler config | Required constraints plus soft score | FailedScheduling versus bound node | Prefer rather than require when resilience needs fallback | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) |
| [Spread, affinity and eligibility](../modules/workload-operations/placement-and-eviction/index.html#spread) | 4/5 | Work full YAML across taint-policy and missing domains | Two hosts plus third tainted domain | Relative skew, role labels and events | Choose minDomains and safe degradation | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) |
| [PDB and drain](../modules/workload-operations/placement-and-eviction/index.html#maintenance) | 4/5 | Unhealthy eviction and observed generation absent | One unhealthy plus three healthy copies | Eviction reason and disruptionsAllowed | Move in batches without bypass | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) |

## 07 — Capacity, admission and autoscaling

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Allocatable, requests and runtime limits](../modules/workload-operations/capacity-and-autoscaling/index.html#budget) | 5/5 | Bound CPU throttling evidence on actual cgroup | 1000m node, 600m committed, 250m copies | Requests, CPU throttling, OOM state | Measure request and limit separately | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) |
| [Quota, defaulting, scheduling and OOM](../modules/workload-operations/capacity-and-autoscaling/index.html#admission-vs-runtime) | 4/4 | Demonstrate equal symptom at three enforcement layers | Admission deny, admitted Pending, bound OOM | API rejection, event, termination reason | Repair earliest failing authority | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) |
| [HPA feedback, metrics and capacity coupling](../modules/workload-operations/capacity-and-autoscaling/index.html#capacity-case) | 5/5 | App-only CPU metric and downscale decisions | 540m load and missing sample recalc | Metric freshness, desired and ready population | Bound load, scale demand or add capacity | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) |

## 08 — Identity, permissions and API access

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Authentication, authorization and admission](../modules/workload-operations/identity-and-access/index.html#request) | 4/4 | Show request with wrong audience before RBAC | 401 vs 403 vs quota failure | Actual sanitized decision and identity | Fix correct boundary | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/) |
| [RBAC subresources, scopes and aggregation](../modules/workload-operations/identity-and-access/index.html#grant) | 4/5 | Show grants changing with real account groups | Aggregated logs rule and two namespaces | Paired exact action plus real dummy read | Dedicated Role vs shared aggregate | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/) |
| [Projected identity life and refresh](../modules/workload-operations/identity-and-access/index.html#review-effective-grants) | 4/4 | Actual bounded token refresh and reload evidence | Cached vs reopened token file | Read and denial with fresh intended identity | Disable unused token, choose audience | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/access-authn-authz/rbac/) |

## 09 — Service discovery and the packet path

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Pod namespace, cross-node forwarding](../modules/networking-storage/service-discovery/index.html#pod-path) | 4/4 | Correlated node trace for actual selected dataplane | Local then remote peer traffic | Interfaces, route, marker | Isolate CNI issue from VIP mapping | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/) |
| [Service variants, Slice and named ports](../modules/networking-storage/service-discovery/index.html#virtual-address) | 5/5 | Named/numeric port release still illustrative | Old port 80, new port 8080, same name | All Slices, per-version requests | Stable frontend and upgrade-compatible target | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/) |
| [CoreDNS, suffixes and headless](../modules/networking-storage/service-discovery/index.html#name-resolution) | 4/4 | Compare actual cached negative result | Short vs absolute name in different namespace | DNS answer, TTL, correct family | DNS lookup vs reachable endpoint | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/endpoint-slices/) |

## 10 — Network isolation that you can verify

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Additive ingress and egress](../modules/networking-storage/network-policy/index.html#direction) | 4/4 | Show policy type defaults and CNI programming interval | Matched peer denied by opposite direction | Paired fresh flows and clean control | Least permission, independent directions | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/network-policies/) |
| [Pod/namespace selector and labels](../modules/networking-storage/network-policy/index.html#peer-logic) | 4/5 | Add who can mutate labels to runnable tenant model | Namespace-only vs same-item joint selector | Label and path matrix | Namespace delegation vs stronger isolation | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/network-policies/) |
| [DNS, NAT and policy implementation](../modules/networking-storage/network-policy/index.html#egress-example) | 4/5 | Compare node-local DNS and translation hook on another CNI | Named, VIP and direct Pod tests under egress | Resolver address and per-path result | Choose portable constraints and plugin-specific tests | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/services-networking/network-policies/) |

## 11 — Ingress, Gateway API and TLS

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [DNS, TCP, reverse proxy and HTTP route](../modules/networking-storage/ingress-gateway-tls/index.html#edge-path) | 4/4 | Show observed client and proxy paths with correlated IDs | Name failure vs route miss vs backend 500 | Resolver, TCP, proxy and upstream logs | Separate transport and app diagnosis | [Reference](https://gateway-api.sigs.k8s.io/reference/api-spec/main/spec/) |
| [TLS chain, SNI and hostname](../modules/networking-storage/ingress-gateway-tls/index.html#edge-fault-ladder) | 4/5 | Pin implementation and capture paired real trust/mismatch | Same IP, wrong SAN vs wrong CA vs wrong Host | Verified hostname, chain and response | End-to-end encryption vs edge termination | [Reference](https://gateway-api.sigs.k8s.io/reference/api-spec/main/spec/) |
| [Ingress/Gateway ownership and references](../modules/networking-storage/ingress-gateway-tls/index.html#route-objects) | 4/5 | Work exact cross-namespace ReferenceGrant with status | Route allowed but backend grant absent | Listener/parent generation and success/denial | Separate attachment and backend ownership | [Reference](https://gateway-api.sigs.k8s.io/reference/api-spec/main/spec/) |

## 12 — Persistent storage and stateful workloads

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [File handles, mount and durability](../modules/networking-storage/persistent-storage/index.html#storage-chain) | 4/4 | Show open descriptor across path/mount transition | Same path with writable layer vs durable volume | Mount and written marker under process UID | Choose lifetime and application durability | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/) |
| [PVC, class, CSI topology/attach/mount](../modules/networking-storage/persistent-storage/index.html#storage-differential) | 4/5 | Capture attach/node-plugin evidence on a real CSI driver | Bound but old attachment or failed mount | VolumeAttachment, events and recoverability | Fence writer, don't format/delete claim | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/) |
| [StatefulSet, reclaim and recovery](../modules/networking-storage/persistent-storage/index.html#retention-cases) | 4/5 | Demonstrate DB-native restore and failed-node placement | Replace ordinal, then restore to new claim | Identity, committed row and new transaction | Retention, replication and backup | [Reference](https://v1-35.docs.kubernetes.io/docs/concepts/storage/persistent-volumes/) |

## 13 — Helm, Kustomize and operators

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Plain manifests and Kustomize overlay](../modules/administration-recovery/helm-kustomize-operators/index.html#render) | 4/4 | Compare three live objects and immutable selector | Base with only replica override | Render and server dry-run; live template | Choose overlay or distribution mechanism | [Reference](https://helm.sh/docs/helm/helm_upgrade/) |
| [Helm rendering and release recovery](../modules/administration-recovery/helm-kustomize-operators/index.html#same-web-chart) | 4/5 | Hook/data side effects require a separate case | Probe 404 upgrade and release revision rollback | History, events and client marker | Roll back release independently from migrations | [Reference](https://helm.sh/docs/helm/helm_upgrade/) |
| [CRD and continuous reconciliation](../modules/administration-recovery/helm-kustomize-operators/index.html#extension) | 4/5 | Concrete version/schema and finalizer cleanup trace absent | Missing issuer then reconcile after repair | Current condition, Secret metadata and cleanup | Explicit ownership and retention | [Reference](https://helm.sh/docs/helm/helm_upgrade/) |

## 14 — Bootstrap, node lifecycle and upgrades

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Init, static control plane, CRI and CNI](../modules/administration-recovery/node-lifecycle-and-upgrades/index.html#init-join-trace) | 4/4 | Inspect lab static manifest/CRI mappings | API ready before CNI Ready | Local manifest, readiness and worker status | Use profile owner vs real kubeadm | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta4/) |
| [Discovery, TLS bootstrap and node identity](../modules/administration-recovery/node-lifecycle-and-upgrades/index.html#init-join-trace) | 4/5 | Read sanitized CSR and post-approval registration sequence | Reachable API, bad pin vs unissued CSR | Pin provenance, CSR state and Lease | Don't approve unknown identity | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta4/) |
| [Mixed-version upgrade and stop plan](../modules/administration-recovery/node-lifecycle-and-upgrades/index.html#upgrade-example) | 4/5 | Add interrupted transition and fix-forward table | API servers on two minors behind one frontend | Version, writes, availability and old data | Establish compatibility/rollback boundary | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/config-api/kubeadm-config.v1beta4/) |

## 15 — Control plane availability and recovery

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Raft quorum and replication](../modules/administration-recovery/control-plane-recovery/index.html#majority) | 4/5 | Correlate partition, commit index and member state | Three members split 1/2 | Leader, healthy writes and stale read distinction | Spread voters independently | [Reference](https://etcd.io/docs/v3.6/op-guide/recovery/) |
| [Endpoint redundancy vs datastore health](../modules/administration-recovery/control-plane-recovery/index.html#api-endpoint-incident) | 4/4 | Observe trusted failover separately | Spare API endpoint healthy vs no quorum | Authenticated decision and new writes | Restore frontend or members, not arbitrary state | [Reference](https://etcd.io/docs/v3.6/op-guide/recovery/) |
| [Snapshot and operational recovery](../modules/administration-recovery/control-plane-recovery/index.html#restore-walkthrough) | 4/5 | Full Kubernetes controller relist and recovery timeline absent | Restored sentinel present, later key absent | New cluster ID, live write and RTO/RPO | Restore authority only after readers/writers fenced | [Reference](https://etcd.io/docs/v3.6/op-guide/recovery/) |

## 16 — Troubleshooting under time pressure

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Evidence provenance and incident sequence](../modules/administration-recovery/troubleshooting/index.html#method) | 4/5 | More real correlated event/log traces | Current/previous container plus observed generation | First divergence and healthy control | Preserve volatile evidence before correction | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/debug/debug-cluster/) |
| [Workload, scheduler, Service and node symptoms](../modules/administration-recovery/troubleshooting/index.html#incidents) | 4/4 | More exact captured commands for each incident | Bound Pod vs no bind; Service vs Pod check | Conditions, Slice and real request | Recover responsible boundary only | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/debug/debug-cluster/) |
| [OOM, DNS, storage and control-plane differential](../modules/administration-recovery/troubleshooting/index.html#four-more-boundaries) | 4/5 | Incident outputs illustrative and narrow | Four similar symptoms with distinct first failures | Corrective test and before/after user result | Prevent recurrence at source | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/debug/debug-cluster/) |

## 17 — Capstone I · Recover a data pipeline

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [HTTP validation, ID, commit and retry](../modules/cka-readiness/pipeline-recovery/index.html#pipeline) | 4/5 | Minimal literal HTTP slice now executed; include lost response and concurrent valid conflicts | Identical and conflicting concurrent submissions | Status and one committed canonical input | Define acknowledgement and replay contract | [Reference](https://www.postgresql.org/docs/17/transaction-iso.html) |
| [Worker acquisition, atomic completion and rollback](../modules/cka-readiness/pipeline-recovery/index.html#transaction-trace) | 4/5 | Actual concurrency and worker termination remain | Before/after commit timelines and SQL rollback | Receipt and normalized output rows | Reconcile effects across transaction boundaries | [Reference](https://www.postgresql.org/docs/17/transaction-iso.html) |
| [Backlog, outages and reconciliation](../modules/cka-readiness/pipeline-recovery/index.html#slo) | 4/5 | End-to-end measured drain and application recovery | Service outage across intervals | Expected vs accepted vs complete IDs and age | Rate/connection limits and recovery target | [Reference](https://www.postgresql.org/docs/17/transaction-iso.html) |

## 18 — CKA assessment

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Context, allocation and partial completion](../modules/cka-readiness/cka-assessment/index.html#timebox) | 4/5 | Practice independent prioritization across tasks | 120-minute stop/review plan | Evidence per item before timer ends | Move on without unsafe forcing | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_explain/) |
| [Discovery and construction](../modules/cka-readiness/cka-assessment/index.html#schema-drill) | 4/4 | Compare version mismatch and dry-run fault | New Deployment with hard spread | API discovery, live spec, 2+1 placement | Select the schema and invariant | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_explain/) |
| [Evidence and recovery](../modules/cka-readiness/cka-assessment/index.html#worked) | 4/5 | Need independently observed practice | Wrong Service selector, unchanged Deployment | HTTP plus IDs/generation | Repair narrowly and score only proof | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/kubectl/generated/kubectl_explain/) |

## 19 — Cluster setup and hardening

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Threat models and enforcement boundaries](../modules/platform-security/cluster-hardening/index.html#trust) | 4/5 | Compare effective API/etcd settings and reachability | Authorized minimum read and denied dummy Secret | Identity, listener and correct control evidence | Scope by asset and actor | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/) |
| [Benchmark applicability and artifact trust](../modules/platform-security/cluster-hardening/index.html#benchmark) | 3/4 | Concrete benchmark edition/ID and actual observations absent | Versioned check plus trusted checksum | Matched artifact and platform evidence | Exception owner and expiry | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/) |
| [Kubelet auth and metadata protection](../modules/platform-security/cluster-hardening/index.html#kubelet-review) | 4/5 | Live pre/post authorized path and versioned CIS linkage | 403 anonymous identity vs 401 unauthenticated | TLS verification and approved Pod logs | Stage canary/rollback, don't infer cloud guarantees | [Reference](https://v1-35.docs.kubernetes.io/docs/reference/access-authn-authz/kubelet-authn-authz/) |

## 20 — Linux isolation and Pod security

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Admission, kernel security and runtime boundary](../modules/platform-security/linux-and-pod-security/index.html#enforcement) | 4/5 | AppArmor and RuntimeClass feasibility still open | Admitted Pod with absent runtime handler | Admission status plus node evidence | Choose sandbox and patch cost | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/) |
| [Restricted Pod, scratch and effective UID](../modules/platform-security/linux-and-pod-security/index.html#restricted-workload) | 4/4 | Verify full authority beyond UID | Expected scratch write and denied root write | New Pod, identity and app marker | Preserve health and least privilege | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/) |
| [Process authority and observability](../modules/platform-security/linux-and-pod-security/index.html#effective-controls) | 4/4 | Supported profile selection needs live trace | Probe capability bits, NoNewPrivs, seccomp mode | PID 1 status and active LSM | Don't confuse policy selection with enforcement | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/configure-pod-container/security-context/) |

## 21 — Secrets, tenant isolation and mTLS

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Secret storage, delivery and encryption rotation](../modules/platform-security/secrets-and-mtls/index.html#credential-flow) | 4/5 | HA reader-before-writer rehearsal and recovery evidence | Staggered API-server rollout | Read on every endpoint and storage coverage | Stage compatibility before writes | [Reference](https://istio.io/latest/docs/ops/configuration/traffic-management/tls-configuration/) |
| [Process credential rotation and session pools](../modules/platform-security/secrets-and-mtls/index.html#rotation) | 4/5 | Real Secret propagation and old/new fresh login observations | Mounted update, app reload, old revoked | Login identity, return codes, backlog | Overlap credentials but retire old sessions | [Reference](https://istio.io/latest/docs/ops/configuration/traffic-management/tls-configuration/) |
| [mTLS, namespace principal and authorization](../modules/platform-security/secrets-and-mtls/index.html#mesh-evidence) | 4/5 | Exact scoped authorization policy and installed telemetry absent | Enrolled allowed/denied plus plaintext reject | TLS/principal plus upstream HTTP | Enforce identity separately from transport | [Reference](https://istio.io/latest/docs/ops/configuration/traffic-management/tls-configuration/) |

## 22 — Software supply chain

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Build, SBOM and scan](../modules/platform-security/supply-chain/index.html#artifact) | 3/4 | Versioned tool commands and captured outputs absent | Equivalent multi-stage image on both architectures | Same HTTP, image digest and package difference | Trade support for attack surface | [Reference](https://docs.sigstore.dev/cosign/verifying/verify/) |
| [Signature, provenance and subject identity](../modules/platform-security/supply-chain/index.html#artifact-ledger) | 4/5 | Full image/attestation verification not worked live | Same tag, different manifest and signer | Matched signer/source and changed-copy denial | Approve correct subject, not a tag | [Reference](https://docs.sigstore.dev/cosign/verifying/verify/) |
| [CEL enforcement and scope](../modules/platform-security/supply-chain/index.html#admission) | 4/5 | Add binding absence, error-policy and later updates | Allowed digest and disallowed init reference | Admission decision plus fresh health | Syntax is not publisher verification | [Reference](https://docs.sigstore.dev/cosign/verifying/verify/) |

## 23 — Capstone II · Detect and contain an incident

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Policy order, stages and evidence security](../modules/platform-security/incident-response/index.html#audit) | 4/5 | API server configuration and live evidence pair | Denied synthetic operation and allowed read | Audit ID, stage, caller and result | Minimize sensitive capture, protect backend | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/debug/debug-cluster/audit/) |
| [Runtime sensor and attribution](../modules/platform-security/incident-response/index.html#evidence-correlation) | 4/5 | Pin supported sensor and measure dropped events live | Similar timestamps, different container UID | Runtime ID, process and collector coverage | Correlate without overclaiming | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/debug/debug-cluster/audit/) |
| [Quarantine and service restoration](../modules/platform-security/incident-response/index.html#containment) | 4/5 | Live recovery and independent probe missing | Confirm source restriction and healthy capacity | Fresh allowed/denied flows and transaction | Preserve evidence and avoid label-induced replacement | [Reference](https://v1-35.docs.kubernetes.io/docs/tasks/debug/debug-cluster/audit/) |

## 24 — CKS assessment

| Concept and lesson section | Current / required | Missing or bounded explanation | Worked example | Observable evidence | Engineering decision | Official reference |
|---|:---:|---|---|---|---|---|
| [Convert threat wording to scoped verification](../modules/platform-security/cks-assessment/index.html#paired-checks) | 4/5 | Independent unseen exercise judgement | Compare plaintext, a wrong principal and valid peer | Trust outcome, identity and application health | Preserve service while denying intended operation | [Reference](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/) |
| [Timed admission and kernel evidence](../modules/platform-security/cks-assessment/index.html#timed-boundary) | 4/4 | Observe independent candidate attempts | Direct Pod dry-run pair and fresh healthy workload | Correct reason, actual behavior and review | Don't bypass policy for time | [Reference](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/) |
| [Evidence-based scoring and recovery](../modules/platform-security/cks-assessment/index.html#scoring-example) | 4/5 | Actual unseen mixed-domain attempt needed | Partial admission, complete artifact test | Separate scope, allowed, denied and proof location | Allocate time without claiming false credit | [Reference](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist/) |
