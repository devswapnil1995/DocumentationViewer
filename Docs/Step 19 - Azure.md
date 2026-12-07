## Azure Functions

**Azure Functions** = serverless, event-driven compute. Azure manages the hosting/execution environment and the function runs in response to a trigger.

```text
Trigger/Event → Function → Azure-managed execution
```

### Azure Functions vs ASP.NET Core API

| ASP.NET Core API | Azure Functions |
|---|---|
| Continuously hosted application | Event-driven execution |
| Controllers/endpoints | Functions/triggers |
| Good for APIs and long-running application processes | Good for specific event-driven workloads |
| Application manages its structure | Azure provides the Function runtime |

**Do not say:** Azure Functions replaces ASP.NET Core. They solve different problems.

### Triggers

Every Function has **one trigger** — the event that starts execution.

| Trigger | Typical use |
|---|---|
| HTTP | Lightweight API/webhook |
| Timer | Scheduled jobs |
| Service Bus | Async message processing |
| Queue Storage | Queue processing |
| Blob Storage | Blob/file events |
| Event Grid | Event-driven integration |
| Event Hubs | Event/stream processing |
| Cosmos DB | Database change events |

**Interview examples:**
- HTTP Trigger → lightweight API
- Service Bus Trigger → asynchronous processing
- Timer Trigger → cleanup/report/batch job

### Trigger vs Binding

- **Trigger** = what starts the Function.
- **Binding** = how the Function connects to input/output resources.

```text
Trigger → Function → Input/Output bindings
```

- Input binding → read data
- Output binding → write data

### .NET Azure Functions

For modern .NET Functions, use the **isolated worker model**.

Benefits:
- Normal .NET dependency injection
- Middleware support
- Independent .NET versioning

```bash
func init MyFunctionApp --worker-runtime dotnet-isolated
```

Basic HTTP Function:

```csharp
[Function("Hello")]
public HttpResponseData Run(
    [HttpTrigger(AuthorizationLevel.Function, "get")] HttpRequestData req)
{
    var response = req.CreateResponse(HttpStatusCode.OK);
    response.WriteString("Hello from Azure Function!");
    return response;
}
```

**Dependency Injection**

```csharp
// Program.cs
builder.Services.AddScoped<IOrderService, OrderService>();

public class OrderFunction
{
    private readonly IOrderService _orderService;

    public OrderFunction(IOrderService orderService)
    {
        _orderService = orderService;
    }
}
```

---

**Important Function Scenarios**

—> `Function + Service Bus`

```text
Order Service
    ↓
OrderCreated
    ↓
Azure Service Bus
    ↓
Payment Function
```

```csharp
[Function("ProcessPayment")]
public async Task Run(
    [ServiceBusTrigger("orders", Connection = "ServiceBusConnection")]
    string message)
{
    // Process message
}
```

Why use it?

```text
Order API
   ↓
Save Order
   ↓
Publish OrderCreated
   ↓
Service Bus
   ├── Payment Function
   ├── Notification Function
   └── Invoice Function
```

Benefits:
- Asynchronous communication
- Message broker
- Load leveling
- Retry
- Dead-letter queue (DLQ)
- Event-driven architecture
- Supports idempotent consumers

—> `Function + Timer`

Use Timer Trigger for scheduled work.

```csharp
[Function("Cleanup")]
public async Task Run(
    [TimerTrigger("0 0 2 * * *")] TimerInfo timer)
{
    await cleanupService.CleanupAsync();
}
```

Typical uses:
- Scheduled reports
- Cleanup
- Data synchronization
- Batch jobs
- Periodic processing

—> `Function + Blob`

```text
File uploaded
    ↓
Blob Storage
    ↓
Blob Trigger
    ↓
Azure Function
    ↓
Process file
```

**Function vs BackgroundService**

**BackgroundService:** runs inside your ASP.NET Core application; you manage the hosting/application lifecycle.

**Azure Function:** Azure manages the execution environment and is better suited to event-driven, scheduled, queue, webhook, and integration workloads.

Choose BackgroundService when work is tightly coupled to a continuously running ASP.NET Core application or needs long-running process behavior that does not fit the Functions execution model.

**Function vs Microservice**

- **Microservice** = architectural/business boundary.
- **Function** = serverless execution unit.

```text
Payment Microservice
       ↓
Azure Functions
```

A Function is **not automatically a microservice**.

**Hosting Plans**

Know the major options:
- Flex Consumption
- Consumption
- Premium
- Dedicated/App Service
- Container Apps

Interview-level understanding:

```text
Consumption/Flex Consumption → serverless / scale with demand
Premium → more control / warm instances
Dedicated → App Service infrastructure
```

Do not memorize pricing unless asked.

**Cold Start**

When an inactive Function needs a new instance:

```text
Request
  ↓
No active instance
  ↓
Start instance
  ↓
Execute
```

The startup delay is called **cold start**. Hosting choices such as Premium can help when cold-start latency matters.

---

**Durable Functions**

Durable Functions support **stateful, long-running workflows** in a serverless environment. They can manage state, checkpoints, retries, and recovery.

```text
Orchestrator
    ↓
Activity 1
    ↓
Activity 2
    ↓
Activity 3
    ↓
Complete
```

Example:

```text
Create Order
    ↓
Process Payment
    ↓
Reserve Inventory
    ↓
Generate Invoice
    ↓
Send Notification
```

**Durable Functions vs Saga**

**Saga** = distributed transaction/business workflow pattern.

**Durable Functions** = Azure technology for orchestrating stateful serverless workflows.

```text
Saga = pattern
Durable Functions = technology
```

A Durable Function can orchestrate a workflow that follows Saga-like business logic, but the two concepts are not identical.

---

**Function in Clean Architecture / Modular Monolith**

A Function should be a **thin entry point**. Business logic belongs in Application services.

Recommended structure:

```text
MyCompany.sln
├── MyCompany.Web
├── MyCompany.Application
├── MyCompany.Domain
├── MyCompany.Infrastructure
└── MyCompany.Functions
```

```text
                 Application Layer
                  /             \
                 ↓               ↓
        ASP.NET Core         Azure Function
             ↓                    ↓
           HTTP                  Timer/Event
```

