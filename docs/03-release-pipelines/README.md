# Domain 3 (continued): Design and Implement Release Pipelines (CD)

## Key Topics

1. [Release Strategy Concepts](#release-strategy-concepts)
2. [Azure Pipelines Deployment Jobs](#azure-pipelines-deployment-jobs)
3. [Environments and Approvals](#environments-and-approvals)
4. [Deployment Strategies](#deployment-strategies)
5. [Infrastructure as Code (IaC)](#infrastructure-as-code)
6. [Azure Container Registry and AKS](#azure-container-registry-and-aks)
7. [Azure App Service Deployments](#azure-app-service-deployments)
8. [Feature Flags](#feature-flags)

---

## Release Strategy Concepts

### Continuous Delivery vs Continuous Deployment
| | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Definition | Every change is releasable; deploy manually | Every change is automatically deployed |
| Human gate | Yes (before production) | No |
| Risk | Lower | Higher (requires robust testing) |

### Release Gates
Automated checks before/after deployment:
- Query work item count (must be 0 open bugs)
- Invoke Azure Function
- Query Azure Monitor alerts
- Call REST API

### Shift-Left Testing
Move testing earlier in the pipeline:
- Unit tests in CI
- Integration tests in staging
- Reduce bugs reaching production

---

## Azure Pipelines Deployment Jobs

### Deployment Job Syntax
```yaml
stages:
  - stage: Deploy
    jobs:
      - deployment: DeployWeb
        displayName: 'Deploy to Production'
        environment: production
        pool:
          vmImage: ubuntu-latest
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: drop
                - task: AzureWebApp@1
                  inputs:
                    azureSubscription: 'MyConnection'
                    appName: 'my-web-app'
                    package: '$(Pipeline.Workspace)/drop/**/*.zip'
```

### Deployment Job vs Regular Job
| | Regular Job | Deployment Job |
|---|---|---|
| Tracks deployments | No | Yes |
| Environment integration | No | Yes |
| Deployment history | No | Yes |
| Rollback support | No | Yes |
| Strategy support | No | Yes (runOnce, rolling, canary) |

---

## Environments and Approvals

### Environment Definition
```yaml
# Creates environment 'production' if it doesn't exist
- deployment: Deploy
  environment:
    name: production
    resourceType: VirtualMachine
    tags: web-servers
```

### Approval Gates
Configure in **Azure DevOps → Environments → Approvals and checks**:
- **Manual approval**: Named approvers must approve before deployment
- **Invoke Azure Function**: Run custom validation logic
- **Query Azure Monitor Alerts**: Ensure no active alerts
- **Required template**: Enforce use of specific pipeline templates

### Branch Control Check
Restrict which branches can deploy to an environment:
```
Environment: production
Check: Branch control
  - Allowed branches: refs/heads/main, refs/heads/release/*
  - Verify branch protection: true
```

---

## Deployment Strategies

### RunOnce (Default)
```yaml
strategy:
  runOnce:
    preDeploy:
      steps: []
    deploy:
      steps: []
    routeTraffic:
      steps: []
    postRouteTraffic:
      steps: []
    on:
      failure:
        steps: []
      success:
        steps: []
```

### Rolling Deployment
Gradually replace old instances with new:
```yaml
strategy:
  rolling:
    maxParallel: 2         # or percentage: 25%
    preDeploy:
      steps: []
    deploy:
      steps: []
    postRouteTraffic:
      steps: []
    on:
      failure:
        steps:
          - script: echo "Rollback logic here"
```

**Pros**: No extra infrastructure; **Cons**: Mixed versions during rollout

### Canary Deployment
Route a small % of traffic to new version first:
```yaml
strategy:
  canary:
    increments: [10, 20]   # First 10%, then 20%, then 100%
    preDeploy:
      steps: []
    deploy:
      steps: []
    routeTraffic:
      steps: []
    postRouteTraffic:
      steps: []
    on:
      failure:
        steps: []
      success:
        steps: []
```

**Pros**: Early production validation; **Cons**: Complex routing needed

### Blue-Green Deployment
Maintain two identical environments, switch traffic:

```
Blue (current production) ←→ Load Balancer ←→ Users
Green (new version, idle)
```

Steps:
1. Deploy to green (idle) slot
2. Run smoke tests on green
3. Switch load balancer to green
4. Keep blue as rollback target

**Azure App Service implementation**: Use **deployment slots**
```yaml
- task: AzureWebApp@1
  inputs:
    azureSubscription: 'MyConnection'
    appName: 'my-app'
    deployToSlotOrASE: true
    resourceGroupName: 'MyRG'
    slotName: 'staging'      # Deploy to staging slot

- task: AzureAppServiceManage@0
  inputs:
    azureSubscription: 'MyConnection'
    Action: 'Swap Slots'
    WebAppName: 'my-app'
    ResourceGroupName: 'MyRG'
    SourceSlot: 'staging'    # Swap staging → production
```

**Pros**: Zero-downtime, instant rollback; **Cons**: Doubles infrastructure cost

### A/B Testing
- Similar to canary but user-segmented (by cookie, header, geography)
- Used for feature validation, not just deployment safety

---

## Infrastructure as Code

### ARM Templates
```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "location": {
      "type": "string",
      "defaultValue": "[resourceGroup().location]"
    }
  },
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-01-01",
      "name": "mystorageaccount",
      "location": "[parameters('location')]",
      "sku": { "name": "Standard_LRS" },
      "kind": "StorageV2"
    }
  ]
}
```

Deploy via pipeline:
```yaml
- task: AzureResourceManagerTemplateDeployment@3
  inputs:
    deploymentScope: 'Resource Group'
    azureResourceManagerConnection: 'MyConnection'
    subscriptionId: '$(subscriptionId)'
    action: 'Create Or Update Resource Group'
    resourceGroupName: 'MyRG'
    location: 'East US'
    templateLocation: 'Linked artifact'
    csmFile: '$(Pipeline.Workspace)/drop/azuredeploy.json'
    csmParametersFile: '$(Pipeline.Workspace)/drop/azuredeploy.parameters.json'
    deploymentMode: 'Incremental'
```

### Bicep
Modern ARM replacement with cleaner syntax:
```bicep
param location string = resourceGroup().location
param storageName string

resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageName
  location: location
  sku: {
    name: 'Standard_LRS'
  }
  kind: 'StorageV2'
}

output storageId string = storage.id
```

```yaml
- task: AzureCLI@2
  inputs:
    azureSubscription: 'MyConnection'
    scriptType: bash
    inlineScript: |
      az deployment group create \
        --resource-group MyRG \
        --template-file main.bicep \
        --parameters storageName=mystorageaccount
```

### Terraform
```hcl
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
  backend "azurerm" {
    resource_group_name  = "tfstate-rg"
    storage_account_name = "tfstatestorage"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}

resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "East US"
}
```

```yaml
- task: TerraformTaskV4@4
  inputs:
    provider: azurerm
    command: init
    backendServiceArm: 'MyConnection'
    backendAzureRmResourceGroupName: 'tfstate-rg'
    backendAzureRmStorageAccountName: 'tfstatestorage'
    backendAzureRmContainerName: 'tfstate'
    backendAzureRmKey: 'prod.terraform.tfstate'

- task: TerraformTaskV4@4
  inputs:
    provider: azurerm
    command: plan
    environmentServiceNameAzureRM: 'MyConnection'

- task: TerraformTaskV4@4
  inputs:
    provider: azurerm
    command: apply
    environmentServiceNameAzureRM: 'MyConnection'
```

### IaC Best Practices
- Store state remotely (Azure Storage for Terraform)
- Use **incremental** deployment mode for ARM (not complete — that deletes resources)
- Lint/validate IaC in CI: `bicep build`, `terraform validate`, `arm-ttk`
- Use **what-if** operations before applying: `az deployment group what-if`

---

## Azure Container Registry and AKS

### Build and Push Docker Image
```yaml
- task: Docker@2
  displayName: 'Build and push image'
  inputs:
    containerRegistry: 'MyACRConnection'
    repository: 'myapp'
    command: 'buildAndPush'
    Dockerfile: '**/Dockerfile'
    tags: |
      $(Build.BuildId)
      latest
```

### Deploy to AKS
```yaml
- task: KubernetesManifest@1
  displayName: 'Deploy to AKS'
  inputs:
    action: 'deploy'
    connectionType: 'azureResourceManager'
    azureSubscriptionConnection: 'MyConnection'
    azureResourceGroup: 'MyRG'
    kubernetesCluster: 'my-aks'
    namespace: 'production'
    manifests: |
      $(Pipeline.Workspace)/drop/k8s/deployment.yaml
      $(Pipeline.Workspace)/drop/k8s/service.yaml
    containers: |
      myacr.azurecr.io/myapp:$(Build.BuildId)
```

### Helm Chart Deployment
```yaml
- task: HelmDeploy@0
  inputs:
    connectionType: 'Azure Resource Manager'
    azureSubscription: 'MyConnection'
    azureResourceGroup: 'MyRG'
    kubernetesCluster: 'my-aks'
    command: 'upgrade'
    chartType: 'FilePath'
    chartPath: '$(Pipeline.Workspace)/drop/helm/myapp'
    releaseName: 'myapp'
    valueFile: 'helm/values.prod.yaml'
    arguments: '--set image.tag=$(Build.BuildId) --install'
```

---

## Azure App Service Deployments

### Deployment Slots
- **Production slot**: Live traffic
- **Staging slot**: Pre-production validation
- Swap operation: Instant traffic switch

### Auto-swap
```bash
az webapp deployment slot auto-swap \
  --resource-group MyRG \
  --name my-app \
  --slot staging \
  --auto-swap-slot production
```

### Deployment Methods
| Method | Best For |
|---|---|
| Azure Pipelines task | CI/CD pipelines |
| GitHub Actions | GitHub-based repos |
| ZIP deploy | Simple deployments |
| Run from package | Better cold-start performance |

---

## Feature Flags

### Why Feature Flags?
- Decouple deployment from feature release
- Progressive rollouts
- A/B testing
- Kill switch for problematic features

### Azure App Configuration with Feature Flags
```csharp
// Program.cs
builder.Configuration.AddAzureAppConfiguration(options => {
    options.Connect(connectionString)
           .UseFeatureFlags(featureFlagOptions => {
               featureFlagOptions.CacheExpirationInterval = TimeSpan.FromSeconds(30);
           });
});

// Controller
[HttpGet]
public async Task<IActionResult> Get()
{
    if (await _featureManager.IsEnabledAsync("NewFeature"))
        return Ok("New experience");
    return Ok("Classic experience");
}
```

### Azure App Configuration in Pipeline
```yaml
- task: AzureAppConfiguration@10
  inputs:
    azureSubscription: 'MyConnection'
    AppConfigurationEndpoint: 'https://myconfig.azconfig.io'
    KeyFilter: 'MyApp:*'
    Label: '$(Build.SourceBranchName)'
```

---

## Exam Tips for Release Pipelines

- **Deployment jobs** (not regular jobs) record deployment history and support strategies
- **Blue-green** = deployment slots in App Service; instant rollback
- **Canary** = gradual traffic shift; requires traffic routing (App Gateway, Traffic Manager)
- **Rolling** = replaces instances in batches; no extra infrastructure needed
- **ARM incremental mode** is safe; **complete mode** deletes unlisted resources
- **Terraform state** must be stored remotely for team use (Azure Storage)
- **Environment approvals** block a deployment stage until a human approves
- **Branch control check** on environments prevents non-main branches deploying to production
- **Feature flags** with Azure App Configuration decouple release from deployment
- Know `AzureWebApp@1` for App Service and `KubernetesManifest@1` for AKS
