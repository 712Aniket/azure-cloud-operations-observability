# Azure Cloud Operations & Observability Platform

**Project status — 2 December 2026: implementation completed historically; Azure infrastructure intentionally decommissioned.**

This repository preserves the engineering work, source, KQL, workbook definition, test evidence, operational decisions and runbooks for a portfolio observability platform built with Azure Monitor, Application Insights, Log Analytics, Terraform, GitHub Actions and Azure Boards. It is a historical portfolio project, not a currently deployed Azure environment.

> **Decommission notice:** On December 2, 2026, the Project 2 monitoring resources, workbooks, alerts, web test, Application Insights/Log Analytics components, cost-cache data and Terraform state storage were removed after local backups were created. The Project 1 Function App was retained for the live portfolio, but Project 2 analytics/cost-cache routes and its timer trigger are no longer deployed. No Project 2 Azure monitoring resources are currently running.
>
> **Do not redeploy from this repository as-is.** The previous Terraform backend was deleted, its state account no longer exists, and both Terraform GitHub Actions workflows have been disabled and archived. The historical Terraform files are retained as non-executable `.disabled` files under `docs/archive/decommissioned-2026-12-02/`.

## Project objectives and delivered scope

The project was built to demonstrate:

- HTTP 5xx failure monitoring and API availability checks.
- Application Insights request, dependency, exception and performance investigation.
- Log Analytics and KQL-based operational queries.
- Azure Monitor alerts, Action Group notification and synthetic web tests.
- An Azure Monitor Workbook combining telemetry, portfolio analytics, Cost Management and Resource Graph data.
- Terraform-managed monitoring infrastructure and remote state.
- GitHub Actions validation and manually approved deployment using Microsoft Entra ID OIDC.
- Azure Boards backlog planning, implementation tracking and operational runbooks.

These capabilities were implemented and validated while the Azure environment existed. The resource inventory and test results below are historical evidence, not a statement of current availability.

## Historical architecture

```mermaid
flowchart TD
    A[Portfolio API / Function App] --> B[Application Insights]
    B --> C[Log Analytics and KQL]
    C --> D[Azure Monitor Alerts and Workbook]
    D --> E[Email Action Group]
    W[Workbook] --> F[Azure Cost Management]
    W --> G[Azure Resource Graph]
    W --> H[Historical portfolio analytics endpoint]
    R[GitHub] --> CI[GitHub Actions]
    CI --> OIDC[Microsoft Entra ID OIDC]
    OIDC --> TF[Terraform]
    TF --> STATE[Former Azure Storage remote state]
```

The diagram represents the former deployment. The associated Azure services and endpoints were decommissioned; do not infer that the architecture is currently running.

## Historical Azure resources

The following Project 2 resources were previously deployed in `rg-portfolio`, Central India, and were removed during the December 2, 2026 cleanup:

| Resource | Historical name | Current status |
|---|---|---|
| Application Insights | `aniket-portfolio-api` | Deleted |
| Action Group | `ag-portfolio-failures` | Deleted |
| Scheduled Query Alert | `alert-portfolio-api-failures` | Deleted |
| Availability Web Test | `portfolio-api-health-check-aniket-portfolio-api` | Deleted |
| Availability Metric Alert | `portfolio-api-health-check-aniket-portfolio-api` | Deleted |
| Azure Monitor Workbooks | Primary and retired workbook definitions | Deleted from Azure; JSON retained in repository |
| Log Analytics workspace | `DefaultWorkspace-...-CID` | Deleted after export/backup |
| Terraform state account | `aniketterraformstate26` | Deleted after local backup |
| Project 2 cost cache | `project2-cost-cache` | Container deleted after backup |
| Project 2 state blob | `project2.tfstate` | Blob deleted after backup |

The Project 1 resource group remains for the live portfolio. The ₹300 monthly Resource Group budget is retained as a shared notification mechanism; it is not a Project 2-only budget or a spending cap.

## Workbook and analytics artifacts

The historical 25-component Azure Monitor Workbook combined:

