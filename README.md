# Kubernetes on Minikube

Follow the [learning path](index.html#roadmap) through six modules and 24 lessons. Each topic explains the concepts, sets two practical assignments or mock attempts, and lists the evidence needed to pass.

1. Read the [lab setup](index.html#start), then start with [Linux and containers](modules/control-loop/linux-and-containers/index.html).
2. Copy the [lab plan](templates/lab.md) and [evidence record](templates/evidence.md) into the topic folder alongside your manifests. Review each criterion and record the result, including blocked or simulated work. Then follow **Next** at the bottom of the lesson.
3. Use the [capstone workspace](capstone/README.md) for pipeline recovery and incident response. Take the timed mocks in the [CKA](modules/cka-readiness/cka-assessment/index.html#practice) and [CKS](modules/platform-security/cks-assessment/index.html#practice) assessment lessons.

Work only in dedicated local Minikube profiles and disposable namespaces. Check the context and namespace before changing anything. Commit sanitized evidence only; keep credentials, kubeconfigs, private keys, snapshots and raw logs outside the repository. The ignore rules are a backstop, not a secret scanner.

The guide is maintained directly in [`index.html`](index.html); no build is required.
