# Capstone: ten-minute ingestion pipeline

Build on the [course brief](../kubernetes-minikube-course.html#project). Use [week 17](../weeks/17/README.md) for delivery and recovery, and [week 23](../weeks/23/README.md) for hardening, detection and containment. This is a workspace, not a deployable sample.

| Path | What belongs here |
| --- | --- |
| [api/](api/README.md) | HTTP ingestion code and request contract tests |
| [worker/](worker/README.md) | Batch processing code and replay/restart tests |
| [manifests/](manifests/README.md) | Minikube workloads, storage, configuration and security policies |

## Evidence to deliver

Use the [evidence template](../templates/evidence.md) to record the following in the corresponding week. Keep the design decision and tested recovery runbook here once written.

1. Submit ten distinct batch IDs and replay three. Verify exactly ten outputs and reconcile amounts.
2. Restart the worker during processing and replace the database Pod. Verify durable data, no duplicate output and the measured interruption.
3. Break routing for one scheduled interval, repair it and replay missing IDs. Verify zero backlog within ten minutes after repair. Record detection and recovery times separately.
4. Roll forward and roll back under traffic. After hardening, verify an untrusted Pod cannot connect to PostgreSQL while the worker still processes batches.

For week 23, add a UTC incident timeline, isolation evidence, a healthy-service check and a prevention change. Mark any simulated or unsupported runtime detection explicitly.
