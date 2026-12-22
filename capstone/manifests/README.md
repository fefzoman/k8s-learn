# Minikube manifests

Put the scheduled producer, two-replica API Deployment and Service, worker Deployment, and PostgreSQL StatefulSet, PVC and headless Service here. Add resource requests and separate service accounts. Use a ConfigMap for non-sensitive settings and reference a locally created Secret; never commit credential values.

Start with the `fleet` profile, use explicit image tags, and confirm the storage class. Start the producer on a one-minute interval for rapid testing, then verify the ten-minute schedule. Keep the alternate overlay and security changes here as you build them. Preserve DNS and test that only the intended workloads reach the API and database.