The Function can share appropriate Domain/Application/Infrastructure components with the existing application.

**Thin Function**

```csharp
public class NameAddressSyncFunction
{
    private readonly INameAddressSyncService _syncService;

    public NameAddressSyncFunction(INameAddressSyncService syncService)
    {
        _syncService = syncService;
    }

    [Function("NameAddressSync")]
    public async Task Run(
        [TimerTrigger("0 0 0 * * *")] TimerInfo timer)
    {
        await _syncService.SyncAsync();
    }
}
```

The Function should mainly do:

```text
Trigger → Application Service
```

Do **not** put hundreds of lines of business logic inside the Function.

**Timer CRON**

Azure Functions Timer Trigger uses a six-field NCRONTAB expression:

```text
0 0 0 * * *
│ │ │ │ │ │
│ │ │ │ │ └─ Day of week
│ │ │ │ └─── Month
│ │ │ └───── Day
│ │ └─────── Hour
│ └───────── Minute
└─────────── Second
```

`0 0 0 * * *` = every day at midnight.

For environment-specific schedules:

```csharp
[TimerTrigger("%NameAddressSyncSchedule%")]
```

Then configure the value in Function App settings.

---

**Application Service / Processing Pattern**

Example service:

```csharp
public interface INameAddressSyncService
{
    Task SyncAsync(CancellationToken cancellationToken);
}
```

Typical flow:

```text
Timer Trigger
    ↓
Application Service
    ↓
Fetch eligible records
    ↓
Validate
    ↓
Map DTO
    ↓
Call external API
    ↓
Update status
```

**Important Practices**

**Fetch only eligible records:**

```csharp
var records = await _repository
    .GetPendingRecordsAsync(cancellationToken);
```

Avoid loading unnecessary records.

**CancellationToken:** pass it through database and HTTP calls.

**Logging:** log execution start, record count, success/failure, and completion.

**Execution/Correlation ID:** use one ID per Function execution so logs can be correlated.

```csharp
var executionId = Guid.NewGuid();
```

**One-record failure:** do not necessarily fail the entire batch. Log the failed record and use a retry/status strategy appropriate to the business requirement.

---

**Retry + Idempotency**

For external API failures:

```text
Function
   ↓
External API
   ↓
503
   ↓
Retry
```

Modern .NET HTTP clients can use the standard resilience handler:

```csharp
builder.Services
    .AddHttpClient<IContentManagerService, ContentManagerService>()
    .AddStandardResilienceHandler();
```

**Critical:** Retry should be combined with **idempotency**. If the first request succeeded but the response was lost, an unsafe retry can create a duplicate.

Key interview phrase:

> Retry + idempotency must be considered together.

---

**Configuration & Secrets**

Do not hardcode connection strings, passwords, or keys.

Local:

```text
local.settings.json
```

Azure:

```text
Function App Settings / Environment Variables
```

Example:

```text
ContentManager__BaseUrl
ConnectionStrings__AppDb
```

`__` represents configuration hierarchy.

For secrets, prefer:

```text
Application
    ↓
Managed Identity
    ↓
Azure Key Vault
    ↓
Secrets
```

---

**Production Architecture — Scheduled Sync**

```text
Existing Modular Monolith

Angular
   ↓
ASP.NET Core
   ↓
Application DB

                 ↓
          Azure Function App
                 ↓
           Timer Trigger
                 ↓
       NameAddressSyncService
              /       \
             ↓         ↓
       Validation   Idempotency
              \       /
                 ↓
          Content Manager API
```

Monitoring:

```text
Azure Function
    ↓
Application Insights
    ↓
Azure Monitor
    ↓
Logs / Metrics / Exceptions / Traces
```

---

**Event-Driven Document Processing**

A useful enterprise architecture from the document:

```text
User
  ↓
Angular
  ↓
ASP.NET Core API
  ↓
Document Central
  ├── Metadata → Database
  └── File → Azure Blob Storage
                    ↓
                 Event Grid
                    ↓
                Service Bus
                    ↓
              Azure Function
                /         \
               ↓           ↓
         SharePoint    Content Manager
```

**Azure Resources**

```text
Resource Group
├── Storage Account / Blob Container
├── Event Grid
├── Service Bus Namespace / Queue
├── Function App
├── Application Insights
└── Key Vault (if required)
```

Potential networking components for private systems:

```text
VNet
Private Endpoint
VPN / ExpressRoute
Firewall / DNS configuration
```

***Why Blob Storage?***

Store the actual document in Blob Storage rather than putting large binary content into Service Bus.

Message should contain a reference/metadata:

```json
{
  "documentId": "1001",
  "blobContainer": "documents",
  "blobName": "1001/Contract.pdf",
  "fileName": "Contract.pdf"
}
```

**Document Upload Flow**

```text
API
 ↓
Validate request
 ↓
Create DB record
 ↓
Upload file to Blob
 ↓
Save Blob reference
 ↓
Return document ID
```

**Typical DB fields:**

```text
Document
----------------
Id
FileName
ContentType
BlobContainer
BlobName
Status
CreatedAt
ProcessingStatus
```

**Blob SDK**

```bash
dotnet add package Azure.Storage.Blobs
```

Use an abstraction such as:

```csharp
public interface IDocumentStorageService
{
    Task<string> UploadAsync(
        Stream file,
        string fileName,
        string contentType,
        CancellationToken cancellationToken);
}
```

Prefer Managed Identity in production instead of storage account keys.

---

**Event Grid + Service Bus**

Blob creation can produce a `BlobCreated` event:

```text
Blob Storage
    ↓ BlobCreated
Event Grid
    ↓
Service Bus Queue
    ↓
Azure Function
```

**Why Service Bus?**

If the downstream system is unavailable:

```text
Blob
 ↓
Event Grid
 ↓
Service Bus Queue
 ↓
Function
 ↓
Content Manager unavailable
```

The message can remain available for later processing according to the queue/retry configuration.

Benefits:
- Durable messaging
- Retry
- Dead-letter queue
- Load leveling
- Multiple consumers

**Delayed Processing**

