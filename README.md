# Kubernetes on Minikube

This repository is a workspace for the 24-week CKA → CKS course. Open [index.html](index.html) in a browser for the workspace guide. The [original course](kubernetes-minikube-course.html) is the source for assignments, pass criteria, progress tracking and mock scores.

1. Read the [lab setup](kubernetes-minikube-course.html#setup), then start in [week 01](weeks/01/README.md). The guide links to all 24 workspaces.
2. Copy the [lab plan](templates/lab.md) and [evidence record](templates/evidence.md) into the current week's folder. Add your manifests alongside them, and mark the week complete in the course only after verifying its pass criteria.
3. Use [capstone/](capstone/README.md) for the shared pipeline in weeks 17 and 23. The [timed mocks](kubernetes-minikube-course.html#exam) belong to weeks 18 and 24.

Work only in dedicated local Minikube profiles and disposable namespaces. Check the context and namespace before changing anything. Commit sanitized evidence only; keep credentials, kubeconfigs, private keys, snapshots and raw logs outside the repository. The ignore rules are a backstop, not a secret scanner.

The guide is checked in as standalone HTML. To rebuild it with the installed `html-compose` skill:

```sh
python3 ~/.codex/skills/html-compose/scripts/build.py docs/guide.content.html index.html --title "Kubernetes on Minikube | Workspace guide" --require-objects --verify
```
