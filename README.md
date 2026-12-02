# .NET API Diagram Maker

A [Claude Code](https://claude.com/claude-code) skill that reads the source code of a **.NET Web API built with Dapper and SQL Server** and generates **Mermaid sequence diagrams** for its endpoints. Each diagram traces the full request path, from the endpoint down to the **database tables** and **external services** the API calls.

```
Client → Controller / Minimal API → Service / Handler → Repository → SQL Server tables
                                                    ↘ External services (HTTP APIs, queues, cache, storage)
```

## Example output

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant PC as OrderController
    participant PS as OrderService
    participant PR as OrderRepository
    participant SR as StockRepository

    box External services
        participant PAY as Payments API
        participant Q as order-created queue
    end

    box SQL Server
        participant TO as dbo.Orders
        participant TI as dbo.OrderItems
        participant TS as dbo.Stock
    end

    Client->>PC: POST /api/orders
    PC->>PS: CreateAsync(dto)
    PS->>SR: GetBalanceAsync(productIds)
    SR->>TS: SELECT by ProductId
    TS-->>SR: balances
    SR-->>PS: balances
    alt Insufficient stock
        PS-->>PC: validation error
        PC-->>Client: 409 Conflict
    else Stock ok
        PS->>PAY: POST /charges
        Note over PS,PAY: Polly: 3 retries
        PAY-->>PS: 201 + chargeId
        critical Transaction
            PS->>PR: InsertAsync(order)
            PR->>TO: INSERT
            loop each item
                PR->>TI: INSERT
            end
            PR->>TS: UPDATE Quantity
        end
        PS-)Q: OrderCreatedEvent
        PS-->>PC: OrderResponse
        PC-->>Client: 201 Created
    end
```

## Features

- **Endpoint discovery**: finds controllers (`[ApiController]`, `[HttpGet]`, `[Route]`…) and Minimal APIs (`MapGet`, `MapPost`, `MapGroup`…), including the final route.
- **Call chain tracing**: resolves interfaces to their implementations from the DI setup in `Program.cs` / `Startup.cs`. It also follows MediatR (`Send` → `IRequestHandler`, `Publish` → `INotificationHandler`) and generic base repositories.
- **Dapper down to the tables**: locates the SQL of every Dapper call (inline strings, constants, `.sql` files, dynamically built queries) and extracts the tables and operations (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`).
- **Stored procedures**: if the procedure's definition is in the repository (`.sql` files, SSDT `.sqlproj`, migrations), the skill expands it down to the tables it touches. If not, the procedure appears as a black box and is listed under *Pending items*.
- **External services**: detects HTTP clients (`HttpClient`, `IHttpClientFactory`, typed clients, Refit, RestSharp, Flurl), gRPC, message brokers (MassTransit, Azure Service Bus, RabbitMQ, Kafka, AWS SQS/SNS), distributed cache (Redis, `IDistributedCache`), storage (Azure Blob, S3) and e-mail.
- **Control flow**: `if/else` → `alt`, optional steps → `opt`, `foreach` with I/O → `loop` (flagging possible N+1 queries), `Task.WhenAll` → `par`, transactions → `critical`.
- **Sync vs. async**: synchronous calls use `->>` with a return arrow. Queue/topic publications use the async arrow `-)` with no return.
- **No guessing**: every table and external call must come from code that was actually read, with a `file:line` reference. Anything that can't be resolved goes to a *Pending items* section instead of the diagram.
- **No secrets**: connection strings, passwords, tokens and keys from `appsettings.json` are never copied. Only logical names (database name, queue name, config key) are used.

## Installation

The skill lives in [`skills/diagrama-sequencia-dotnet/SKILL.md`](skills/diagrama-sequencia-dotnet/SKILL.md).

**Per project** (shared with everyone on the team who uses Claude Code): copy the folder into the API repository:

```bash
mkdir -p .claude/skills
cp -r skills/diagrama-sequencia-dotnet .claude/skills/
```

**Personal** (available in all your projects):

```bash
mkdir -p ~/.claude/skills
cp -r skills/diagrama-sequencia-dotnet ~/.claude/skills/
```

## Usage

Open Claude Code in the root of your .NET API and ask for a diagram. The skill triggers automatically on requests like these:

- `Generate the sequence diagram for POST /api/orders`
- `Create diagrams for every endpoint in OrderController`
- `Map the flows of the whole API` (it first lists every endpoint and asks you to confirm)

> The skill's instructions are written in Brazilian Portuguese, so the generated files use Portuguese headings and folder names by default. You can ask Claude to write the output in English.

## Output

One Markdown file per endpoint, at `docs/diagramas/<Controller>/<Method>.md` by default:

| Section | Contents |
|---|---|
| Summary | One or two sentences describing the flow |
| Diagram | The Mermaid `sequenceDiagram` |
| Tables accessed | Table, operations and `file:line` where the SQL lives |
| External dependencies | Service, type (HTTP, queue, cache…), destination and `file:line` |
| Pending items | What couldn't be resolved (ambiguous dynamic SQL, missing procedure definitions, implementations chosen at runtime…) |

When several endpoints are generated, a `docs/diagramas/README.md` index is created as well.

Mermaid renders natively on GitHub, GitLab and Azure DevOps. In VS Code you'll need a Markdown preview extension with Mermaid support.

## Supported stack

| Layer | Supported |
|---|---|
| Endpoints | ASP.NET Core Controllers, Minimal APIs |
| Mediation | MediatR |
| Data access | Dapper (`Query*`, `Execute*`, `QueryMultiple`, multi-mapping), stored procedures |
| Database | SQL Server (multiple databases are drawn as separate boxes) |
| HTTP / RPC | `HttpClient`, `IHttpClientFactory`, Refit, RestSharp, Flurl, gRPC |
| Messaging | MassTransit, Azure Service Bus, RabbitMQ, Kafka, AWS SQS/SNS |
| Other | Redis / `IDistributedCache`, Azure Blob Storage, S3, SMTP/SendGrid, Polly |

## Limitations

- Entity Framework is not covered. The skill targets Dapper and raw SQL.
- Fully dynamic SQL, or implementations chosen at runtime, may not be fully resolvable. These cases are reported under *Pending items*.
- Message consumers are not expanded by default. They're mentioned in a note, and you can ask for a separate diagram.