For a required 2–3 minute delay, do **not** use:

```csharp
Task.Delay(TimeSpan.FromMinutes(3));
```

Use **Service Bus scheduled delivery**:

```text
Event Grid
   ↓
Scheduled Service Bus message
   ↓
2–3 minutes
   ↓
Message becomes available
   ↓
Function processes it
```

---

**Document Processing Function**

Keep the Function thin:

```csharp
public class DocumentProcessingFunction
{
    private readonly IDocumentProcessingService _service;

    public DocumentProcessingFunction(IDocumentProcessingService service)
    {
        _service = service;
    }

    [Function("DocumentProcessing")]
    public async Task Run(
        [ServiceBusTrigger("document-processing", Connection = "ServiceBus")]
        string message)
    {
        await _service.ProcessAsync(message);
    }
}
```

Processing service:

```text
Service Bus Trigger
      ↓
DocumentProcessingService
      ↓
Check document status
      ↓
Check idempotency
      ↓
Download Blob
      ↓
Upload to SharePoint
      ↓
Upload to Content Manager
      ↓
Update processing status
```

Message should contain metadata/reference, not the binary file.

```csharp
public interface IDocumentProcessingService
{
    Task ProcessAsync(
        DocumentProcessingMessage message,
        CancellationToken cancellationToken);
}
```

External integrations should be behind abstractions:

```text
DocumentProcessingService
   ├── IBlobStorageService
   ├── ISharePointService
   └── IContentManagerService
```

---

### Deployment & Production

***Local → Azure***

```text
Developer
   ↓
Git / Pull Request
   ↓
Build
   ↓
Unit Tests
   ↓
Security / Quality Checks
   ↓
Package
   ↓
Deploy Dev
   ↓
Test
   ↓
Deploy QA
   ↓
Deploy Production
```

**Function App**

A Function App is the deployment/scaling boundary for the Functions it contains; Functions in the same Function App are deployed and scaled together.

Typical resources:

```text
Resource Group
├── Function App
├── Storage Account
└── Application Insights
```

Choose runtime/hosting/networking based on workload, execution duration, scaling, cost, and organizational requirements.

**Network Access**

If DB or external systems are private:

```text
Function
   ↓
VNet / Private Connectivity
   ↓
Private Endpoint / VPN / ExpressRoute
   ↓
Private resource
```

Also consider firewall rules and DNS.

---
---

## Managed Identity

***What problem does it solve?***

Without Managed Identity:

```text
Application
   ↓
Storage Key / Password / Connection Secret
   ↓
Azure Resource
```

Problems:
- Secrets must be stored
- Secrets can leak
- Rotation is required
- Risk of accidental source-control commits

With Managed Identity:

```text
Azure Application
      ↓
Managed Identity
      ↓
Microsoft Entra ID
      ↓
Access Token
      ↓
Azure Resource
      ↓
RBAC permission check
```

**Mental model:** Managed Identity is an Azure-managed identity/service identity for an application.

**System-assigned vs User-assigned**

| System-assigned | User-assigned |
|---|---|
| Tied to one Azure resource | Separate identity resource |
| Created/managed with resource | Can be attached to multiple resources |
| Deleted with resource | Lifecycle is independent |

Important: **Creating an identity does not automatically grant access.**

You still need Azure RBAC role assignments on the target resource.

---

**Azure RBAC**

Example:

```text
Function App Managed Identity
          ↓
Storage Account
          ↓
Access Control (IAM)
          ↓
Role Assignment
          ↓
Storage Blob Data Reader
```

Typical roles from the scenario:

```text
Blob Storage → Storage Blob Data Reader / Contributor
Service Bus  → appropriate Data Receiver role
Key Vault    → Key Vault Secrets User
```

RBAC role assignments can be scoped at appropriate levels:

```text
Management Group
      ↓
Subscription
      ↓
Resource Group
      ↓
Resource
```

**Identity authenticates; RBAC authorizes.**

---

**Managed Identity with .NET**

Install:

```bash
dotnet add package Azure.Identity
```

Use:

```csharp
using Azure.Identity;

var credential = new DefaultAzureCredential();
```

Example Blob client:

```csharp
var blobServiceClient = new BlobServiceClient(
    new Uri(configuration["Storage:BlobServiceUri"]!),
    new DefaultAzureCredential());

var containerClient =
    blobServiceClient.GetBlobContainerClient("documents");

var blobClient =
    containerClient.GetBlobClient("1001/Contract.pdf");

var response =
    await blobClient.DownloadStreamingAsync();
```

No storage account key is required in the application code.

**DefaultAzureCredential**

The same application code can work in both environments:

```text
LOCAL
.NET Application
      ↓
DefaultAzureCredential
      ↓
Developer credential
(Azure CLI / Visual Studio)

AZURE
Azure Function / App Service
      ↓
DefaultAzureCredential
      ↓
Managed Identity
```

Microsoft Entra ID issues the token; the target Azure resource validates the token and RBAC permissions.

---

**Authentication vs Managed Identity**

Do not confuse these two scenarios.

**User → API authentication**

Example:

```text
Angular
   ↓
Microsoft Entra ID / JWT
   ↓
ASP.NET Core API
```

This answers:

> Who is the user and are they authenticated?

**API → Azure resource authentication**

Example:

```text
ASP.NET Core / Function
   ↓
Managed Identity
   ↓
Microsoft Entra ID
   ↓
Azure Storage / Key Vault / Service Bus
```

This answers:

> Can this application securely access the Azure resource?

You can use both in the same application.

---

**Final Architecture to Remember**

```text
                         USER
                           ↓
                        Angular
                           ↓
                    ASP.NET Core API
                           ↓
                    Document Central
                     /             \
                    ↓               ↓
               Metadata DB      Blob Storage
                                    ↓
                                Event Grid
                                    ↓
                              Service Bus
                                    ↓
                           Azure Function
                            /           \
                           ↓             ↓
                     SharePoint    Content Manager

Authentication / Azure access:

Function / API
      ↓
Managed Identity
      ↓
Microsoft Entra ID
      ↓
Access Token
      ↓
Azure Resource
      ↓
RBAC

Monitoring:

Function
   ↓
Application Insights
   ↓
Azure Monitor
```

