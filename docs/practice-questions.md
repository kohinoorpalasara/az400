# AZ-400 Practice Questions

## Domain 1: Source Control

**Q1.** Your team uses Azure Repos and wants to ensure that no developer can merge their own pull requests, all conversations are resolved before merging, and every PR triggers a build. Which THREE branch policies should you configure?

<details>
<summary>Answer</summary>

1. **Require a minimum number of reviewers** (set to 1+, with "Allow requestors to approve their own changes" unchecked)
2. **Check for comment resolution** (all comments must be resolved)
3. **Build validation** (trigger a pipeline on PR creation/update)

</details>

---

**Q2.** Your organization stores large binary assets (PSD files, videos) in Git. The repository has grown to 50 GB and clone times are unacceptable. What is the BEST solution?

<details>
<summary>Answer</summary>

Implement **Git LFS (Large File Storage)**. Run `git lfs track "*.psd"` and `git lfs track "*.mp4"` to move large files out of Git history into LFS storage. Use `git lfs migrate import` to convert existing history.

</details>

---

**Q3.** A team currently uses TFVC. They want to migrate to Git while preserving commit history. What tool should they use?

<details>
<summary>Answer</summary>

Use **git-tfs** or the built-in **Azure DevOps Import Repository** feature (Repos → Import Repository, select TFVC as source). git-tfs preserves full history including changesets.

</details>

---

**Q4.** Your team practices GitFlow. A critical bug is discovered in production. What branch type should you create and from where?

<details>
<summary>Answer</summary>

Create a **hotfix branch** from `main` (production branch). After fixing, merge it back into BOTH `main` AND `develop` to ensure the fix is in both production and the development line.

</details>

---

## Domain 2: Build Pipelines

**Q5.** You have a multi-stage YAML pipeline. The Deploy stage should only run if both the Build and Test stages succeeded AND the source branch is `main`. What condition should you add to the Deploy stage?

<details>
<summary>Answer</summary>

```yaml
- stage: Deploy
  dependsOn:
    - Build
    - Test
  condition: and(succeeded('Build'), succeeded('Test'), eq(variables['Build.SourceBranchName'], 'main'))
```

</details>

---

**Q6.** You want a pipeline step to set a variable that subsequent steps in the SAME job can use. What is the correct syntax?

<details>
<summary>Answer</summary>

```yaml
- bash: echo "##vso[task.setvariable variable=myVar]myValue"
  name: setVar

- bash: echo "$(myVar)"    # Uses the variable set above
```

For a variable to be available in a DIFFERENT job, add `isOutput=true` and reference it as `$(stageName.jobName.stepName.varName)`.

</details>

---

**Q7.** Your security team requires all pipelines to include a mandatory security scan step that cannot be bypassed. What Azure Pipelines feature should you use?

<details>
<summary>Answer</summary>

Use **pipeline templates with `extends`**. Create a base template that includes the mandatory security scan, then require all pipelines to use `extends: template: secure-base.yml`. Combine with a **Required template check** on the environment to enforce it.

</details>

---

**Q8.** A developer pushes to a feature branch daily. The nightly integration tests take 45 minutes. You want nightly tests to run even if there are no code changes. What trigger type and setting should you use?

<details>
<summary>Answer</summary>

Use a **scheduled trigger** with `always: true`:
```yaml
schedules:
  - cron: "0 2 * * *"    # 2 AM UTC daily
    displayName: Nightly integration tests
    branches:
      include:
        - main
    always: true           # Run even without code changes
```

</details>

---

**Q9.** You want to store a NuGet package in Azure Artifacts and make it available to all teams in your organization. What scope should the feed use?

<details>
<summary>Answer</summary>

Create an **organization-scoped feed** (not a project-scoped feed). Organization feeds are visible to all projects. Project feeds are only visible within that project.

</details>

---

**Q10.** Your pipeline builds Docker images and pushes them to Azure Container Registry. The build agent needs to authenticate to ACR. What is the BEST approach?

<details>
<summary>Answer</summary>

Create a **Docker Registry service connection** pointing to ACR using an **Azure Resource Manager** connection type (which uses the service principal or workload identity). Reference it in the `Docker@2` task via `containerRegistry` input. This avoids storing credentials in variables.

</details>

---

## Domain 3: Release Pipelines

