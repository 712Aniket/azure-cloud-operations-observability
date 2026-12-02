# Project 2 Historical Operations Runbooks

> **Decommission notice — December 2, 2026:** Project 2 Azure monitoring resources and its Terraform backend were intentionally removed. These runbooks document the historical deployment and are retained for reference only. They are not instructions for operating currently deployed Project 2 resources. Do not execute deployment, workbook creation, Terraform or alert-testing procedures unless a new deployment is explicitly approved and reviewed.

| Historical task | Runbook | Use now |
|---|---|---|
| HTTP 5xx failure investigation | [API failure investigation](api-failure.md) | Historical learning/reference |
| API availability and recovery | [API availability](api-availability.md) | Historical learning/reference |
| Application Insights/KQL troubleshooting | [Application Insights](application-insights.md) | Historical learning/reference; resource deleted |
| Cost Management and 429 throttling | [Cost management](cost-management.md) | Historical reference; Project 2 cache was deleted |
| Terraform deployment and remote-state recovery | [Terraform deployment](terraform-deployment.md) | Retired; backend deleted; do not execute |
| Networking scope decision | [Networking scope](networking-scope.md) | Historical architecture decision |

## Current safety boundaries

- Project 1 continues to use `rg-portfolio` for the live portfolio resources. Do not delete or recreate those resources as a Project 2 action.
- Project 2 has no remaining dedicated Azure monitoring resources or Terraform backend.
- The `portfolio-monthly-budget` is scoped to `rg-portfolio`, not a Project 2-only budget. It sends notifications and does not cap spending.
- Do not restore the archived Terraform workflows or run archived Terraform configuration against the old backend name.
- Never publish Function keys, credentials, `.env`, Terraform state or saved plans.
