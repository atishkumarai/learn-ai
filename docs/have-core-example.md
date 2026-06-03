---
title: HVE Core Capabilities and How to Use Them
description: Practical guide to using HVE Core with a settlement and confirmation system example
sidebar_position: 2
author: Microsoft
ms.date: 2026-06-03
ms.topic: overview
keywords:
  - hve core
  - github copilot
  - agents
  - prompts
  - instructions
  - skills
  - rpi workflow
  - settlement
estimated_reading_time: 10
---

## HVE Core in one view

HVE Core turns GitHub Copilot into a convention-driven engineering workflow that blends research, planning, implementation, and review with curated agents, prompts, instructions, and skills. You install a collection, choose an agent, and follow a structured flow that keeps work aligned with your repo standards.

This guide uses one domain example so you can see how each capability fits into a real workflow. You can map the same patterns to your own systems, whether you build APIs, data pipelines, or platform tooling.

## Example domain used throughout

Use a settlement and confirmation system for a trading platform as the running example. The system receives trades, matches confirmations between parties, generates settlement instructions, tracks settlement status, and reconciles breaks.

Assume the platform handles multiple asset classes, supports same-day and T+1 settlement, and integrates with a custodial network for confirmations.

## Settlement flow at a glance

```mermaid
flowchart LR
  T[Trade ingestion] --> C[Confirmations matched]
  C --> S[Settlement instruction created]
  S --> E[Settlement executed]
  E --> R[Reconciliation and breaks]
```

Use RPI to research each stage, plan the change, implement safely, and review reconciliation outcomes.

## Quick start for the example

1. Install the HVE Core extension or HVE Core All collection.
2. Open your settlement repo in VS Code and launch Copilot Chat.
3. Run the RPI flow with the prompts shown below:

```text
/task-research settlement confirmation pipeline
/clear
/task-plan settlement confirmation pipeline
/clear
/task-implement settlement confirmation pipeline
/clear
/task-review settlement confirmation pipeline
```

> [!TIP]
> Use the rpi-agent when you want a single-session workflow instead of separate phases.

## Capabilities with settlement and confirmation examples

### RPI workflow

RPI breaks complex work into Research, Plan, Implement, and Review, which keeps the agent grounded in evidence.

Example in the settlement system:

* Research existing trade ingest flows, confirmation schemas, and reconciliation jobs.
* Plan the change to add same-day settlement for a specific asset class.
* Implement the new settlement rules and status transitions.
* Review with tests and validation scripts for reconciliation accuracy.

Additional examples:

* Research how confirmations are deduplicated across custodians before changing matching logic.
* Plan a phased rollout for a new confirmation adapter to avoid breaking legacy brokers.
* Implement a new settlement calendar service for regional holidays.
* Review reconciliation reports for aging breaks after the change.
* Research the impact of partial fills on confirmation matching.
* Plan retries and backoff for confirmation acknowledgments during market spikes.
* Implement a fallback path for manual confirmation overrides.
* Research how netting batches affect downstream settlement risk reports.
* Plan how to backfill settlement status history for legacy trades.
* Implement configurable confirmation cutoffs by market region.
* Review settlement exception dashboards for new alert thresholds.
* Research a rollback plan for same-day settlement toggles.

### Agents

Agents are specialized personas that operate within a defined scope and output structured artifacts.

Example in the settlement system:

* Task Researcher maps current trade matching logic and identifies the confirmation mismatch conditions.
* Task Planner produces a checklist to add a confirmation timeout and break escalation path.
* Task Implementor adds the new state machine transitions and database migrations.
* Task Reviewer validates code changes against the plan and runs reconciliation tests.

Additional examples:

* Security Planner evaluates message signing on inbound confirmations.
* Adr Creation agent drafts a decision record for real-time settlement vs batch settlement.
* Arch Diagram Builder produces a sequence diagram for confirmation and settlement events.
* Task Researcher catalogs batch windows and latency constraints for settlement cutoffs.
* Task Planner defines rollback steps for a failed settlement rules deployment.
* Task Implementor adds a new confirmation normalization module.
* Task Reviewer validates reconciliation edge cases for partial settlements.
* Security Planner reviews custody API authentication flows.
* Prompt Builder drafts a custom settlement review prompt.
* Adr Creation agent documents the move to event-driven settlement processing.

### Prompts

Prompts trigger repeatable workflows and provide consistent input structure.

Example in the settlement system:

* `/task-research` with inputs like trade types, settlement windows, and confirmation sources.
* `/task-plan` to generate a phased plan with checks for message idempotency and audit logs.
* `/git-commit` to produce a commit message aligned with repository conventions.
* `/pull-request` to summarize the change set and verification steps.

Additional examples:

