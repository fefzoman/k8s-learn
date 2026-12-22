# Capstone: ten-minute ingestion pipeline

Use [Pipeline recovery](../modules/cka-readiness/pipeline-recovery/index.html) for delivery and recovery, and [Incident response](../modules/platform-security/incident-response/index.html) for hardening, detection and containment. This is a workspace, not a deployable sample.

| Path | What belongs here |
| --- | --- |
| [api/](api/README.md) | HTTP ingestion code and request contract tests |
| [worker/](worker/README.md) | Batch processing code and replay/restart tests |
| [manifests/](manifests/README.md) | Minikube workloads, storage, configuration and security policies |

## Batch contract

A CronJob submits a synthetic batch every ten minutes. Run two API replicas behind a Service, one worker Deployment, and PostgreSQL in a StatefulSet with a PVC and headless Service. Keep credentials in a Secret and non-sensitive settings in a ConfigMap; use resource requests and separate service accounts.

- `POST /batches` accepts a nonempty batch ID and source, a UTC timestamp, and an integer amount in agreed minor units. Return 400 for invalid input, 201 for a new batch, 200 with the existing state for an identical retry, and 409 for a different payload with the same ID.
- Enforce unique IDs on input and output. The worker claims pending rows and commits the normalized output and completion status in one transaction. Document the normalization rule and expected totals. Derive producer IDs from the intended interval and source so retries do not create duplicates.
- Log batch ID, duration and result without credentials. Track time since last success, backlog, restarts and non-2xx responses. Alert on a missing batch; test on a one-minute schedule before restoring ten minutes.
- For the security phase, allow the producer to reach the API and only the API and worker to reach PostgreSQL. Preserve required DNS traffic, restrict Pod privileges, pin images and audit changes. Repeat the original service checks after hardening.

## Evidence to deliver

Record the following in the corresponding topic folder. For each check, include the expected and observed results, sanitized evidence, and whether it passed, failed, was blocked, or was not run. Keep the design decision and tested recovery runbook here once written.

1. Submit ten distinct batch IDs and replay three. Verify exactly ten outputs and reconcile amounts.
2. Restart the worker during processing and replace the database Pod. Verify durable data, no duplicate output and the measured interruption.
3. Break routing for one scheduled interval, repair it and replay missing IDs. Verify zero backlog within ten minutes after repair. Record detection and recovery times separately.
4. Roll forward and roll back under traffic. In the security phase, verify an untrusted Pod cannot connect to PostgreSQL while the worker still processes batches.

For incident response, add a UTC timeline, isolation evidence, a healthy-service check and a prevention change. Mark any simulated or unsupported runtime detection explicitly.
