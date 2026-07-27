# Customer Onboarding Manager Agent Instructions

## Repository structure

- Treat this repository root as both the Git repository and GitHub Spec Kit root.
- Treat the repository root as the Salesforce DX project root; do not recreate a nested `salesforce-demo/` project.
- Preserve `.specify/`, `.agents/`, their templates, scripts, skills, manifests, and generated artifact conventions.
- Use the existing Spec Kit workflow for specification, planning, and task generation.
- Do not manually bypass, replace, delete, move, ignore, or overwrite Spec Kit-generated artifacts.

## Agent-driven development

- Perform all implementation changes through agent actions.
- Do not ask the user to manually edit source files, create Salesforce metadata, or deploy Salesforce metadata.
- Do not use destructive Git commands.
- Do not delete or overwrite unrelated Salesforce metadata.
- Do not create Customer Onboarding Manager application metadata during the environment-preparation phase.
- Stop for review after each project phase.

## Salesforce operations

- Use Salesforce CLI for deployment previews, deployments, retrievals, SOQL queries, Apex tests, permission-set assignment, and org verification.
- Never deploy before running a deployment preview.
- Do not use `--ignore-conflicts` unless the user explicitly approves it.
- Do not modify an existing Lightning Record Page or page layout before retrieving and reviewing it.
- Prefer project-specific Lightning pages, layouts, record types, flows, and metadata names.

## Secure implementation

- Enforce sharing in Apex.
- Enforce CRUD and field-level security.
- Sanitize errors exposed to users.
- Use governor-limit-safe logic.
- Do not place SOQL or DML in loops.
- Run relevant Apex tests after Apex changes.
- Run linting and applicable Jest tests after LWC changes.
- Run Salesforce Code Analyzer before completing implementation phases.

## Security and evidence

- Never expose or commit credentials, tokens, authentication URLs, `.sf/`, `.sfdx/`, `.env`, or other secrets.
- Show commands, diffs, deployment output, test results, and verification evidence after every phase.
