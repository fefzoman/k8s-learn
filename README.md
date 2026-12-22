# Kubernetes on Minikube

This CKA → CKS workspace is organized as `modules/<module>/<topic>/`. Open the [HTML guide](index.html) to browse all six modules and 24 topics. Each topic folder has an `index.html` with the course excerpt and links to the lab and evidence templates. Use the [original course](kubernetes-minikube-course.html) for progress tracking and mock scores.

1. Read the [lab setup](kubernetes-minikube-course.html#setup), then start with [Linux and containers](modules/control-loop/linux-and-containers/index.html).
2. Copy the [lab plan](templates/lab.md) and [evidence record](templates/evidence.md) into the topic folder alongside your manifests. Mark the assignment complete in the original course only after verifying its pass criteria.
3. Use the [capstone workspace](capstone/README.md) for the pipeline recovery and incident response topics. Use the [timed mocks](kubernetes-minikube-course.html#exam) for the CKA and CKS assessment topics.

Work only in dedicated local Minikube profiles and disposable namespaces. Check the context and namespace before changing anything. Commit sanitized evidence only; keep credentials, kubeconfigs, private keys, snapshots and raw logs outside the repository. The ignore rules are a backstop, not a secret scanner.

The guide is checked in as standalone HTML. To rebuild it with the installed `html-compose` skill:

```sh
python3 ~/.codex/skills/html-compose/scripts/build.py docs/guide.content.html index.html --title "Kubernetes on Minikube | Workspace guide" --require-objects --verify
```
