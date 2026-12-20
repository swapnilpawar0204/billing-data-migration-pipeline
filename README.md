1. Billing Data Migration Pipeline

Suggested repo name: billing-data-migration-pipeline
Description (GitHub "About"): Containerised FastAPI + MySQL pipeline for billing data ingestion, validation, reconciliation and rollback, with idempotent processing and CI (93 passing tests).
Topics: python fastapi mysql sqlalchemy docker docker-compose github-actions ci-cd pytest data-pipeline rest-api devops

markdown
# Billing Data Migration Pipeline

![CI](https://github.com/swapnilpawar0204/billing-data-migration-pipeline/actions/workflows/TODO-workflow-file.yml/badge.svg)
![Python](https://img.shields.io/badge/python-3.x-blue)
![Tests](https://img.shields.io/badge/tests-93%20passing-brightgreen)

A containerised REST API that ingests, validates, transforms and migrates structured billing data into MySQL, built to be safe to re-run.

## Why this project
Billing migrations fail when records are duplicated, partially loaded or impossible to audit. This pipeline focuses on **reliability**: idempotent processing, reconciliation, rollback and health checks.

## Features
- REST API (FastAPI) for billing data ingestion, validation, transformation and migration
- **Idempotency:** duplicate detection using external transaction identifiers
- **Reconciliation** to verify migrated data against the source
- **Rollback handling** for failed migrations
- **Health-check endpoint** for monitoring
- Containerised with Docker and Docker Compose
- **CI:** GitHub Actions runs the test suite on every push
- **93 automated tests** with Pytest

## Architecture
```mermaid
flowchart LR
    A[Client / Source data] --> B[FastAPI service]
    B --> C[Validation]
    C --> D{Duplicate?\nexternal transaction ID}
    D -- yes --> E[Skip / report]
    D -- no --> F[Transform]
    F --> G[(MySQL via SQLAlchemy)]
    G --> H[Reconciliation]
    H -- mismatch --> I[Rollback]
    B --> J[/health]
```
<!-- TODO: adjust the diagram to match your real flow -->

## Tech stack
Python · FastAPI · SQLAlchemy · MySQL · Docker · Docker Compose · Pytest · GitHub Actions

## Quick start
```bash
git clone https://github.com/swapnilpawar0204/billing-data-migration-pipeline.git
cd billing-data-migration-pipeline
cp .env.example .env        # TODO: make sure .env.example exists, never commit real secrets
docker compose up --build
```
API docs: http://localhost:8000/docs  <!-- TODO: confirm port -->
Health check: http://localhost:8000/health  <!-- TODO: confirm path -->

## Running tests
```bash
pytest -q
```
<!-- TODO: add a screenshot of the passing test run and of the Swagger UI -->

## What I learned
- Designing idempotent operations with external identifiers
- Making migrations auditable with reconciliation and rollback
- Wiring tests into CI so every push is verified

## Roadmap
- [ ] Deploy to AWS (ECS + RDS) or Azure
- [ ] Add structured logging and basic metrics
- [ ] Add a Terraform module for the infrastructure
