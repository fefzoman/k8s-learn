# Kubernetes on Minikube

Follow the [learning path](index.html#roadmap) through six modules and 24 lessons. Each topic explains the concepts, sets two practical assignments or mock attempts, and lists the evidence needed to pass. The [handbook](docs/course-handbook.html) holds the lab setup, progress checklist, capstone brief, reading shelf and four timed mocks.

1. Read the [lab setup](docs/course-handbook.html#setup), then start with [Linux and containers](modules/control-loop/linux-and-containers/index.html).
2. Copy the [lab plan](templates/lab.md) and [evidence record](templates/evidence.md) into the topic folder alongside your manifests. Review each criterion before checking off the topic in the handbook; keep blocked or simulated work visible in your evidence. Then follow **Next** at the bottom of the lesson, including when you move to a new module.
3. Use the [capstone workspace](capstone/README.md) for pipeline recovery and incident response. Take the [timed mocks](docs/course-handbook.html#exam) after the corresponding modules.

Work only in dedicated local Minikube profiles and disposable namespaces. Check the context and namespace before changing anything. Commit sanitized evidence only; keep credentials, kubeconfigs, private keys, snapshots and raw logs outside the repository. The ignore rules are a backstop, not a secret scanner.

See the [lesson redesign tracker](docs/lesson-redesign.md), [editorial and technical assessment](docs/lesson-validation.md) and [practical verification matrix](docs/practical-validation.md) for the baseline, current evidence and remaining gaps.

The guide is checked in as standalone HTML. To rebuild it with the installed `html-compose` skill:

```sh
python3 ~/.codex/skills/html-compose/scripts/build.py docs/guide.content.html index.html --title "Kubernetes on Minikube | Workspace guide" --require-objects --verify
```
