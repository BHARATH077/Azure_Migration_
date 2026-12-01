# Azure Infrastructure Migration Lab

<escape></escape>

![Azure](https://img.shields.io/badge/Platform-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Infrastructure-Terraform-7B42BC?logo=terraform)
![Azure DevOps](https://img.shields.io/badge/Automation-Azure%20DevOps-0078D4?logo=azuredevops)
![PowerShell](https://img.shields.io/badge/Scripting-PowerShell-5391FE?logo=powershell)

**A hands-on portfolio project for planning and implementing a repeatable migration of on-premises workloads to Azure.**

> This repository is an independently developed learning and portfolio lab. Its scenarios, documentation, configurations and scripts are illustrative—not deliverables from an actual client engagement. Adapt the scope and claims to work you have personally completed and tested.

---

## Project goals

This lab explores how a cloud engineering team could prepare, migrate, secure and support workloads hosted in Azure. It is organized around practical work products and checkpoints rather than a single deployment script.

- Build an Azure foundation with repeatable Terraform configurations.
- Inventory example workloads and organize them into migration groups.
- Automate common deployment and validation tasks.
- Introduce security, governance, monitoring and cost controls.
- Practice migration cutover planning and recovery procedures.

## Scenario

A fictional organization is moving a selection of internal applications and supporting servers from a traditional datacenter to Azure. The lab uses sample inventory and environment configurations to demonstrate a staged approach. No real company infrastructure, customer information or production credentials are included.

## Workstreams

### 1. Inventory and migration planning
- Create an inventory template for server, application, dependency and ownership data.
- Identify migration candidates and document assumptions and blockers.
- Group sample workloads into migration batches.
- Record readiness checks and acceptance criteria.

### 2. Azure foundation
- Organize subscriptions and resource groups for separation of duties.
- Plan hub-and-spoke connectivity and address allocation.
- Configure identity, role assignments and managed identities.
- Store Terraform state remotely and protect it against accidental changes.

### 3. Infrastructure automation
- Create reusable Terraform building blocks.
- Separate environment settings from shared configuration.
- Run formatting, validation and static checks in CI.
- Require review and approval before changes to production-like environments.

### 4. Migration execution
- Document migration runbooks and sequencing.
- Define pre-cutover checks, stakeholder communications and change windows.
- Validate connectivity, service health and application behavior after cutover.
- Record rollback conditions and recovery steps.

### 5. Security and governance
- Apply baseline Azure Policy controls.
- Use Key Vault for secrets and managed identities where appropriate.
- Enable diagnostic logging and security monitoring.
- Review tagging, access and budget alerts.

### 6. Operations and handover
- Define service-health checks and alert thresholds.
- Create operational runbooks for common incidents.
- Plan recovery exercises and post-migration reviews.
- Document support ownership and handover requirements.

## Repository layout

```text
.
├── docs/
│   ├── architecture/
│   ├── planning/
│   ├── runbooks/
│   └── decisions/
├── scripts/
│   ├── powershell/
│   └── python/
├── terraform/
│   ├── modules/
│   └── environments/
│       ├── dev/
│       ├── test/
│       └── prod/
├── pipelines/
│   └── templates/
├── tests/
│   ├── validation/
│   └── smoke/
└── README.md
```

*The structure above is a proposed organization; directories and scripts should be added as they are implemented.*

## Tooling

| Area | Tools / concepts |
|---|---|
| Cloud | Microsoft Azure |
| Infrastructure as code | Terraform |
| Automation | PowerShell, Python, Bash |
| CI/CD | Azure DevOps Pipelines or GitHub Actions |
| Migration planning | Azure Migrate, dependency and readiness assessment |
| Recovery | Azure Site Recovery concepts and test plans |
| Security | Azure Policy, Key Vault, Defender for Cloud |
| Observability | Azure Monitor, Log Analytics, KQL |
| Validation | Terraform validation, static analysis, scripted smoke tests |

## Getting started

### Prerequisites
- An Azure subscription and appropriate permissions
- Azure CLI
- Terraform
- PowerShell 7 or Python, as required by the scripts
- Git

### Clone the repository
```bash
git clone <your-repository-url>
cd <repository-directory>
```

### Authenticate to Azure
```bash
az login
az account show
```

### Initialize Terraform
Run this only from an environment directory containing Terraform configuration:

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Review the plan carefully before applying. Do not run `terraform apply` against a real subscription until you understand the resources, permissions, costs and teardown steps.

## Project deliverables

As the lab evolves, add and maintain:

- Architecture diagram and decision records
- Example workload inventory and migration grouping
- Terraform modules and environment configuration
- Pipeline validation and approval workflow
- Cutover, rollback and post-migration checklists
- Monitoring, security and cost-management documentation
- Test evidence and lessons learned

## Disclaimer

This is a portfolio and practice environment. It is not an official Microsoft solution or a production-ready migration framework. Azure service features and recommendations can change; verify implementation details against Microsoft's current documentation. Do not commit secrets, personal data, proprietary files or customer information.

## Attribution and licensing

This README and the project layout are written for this personal lab. If you reuse code, documentation, diagrams or other material from third-party repositories, retain the applicable copyright notices and comply with the original license. Concepts and product names are referenced for descriptive purposes; Microsoft trademarks remain the property of Microsoft.