**Must Remember**

1. Function = event-driven execution.
2. Trigger starts the Function; binding connects resources.
3. Keep Functions thin; business logic belongs in Application services.
4. Service Bus = durable asynchronous messaging.
5. Blob Storage = large file/object storage.
6. Event Grid = event notification/routing.
7. Durable Functions = stateful serverless workflows.
8. Saga = distributed transaction pattern.
9. Retry must be considered with idempotency.
10. Managed Identity removes the need to store Azure credentials.
11. Entra ID authenticates; RBAC authorizes.
12. `DefaultAzureCredential` supports local developer credentials and Azure Managed Identity.
13. Use Key Vault/identity-based access instead of hardcoded secrets.
14. Use Application Insights/Azure Monitor for production observability.
------
---------

## Azure Service Bus

**What is it?**  
Azure Service Bus is a **message broker** used for **asynchronous communication** between applications/services.

Instead of Service A directly calling Service B and waiting, Service A puts a message in Service Bus, and Service B processes it later.

### Simple Example

**Booking + Payment**

```text
User
 ↓
Booking API
 ↓
Azure Service Bus
 ↓
Payment Service
 ↓
Payment processed
```

For example, when a user books a ticket:

1. Booking API creates the booking.
2. Booking API sends a `PaymentRequired` message to Service Bus.
3. Booking API can return quickly without waiting for payment processing.
4. Payment Service reads the message.
5. Payment Service processes the payment.
6. Payment Service can publish another message like `PaymentCompleted`.

**Main benefit:** Services are **loosely coupled** and processing can happen asynchronously.

---

## Queue vs Topic

### 1. Queue

Use a **Queue when one message should be processed by one consumer/service**.

```text
Producer
   ↓
 Queue
   ↓
Consumer
```

Example:

```text
Order API
   ↓
Order Queue
   ↓
Order Processing Service
```

If there are multiple instances of Order Processing Service, they can share the queue and **one instance processes a particular message**.

**Think:**  
> "I have a task, and I want one worker to process it."

---

### 2. Topic

Use a **Topic when one message needs to go to multiple consumers**.

```text
                → Payment Service
Producer → Topic → Email Service
                → Notification Service
```

Example:

```text
Order Created
      ↓
   Topic
   / | \
  /  |  \
Payment Email Inventory
```

Each subscriber gets its **own copy** of the message.

**Think:**  
> "I have an event, and multiple services are interested in it."

---

## Easy Interview Difference

| Queue | Topic |
|---|---|
| One message → one consumer | One message → multiple subscribers |
| Point-to-point | Publish/Subscribe |
| Good for tasks/commands | Good for events |
| Example: Process Payment | Example: Order Created |

### Remember this

> **Queue = One-to-one**  

> **Topic = One-to-many**

And your first statement can be corrected to:

> **"I have a message/event that I don't want to send directly to another service. I put it into Azure Service Bus, and the interested consumer/subscriber processes it asynchronously."**


Think of **Azure Service Bus whenever you don't want two services to depend on each other communicating synchronously**.

---

### When should I use Azure Service Bus?

#### 1. Long-running processing
When an operation takes time and the user doesn't need to wait.

**Example:**
```text
User uploads document
        ↓
API → Service Bus → Background Service
                    ↓
                Process document
```

API can respond immediately while processing happens in the background.

---

#### 2. Payment / Order processing

```text
Order API
   ↓
Service Bus
   ↓
Payment Service
   ↓
Inventory Service
```

Useful when payment, inventory, invoice, etc. should be processed asynchronously.

---

#### 3. One event → multiple services

Use **Topic** when multiple services need to know about something.

```text
Order Created
     ↓
   Topic
   ├── Payment Service
   ├── Inventory Service
   └── Notification Service
```

Each subscriber can process the event independently.

---

#### 4. Handle traffic spikes

Suppose your application normally receives 100 requests/sec but suddenly gets 10,000.

Instead of processing everything immediately:

```text
10,000 requests
      ↓
 Service Bus Queue
      ↓
Workers process gradually
```

The queue acts as a **buffer** and prevents your backend from getting overloaded.

---

#### 5. Reliable communication

If the consumer service is temporarily down:

```text
Order API
   ↓
Queue
   ↓
Payment Service ❌ temporarily down
```

The message can remain in the queue and be processed when the service becomes available.

This is one of the important reasons to use a message broker.

---

### When NOT to use it?

Don't use Service Bus for every API call.

If you need an **immediate response**, normal synchronous communication is usually better:

```text
Angular → API → Database → Response
```

For example, fetching a user's profile doesn't need Service Bus.

| | Azure Service Bus | RabbitMQ | Kafka |
|---|---|---|---|
| Main purpose | Enterprise messaging | Message broker | Event streaming |
| Queue | ✅ | ✅ | Similar concept via partitions |
| Pub/Sub | ✅ Topic | ✅ Exchange | ✅ |
| Async processing | ✅ | ✅ | ✅ |
| Message acknowledgment | ✅ | ✅ | ✅ |
| Best for | Azure enterprise apps | General distributed apps | High-volume event streaming |
| Managed by Azure | ✅ | ❌ Usually you manage/deploy it | ❌ Unless using managed Kafka |

---------

### What is a Trigger?

A **trigger is something that starts/execut es a piece of code when a particular event happens.**

Think:

> **"When X happens → start my function/process."**

For example:

```text
Message arrives
      ↓
   Trigger
      ↓
Azure Function executes
```

### How Service Bus + Trigger work together

A very common Azure architecture is:

```text
Order API
    ↓
Azure Service Bus Queue
    ↓
Service Bus Trigger
    ↓
Azure Function
    ↓
Process Order
```

Here:

- **Service Bus Queue** → stores the message.
- **Service Bus Trigger** → detects that a message is available.
- **Azure Function** → executes your business logic.

So the trigger basically says:

> **"Whenever a message arrives in this Service Bus queue, run this Azure Function."**

### Example

Suppose your booking API sends:

```json
{
  "BookingId": 123,
  "UserId": 50,
  "Amount": 500
}
```