**Q11.** Your application runs on Azure App Service. You want zero-downtime deployments with the ability to instantly roll back. Which deployment strategy should you implement?

<details>
<summary>Answer</summary>

**Blue-Green deployment using Azure App Service deployment slots**:
1. Deploy new version to the `staging` slot
2. Run smoke tests against the staging URL
3. Use **slot swap** to route production traffic to staging (instant)
4. The old version remains in the original slot for instant rollback

</details>

---

**Q12.** You need to gradually roll out a new version to 10% of users, monitor it, then expand to 100%. Which strategy is MOST appropriate?

<details>
<summary>Answer</summary>

**Canary deployment**. Configure in YAML with:
```yaml
strategy:
  canary:
    increments: [10, 100]
```
Use Azure Application Gateway or Azure Traffic Manager to route traffic percentages.

</details>

---

**Q13.** A team wants to prevent deployments to production during business hours to avoid disrupting users. What type of check should be added to the production environment?

<details>
<summary>Answer</summary>

Add a **Business Hours check** (also called an Invoke Azure Function check that validates the current time, or use the built-in **Business hours** gate available in environment checks). This blocks deployments outside the allowed window.

</details>

---

**Q14.** You are deploying Terraform. The state file must be shared across team members. Where should you store it?

<details>
<summary>Answer</summary>

Store Terraform state in an **Azure Storage Account** using the `azurerm` backend:
```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "tfstate-rg"
    storage_account_name = "tfstatestorage"
    container_name       = "tfstate"
    key                  = "prod.terraform.tfstate"
  }
}
```
Enable **versioning** and **soft delete** on the storage container for state recovery.

</details>

---

**Q15.** Your ARM template deployment fails because it tries to delete a resource that was manually created in the resource group. What deployment mode should you use instead?

<details>
<summary>Answer</summary>

Use **Incremental mode** (not Complete mode). In `Complete` mode, ARM deletes resources in the resource group that are not in the template. In `Incremental` mode, ARM only adds/updates resources in the template and leaves others untouched.

</details>

---

## Domain 4: Security & Compliance

**Q16.** A developer accidentally committed an API key to GitHub. What should be done IMMEDIATELY and LONG-TERM?

<details>
<summary>Answer</summary>

**Immediately**:
1. Revoke/rotate the compromised API key — assume it is already exposed
2. Remove it from history using `git filter-branch` or BFG Repo Cleaner
3. Force-push the cleaned history

**Long-term**:
1. Enable **GitHub Secret Scanning** to detect future leaks
2. Enable **pre-commit hooks** (e.g., gitleaks) to prevent future commits with secrets
3. Use **Azure Key Vault** and reference secrets via Key Vault references, not hardcoded values

</details>

---

**Q17.** Your team wants to scan all dependencies for known CVEs and automatically create PRs for updates. Which tool should you configure?

<details>
<summary>Answer</summary>

Configure **GitHub Dependabot** (for GitHub repos) or **OWASP Dependency-Check** (for Azure Pipelines). Dependabot automatically opens PRs with updated package versions when vulnerabilities are detected.

</details>

---

**Q18.** You need to deploy to Azure from Azure Pipelines without storing any credentials. What modern authentication method should you use?

<details>
<summary>Answer</summary>

Configure **Workload Identity Federation** on the service connection. This creates an Azure AD app registration with federated credentials that trusts the Azure DevOps OIDC token. No client secrets are stored — authentication happens via token exchange.

</details>

---

**Q19.** Your organization must ensure all Azure VMs have a specific tag. VMs without the tag should be blocked from creation. Which Azure service and effect should you use?

<details>
<summary>Answer</summary>

Use **Azure Policy** with the **Deny** effect. Assign a policy that requires the tag to be present on `Microsoft.Compute/virtualMachines` resources. Any creation or update without the required tag will be denied.

</details>

---

## Domain 5: Instrumentation

**Q20.** You want to find all failed HTTP requests in the last 24 hours grouped by operation name. Write the KQL query.

<details>
<summary>Answer</summary>

```kql
requests
| where timestamp > ago(24h)
| where success == false
| summarize FailureCount=count() by name
| order by FailureCount desc
```

</details>

---

**Q21.** Application Insights is generating too much telemetry data and costs are high. You want to reduce data volume while preserving statistical accuracy for performance analysis. What should you configure?

