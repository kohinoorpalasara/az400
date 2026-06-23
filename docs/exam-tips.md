# AZ-400 Exam Tips and Strategy

## Exam Format

- **Duration**: 120 minutes (extra time available for non-native English speakers)
- **Questions**: 40–60 questions
- **Types**: Multiple choice, multiple select, drag-and-drop, ordering, case studies
- **Passing score**: 700/1000
- **You CAN mark and return** to questions (except case study sections)

---

## Top 10 Things to Know Cold

1. **DORA metrics** — definitions and elite benchmarks (memorize all four)
2. **YAML pipeline structure** — Pipeline > Stage > Job > Step; `dependsOn`, `condition`
3. **Deployment strategies** — blue-green, canary, rolling, and when to use each
4. **KQL basics** — `summarize`, `where`, `project`, `join`, `render timechart`
5. **Branch policies** — required reviewers, build validation, comment resolution
6. **Key Vault integration** — variable groups, `AzureKeyVault@2` task, Key Vault references
7. **Workload identity federation** — replaces service principal secrets in service connections
8. **ARM template modes** — Incremental (safe) vs Complete (deletes unlisted resources)
9. **Azure Boards work item linking** — `AB#id` in commit messages/PRs
10. **Application Insights tables** — requests, exceptions, dependencies, traces, customEvents

---

## Common Exam Traps

### Source Control
- **Squash merge** loses individual commit history — great for clean main branch, bad for audit trail
- **Complete mode** in ARM deletes resources not in the template — almost always use **Incremental**
- **TFVC shelvesets** cannot be migrated to Git — they must be converted or abandoned
- Git hooks are **client-side** by default; use **branch policies** for server-side enforcement

### Pipelines
- `${{ variables.x }}` is **compile-time** (evaluated when YAML is parsed)
- `$(variables.x)` is **runtime** (evaluated when step executes)
- **Deployment jobs** (not regular jobs) track deployment history and support strategies
- **Agent pools** ≠ **agent capabilities** — pools organize agents, capabilities filter which agent runs a job
- You need **parallel jobs** to run stages concurrently — free tier = 1 parallel job

### Security
- **Azure Policy Deny** blocks resource creation; **Audit** just logs it
- **SAST** = static analysis at build; **DAST** = dynamic analysis of running app
- **Dependabot** creates PRs for dependency updates; it does NOT auto-merge
- Rotating a compromised secret is NOT enough — assume it was already used

### Monitoring
- **Smart Detection** requires no configuration — it's automatic AI-based detection
- **Sampling** does NOT affect exceptions — they are always captured
- **Metric alerts** react faster (near real-time); **Log alerts** have up to 5-minute latency
- **MTTD** = time to detect; **MTTR** = time to recover/repair

---

## Scenario Keywords → Answer Mapping

| If the scenario says... | Think... |
|---|---|
| "zero-downtime, instant rollback" | Blue-green / deployment slots |
| "gradually roll out to 10%" | Canary deployment |
| "replace instances one by one" | Rolling deployment |
| "decouple feature release from deployment" | Feature flags (Azure App Configuration) |
| "no secrets in pipeline YAML" | Key Vault + variable groups OR workload identity |
| "enforce mandatory pipeline steps" | extends template + Required template check |
| "block deployments to production" | Environment manual approval check |
| "restrict branch to production deploys" | Branch control check on environment |
| "scan code for security vulnerabilities" | SonarQube / CodeQL (SAST) |
| "scan running application" | OWASP ZAP (DAST) |
| "audit dependency licenses/CVEs" | Dependabot / OWASP Dependency-Check (SCA) |
| "store large binary files in Git" | Git LFS |
| "migrate from TFVC to Git" | git-tfs / Azure DevOps import |
| "measure commit to production time" | Lead Time for Changes (DORA) |
| "measure recovery time from incidents" | Time to Restore Service (DORA) |
| "reduce KQL log query costs" | Adaptive sampling / data retention policies |
| "auto-detect anomalies without thresholds" | Smart Detection (App Insights) |
| "cross-team package sharing" | Azure Artifacts (organization-scoped feed) |
| "auto-scale build agents" | VMSS agent pool (Scale Set agents) |
| "deploy to multiple regions in sequence" | Deployment rings (Ring-based deployment) |

---

## High-Priority Topics by Weight

### Must Know (Build/Release = 40–45%)
- Complete YAML pipeline structure with all major features
- All deployment strategies with their tradeoffs
- Environments, approvals, and checks
- Service connections (types and when to use each)
- Templates and extends for pipeline governance
- Azure Artifacts feeds (scopes, upstream sources)
- Container builds and AKS deployments
- IaC with ARM, Bicep, and Terraform

### Important (Source Control = 15–20%)
- Branch strategies (especially GitFlow vs trunk-based)
- PR policies in Azure Repos
- Git LFS
- TFVC to Git migration

### Important (Security = 10–15%)
- Key Vault integration patterns
- SAST, DAST, SCA distinctions
- Container security
- Azure Policy effects

### Important (Instrumentation = 10–15%)
- KQL queries (write from scratch)
- Alert types and action groups
- Application Insights tables and telemetry types
- Release gates with Azure Monitor

### Know Well (Processes = 10–15%)
- DORA metrics (all four, with numbers)
- Azure Boards features
- Kanban WIP limits
- Value Stream Mapping concepts

---

## Study Timeline (3–4 weeks)

### Week 1: Foundation
- [ ] Complete Build Pipelines guide — write sample YAML by hand
- [ ] Set up Azure DevOps free org and create your first pipeline
- [ ] Practice deploying a sample app to App Service

### Week 2: Advanced Pipelines + Source Control
- [ ] Complete Release Pipelines guide — implement blue-green with slots
- [ ] Complete Source Control guide — practice PR policies
- [ ] Create multi-stage pipeline with approvals

### Week 3: Security + Instrumentation
- [ ] Complete Security guide — add Key Vault integration to pipeline
- [ ] Complete Instrumentation guide — write KQL queries in Log Analytics
- [ ] Set up Application Insights and explore the portal

### Week 4: Review + Practice
- [ ] Complete all practice questions in this repo
- [ ] Take a full practice exam (MeasureUp, Whizlabs)
- [ ] Review cheat sheet daily
- [ ] Focus on weak areas

---

## On Exam Day

1. **Read every word of the question** — "MOST appropriate," "LEAST expensive," "WITHOUT requiring" change the answer
2. **Eliminate obviously wrong answers** first
3. **Case studies**: Read the requirements before the scenario — it tells you what to look for
4. **Mark uncertain questions** and return — don't spend more than 2 min on any single question
5. **Trust your first instinct** — second-guessing often leads to wrong answers
6. **"Workload identity federation"** is almost always better than "service principal with secret"
7. **"Pipeline artifacts"** is almost always better than "build artifacts" when both are options
8. **"YAML pipeline"** is almost always better than "classic pipeline" for new scenarios

---

## Resources

- [Official Microsoft Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-400/)
- [Azure DevOps Labs](https://azuredevopslabs.com/) — hands-on exercises
- [Azure Pipelines documentation](https://learn.microsoft.com/en-us/azure/devops/pipelines/)
- [KQL quick reference](https://learn.microsoft.com/en-us/azure/data-explorer/kql-quick-reference)
- [MeasureUp Practice Tests](https://www.measureup.com/az-400-microsoft-azure-devops-solutions.html)