to Service Bus.

Then you have an Azure Function:

```csharp
[Function("ProcessPayment")]
public async Task Run(
    [ServiceBusTrigger("payment-queue", Connection = "ServiceBusConnection")]
    string message)
{
    // Process payment
}
```

Flow:

```text
Booking API
     │
     │ message
     ▼
Service Bus Queue
     │
     │ message arrives
     ▼
Service Bus Trigger
     │
     ▼
Azure Function
     │
     ▼
Payment processing
```

### Important distinction

**Service Bus is the messaging service.**

**Trigger is what starts your code when something happens.**

Triggers can be for many things, not just Service Bus:

```text
HTTP request       → HTTP Trigger
Timer              → Timer Trigger
Service Bus message → Service Bus Trigger
Blob uploaded       → Blob Trigger
Queue message       → Queue Trigger
```

### Interview shortcut

Remember:

> **Service Bus = carries/stores the message.**  

> **Trigger = detects the event and starts execution.**

And **Service Bus + Azure Function + Service Bus Trigger** is a very common Azure serverless pattern.

-----
## Azure Functions — Simple Notes

### What is Azure Function?

**Azure Functions is a serverless compute service** where you write a small piece of code that runs when a particular event/trigger occurs.

You don't need to manage the server yourself.

> **Something happens → Trigger → Function runs → Work is done**

---

### When should I use Azure Functions?

### 1. Background / asynchronous processing

Very common with **Service Bus**.

```text
Order API
   ↓
Service Bus Queue
   ↓
Service Bus Trigger
   ↓
Azure Function
   ↓
Process Order
```

Use it when processing doesn't need to happen inside the user's API request.

---

### 2. Scheduled jobs

For tasks that need to run at a specific time.

Example:

> Every night at 2 AM, generate reports.

```text
Timer Trigger
     ↓
Azure Function
     ↓
Generate Report
```

Examples:
- Daily cleanup
- Send reminders
- Generate reports
- Delete expired data

---

### 3. File processing

When a file is uploaded to Azure Blob Storage:

```text
File uploaded
     ↓
Blob Trigger
     ↓
Azure Function
     ↓
Process file
```

Example:
- Resize image
- Read CSV
- Process uploaded document

---

### 4. Lightweight APIs

Azure Functions can also expose HTTP endpoints.

```text
Angular
   ↓
HTTP Trigger
   ↓
Azure Function
   ↓
Response
```

Good for **small/simple APIs**, webhooks, integrations, etc.

For a large business API, though, **Azure App Service / ASP.NET Core Web API** is often more appropriate.

---

### 5. Event-driven processing

When something happens in another Azure service, a Function can react to it.

For example:

```text
Event
  ↓
Trigger
  ↓
Function
  ↓
Business logic
```

This is the main idea behind Azure Functions.

---

### Important triggers

| Trigger | Function runs when... | Example |
|---|---|---|
| **HTTP** | HTTP request arrives | API / webhook |
| **Timer** | Scheduled time arrives | Daily cleanup |
| **Service Bus** | Message arrives | Process payment |
| **Blob Storage** | Blob/file event occurs | Process uploaded file |
| **Queue Storage** | Queue message arrives | Background processing |
| **Event Grid** | Event occurs | React to Azure events |
| **Event Hubs** | Event/stream arrives | Telemetry/log processing |

---

### Binding

**Connects the Function to another service without writing all the connection code yourself.**

For example:

```text
Function
   ↓
Output Binding
   ↓
Blob Storage
```

So remember:

> **Trigger = What starts my function?**

> **Binding = What does my function read/write/connect to?**

---

## When NOT to use Azure Functions?

Don't automatically use Functions for everything.

If you have:

- Large/complex ASP.NET Core Web API
- Many controllers/endpoints
- Complex business logic
- Long-running application processes
- Need complete control over application/server configuration

then **ASP.NET Core + Azure App Service** may be a better fit.

```text
HTTP Trigger       → API/Webhook
Timer Trigger      → Scheduled job
Service Bus Trigger → Background processing
Blob Trigger       → File processing
Event Grid Trigger → React to events
```
-------

### Your company scenario

From what you remember:

```text
User uploads file
      ↓
Temporary location
      ↓
After 2–3 minutes
      ↓
Check file type
      ↓
 ┌────┼───────────┐
 ↓    ↓           ↓
Blob SharePoint Content Management
```

This could be implemented using several Azure services.

---

### Option 1 — Service Bus + Azure Function

This is probably the easiest architecture to understand.

```text
             Upload File
                 ↓
        Temporary Storage
                 ↓
          Create Message
                 ↓
          Azure Service Bus
                 ↓
       Service Bus Trigger
                 ↓
          Azure Function
                 ↓
       Check File Type
          /      |      \
         ↓       ↓       ↓
       Blob  SharePoint  CMS
```

### What happens?

When the file is uploaded:

**Step 1 — Upload**

File goes into some temporary storage.

```text
uploads/
   invoice.pdf
   employee.xlsx
   contract.docx
```

**Step 2 — Send message**

Your application sends something like this to Service Bus:

```json
{
  "fileId": "12345",
  "fileName": "invoice.pdf",
  "fileType": "pdf",
  "temporaryPath": "/uploads/invoice.pdf"
}
```

Notice that we're **not putting the actual file into Service Bus**.

We're just sending **metadata/reference to the file**.

---

### Step 3 — Function gets triggered

Azure Function has a **Service Bus Trigger**.

```text
Service Bus
     ↓
"invoice.pdf needs processing"
     ↓
Azure Function
```

The Function reads the message.

Then:

```text
if PDF
   → Blob Storage

if DOCX
   → SharePoint

if certain business document
   → Content Management System
```

The Function then moves/copies the file to the required destination.

---

### But what about the 2–3 minute delay?

This is important.

You **don't necessarily need to wait 2–3 minutes inside the Function**.

Instead, you have a few options.

### Option A — Service Bus scheduled message

When uploading the file, schedule the Service Bus message for a future time.

Conceptually:

```text
Upload
  ↓
Service Bus
  ↓
Wait ~3 minutes
  ↓
Message becomes available
  ↓
Function Trigger
  ↓
Process file
```

