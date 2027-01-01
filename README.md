Agent Skills
---

My personalized collection of (OpenCode) agent skills for creating, configuring, and updating a range of infrastructure, systems, and applications.

## Skills

This repository contains the following agent skills:

* [argocd-gitops](skills/argocd-gitops) - ArgoCD GitOps deployments
* [dashy](skills/dashy) — Configure and maintain the Dashy self-hosted dashboard: YAML config (pages, sections, items, widgets, icons, status checks) and Kubernetes deployment with Kustomize
* [external-secrets](skills/external-secrets) - Sync Kubernetes Secrets from external secret providers (Vault, AWS, GCP, Azure, Bitwarden)
* [kubernetes-specialist](skills/kubernetes-specialist) - Kubernetes fundamentals
* [kustomize](skills/kustomize) - Customize Kubernetes resource manifests without templating using Kustomize


## Installing Skills

### Installing selected Skills

```shell
npx skills add https://github.com/ben-kemister/agent-skills.git --skill <SKILL_NAME> --agent opencode

# For example to install the 'argocd-gitops' skill use
npx skills add https://github.com/ben-kemister/agent-skills.git --skill argocd-gitops --agent opencode
```

> Use the `--global` flag to install the skill globally (i.e. available across the entire system)

### Install **ALL** Skills in the repository

```shell
npx skills add https://github.com/ben-kemister/agent-skills.git --global --agent opencode
```

## Updating Skills

```shell
# Update all skills in the project
npx skills update -p

# Update all global skills
npx skills update -g
```

## Removing a Skill

```shell
# Interactive remove
npx skills remove
```

```shell
skills rm --global <NAME_OF_SKILL>
```

## Original Sources

Some of the skills were originally sourced from other repositories but have since been customized to suit my needs.

* [kubernetes-specialist](https://github.com/Jeffallan/claude-skills)
* [kustomize](https://github.com/bagelhole/devops-security-agent-skills)
* [external-secrets](https://github.com/Kubexa-Technologies/k8s-agent-skills/tree/main)