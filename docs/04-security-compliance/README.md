# Domain 4: Develop a Security and Compliance Plan (10–15%)

## Key Topics

1. [Shift-Left Security (DevSecOps)](#devsecops-shift-left-security)
2. [Azure Key Vault Integration](#azure-key-vault-integration)
3. [Managed Identities](#managed-identities)
4. [SAST and DAST](#sast-and-dast)
5. [Dependency Scanning](#dependency-scanning)
6. [Container Security](#container-security)
7. [Compliance and Governance](#compliance-and-governance)
8. [Pipeline Security](#pipeline-security)

---

## DevSecOps: Shift-Left Security

Security integrated into every stage of the SDLC:

```
Code → Build → Test → Deploy → Monitor
  ↑       ↑       ↑       ↑        ↑
SAST  Dependency DAST  IaC Scan  Runtime
      Scan                       Monitor
```

### Security Scanning Types
| Type | When | Tools |
|---|---|---|
| SAST (Static Analysis) | At commit/build | SonarQube, Checkmarx, Semgrep, GitHub CodeQL |
| DAST (Dynamic Analysis) | Post-deploy | OWASP ZAP, Burp Suite |
| SCA (Software Composition Analysis) | At build | Dependabot, Mend (WhiteSource), OWASP Dependency-Check |
| IaC Scanning | At build | Checkov, tfsec, ARM-TTK |
| Secret Scanning | At commit | GitHub Secret Scanning, Gitleaks |
| Container Scanning | At build | Microsoft Defender for Containers, Trivy, Snyk |

---

## Azure Key Vault Integration

### Why Key Vault?
- Store secrets, keys, and certificates centrally
- Rotate secrets without redeployment
- Audit access logs
- RBAC control

### Key Vault Access Policies vs RBAC
| | Access Policies (legacy) | RBAC (recommended) |
|---|---|---|
| Granularity | Per-vault | Per-secret/key/certificate |
| Azure AD groups | Limited | Full |
| Audit | Basic | Full with Azure Monitor |

### Link Variable Group to Key Vault
1. **Azure DevOps → Library → Variable Groups → Link secrets from Azure Key Vault**
2. Select Key Vault and secrets to expose as variables

```yaml
variables:
  - group: 'KeyVault-Secrets'   # Variable group linked to Key Vault
```

### Key Vault in Pipeline (direct)
```yaml
- task: AzureKeyVault@2
  inputs:
    azureSubscription: 'MyConnection'
    KeyVaultName: 'my-keyvault'
    SecretsFilter: 'DatabasePassword,ApiKey'
    RunAsPreJob: true           # Makes secrets available as variables
```

### Key Vault References in App Service
```bash
# Set app setting to reference Key Vault secret
az webapp config appsettings set \
  --resource-group MyRG \
  --name my-app \
  --settings "ConnectionString=@Microsoft.KeyVault(SecretUri=https://mykv.vault.azure.net/secrets/DbConnection/)"
```

---

## Managed Identities

Eliminates credential management — Azure handles identity lifecycle.

### Types
| | System-assigned | User-assigned |
|---|---|---|
| Lifecycle | Tied to resource | Independent |
| Sharing | One resource | Multiple resources |
| Use case | Single-resource scenarios | Shared identity |

### Assign Key Vault Access to Managed Identity
```bash
# System-assigned MI on App Service accessing Key Vault
az webapp identity assign \
  --resource-group MyRG \
  --name my-app

# Grant Key Vault access
az keyvault set-policy \
  --name my-keyvault \
  --object-id <principal-id> \
  --secret-permissions get list
```

### Workload Identity Federation (Azure Pipelines)
Replace service principal secrets with federated credentials:
```bash
# Create federated credential on app registration
az ad app federated-credential create \
  --id <app-object-id> \
  --parameters '{
    "name": "AzureDevOpsFederation",
    "issuer": "https://vstoken.dev.azure.com/<org-id>",
    "subject": "sc://<org>/<project>/<service-connection-name>",
    "audiences": ["api://AzureADTokenExchange"]
  }'
```

---

## SAST and DAST

### SonarQube/SonarCloud Integration
```yaml
- task: SonarQubePrepare@5
  inputs:
    SonarQube: 'SonarQubeConnection'
    scannerMode: 'MSBuild'
    projectKey: 'my-project'
    projectName: 'My Project'
    extraProperties: |
      sonar.coverage.exclusions=**/*Tests*/**

- task: DotNetCoreCLI@2
  inputs:
    command: build

- task: SonarQubeAnalyze@5

- task: SonarQubePublish@5
  inputs:
    pollingTimeoutSec: '300'
```

### GitHub CodeQL
```yaml
# .github/workflows/codeql.yml
name: CodeQL

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 6 * * 1'   # Weekly

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      security-events: write

    steps:
      - uses: actions/checkout@v4

      - name: Initialize CodeQL
        uses: github/codeql-action/init@v3
        with:
          languages: csharp, javascript

      - name: Autobuild
        uses: github/codeql-action/autobuild@v3

      - name: Perform CodeQL Analysis
        uses: github/codeql-action/analyze@v3
```

### OWASP ZAP (DAST)
```yaml
- script: |
    docker run -d -p 8080:8080 myapp:latest
    sleep 10  # Wait for startup
    docker run --rm owasp/zap2docker-stable zap-baseline.py \
      -t http://localhost:8080 \
      -r zap-report.html \
      -x zap-report.xml
  displayName: 'Run OWASP ZAP baseline scan'
```

---

## Dependency Scanning

### Dependabot (GitHub)
```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: nuget
    directory: /
    schedule:
      interval: weekly
    open-pull-requests-limit: 10

  - package-ecosystem: npm
    directory: /frontend
    schedule:
      interval: daily
    labels:
      - dependencies
      - security
```

### OWASP Dependency Check (Azure Pipelines)
```yaml
- task: dependency-check-build-task@6
  inputs:
    projectName: 'MyApp'
    scanPath: '$(Build.SourcesDirectory)'
    format: 'HTML,JUNIT'
    failOnCVSS: '7'     # Fail on HIGH severity
    suppressionPath: 'suppression.xml'
```

---

## Container Security

### Microsoft Defender for Containers
- Scans ACR images for vulnerabilities on push
- Runtime threat detection in AKS
- Enabled per subscription

### Scan with Trivy in Pipeline
```yaml
- script: |
    docker pull aquasec/trivy:latest
    docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
      aquasec/trivy:latest image \
      --exit-code 1 \
      --severity HIGH,CRITICAL \
      myacr.azurecr.io/myapp:$(Build.BuildId)
  displayName: 'Scan container image'
```

### Dockerfile Best Practices
```dockerfile
# Use specific, minimal base image
FROM mcr.microsoft.com/dotnet/aspnet:8.0-alpine AS base

# Run as non-root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Don't store secrets in image
# Use environment variables or volume mounts at runtime
```

### Pod Security (AKS)
```yaml
# k8s/deployment.yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
  containers:
    - name: myapp
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

---

## Compliance and Governance

### Azure Policy
- Enforce standards at scale
- **Deny**: Block non-compliant resources
- **Audit**: Log non-compliant resources
- **DeployIfNotExists**: Auto-remediate
- **Append**: Add required properties

```bash
# Assign a built-in policy
az policy assignment create \
  --name 'require-tag-env' \
  --scope /subscriptions/<subId>/resourceGroups/MyRG \
  --policy /providers/Microsoft.Authorization/policyDefinitions/<policyId> \
  --params '{"tagName": {"value": "Environment"}}'
```

### RBAC Best Practices
- Assign roles at the narrowest scope
- Use **Contributor** for deployments, not **Owner**
- Use **groups**, not individual users
- Review access with **Access Reviews** (Azure AD)

### Compliance Reports
- **Microsoft Defender for Cloud**: Regulatory compliance dashboard
- **Azure Policy compliance state**: Per-subscription view
- Standards: PCI DSS, ISO 27001, SOC 2, CIS, NIST

### Software Composition Analysis (SCA) Workflow
```
Developer pushes code
  → SCA scan runs in CI
    → License check (MIT ok, GPL may not be)
    → Vulnerability check (CVE database)
      → If severity >= threshold: fail build
      → Report generated
```

---

## Pipeline Security

### Protecting Secrets
- Never echo secrets: `set -x` will expose them in bash — avoid with sensitive commands
- Use `issecret=true` in `##vso[task.setvariable]`
- Limit variable group permissions to specific pipelines

### YAML Pipeline Security
```yaml
# Limit which repos can use this pipeline
resources:
  repositories:
    - repository: templates
      type: git
      name: MyProject/SharedTemplates
      ref: refs/heads/main

# Require template usage (compliance enforcement)
extends:
  template: secure-pipeline-base.yml@templates
```

### Required Reviewers for Pipeline Changes
- **Azure DevOps → Project Settings → Repositories → Branch Policies**
- Add **Required Reviewers** for changes to `azure-pipelines.yml`

### Audit Logs
- **Azure DevOps**: Organization Settings → Audit
- Events: pipeline runs, permission changes, service connection usage
- Export to Azure Monitor, Splunk, or Event Hub

---

## Exam Tips for Security & Compliance

- **Key Vault linked variable groups** expose secrets as pipeline variables without hardcoding
- **Workload identity federation** replaces service principal secrets — no credential rotation needed
- **SAST** scans code statically (at build); **DAST** scans running application (post-deploy)
- **Dependabot** automates dependency update PRs in GitHub
- **Microsoft Defender for Containers** scans ACR images and monitors AKS runtime
- **Azure Policy** with `Deny` effect prevents non-compliant resource creation
- **Managed identities** are preferred over service principals for Azure-to-Azure auth
- **Branch policies** requiring reviewers for pipeline YAML changes prevent supply chain attacks
- **Container images** should run as non-root with read-only filesystem
- Know the difference between **access policies** (legacy) and **RBAC** (recommended) for Key Vault