This is a good fit if the requirement really is:

> "Process this file after approximately 3 minutes."

---

### Option B — Timer-based polling

Another architecture could be:

```text
Upload file
     ↓
Storage
     ↓
Timer Function
     ↓
Every X minutes check for files
     ↓
Process files
```

But this is generally less elegant than event/message-driven processing if you already know exactly when a file needs processing.

---

### Option C — Storage event → Service Bus

You could also have:

```text
File uploaded
     ↓
Blob Storage
     ↓
Event Grid
     ↓
Service Bus
     ↓
Azure Function
     ↓
Process file
```

This is useful when you want a more event-driven architecture.

---

### What I would remember for an interview

Don't say:

> "Service Bus moves the files."

Instead say:

> **"The file would be stored in temporary/blob storage, and Service Bus would carry the file-processing message or reference. A Service Bus-triggered Azure Function would consume the message, determine the document type and move/copy the file to the appropriate destination such as Blob Storage, SharePoint, or a content management system."**

That's a strong enterprise-level answer.

### One more important point

Your company's actual architecture **may not have used Service Bus at all**.

It could have been:

```text
Upload
 ↓
Blob Storage
 ↓
Event Grid
 ↓
Azure Function
 ↓
SharePoint / CMS
```

or:

```text
Upload
 ↓
Application
 ↓
Background Worker
 ↓
SharePoint / CMS
```

or even an enterprise product/workflow engine.

So based only on "file uploaded → wait 2–3 minutes → route based on type", we **can't conclude Service Bus was being used**.

The important concepts to recognize are:

**File storage → event/message → background processing → routing → destination.**

That pattern is exactly where **Azure Service Bus, Event Grid, Azure Functions, Blob Storage, and background workers** can work together.


```
User uploads file
       ↓
Azure Blob Storage
       ↓
   Blob Trigger
       ↓
Azure Function
       ↓
Process file
```
-----------

## Azure SQL

**Azure SQL Database** is a cloud database service from Microsoft based on the SQL Server database engine.

Instead of installing SQL Server on your own machine/server:

```text
Your application
      ↓
SQL Server installed on server
      ↓
Database
```

with Azure SQL:

```text
Your application
      ↓
Azure SQL Database
      ↓
Database
```

Microsoft manages much of the infrastructure for you.

---

## 2. Azure SQL vs MS SQL Server

The important distinction is:

**SQL Server** = database software/product that you can install and manage yourself.

**Azure SQL Database** = managed cloud database service based on SQL Server technology.

| | SQL Server | Azure SQL Database |
|---|---|---|
| Where? | Your machine/server/on-prem/cloud VM | Azure |
| Installation | You manage it | Microsoft manages service |
| OS/server management | You manage | Mostly Microsoft |
| Backups | You configure/manage | Built-in managed capabilities |
| Scaling | You manage | Azure provides scaling options |
| High availability | You design/configure | Built into the managed service |
| Access | Local/network | Internet/private Azure network |
| SQL/T-SQL | ✅ | ✅ |

So **Azure SQL isn't a completely different database language**. You still use SQL/T-SQL and tools such as SSMS/Azure Data Studio.

---

## 3. How would I use Azure SQL in development?

Suppose you build your ASP.NET Core application.

### Development

You might have:

```text
Angular
   ↓
.NET 10 Web API
   ↓
EF Core
   ↓
SQL Server
```

On your local machine, you could use:

```text
SQL Server Developer/Express
```

Then when deploying to Azure:

```text
Angular
   ↓
Azure App Service
   ↓
.NET API
   ↓
Azure SQL Database
```

Your application connection string changes from your local database to Azure SQL.

For example:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=...;Database=MyApp;..."
  }
}
```

Your EF Core code doesn't fundamentally change:

```csharp
services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));
```

That's one of the nice things: **your application can use SQL Server locally and Azure SQL in production with the same EF Core approach.**

---

## 4. Why would a company choose Azure SQL?

Imagine your company has an application running in Azure:

```text
Angular
   ↓
Azure App Service
   ↓
.NET API
   ↓
Azure SQL
```

Using Azure SQL means Microsoft handles many infrastructure responsibilities such as:

- Database infrastructure
- Automated backups
- Patching
- High availability capabilities
- Monitoring/integration with Azure
- Scaling options

Your team can focus more on the **application and database design** rather than maintaining the database server itself.

---

## 5. Important: Azure SQL has different offerings

This can confuse people in interviews.

### Azure SQL Database

A managed database service.

```text
Azure
 └── SQL Database
      └── Your database
```

This is what people commonly mean when they say **"Azure SQL."**

### Azure SQL Managed Instance

More like a managed SQL Server instance with broader SQL Server compatibility.

Useful when migrating existing SQL Server applications where you need more instance-level capabilities.

### SQL Server on Azure VM

You install/run SQL Server on an Azure virtual machine.

```text
Azure VM
   ↓
Windows/Linux
   ↓
SQL Server
   ↓
Database
```

Here you have much more responsibility for managing the VM and SQL Server.

---

> **SQL Server = database software you manage.**

> **Azure SQL = SQL Server technology delivered as a managed Azure cloud service.**

> Local SQL Server → usually direct/local authentication.

> Local app → Azure SQL → can use Entra ID authentication, potentially with MFA depending on company policy.

> Azure App Service → Azure SQL → commonly Managed Identity, so you don't store database credentials.
------

## Performance check

> "First I identify whether the slowness is actually coming from the database, using Application Insights or application logs. Then I check query duration, CPU and reads. I inspect the actual execution plan for scans, expensive joins, key lookups and incorrect estimates. I check indexes and statistics, and also verify whether blocking or deadlocks are involved. For Azure SQL, I additionally use Azure Metrics, Query Performance Insight, Query Store and Intelligent Performance features. After making the change, I compare the execution plan and performance before and after."

## 1. First understand the overall process

When someone says:

> "This SQL query is slow."

Don't immediately create an index.

Think:

```text
Slow Query
   ↓
Identify the query
   ↓
Check duration / CPU / reads
   ↓
Check Execution Plan
   ↓