- Application Insights/KQL telemetry queries.
- Portfolio visitor, resume/certificate and engagement aggregates from the former Project 1 Function App extension.
- Azure Cost Management ARM queries grouped by date, resource and service.
- Azure Resource Graph inventory, security and RBAC queries.

The canonical workbook JSON and KQL query files remain under `docs/workbook/`. The workbook definitions are preserved as project evidence only. The former workbook resources were deleted, and the old Project 2 Function App endpoints (`/api/portfolio-analytics`, `/api/cost-analytics`, `/api/cost-cache-refresh`) and `daily_cost_cache_refresh` timer are not deployed. Do not describe these endpoints as live.

The former workbook deployment script is preserved as `docs/archive/decommissioned-2026-12-02/scripts/deploy_workbook.py.disabled`. It is historical source, not an active deployment entry point. Do not restore or execute it without a newly reviewed deployment decision and explicit approval.

## Terraform and GitHub Actions status

The former Terraform backend used the storage account `aniketterraformstate26`, container `project2-tfstate`, and key `project2.tfstate`. That storage account was deleted on December 2, 2026 after local backups were verified. No active remote backend exists for Project 2.

The former Terraform `.tf` files and both GitHub Actions workflows are preserved under:

- `docs/archive/decommissioned-2026-12-02/terraform/`
- `docs/archive/decommissioned-2026-12-02/workflows/`

Files use a `.disabled` suffix and are not executable Terraform configuration or active GitHub workflows. The active `terraform/` directory contains only a warning README. The old workflow definitions must not be restored to `.github/workflows/` without a new backend, reviewed configuration, state-ownership plan and explicit deployment approval.

No Terraform state, plan file, credential, Function key or `.env` file should be committed. Local state backups remain protected outside the published repository.

## Validation performed while deployed

The following results were recorded before decommissioning:

| Validation | Historical result |
|---|---|
| API health endpoint | HTTP 200 |
| Controlled HTTP 500 failure | Triggered failure detection |
| Application Insights failure detection | Verified |
| Azure Monitor alert and email notification | Verified with controlled failure |
| Temporary failure endpoint removal | Completed |
| Terraform plan after state migration | No changes |
| Separate Apply OIDC identity | Successful; approved no-op plan, 0 added / 0 changed / 0 destroyed |
| Cosmos DB local/key authentication | Disabled during security hardening |
| Function App HTTPS-only | Enabled |
| Protected cost-cache routes | Anonymous requests returned HTTP 401 while those routes were deployed |

The latest Terraform CI attempt before decommissioning failed at `terraform fmt -check`; it did not reach Terraform initialization, validation or planning. Earlier successful CI/Apply runs are historical and do not validate the current archived files.

## Azure Boards and project tracking

The backlog used an Epics → Features → User Stories → Tasks hierarchy. The repository retains backlog templates and helper scripts. Any untracked local scripts or work-item review exports should be reviewed individually before being added to Git; do not bulk-add generated CSV/JSON output or local `.env` files.

## Repository map

- `docs/workbook/` — historical serialized workbook definition and KQL queries.
- `docs/screenshots/` — sanitized deployment and testing evidence.
- `docs/runbooks/` — historical operational procedures, retained for project learning.
- `docs/archive/decommissioned-2026-12-02/` — disabled Terraform, GitHub workflow, workbook deployment and Azure Boards reconciliation source.
- `scripts/` — workbook and cost-cache helper source; the former workbook deployer is archived; cache-reading scripts no longer have a live Project 2 cache to read.
- `work_items/` — Azure Boards backlog templates and helpers.

## Current status and limitations

**Project implementation:** completed historically.

**Project 2 Azure deployment:** intentionally decommissioned on December 2, 2026.

**Project 2 live monitoring:** none.

**Terraform backend and deployment workflows:** retired and archived.

**Cost verification:** post-decommission billing may lag; review Azure Cost Management after the billing data refreshes before asserting final realized savings.

This project remains a valid portfolio demonstration of Azure observability, KQL, monitoring, cost analysis, Terraform, OIDC and operational practices. Its value is the engineering implementation and evidence, not a currently running Azure deployment.

## Author

Aniket Pawar

GitHub: https://github.com/712Aniket

Portfolio: https://aniketpawar.is-a.dev
