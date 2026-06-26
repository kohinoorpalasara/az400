# Domain 5: Implement an Instrumentation Strategy (10–15%)

## Key Topics

1. [Azure Monitor Overview](#azure-monitor-overview)
2. [Application Insights](#application-insights)
3. [Log Analytics](#log-analytics)
4. [Alerts and Action Groups](#alerts-and-action-groups)
5. [Distributed Tracing](#distributed-tracing)
6. [Dashboards and Workbooks](#dashboards-and-workbooks)
7. [Monitoring in CI/CD Pipelines](#monitoring-in-cicd-pipelines)

---

## Azure Monitor Overview

```
Data Sources → Azure Monitor → Analysis / Action
  ├── Applications (App Insights)
  ├── Operating System (VM agents)
  ├── Azure Resources (platform metrics/logs)
  ├── Azure Subscription (Activity Log)
  └── Azure Tenant (Azure AD logs)
                ↓
    ┌───────────────────────┐
    │    Azure Monitor      │
    │  ┌────┐  ┌─────────┐ │
    │  │Metr│  │  Logs   │ │
    │  │ics │  │(LA Wksp)│ │
    │  └────┘  └─────────┘ │
    └───────────────────────┘
                ↓
    Analyze / Alert / Export
```

### Data Types
| Type | Description | Retention |
|---|---|---|
| Metrics | Numerical time-series (CPU %, requests/sec) | 93 days |
| Logs | Structured/unstructured text (KQL queryable) | 30 days default (configurable) |
| Activity Log | Subscription-level operations | 90 days |
| Resource Logs | Diagnostic logs from Azure resources | Configurable |

---

## Application Insights

Application Performance Monitoring (APM) for live applications.

### Key Capabilities
- **Request tracking**: HTTP requests, response times, failure rates
- **Dependency tracking**: SQL, HTTP calls to external services
- **Exception tracking**: Unhandled and handled exceptions
- **Custom events/metrics**: Business-level telemetry
- **Availability tests**: Ping tests, multi-step web tests
- **User behavior**: Page views, sessions, user flows
- **Live Metrics**: Real-time telemetry stream

### SDK Integration (.NET)
```csharp
// Program.cs
builder.Services.AddApplicationInsightsTelemetry(options => {
    options.ConnectionString = builder.Configuration["APPLICATIONINSIGHTS_CONNECTION_STRING"];
});
```

```csharp
// Custom telemetry
public class OrderService
{
    private readonly TelemetryClient _telemetry;
    
    public async Task PlaceOrder(Order order)
    {
        var startTime = DateTime.UtcNow;
        var timer = Stopwatch.StartNew();
        
        try {
            await _orderRepo.Save(order);
            
            // Custom event
            _telemetry.TrackEvent("OrderPlaced", new Dictionary<string, string> {
                ["CustomerId"] = order.CustomerId,
                ["Amount"] = order.Total.ToString()
            });
            
            // Custom metric
            _telemetry.TrackMetric("OrderValue", (double)order.Total);
        }
        catch (Exception ex) {
            _telemetry.TrackException(ex, new Dictionary<string, string> {
                ["OrderId"] = order.Id
            });
            throw;
        }
        finally {
            timer.Stop();
            // Custom dependency
            _telemetry.TrackDependency("Database", "SaveOrder", startTime, timer.Elapsed, true);
        }
    }
}
```

### Connection String vs Instrumentation Key
- **Connection String** (recommended): Contains endpoint info, more flexible
- **Instrumentation Key** (legacy): Being deprecated

```bash
# Set in App Service
az webapp config appsettings set \
  --resource-group MyRG \
  --name my-app \
  --settings APPLICATIONINSIGHTS_CONNECTION_STRING="InstrumentationKey=...;IngestionEndpoint=..."
```

### Sampling
Reduces telemetry volume while preserving statistical accuracy:
- **Adaptive sampling** (default): Automatically adjusts rate
- **Fixed-rate sampling**: Set percentage
- **Ingestion sampling**: Applied at the portal (after data arrives)

```json
{
  "ApplicationInsights": {
    "EnableAdaptiveSampling": false,
    "MaxTelemetryItemsPerSecond": 5
  }
}
```

### Application Map
Visualizes service topology and dependencies:
- Each node = one application component
- Edges = dependency calls
- Color = health (red = failures, yellow = warnings)

### Smart Detection
AI-based anomaly detection:
- Sudden increase in failure rates
- Abnormal rise in response times
- Memory leak detection
- Automatic alerting — no manual threshold configuration needed

---

## Log Analytics

Centralized log storage with KQL query language.

### Kusto Query Language (KQL) — Exam Essential

```kql
// Basic query: last 24h requests with >1s response time
requests
| where timestamp > ago(24h)
| where duration > 1000
| project timestamp, name, duration, resultCode
| order by duration desc

// Failed requests count by operation
requests
| where success == false
| summarize FailureCount=count() by name
| order by FailureCount desc

// Exception frequency by type
exceptions
| where timestamp > ago(7d)
| summarize Count=count() by type, outerMessage
| order by Count desc

// Availability trend
availabilityResults
| where timestamp > ago(30d)
| summarize AvailabilityRate=avg(success)*100 by bin(timestamp, 1d)
| render timechart

// Join custom events with requests
customEvents
| where name == "OrderPlaced"
| join kind=leftouter (requests | project operation_Id, duration) on operation_Id
| project timestamp, customDimensions, duration
```

### Log Analytics Workspace
- Central repository for all Azure Monitor logs
- One workspace per region recommended
- Data sources: VMs, App Insights, Azure resources, custom sources

### Diagnostic Settings
Route Azure resource logs to Log Analytics:
```bash
az monitor diagnostic-settings create \
  --name MyDiagSettings \
  --resource /subscriptions/<subId>/resourceGroups/MyRG/providers/Microsoft.Web/sites/my-app \
  --workspace /subscriptions/<subId>/resourceGroups/MyRG/providers/Microsoft.OperationalInsights/workspaces/my-workspace \
  --logs '[{"category": "AppServiceHTTPLogs", "enabled": true}]' \
  --metrics '[{"category": "AllMetrics", "enabled": true}]'
```

---

## Alerts and Action Groups

### Alert Types
| Type | Based On | Use Case |
|---|---|---|
| Metric alert | Metric threshold | CPU > 80% for 5 min |
| Log alert | KQL query | Error count > 10 in 15 min |
| Activity log alert | Azure operations | "Delete VM" operation |
| Smart detection alert | AI anomaly | Automatic, no config needed |

### Creating a Metric Alert
```bash
az monitor metrics alert create \
  --name 'High CPU Alert' \
  --resource-group MyRG \
  --scopes /subscriptions/<subId>/resourceGroups/MyRG/providers/Microsoft.Compute/virtualMachines/MyVM \
  --condition "avg Percentage CPU > 80" \
  --window-size 5m \
  --evaluation-frequency 1m \
  --action /subscriptions/<subId>/resourceGroups/MyRG/providers/Microsoft.Insights/actionGroups/DevOpsTeam \
  --severity 2
```

### Creating a Log Alert
```bash
az monitor scheduled-query create \
  --name 'High Error Rate' \
  --resource-group MyRG \
  --scopes /subscriptions/<subId>/resourceGroups/MyRG/providers/microsoft.insights/components/my-appinsights \
  --condition "count > 10" \
  --condition-query "exceptions | where timestamp > ago(15m)" \
  --evaluation-frequency 5m \
  --window-size 15m \
  --severity 1 \
  --action-groups /subscriptions/<subId>/resourceGroups/MyRG/providers/Microsoft.Insights/actionGroups/DevOpsTeam
```

### Action Groups
Define what happens when an alert fires:
- **Email/SMS/Push/Voice**: Notify people
- **Azure Function**: Run custom logic
- **Logic App**: Complex workflows
- **Webhook**: Call external systems (PagerDuty, OpsGenie)
- **ITSM connector**: ServiceNow, System Center
- **Automation Runbook**: Run Azure Automation

---

## Distributed Tracing

Track requests across multiple services.

### OpenTelemetry (Recommended)
```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSqlClientInstrumentation()
        .AddAzureMonitorTraceExporter(options => {
            options.ConnectionString = connectionString;
        }));
```

### Correlation IDs
- App Insights automatically propagates `traceparent` / `Request-Id` headers
- All telemetry from a single request shares the same `operation_Id`

```kql
// Trace a single user request across all services
union requests, dependencies, exceptions, traces
| where operation_Id == "abc123"
| order by timestamp asc
```

### Application Map
- Visualizes distributed dependencies
- Click any component to see its health metrics
- Identify bottlenecks across microservices

---

## Dashboards and Workbooks

### Azure Dashboards
- Shared across teams
- Pin metrics charts, log query results, resource status
- Export/import as JSON

### Azure Monitor Workbooks
- Interactive reports combining text, queries, parameters
- Templates available: App Performance, Failure Analysis, etc.

```kql
// Workbook parameter-driven query
requests
| where timestamp > {timeRange:start} and timestamp < {timeRange:end}
| where success == {successFilter}
| summarize RequestCount=count(), AvgDuration=avg(duration) by bin(timestamp, 1h)
| render timechart
```

### Grafana Integration
```bash
# Deploy Grafana in AKS
helm repo add grafana https://grafana.github.io/helm-charts
helm install grafana grafana/grafana \
  --set persistence.enabled=true \
  --set adminPassword='SecurePassword123!'
```

Azure Managed Grafana is GA — use for production.

---

## Monitoring in CI/CD Pipelines

### Release Gates with Azure Monitor
```yaml
# In release pipeline (classic or YAML) — configure in environment checks
# Check: Query Azure Monitor Alerts
# If active alerts exist, block deployment
```

### Post-Deployment Monitoring
```yaml
- stage: Monitor
  dependsOn: Deploy
  jobs:
    - job: WaitForStability
      pool: server
      steps:
        - task: AzureMonitor@1
          inputs:
            connectedServiceName: 'MyConnection'
            ResourceGroupName: 'MyRG'
            filterType: 'None'
```

### Availability Tests
```csharp
// Configure in Azure Portal:
// Application Insights → Availability → Add test
// Types:
// - URL ping test (simple HTTP check)
// - Standard test (TLS, response time, response codes)
// - Custom TrackAvailability (from code)

_telemetry.TrackAvailability(
    "My API Health",
    DateTimeOffset.UtcNow,
    TimeSpan.FromMilliseconds(200),
    "East US",
    success: true
);
```

---

## Exam Tips for Instrumentation

- **Application Insights** is the primary APM tool — know SDK integration and key telemetry types
- **KQL is heavily tested** — practice `summarize`, `project`, `where`, `join`, `render`
- **Connection String** is preferred over Instrumentation Key for App Insights
- **Adaptive sampling** reduces volume automatically without losing statistical validity
- **Smart Detection** uses AI — no alert rules needed for common anomalies
- **Log Analytics workspace** stores all logs; **Application Insights** stores app telemetry
- **Metric alerts** react faster; **Log alerts** are more flexible but have query latency
- **Action groups** define WHO gets notified and HOW — reusable across multiple alerts
- **Distributed tracing** links requests across services via `operation_Id`
- **Release gates** in Azure Pipelines can query Azure Monitor alerts before promoting deployments
- Know `availabilityResults`, `requests`, `dependencies`, `exceptions`, `traces`, `customEvents` tables
