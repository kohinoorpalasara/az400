# Domain 1: Configure Processes and Communications (10–15%)

## Key Topics

1. [Azure Boards and Work Item Tracking](#azure-boards-and-work-item-tracking)
2. [Agile Planning](#agile-planning)
3. [GitHub Issues and Projects](#github-issues-and-projects)
4. [DevOps Metrics](#devops-metrics)
5. [Feedback Mechanisms](#feedback-mechanisms)
6. [Notifications and Integrations](#notifications-and-integrations)

---

## Azure Boards and Work Item Tracking

### Work Item Types (Agile Process)
```
Epic
└── Feature
    └── User Story
        ├── Task
        └── Bug
```

### Process Templates
| Template | Work Items | Best For |
|---|---|---|
| Agile | Epic, Feature, User Story, Task, Bug | Scrum/Kanban teams |
| Scrum | Epic, Feature, PBI, Task, Bug | Formal Scrum |
| CMMI | Epic, Feature, Requirement, Task, Bug, Change Request | Formal/regulated |
| Basic | Epic, Issue, Task | Simple tracking |

### Linking Work Items to Code
- **In commit messages**: `AB#1234` links to work item 1234
- **In PR descriptions**: `AB#1234 Fixed` or `Fixes AB#1234`
- **Automatically transition**: Configure to close work items on PR merge

```bash
# Git commit with work item link
git commit -m "Fix login timeout issue

AB#4521 - resolves login session expiry bug"
```

### Queries and Charts
```
# Example query: Active bugs assigned to me
Work Item Type = Bug
AND State <> Closed
AND Assigned To = @Me
AND Area Path = MyProject\Backend
```

### Team Capacity Planning
- Set capacity per sprint (hours/day per person)
- Account for days off
- Balance work across team members in sprint planning

---

## Agile Planning

### Sprint Ceremonies
| Ceremony | Purpose | Frequency |
|---|---|---|
| Sprint Planning | Select PBIs, create tasks | Start of sprint |
| Daily Standup | Sync, unblock | Daily |
| Sprint Review | Demo to stakeholders | End of sprint |
| Retrospective | Process improvement | End of sprint |
| Backlog Refinement | Estimate, clarify | Mid-sprint |

### Definition of Done (DoD)
Team agreement on what "done" means:
- Code reviewed and approved
- Unit tests written and passing
- Integration tests passing
- Documentation updated
- Deployed to staging
- No critical security findings

### Definition of Ready (DoR)
Criteria before a story enters a sprint:
- Acceptance criteria defined
- Estimated (story points)
- Dependencies identified
- UI mockups available (if UI work)

### Velocity and Capacity
- **Velocity**: Story points completed per sprint (historical average)
- **Capacity**: Available hours this sprint
- Use velocity to predict future delivery dates

### Kanban Boards
- **WIP limits**: Cap work in progress per column to reduce multitasking
- **Lead time**: From item creation to completion
- **Cycle time**: From work started to completion
- **Cumulative Flow Diagram (CFD)**: Shows flow and bottlenecks

---

## GitHub Issues and Projects

### Issue Templates
```markdown
<!-- .github/ISSUE_TEMPLATE/bug_report.md -->
---
name: Bug Report
about: Create a report to help us improve
labels: bug
---

## Describe the bug
<!-- Clear description of what the bug is -->

## To Reproduce
1. Go to '...'
2. Click on '...'
3. See error

## Expected behavior
<!-- What you expected to happen -->

## Environment
- OS: [e.g. Windows 11]
- Browser: [e.g. Chrome 120]
- Version: [e.g. 2.1.0]
```

### GitHub Projects (v2)
- Kanban-style board with custom fields
- Auto-close issues linked to merged PRs
- Roadmap view for timeline planning
- Insights: burnup/burndown charts

### Labels and Milestones
```bash
# Create labels via GitHub CLI
gh label create "priority: high" --color FF0000 --description "High priority items"
gh label create "area: backend" --color 0075ca

# Create milestone
gh api repos/myorg/myrepo/milestones \
  --method POST \
  --field title="v2.0" \
  --field due_on="2024-12-31T00:00:00Z"
```

---

## DevOps Metrics

### DORA Metrics (Key Exam Topic)
The four key metrics from the DevOps Research and Assessment team:

| Metric | Definition | Elite | High | Medium | Low |
|---|---|---|---|---|---|
| **Deployment Frequency** | How often you deploy to production | Multiple/day | Weekly | Monthly | < Monthly |
| **Lead Time for Changes** | Commit to production deploy | < 1 hour | 1 day – 1 week | 1 week – 1 month | > 6 months |
| **Change Failure Rate** | % of deploys causing incidents | 0–15% | 16–30% | 16–30% | 16–30% |
| **Time to Restore Service** | Mean time to recover from failure | < 1 hour | < 1 day | 1 day – 1 week | > 6 months |

### Other Important Metrics

| Metric | Formula | Goal |
|---|---|---|
| Mean Time to Detect (MTTD) | Avg time from incident start to detection | Minimize |
| Mean Time to Repair (MTTR) | Avg time from detection to resolution | Minimize |
| Mean Time Between Failures (MTBF) | Avg time between incidents | Maximize |
| Cycle Time | Work started → Done | Minimize |
| Throughput | Stories completed per sprint | Stable/increasing |
| Technical Debt Ratio | Remediation time / Development time | < 5% |

### Flow Metrics
- **Flow Velocity**: Work items completed per time period
- **Flow Efficiency**: Active time / Total elapsed time
- **Flow Load**: Work in progress
- **Flow Distribution**: Split across value streams

---

## Feedback Mechanisms

### Shift-Right Testing
- Production testing with real user traffic
- A/B testing to compare feature variants
- Chaos engineering to test resilience
- Synthetic monitoring (availability tests)

### User Feedback Integration
- **Azure DevOps Feedback**: Extension for capturing user feedback during sessions
- **Application Insights User Flows**: Visualize navigation paths
- **Usability testing**: Link to work items from feedback

### InnerSource
- Applying open-source practices to internal development
- Contribution guidelines, CONTRIBUTING.md
- Inner source portals (GitHub Enterprise, Azure DevOps)
- Cross-team visibility and reuse

### Value Stream Mapping
Identify waste in the delivery process:
```
Idea → Backlog → Development → Review → Testing → Deploy → Production
  ↑         ↑          ↑          ↑          ↑
Waste:  Long wait   Context    Rework    Manual
       times       switching            gates
```

---

## Notifications and Integrations

### Azure DevOps Notifications
- **Personal subscriptions**: Individual alerts (PR assigned to you)
- **Team subscriptions**: Team-level alerts
- **Custom notifications**: KQL-based work item alerts

```bash
# Configure notification via CLI
az devops service-endpoint list --organization https://dev.azure.com/myorg
```

### Microsoft Teams Integration
```yaml
# Azure DevOps → Project Settings → Service Hooks → Teams
# Triggers:
# - Build completed
# - Release deployment completed
# - Work item created/updated
# - PR created/updated
```

### Slack Integration
- Azure DevOps Slack app from Marketplace
- GitHub Slack app: `/github subscribe org/repo`
- Notify on: push, PR, issue, check failure

### Service Hooks (Webhooks)
```json
// Example: Trigger on build completion
{
  "publisherId": "tfs",
  "eventType": "build.complete",
  "resourceVersion": "1.0",
  "consumerId": "webHooks",
  "consumerActionId": "httpRequest",
  "publisherInputs": {
    "buildStatus": "Failed",
    "definitionName": "MyApp-CI"
  },
  "consumerInputs": {
    "url": "https://hooks.example.com/notify"
  }
}
```

---

## Exam Tips for Processes & Communications

- **DORA metrics** are almost always tested — know all four definitions and their elite benchmarks
- **AB#<id>** syntax links Azure Boards work items to commits/PRs
- **Definition of Done** is a team agreement; **Definition of Ready** is backlog entry criteria
- **WIP limits** in Kanban reduce context-switching and improve flow
- **Lead Time for Changes** starts at commit, ends at production deployment
- **MTTR** (Time to Restore) is the recovery speed metric; **MTBF** is the reliability metric
- **Azure DevOps process templates**: Agile, Scrum, CMMI, Basic — Agile is most common on exam
- **Service hooks** send Azure DevOps events to external systems (Teams, Slack, webhooks)
- **InnerSource** = open-source practices within an organization
- **Velocity** (points/sprint) is used for sprint planning capacity forecasting