Check indexes
   ↓
Check blocking / deadlocks
   ↓
Check statistics
   ↓
Optimize
   ↓
Test again
```

---

## 2. SQL Server — easiest way to investigate

Assume you're using **SQL Server Management Studio (SSMS)**.

### Navigation

```text
SSMS
 ↓
Connect to SQL Server
 ↓
Select Database
 ↓
New Query
```

---

## Method 1 — Actual Execution Plan

This is one of the most important things to know.

In SSMS:

```text
Query Window
   ↓
Query
   ↓
Include Actual Execution Plan
```

Shortcut:

```text
Ctrl + M
```

Then execute:

```sql
SELECT *
FROM Orders
WHERE CustomerId = 100;
```

After execution you'll see:

```text
Results | Messages | Execution Plan
```

Click:

**Execution Plan**

You'll see operators such as:

```text
Index Seek
Index Scan
Table Scan
Key Lookup
Sort
Hash Match
Nested Loops
```

You can click each operator to see details.

### What are you looking for?

For example:

```text
Table Scan
   ↓
10 million rows
```

That immediately deserves investigation.

Or:

```text
Index Seek
   ↓
100 rows
```

That may be perfectly fine.

---

## 3. Estimated vs Actual Execution Plan

### Estimated

SQL Server predicts how it will execute the query.

In SSMS:

```text
Ctrl + L
```

### Actual

SQL Server actually executes the query and shows what happened.

```text
Ctrl + M
```

For performance troubleshooting, **Actual Execution Plan is particularly useful** because you can compare estimated vs actual rows.

Example:

```text
Estimated rows: 10
Actual rows:    500,000
```

That can indicate **bad statistics/cardinality estimation**, which may lead to a poor execution plan.

---

### 4. Check query duration

In SSMS you can enable:

```text
Query
 ↓
Include Client Statistics
```

Or:

```text
Tools
 ↓
Options
 ↓
Query Execution
 ↓
SQL Server
 ↓
Advanced
```

But for everyday troubleshooting, I would focus more on:

- Execution time
- CPU time
- Logical reads
- Execution plan

---

### 5. STATISTICS IO and TIME 

This is very useful.

Run:

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

SELECT *
FROM Orders
WHERE CustomerId = 100;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

Then check **Messages**.

You'll get information about:

```text
logical reads
CPU time
elapsed time
```

### Why is this useful?

Suppose:

```text
Logical reads = 500,000
CPU = 8 seconds
Elapsed = 10 seconds
```

You now have evidence that the query is doing significant work.

---

### 6. Check indexes

In SSMS:

```text
Database
 ↓
Tables
 ↓
dbo.Orders
 ↓
Indexes
```

You can inspect existing indexes.

You can also query metadata.

Example:

```sql
sp_helpindex 'dbo.Orders';
```

Then ask:

> Does the query filter/join/order on columns that have useful indexes?

For example:

```sql
WHERE CustomerId = 100
```

Maybe you need:

```sql
CREATE INDEX IX_Orders_CustomerId
ON Orders(CustomerId);
```

But **don't blindly add an index**.

Check the execution plan and workload first.

---

### 7. Query Store

This is **very important for senior interviews**.

Query Store keeps historical information about queries and their performance.

In SSMS:

```text
Database
 ↓
Query Store
 ↓
Regressed Queries
```

Depending on your SQL Server version/configuration, you'll see Query Store reports such as:

- Regressed Queries
- Top Resource Consuming Queries
- Overall Resource Consumption
- Query Wait Statistics

This helps answer:

> "The application was fast yesterday but became slow today. What changed?"

You can compare query performance over time.

---

### 8. Blocking

Suppose your query isn't CPU-heavy, but it's simply waiting.

You should check:

> Is another transaction blocking my query?

In SSMS:

```text
Database
 ↓
Activity Monitor
```

Or use DMVs.

For example:

```sql
sp_who2;
```

You can investigate sessions and blocking.

More advanced:

```sql
SELECT *
FROM sys.dm_exec_requests
WHERE blocking_session_id <> 0;
```

Conceptually:

```text
Transaction A
     ↓
Locks row
     ↓
Transaction B
     ↓
WAITING
```

So the query may appear "slow", but the real problem is **blocking**.

---

### 9. Deadlocks

Another important production issue.

Example:

```text
Transaction A locks Table 1
       ↓
needs Table 2

Transaction B locks Table 2
       ↓
needs Table 1
```

Neither can proceed.

SQL Server detects the deadlock and normally chooses one transaction as the victim.

For investigation, **Extended Events** and **Query Store/wait information** can help depending on the scenario/version.

You don't need to become a DBA expert initially; understand the concept and how you'd investigate it.

---

### 10. Azure SQL — where do I go?

Now let's say your database is:

```text
Azure Portal
 ↓
Azure SQL
 ↓
Your SQL Database
```

Open:

**Azure Portal → SQL databases → Your Database**

You'll see the database overview page.

---

### 11. Azure SQL — Metrics

Navigation:

```text
Azure Portal
 ↓
SQL databases
 ↓
Your Database
 ↓
Monitoring
 ↓
Metrics
```

You can look at things such as:

- CPU percentage
- DTU percentage, depending on purchasing model
- Data IO
- Log IO
- Sessions/connections

This helps answer:

> "Is the database resource itself under pressure?"

For example:

```text
CPU = 95%
```

for a sustained period could indicate CPU pressure.

But:

> **High CPU doesn't automatically mean the database needs more resources.**

You should still identify the expensive queries.

---

### 12. Azure SQL Query Performance Insight

In Azure Portal, depending on the database/service experience:

```text
SQL Database
 ↓
Intelligent Performance
 ↓
Query Performance Insight
```

This helps identify queries consuming resources.

You can investigate:

- CPU
- Duration
- Execution count
- Resource consumption

This is extremely useful when you don't know **which query is causing the problem**.

---

### 13. Azure SQL Intelligent Performance

Look under:

```text
SQL Database
 ↓
