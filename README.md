# Technical Infrastructure & Automation Portfolio

<p align="center">
  <img src="docs/screenshots/lau-ar-preview.png" alt="Sanitized preview of the public portfolio lau.ar" width="900">
</p>

<p align="center">
  <strong>Small, verifiable examples of Linux, Docker, backups, monitoring and workflow automation.</strong>
</p>

<p align="center">
  <a href="https://lau.ar">Live portfolio</a> ·
  <a href="https://lau.ar/case-files/">Case files</a> ·
  <a href="https://github.com/LautaroFMartinez">GitHub profile</a>
</p>

> Sanitized demonstrations and laboratory work. These examples are not presented as client testimonials, employer credentials or production access.

## What this demonstrates

- Diagnosing infrastructure from evidence instead of guesswork.
- Deploying Docker services with safer defaults.
- Verifying that backups can actually be decrypted and listed.
- Monitoring containers, disk health and service availability.
- Building small n8n/API workflows with validation and human review.
- Turning an operational problem into a bounded, measurable delivery.
- Making the workflow observable and recoverable.

## How a first stage works

A small engagement starts with a bounded, evidence-backed deliverable rather than an open-ended migration:

1. **Discover:** inventory the relevant services, interfaces, failure modes and recovery constraints.
2. **Prioritize:** turn the findings into a short backlog with impact, risk, dependencies and an explicit out-of-scope list.
3. **Implement safely:** apply the smallest useful change with a backup, rollback note, health check and observable result.
4. **Hand off:** leave reproducible commands, validation evidence and the next decision point.

Typical first-stage outputs are a Linux/Docker audit, a backup verification runbook, a monitoring health check or a synthetic webhook/API reliability proof. The repository contains a runnable example or validation path for each of those areas; it does not claim access to a client's production systems.

## Choose a useful starting point

The smallest useful entry point depends on the immediate risk:

- **Unclear exposure or service health:** start with the [Linux/Docker audit](cases/linux-docker-audit/README.md).
- **Uncertain recoverability:** start with the [backup verification runbook](cases/backup-verification/README.md).
- **Repeated manual API or webhook work:** start with the [n8n/API proof](cases/n8n-api-automation/README.md) or the [webhook reliability lab](cases/ecommerce-webhook-lab/README.md).

Each path is intentionally bounded: establish evidence first, define what is out of scope, then leave a reproducible validation step rather than an opaque handoff.

## Visual overview

### Automation and operations architecture

![Sanitized automation architecture](docs/automation-architecture.svg)

A request enters a workflow, is validated, calls an API, persists an outcome and sends an observable notification. Human review protects uncertain or irreversible actions.

### From opportunity to verified delivery

![Technical service delivery architecture](docs/portfolio-operations-flow.svg)

This is the commercial/technical loop behind the case studies: scope a small first stage, implement safely, verify with evidence and leave a useful handoff.

## Portfolio preview

The live portfolio contains the longer-form case files and experience context. The local assets below are intentionally sanitized so the repository remains useful without exposing private systems, credentials, internal identifiers or customer information.

- [Open the live portfolio](https://lau.ar)
- [Browse the live case files](https://lau.ar/case-files/)
- [Explore the sanitized interactive portfolio prototype](v2/index.html)
- [Read the public production operations summary](cases/production-operations/README.md)
- [Read the payment provider onboarding guide](docs/payment-provider-onboarding.md)
- [Choose a case by evidence and runnable proof](docs/evidence-index.md)

## Cases

- [Linux and Docker audit](cases/linux-docker-audit/README.md)
- [Backup verification](cases/backup-verification/README.md)
- [Monitoring and alerting](cases/monitoring-stack/README.md)
- [n8n and API automation](cases/n8n-api-automation/README.md)
- [E-commerce webhook reliability lab](cases/ecommerce-webhook-lab/README.md)
- [Production operations case studies](cases/production-operations/README.md)

## Evidence and verification

The examples are designed to be inspectable and runnable where practical:

- [Linux audit helper](cases/linux-docker-audit/audit.sh)
- [Backup verification script](cases/backup-verification/verify_archive.py)
- [Monitoring health check](cases/monitoring-stack/healthcheck.py)
- [Synthetic n8n/API payload](cases/n8n-api-automation/mock_payload.json)
- [Payment provider onboarding guide](docs/payment-provider-onboarding.md)
- [Portfolio checks workflow](.github/workflows/portfolio-checks.yml)

The GitHub Actions check compiles the Python examples, validates JSON, checks shell syntax and rejects common secret-file patterns.

### Run the public checks locally

From the repository root, the complete credential-free validation can be reproduced with one command:

```bash
bash scripts/check_portfolio.sh
```

The helper compiles tracked Python files, runs the case tests and fixture checks, exercises backup verification and the read-only Linux/Docker audit, validates links/assets/shell syntax, checks the Compose configuration and rejects common secret-file patterns. It does not start the lab or contact an external provider. Individual checks remain visible in the workflow at [.github/workflows/portfolio-checks.yml](.github/workflows/portfolio-checks.yml).

### A quick technical review path

For a fast, evidence-based review:

1. Choose the case that matches the operational risk and read its scope and boundaries.
2. Run `bash scripts/check_portfolio.sh` to exercise the repository-wide credential-free checks.
3. Inspect the case command or fixture and compare its stated success/failure result with the implementation.

This path separates what can be reproduced from the repository from what would require authorized access to a real environment.

## Delivery principles

- Scope a small first stage.
- Back up state before risky changes.
- Keep secrets out of repositories.
- Add logs, health checks and rollback notes.
- Verify the result with reproducible evidence.
- Document unknowns instead of filling gaps with assumptions.
- Keep personal/lab work clearly separated from client or employer claims.

## Repository scope

This repository is the public, sanitized proof layer. The production portfolio at `lau.ar` is maintained in a separate private repository and is deployed independently. A case appearing here does not imply that private infrastructure or customer data is available in this repository.