<details>
<summary>Answer</summary>

Configure **Adaptive Sampling**. It automatically adjusts the sampling rate to keep telemetry volume within a target rate while maintaining statistical validity. Alternatively, configure **fixed-rate sampling** at a specific percentage (e.g., 10%).

Note: Sampling does NOT affect exceptions — those are always captured at 100%.

</details>

---

**Q22.** You want to automatically detect when your application's response time suddenly increases without setting manual thresholds. What Application Insights feature provides this?

<details>
<summary>Answer</summary>

**Smart Detection** (Proactive Detection). It uses machine learning to automatically detect anomalies like:
- Sudden increases in failure rate
- Degradation in server response time
- Memory leak patterns
No alert rules need to be configured — it works automatically.

</details>

---

**Q23.** After deploying to production, you want the pipeline to wait 10 minutes and then check that no critical Azure Monitor alerts are firing before closing the deployment. What feature enables this?

<details>
<summary>Answer</summary>

Configure a **Release Gate** (or **Environment Check**) of type **Query Azure Monitor Alerts**. Set a delay period of 10 minutes and configure it to fail if any critical alerts are active. This post-deployment gate will block the pipeline from proceeding if the deployment caused issues.

</details>

---

## Domain 6: Processes & Communications

**Q24.** Your team wants to measure how long it takes from when a developer commits code to when it reaches production. Which DORA metric is this?

<details>
<summary>Answer</summary>

**Lead Time for Changes** — the time from code commit to production deployment. Elite teams achieve less than 1 hour.

Note: Do not confuse with **Deployment Frequency** (how often you deploy) or **Time to Restore Service** (recovery from failures).

</details>

---

**Q25.** A team's Kanban board shows many items piling up in the "In Review" column. What practice should they implement to address this?

<details>
<summary>Answer</summary>

Implement **WIP (Work in Progress) limits** on the "In Review" column. This caps the number of items that can be in that state simultaneously, forcing the team to complete reviews before starting new work. It reduces context-switching and identifies process bottlenecks.

</details>

---

**Q26.** During a retrospective, the team identifies that most of their time is spent waiting for approvals in the deployment pipeline. This impacts their Lead Time for Changes. According to Value Stream Mapping, what type of waste is this?

<details>
<summary>Answer</summary>

**Wait time** (or "waiting waste") — one of the classic lean waste types. In VSM terms, the approval wait is a **non-value-adding delay**. The team should automate approvals where possible (using deployment gates/checks) and limit manual approvals to high-risk environments only.

</details>

---

## Mixed / Scenario Questions

**Q27.** A company wants to implement a DevOps pipeline for a microservices application. They need: (1) source code in Azure Repos, (2) builds triggered on PRs to main, (3) deployment to AKS with zero-downtime, (4) automatic rollback on deployment failure, (5) no secrets stored in pipeline YAML. List the Azure DevOps features/services for each requirement.

<details>
<summary>Answer</summary>

1. **Azure Repos** with branch policies (build validation on PRs)
2. **Azure Pipelines** with `pr:` trigger and **Build Validation** branch policy
3. **Deployment job** with **canary or rolling strategy** to AKS; or **Blue-Green with Kubernetes** services
4. **`on.failure` steps** in deployment strategy; or configure **rollback in Argo Rollouts / Helm**
5. **Azure Key Vault** linked to **Variable Groups** in Azure DevOps Library; use **Workload Identity Federation** for service connections

</details>

---

**Q28.** You need to ensure code quality gates: minimum 80% code coverage, no critical security issues, and no build warnings treated as errors. Which combination of tools/settings achieves this?

<details>
<summary>Answer</summary>

1. **Code Coverage**: Use `DotNetCoreCLI@2` with `--collect:"XPlat Code Coverage"` + `PublishCodeCoverageResults@2`; enforce minimum via **SonarQube Quality Gate** (coverage < 80% fails the gate)
2. **Security**: **SonarQube** (security hotspots/vulnerabilities) + **GitHub CodeQL** (SAST); configure Quality Gate to fail on critical security issues
3. **Warnings as errors**: Add `/warnaserror` to build arguments in MSBuild/dotnet build task

All three gates should be configured as **build validation** in branch policies so PRs cannot merge if they fail.

</details>