Intelligent Performance
```

Azure can provide recommendations/insights around performance.

Depending on the service/features available, you'll encounter capabilities such as:

- Query Performance Insight
- Automatic tuning
- Performance recommendations
- Query Store-based insights

The exact menu names can evolve in the Azure Portal, so focus on the **concept**, not memorizing every portal label.

---

### 14. Azure SQL Automatic Tuning

This is an interesting interview topic.

Azure SQL can help identify opportunities such as:

```text
Create Index
Drop Index
Force Last Good Plan
```

Conceptually:

```text
Query performance
      ↓
Azure analyzes workload
      ↓
Recommendation
      ↓
Create/Drop/Force plan
```

But you should still understand **why** the recommendation makes sense.

Don't answer:

> "Azure automatically fixes all SQL performance issues."

It doesn't.

---

### 15. Azure SQL Query Store

Azure SQL Database also supports **Query Store**.

You can access/query Query Store information using SQL tools such as SSMS or Azure tooling.

This gives you historical query performance information.

For example:

```text
Query
 ↓
Average duration
 ↓
CPU
 ↓
Logical reads
 ↓
Execution count
 ↓
Plan changes
```

This is especially useful for **query regression**.

---

### 16. Azure SQL Activity Log vs Query Store

Don't confuse them.

### Query Store

Answers:

> **Which SQL queries are slow/expensive?**

### Azure Monitor / Metrics

Answers:

> **Is the database resource under pressure?**

### Activity Log

Answers more around:

> **What Azure resource/configuration operations happened?**

So for SQL performance, Query Store and Metrics are generally more relevant than simply looking at the Activity Log.

---

### 17. Azure Monitor

You can also use:

```text
Azure Portal
 ↓
Monitor
 ↓
Metrics
```

or configure:

```text
Azure Monitor
 ↓
Alerts
```

For example:

```text
CPU > 80%
for 10 minutes
      ↓
Alert
```

You can integrate this with your operational monitoring.

---

### 18. Application Insights — important for YOU as a .NET developer

This is where you connect the **application problem to the SQL problem**.

Suppose the user says:

> "The Order page takes 15 seconds."

Go:

```text
Application
 ↓
Application Insights
 ↓
Transaction / Request
 ↓
Dependency
 ↓
SQL Database
```

You might discover:

```text
API request = 15 sec

SQL dependency = 13 sec
```

Now you know the bottleneck is probably database-related.

Then:

```text
Application Insights
        ↓
Identify SQL dependency
        ↓
Query Store / SQL tools
        ↓
Execution Plan
        ↓
Optimize
```

This is a **very good senior-level troubleshooting approach**.

---

### 19. Your complete production troubleshooting flow

For your interviews, memorize this:

```text
USER SAYS API IS SLOW
          ↓
Application Insights
          ↓
Is SQL dependency slow?
          ↓
        YES
          ↓
Azure SQL Metrics
          ↓
Is DB under CPU/IO pressure?
          ↓
Query Performance Insight / Query Store
          ↓
Which query is expensive?
          ↓
Execution Plan
          ↓
Check:
   ├── Index Scan / Table Scan
   ├── Key Lookup
   ├── Expensive Join
   ├── Sort
   ├── Bad estimates
   └── Excessive reads
          ↓
Check:
   ├── Indexes
   ├── Statistics
   ├── Blocking
   └── Deadlocks
          ↓
Optimize query/index
          ↓
Test again
          ↓
Monitor
```

---

### 20. SQL Server vs Azure SQL — navigation cheat sheet

### Local SQL Server

```text
SSMS
 │
 ├── Execution Plan
 ├── STATISTICS IO/TIME
 ├── Query Store
 ├── Activity Monitor
 ├── DMVs
 ├── Indexes
 └── Extended Events
```

### Azure SQL

```text
Azure Portal
 │
 ├── SQL Database
 │    ├── Metrics
 │    ├── Intelligent Performance
 │    │    ├── Query Performance Insight
 │    │    └── Automatic Tuning
 │    └── Query Store
 │
 ├── Azure Monitor
 │    └── Alerts
 │
 └── Application Insights
      └── Request → SQL Dependency
```

---

## Application Insights

**Application Insights is now part of the Azure Monitor ecosystem**, so don't present them as completely unrelated Azure services.

> **Azure Monitor = overall monitoring platform**  

> **Application Insights = application-level monitoring capability within Azure Monitor**

### Think of it like this

```text
                    Azure Monitor
                         │
          ┌──────────────┼──────────────┐
          ↓              ↓              ↓
      Metrics          Logs      Application Insights
          │                              │
    CPU, memory,                  Requests, exceptions,
    database usage                dependencies, SQL calls
```

### Azure Monitor

Azure Monitor is the **broader monitoring platform** for Azure resources and applications.

For example:

```text
Azure Monitor
    ↓
Azure SQL
    → CPU
    → DTU / vCore usage
    → IO
    → Connections

Azure App Service
    → CPU
    → Memory
    → HTTP metrics

Azure VM
    → CPU
    → Disk
    → Network
```

You can also create **alerts**:

> If CPU > 80% for 10 minutes → send alert.

---

### Application Insights

Application Insights focuses specifically on **your application**.

For your .NET application:

```text
Angular
   ↓
.NET API
   ↓
Application Insights
```

It can help you see:

- HTTP requests
- Response time
- Exceptions
- Dependencies
- SQL calls
- External API calls
- Distributed tracing
- Application failures

```
Application Insights
│
├── Requests          → API performance
├── Exceptions        → Application errors
├── Dependencies       → SQL/API/Service Bus calls
├── Distributed Trace  → Follow request across services
├── Performance        → Slow operations
├── Live Metrics       → Real-time monitoring
├── KQL                → Query telemetry/logs
└── Alerts             → Notify on problems
```

### Example

User says:

> "Order API is very slow."

Application Insights might show:

```text
POST /api/orders
Total: 8 seconds

   ├── Application code: 500 ms
   ├── SQL Database: 6.5 sec
   └── External API: 1 sec
```

Now you know the SQL call is probably the bottleneck.

Then you move to:

```text
Application Insights
        ↓
Identify slow SQL dependency
        ↓
Azure SQL
        ↓
Query Store / Execution Plan
        ↓
Tune query
```

---