* `/task-review` to validate that settlement status codes match the plan.
* `/work-items` or backlog prompts to break a settlement enhancement into sprint tasks.
* `/doc-ops-update` to refresh settlement runbooks after the change.
* `/task-research` to compare netting strategies across asset classes.
* `/pull-request` to document reconciliation test evidence and rollout notes.
* `/task-plan` to stage rollout steps for a new custody adapter.
* `/task-implement` to apply a confirmation schema migration.
* `/task-review` to verify audit trail coverage for settlement updates.
* `/git-commit` to standardize change summaries for settlement fixes.
* `/pull-request` to collect verification steps for release approval.

### Instructions

Instructions are repository-aware rules that Copilot applies automatically to matching files.

Example in the settlement system:

* Apply Java or TypeScript standards in settlement service code to keep API and naming conventions consistent.
* Enforce test layout rules in reconciliation tests to keep scenario coverage readable.
* Require frontmatter and linting conventions for operational runbooks and docs.

Additional examples:

* Enforce data access patterns for confirmation persistence layers.
* Apply security guidelines for logging sensitive trade identifiers.
* Keep API error responses consistent across settlement endpoints.
* Require structured logging fields for trade IDs, broker IDs, and settlement date.
* Enforce pagination and filtering conventions on settlement query endpoints.
* Require correlation IDs on confirmation ingest requests.
* Enforce retry limits and timeout defaults for external custody calls.
* Enforce naming conventions for settlement status enums.
* Require doc templates for settlement runbooks and escalation paths.
* Enforce test data factories for confirmation scenarios.

### Skills

Skills bundle scripts and guidance that add capabilities beyond raw prompting.

Example in the settlement system:

* Use the memory skill to capture domain terms such as DVP, netting, and confirmation cutoffs.
* Use security planning skills to document threat models for confirmation message tampering.
* Use doc-ops skills to create and update operational runbooks for settlement breaks.

Additional examples:

* Use scripts to validate frontmatter for compliance procedures.
* Use security testing helpers to review dependency pinning in CI for settlement services.
* Use script helpers to validate ADR templates for settlement architecture changes.
* Use linting helpers to keep settlement docs aligned with style rules.
* Use a memory skill entry to capture custody API rate limits.
* Use security planning skills for settlement break threat scenarios.
* Use doc-ops skills to generate incident checklists for failed settlement batches.
* Use scripts to validate markdown schemas for operational playbooks.

### Collections

Collections package agents, prompts, instructions, and skills into role or workflow bundles.

Example in the settlement system:

* Choose HVE Core All to access security planning, project planning, and RPI agents for the full pipeline.
* Use HVE Installer to select only the collections needed by your trading systems team.

Additional examples:

* Install the security collection for threat modeling and risk documentation.
* Install project planning artifacts for ADRs, PRDs, and architecture diagrams.
* Install the data science collection when adding settlement forecasting or anomaly detection.
* Install the github collection to standardize issue and PR workflows.
* Install the coding-standards collection to align on settlement service conventions.
* Install the project-planning collection for lifecycle stage templates.
* Install the design-thinking collection for discovery workshops.
* Install the data-science collection for reconciliation trend analysis.

### Lifecycle and role guides

Lifecycle stages and role guides map the right tools to each phase of delivery.

Example in the settlement system:

* Discovery and product definition: use BRD and PRD builders to define settlement SLAs and confirmation rules.
* Implementation: use RPI agents to implement the matching and settlement engine.
* Review and delivery: use review agents and pull request prompts to ship safely.

Additional examples:

* Decomposition: use backlog tooling to split settlement enhancements into deliverable work items.
* Operations: use incident-response and doc-ops artifacts to standardize break handling.
* Delivery: use git-commit and pull-request prompts to standardize release notes.
* Setup: use installer skills to bring the collection into new repos.
* Discovery: use task-researcher to gather confirmation requirements.
* Product definition: use ADR and PRD prompts to align settlement scope.
* Sprint planning: use backlog managers to organize settlement epics.
* Review: use task-reviewer to validate against acceptance criteria.

### Validation and quality gates

HVE Core includes scripts and standards that help validate quality consistently.

Example in the settlement system:

* Validate markdown frontmatter for compliance docs and runbooks.
* Run linting and test scripts for settlement status calculations and reconciliation jobs.
* Use dependency pinning checks to keep CI workflows locked down.

Additional examples:

* Validate code formatting and static analysis rules for settlement services.
* Run smoke tests for confirmation ingestion pipelines before release.
* Run contract tests against custodial confirmation APIs.
* Validate database migrations for settlement status tables.
* Run load tests on confirmation ingestion during peak windows.
* Run reconciliation accuracy checks against golden datasets.
* Validate alerting rules for settlement break thresholds.
* Run integration tests across custody adapters and matching engines.

## Where to go next

* Start with the [Getting Started guide](../getting-started/README.md).
* Explore the [RPI workflow](../rpi/README.md) for complex changes.
* Use the [HVE Guide](README.md) to find lifecycle stages and role guides.
* Browse [Collections](../getting-started/collections.md) to select the right bundles.
