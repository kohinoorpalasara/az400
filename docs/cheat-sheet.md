# AZ-400 Key Services Cheat Sheet

## Azure DevOps Services

| Service | Purpose | Key Feature |
|---|---|---|
| **Azure Boards** | Work item tracking | AB#id links to commits |
| **Azure Repos** | Git/TFVC hosting | Branch policies, PR workflows |
| **Azure Pipelines** | CI/CD automation | YAML pipelines, environments |
| **Azure Artifacts** | Package management | NuGet, npm, Maven, Universal |
| **Azure Test Plans** | Manual/automated testing | Test cases, exploratory testing |

## Pipeline Tasks Quick Reference

| Task | Purpose |
|---|---|
| `DotNetCoreCLI@2` | Build, test, publish .NET apps |
| `Maven@3` / `Gradle@3` | Java builds |
| `NodeTool@0` | Install Node.js |
| `Npm@1` | npm commands |
| `Docker@2` | Build/push Docker images |
| `AzureWebApp@1` | Deploy to App Service |
| `AzureWebAppContainer@1` | Deploy container to App Service |
| `KubernetesManifest@1` | Deploy to AKS |
| `HelmDeploy@0` | Helm chart deployment |
| `AzureResourceManagerTemplateDeployment@3` | ARM/Bicep deployment |
| `TerraformTaskV4@4` | Terraform operations |
| `AzureKeyVault@2` | Fetch Key Vault secrets |
| `PublishPipelineArtifact@1` | Publish artifact |
| `DownloadPipelineArtifact@2` | Download artifact |
| `SonarQubePrepare@5` | SonarQube analysis |
| `AzureCLI@2` | Run Azure CLI commands |
| `PowerShell@2` | Run PowerShell scripts |

## Branching Strategies

| Strategy | Best For | Release Model |
|---|---|---|
| Trunk-based | CD, experienced teams | Continuous |
| GitHub Flow | Most teams, CI-focused | Continuous |
| GitFlow | Versioned software | Scheduled |
| Release Flow | Large scale, rings | Continuous with rings |

## Deployment Strategies

| Strategy | How It Works | Rollback | Infrastructure |
|---|---|---|---|
| Recreate | Stop old, start new | Redeploy old | Same |
| Rolling | Replace instances gradually | Deploy previous version | Same |
| Blue-Green | Switch traffic between two envs | Instant (swap back) | Double |
| Canary | Route % to new version | Reroute traffic | Extra instances |
| A/B | Route by user segment | Reroute traffic | Extra instances |

## DORA Metrics — Elite Benchmarks

| Metric | Elite Benchmark |
|---|---|
| Deployment Frequency | Multiple deploys per day |
| Lead Time for Changes | Less than 1 hour |
| Change Failure Rate | 0–15% |
| Time to Restore Service | Less than 1 hour |

## KQL Quick Reference

```kql
// Count by field
requests | summarize count() by resultCode

// Average over time
requests | summarize avg(duration) by bin(timestamp, 1h) | render timechart

// Top N
exceptions | summarize count() by type | top 10 by count_

// Join
requests | join kind=inner (dependencies) on operation_Id

// Filter time range
requests | where timestamp > ago(24h)

// String contains
traces | where message contains "error"

// Distinct values
requests | summarize dcount(client_IP)
```

## Key Vault Access Models

| Model | Scope | Recommended |
|---|---|---|
| Access Policies | Per-vault | No (legacy) |
| Azure RBAC | Per-secret/key/certificate | Yes |

## Security Scanning Types

| Type | Stage | Tool Examples |
|---|---|---|
| SAST | Build | SonarQube, CodeQL, Semgrep |
| DAST | Post-deploy | OWASP ZAP, Burp Suite |
| SCA | Build | Dependabot, OWASP Dependency Check |
| IaC Scan | Build | Checkov, tfsec |
| Secret Scan | Commit | GitHub Secret Scanning, Gitleaks |
| Container Scan | Build | Trivy, Defender for Containers |

## Azure Monitor Tables (Application Insights)

| Table | Contains |
|---|---|
| `requests` | HTTP request telemetry |
| `dependencies` | Outgoing calls (DB, HTTP, etc.) |
| `exceptions` | Exception telemetry |
| `traces` | Log/trace messages |
| `customEvents` | TrackEvent() calls |
| `customMetrics` | TrackMetric() calls |
| `pageViews` | Browser page views |
| `availabilityResults` | Availability test results |
| `performanceCounters` | System performance counters |

## IaC Comparison

| Tool | Language | State | Provider |
|---|---|---|---|
| ARM Templates | JSON | None (Azure manages) | Azure only |
| Bicep | Bicep DSL | None (Azure manages) | Azure only |
| Terraform | HCL | State file (remote) | Multi-cloud |
| Pulumi | TypeScript/Python/etc. | State file | Multi-cloud |

## Azure App Service Deployment Slots

| Slot | Purpose |
|---|---|
| Production | Live traffic |
| Staging | Pre-production validation |
| Preview | Feature preview |

**Swap command**: `AzureAppServiceManage@0` with `Action: Swap Slots`

## Agent Types

| Type | Managed By | Use Case |
|---|---|---|
| Microsoft-hosted | Microsoft | General use, no persistent state |
| Self-hosted | You | On-prem access, custom software, caching |
| Scale Set (VMSS) | You + Azure | Auto-scaling self-hosted |

## Service Connection Types

| Type | Use Case |
|---|---|
| Azure Resource Manager | Deploy Azure resources |
| Docker Registry | Push/pull container images |
| Kubernetes | Deploy to K8s clusters |
| GitHub | Access GitHub repos |
| Generic | Custom REST endpoints |

## Environment Checks

| Check | Purpose |
|---|---|
| Manual approval | Human gate before deployment |
| Branch control | Restrict which branches can deploy |
| Required template | Enforce pipeline compliance |
| Invoke Azure Function | Custom validation |
| Query Azure Monitor | Check for active alerts |
| Business hours | Restrict deployment times |

## Variable Syntax

| Syntax | Type | Example |
|---|---|---|
| `$(varName)` | Runtime | `$(Build.BuildId)` |
| `${{ variables.varName }}` | Compile-time | `${{ variables.env }}` |
| `$[variables.varName]` | Runtime expression | `$[counter(variables.rev, 0)]` |
| `##vso[task.setvariable]` | Set at runtime | `echo "##vso[task.setvariable variable=x]value"` |
