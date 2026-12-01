---
name: python-tutor
description: An adaptive open-source Python tutoring skill for Codex, featuring prerequisite-based progression, progressive hints, independent assessments, spaced repetition and personalized learning sessions.
version: "1.2.2"
last_updated: "2026-12-01"
compatible_agents:
  tested:
    - codex
  untested: []
categories:
  - education
  - development
job_roles:
  - student
  - teacher
  - developer
author: Titivalto
github: Titivalto
license: MIT
---

# Python Tutor

Python Tutor helps learners work through Python exercises in Codex. Teachers can prepare practice sessions, oral exams and separate learner and examiner materials. The project includes English and French setup guides and French teaching materials. [Source repository](https://github.com/Titivalto/python-tutor-skill)

## When to use it

Use it to practise a Python concept one question at a time, request a hint or prepare an independent assessment. A teacher or trusted host must attest to the independence of work used for automatic progression. [Assessment and export contracts](https://github.com/Titivalto/python-tutor-skill/blob/v1.2.2/docs/schemas.md)

## Trigger phrases

- `$python-tutor` Help me predict what a Python loop will print. Give me time to answer before offering a hint.
- `$python-tutor` Prépare un oral sur les boucles Python. Pose une question à la fois.

## Example

Ask for five minutes of practice with `range(2, 7, 2)`. Predict the values first. If you ask for a hint, the tutor can invite you to think about the step size. [English example](https://github.com/Titivalto/python-tutor-skill#quick-install) · [Exemple français](https://github.com/Titivalto/python-tutor-skill/blob/main/README.fr.md#installation-rapide)

## Installation and verification

Install the upstream release from the project directory, then open a fresh Codex conversation.

```sh
npx skills add Titivalto/python-tutor-skill@v1.2.2 --skill python-tutor -a codex -y
```

All 164 automated tests passed on Windows, Linux and macOS with Python 3.12. Codex is the tested agent. The public package, including its supporting materials and validator, is maintained by Titivalto under MIT. [CI results](https://github.com/Titivalto/python-tutor-skill/actions/runs/46606343092) · [Tagged release](https://github.com/Titivalto/python-tutor-skill/releases/tag/v1.2.2) · [Upstream MIT license](https://github.com/Titivalto/python-tutor-skill/blob/v1.2.2/LICENSE)
