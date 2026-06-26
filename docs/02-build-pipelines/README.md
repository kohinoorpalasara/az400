# Domain 3: Design and Implement Build Pipelines (CI) (40–45%)

> This is the highest-weighted domain. Focus heavily on Azure Pipelines YAML syntax, agents, and CI best practices.

## Key Topics

1. [Azure Pipelines Fundamentals](#azure-pipelines-fundamentals)
2. [YAML Pipeline Syntax](#yaml-pipeline-syntax)
3. [Pipeline Agents](#pipeline-agents)
4. [Pipeline Triggers](#pipeline-triggers)
5. [Variables and Variable Groups](#variables-and-variable-groups)
6. [Templates](#templates)
7. [Artifacts and Feeds](#artifacts-and-feeds)
8. [GitHub Actions CI](#github-actions-ci)
9. [Container Jobs](#container-jobs)
10. [Service Connections](#service-connections)

---

## Azure Pipelines Fundamentals

### Pipeline Hierarchy
```
Pipeline
└── Stage (logical group, e.g. Build, Test, Deploy)
    └── Job (runs on one agent)
        └── Step (task or script)
```

### Classic vs YAML Pipelines
| | Classic (GUI) | YAML |
|---|---|---|
| Version controlled | No | Yes (in repo) |
| Recommended | No (deprecated) | Yes |
| Reusable templates | Limited | Full template support |
| Pipeline as code | No | Yes |

### Pipeline File Location
Default: `azure-pipelines.yml` in repo root  
Custom: configured in pipeline settings

---

## YAML Pipeline Syntax

### Minimal Pipeline
```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Hello, World!"
    displayName: 'Run a one-line script'
```

### Full Structure
```yaml
name: $(BuildDefinitionName)_$(Date:yyyyMMdd)$(Rev:.r)

trigger:
  branches:
    include:
      - main
      - release/*
  paths:
    exclude:
      - docs/**

pr:
  branches:
    include:
      - main

variables:
  buildConfiguration: Release
  dotnetVersion: '8.x'

stages:
  - stage: Build
    displayName: 'Build Stage'
    jobs:
      - job: BuildJob
        displayName: 'Build Application'
        pool:
          vmImage: ubuntu-latest
        steps:
          - task: UseDotNet@2
            inputs:
              version: $(dotnetVersion)

          - task: DotNetCoreCLI@2
            displayName: 'Build'
            inputs:
              command: build
              projects: '**/*.csproj'
              arguments: '--configuration $(buildConfiguration)'

          - task: DotNetCoreCLI@2
            displayName: 'Test'
            inputs:
              command: test
              projects: '**/*Tests.csproj'
              arguments: '--configuration $(buildConfiguration) --collect:"XPlat Code Coverage"'

          - task: PublishBuildArtifacts@1
            inputs:
              pathToPublish: '$(Build.ArtifactStagingDirectory)'
              artifactName: 'drop'
```

### Key Built-in Variables
| Variable | Value |
|---|---|
| `Build.BuildId` | Unique build ID |
| `Build.BuildNumber` | Build number string |
| `Build.SourceBranchName` | Branch name (e.g., `main`) |
| `Build.SourceVersion` | Commit SHA |
| `Build.Repository.Name` | Repository name |
| `Build.ArtifactStagingDirectory` | Temp staging directory |
| `System.DefaultWorkingDirectory` | Working directory |
| `Agent.BuildDirectory` | Agent workspace |

### Expressions and Conditions
```yaml
# Run step only on main branch
- script: echo "Main branch deploy"
  condition: eq(variables['Build.SourceBranchName'], 'main')

# Run only on success AND specific branch
- script: echo "Deploy"
  condition: and(succeeded(), eq(variables['Build.SourceBranchName'], 'main'))

# Always run (even on failure)
- script: echo "Cleanup"
  condition: always()

# Run on failure only
- script: echo "Notify team"
  condition: failed()
```

### Depends On (Stage/Job Dependencies)
```yaml
stages:
  - stage: Build
    jobs:
      - job: BuildApp

  - stage: Test
    dependsOn: Build
    jobs:
      - job: RunTests

  - stage: Deploy
    dependsOn:
      - Build
      - Test
    condition: succeeded('Build', 'Test')
```

---

## Pipeline Agents

### Microsoft-Hosted Agents
| Image | OS | Included Tools |
|---|---|---|
| `ubuntu-latest` | Ubuntu 22.04 | Common Linux tools, Docker |
| `windows-latest` | Windows Server 2022 | VS Build Tools, .NET |
| `macos-latest` | macOS 14 | Xcode, Homebrew |

- Managed by Microsoft, cleaned between jobs
- No persistent state
- 1800 minutes/month free (public), 1800 min free per pipeline (private with parallel job)

### Self-Hosted Agents
```bash
# Download agent
./config.sh --url https://dev.azure.com/myorg \
  --auth pat \
  --token <PAT> \
  --pool MyPool \
  --agent MyAgent \
  --acceptTeeEula

# Run as service
sudo ./svc.sh install
sudo ./svc.sh start
```

**Use self-hosted when:**
- Need access to on-premises resources
- Require specific software/hardware
- Want faster builds (cached dependencies)
- Compliance requires controlled environments

### Agent Pools
- **Azure Pipelines (default)**: Microsoft-hosted
- **Custom pools**: Self-hosted agents, organized by capability
- **Agent capabilities**: Tags that jobs can demand

```yaml
# Use agent with specific capability
pool:
  name: MyPool
  demands:
    - java
    - Agent.OS -equals Windows_NT
```

### Scale Set Agents (VMSS)
- Auto-scale self-hosted agents using Azure VMSS
- Configure in: **Project Settings → Agent Pools → Add pool → Azure virtual machine scale set**

---

## Pipeline Triggers

### CI Triggers
```yaml
trigger:
  branches:
    include:
      - main
      - feature/*
    exclude:
      - feature/experimental
  tags:
    include:
      - v*
  paths:
    include:
      - src/**
    exclude:
      - '**/*.md'
```

### PR Triggers
```yaml
pr:
  branches:
    include:
      - main
  paths:
    exclude:
      - docs/**
  drafts: false   # Don't trigger on draft PRs
```

### Scheduled Triggers
```yaml
schedules:
  - cron: "0 0 * * *"       # Daily at midnight UTC
    displayName: Nightly build
    branches:
      include:
        - main
    always: true             # Run even if no code changes
```

### Pipeline Triggers (downstream)
```yaml
resources:
  pipelines:
    - pipeline: BuildPipeline
      source: 'MyApp-CI'
      trigger:
        branches:
          include:
            - main
```

---

## Variables and Variable Groups

### Variable Types
```yaml
variables:
  # Simple variable
  myVar: 'value'
  
  # Group reference (from Library)
  - group: MyVariableGroup
  
  # Template reference
  - template: variables/common.yml
```

### Runtime vs Compile-time Variables
- **Compile-time**: `${{ variables.myVar }}` — resolved when pipeline is compiled
- **Runtime**: `$(myVar)` — resolved when step executes

### Setting Variables at Runtime
```yaml
- bash: echo "##vso[task.setvariable variable=myVar;isOutput=true]Hello"
  name: setMyVar

- bash: echo "$(setMyVar.myVar)"   # reference output variable
```

### Variable Groups
- Stored in **Azure DevOps Library**
- Can be linked to **Azure Key Vault**
- Access control via pipeline permissions

```yaml
variables:
  - group: ProductionSecrets   # Group containing sensitive values
```

### Secret Variables
- Marked as secret in pipeline variables UI
- Not echoed in logs
- Passed to scripts as environment variables:
```yaml
- script: echo "Token is $(mySecret)"
  env:
    MY_SECRET: $(mySecret)
```

---

## Templates

Templates allow reuse across pipelines.

### Step Template
```yaml
# templates/build-steps.yml
parameters:
  - name: configuration
    default: Release

steps:
  - task: DotNetCoreCLI@2
    inputs:
      command: build
      arguments: '--configuration ${{ parameters.configuration }}'
```

```yaml
# azure-pipelines.yml
steps:
  - template: templates/build-steps.yml
    parameters:
      configuration: Debug
```

### Job Template
```yaml
# templates/deploy-job.yml
parameters:
  - name: environment
    type: string
  - name: serviceConnection
    type: string

jobs:
  - deployment: Deploy
    environment: ${{ parameters.environment }}
    pool:
      vmImage: ubuntu-latest
    strategy:
      runOnce:
        deploy:
          steps:
            - download: current
              artifact: drop
```

### Stage Template
```yaml
# templates/deploy-stage.yml
parameters:
  - name: stageName
    type: string
  - name: env
    type: string

stages:
  - stage: ${{ parameters.stageName }}
    jobs:
      - template: deploy-job.yml
        parameters:
          environment: ${{ parameters.env }}
```

### extends Template (Security)
```yaml
# secure-pipeline.yml — enforces compliance
extends:
  template: templates/secure-base.yml
  parameters:
    runTests: true
```

Use `extends` to enforce mandatory steps (security scanning, compliance checks) that cannot be bypassed.

---

## Artifacts and Feeds

### Build Artifacts vs Pipeline Artifacts
| | Build Artifacts | Pipeline Artifacts |
|---|---|---|
| Task | `PublishBuildArtifacts@1` | `PublishPipelineArtifact@1` |
| Performance | Slower | Faster |
| Recommendation | Legacy | Preferred |

### Publishing Pipeline Artifacts
```yaml
- task: PublishPipelineArtifact@1
  inputs:
    targetPath: '$(Build.ArtifactStagingDirectory)'
    artifact: 'drop'
    publishLocation: 'pipeline'
```

### Downloading Artifacts
```yaml
- task: DownloadPipelineArtifact@2
  inputs:
    buildType: 'current'
    artifactName: 'drop'
    targetPath: '$(Pipeline.Workspace)/drop'
```

### Azure Artifacts (Package Feeds)
- Hosts NuGet, npm, Maven, Python, Universal packages
- Upstream sources: proxy public registries (nuget.org, npmjs.com)

```yaml
# Restore from Azure Artifacts feed
- task: NuGetCommand@2
  inputs:
    command: restore
    feedsToUse: select
    vstsFeed: 'my-project/my-feed'
```

### Universal Packages
```bash
# Publish
az artifacts universal publish \
  --organization https://dev.azure.com/myorg \
  --feed MyFeed \
  --name mypackage \
  --version 1.0.0 \
  --path ./dist

# Download
az artifacts universal download \
  --feed MyFeed \
  --name mypackage \
  --version 1.0.0 \
  --path ./download
```

---

## GitHub Actions CI

### Workflow File Location
`.github/workflows/ci.yml`

### Basic Workflow
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '8.x'
      
      - name: Build
        run: dotnet build --configuration Release
      
      - name: Test
        run: dotnet test --no-build --verbosity normal
```

### Key Concepts
- **Workflows**: Automated processes defined in YAML
- **Events**: Triggers (push, PR, schedule, workflow_dispatch)
- **Jobs**: Run in parallel by default; use `needs:` for sequential
- **Steps**: Individual commands or actions
- **Actions**: Reusable units from GitHub Marketplace
- **Runners**: GitHub-hosted or self-hosted

### Secrets in GitHub Actions
```yaml
- name: Deploy
  env:
    AZURE_CREDENTIALS: ${{ secrets.AZURE_CREDENTIALS }}
  run: az login --service-principal ...
```

---

## Container Jobs

### Run job inside a container
```yaml
jobs:
  - job: BuildInContainer
    container:
      image: mcr.microsoft.com/dotnet/sdk:8.0
      env:
        MY_VAR: value
    steps:
      - script: dotnet build
```

### Service Containers (sidecar)
```yaml
jobs:
  - job: IntegrationTests
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: password
        ports:
          - 5432:5432
    steps:
      - script: dotnet test
        env:
          CONNECTION_STRING: Host=localhost;Database=test;...
```

---

## Service Connections

Used to connect Azure Pipelines to external services.

### Azure Resource Manager Service Connection
- **Recommended**: Workload identity federation (no secrets)
- **Legacy**: Service principal with secret

### Creating via Azure CLI
```bash
az devops service-endpoint azurerm create \
  --azure-rm-service-principal-id <appId> \
  --azure-rm-subscription-id <subId> \
  --azure-rm-subscription-name "My Sub" \
  --azure-rm-tenant-id <tenantId> \
  --name MyAzureConnection
```

### Referencing in Pipeline
```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: 'MyAzureConnection'
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      az group list
```

---

## Exam Tips for Build Pipelines

- **YAML is always preferred** over classic pipelines for new pipelines
- Know the **pipeline hierarchy**: Pipeline → Stage → Job → Step
- **`dependsOn`** controls stage/job execution order
- **`condition`** controls whether a step/job/stage runs
- **Templates** with `extends` enforce compliance policies
- **Variable groups** can be linked to **Key Vault**
- **Self-hosted agents** are needed for on-premises resources or special software
- **Pipeline artifacts** (`PublishPipelineArtifact@1`) are preferred over build artifacts
- **`##vso[task.setvariable]`** sets variables for subsequent steps
- **Scheduled triggers** use cron syntax; set `always: true` to run without code changes
- Know the difference between **compile-time** (`${{ }}`) and **runtime** (`$()`) variable syntax
