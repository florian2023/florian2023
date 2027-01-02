### Hi, I'm Florian Gomes 👋

**Senior Full-Stack Engineer (.NET, Blazor & React)** specializing in end-to-end web applications, resilient RESTful APIs, high-throughput SQL Server data pipelines, and client-side WebAssembly tools.

I architect and deliver complete software solutions—from interactive **Blazor (Server & WebAssembly)** and **React / TypeScript** web interfaces down to fault-tolerant **C# (.NET 8)** backends, optimized **SQL Server** databases, and **Azure OpenAI / Semantic Kernel** workflows.

---

### Core Technical Stack

- **Frontend & Web UI:** Blazor (Server & WebAssembly), React, TypeScript, JavaScript (ES6+), HTML5, CSS3, Progressive Web Apps (PWA), REST & OpenAPI Integration
- **Backend & Architecture:** C# 12, .NET 8, ASP.NET Core Web API, Clean Architecture, Repository & Unit of Work, Enterprise Design Patterns
- **Data & Persistence:** SQL Server (T-SQL, Query Optimization, `SqlBulkCopy`, `MERGE`), Entity Framework Core, Dapper
- **Resilience & Concurrency:** Idempotent APIs, Circuit Breakers, Sliding-Window Rate Limiting, Multi-Threading (`SemaphoreSlim`, `Lazy<T>`, `ConcurrentDictionary`)
- **Cloud, DevOps & AI:** Microsoft Azure, Docker, Docker Compose, Azure OpenAI, Microsoft Semantic Kernel, xUnit, Moq

---

### Featured Portfolio Repositories

| Repository | Architectural Focus | Key Technologies |
| :--- | :--- | :--- |
| **[NetKit Toolbox](https://github.com/florian2023/netkit-toolbox)** | Privacy-first, offline-capable .NET developer toolbox running 100% client-side in WebAssembly—featuring 20+ utilities (Regex, JSON-to-C#, JWT, `.csproj` explainer, SQL/JSON formatters), `Ctrl+K` command search, and smart paste/drop auto-routing. | `Blazor WASM` · `C#` · `PWA` · `xUnit` |
| **[Enterprise Order API & Blazor Portal](https://github.com/florian2023/enterprise-order-api)** | Full-stack order management solution featuring a Clean Architecture ASP.NET Core 8 API, interactive Blazor Server UI, JWT auth, and Docker support. | `ASP.NET Core 8` · `Blazor` · `EF Core` · `SQL Server` |
| **[.NET & SQL Bulk ETL Engine](https://github.com/florian2023/dotnet-sql-bulk-etl-engine)** | Constant-memory CSV streaming pipeline (`IAsyncEnumerable`) with `SqlBulkCopy` staging, atomic T-SQL `MERGE`, and a React + TypeScript batch monitor. | `.NET 8` · `T-SQL` · `React` · `TypeScript` |
| **[.NET Resilience & Patterns](https://github.com/florian2023/dotnet-resilience-and-patterns)** | Thread-safe implementations of idempotent payment processing, sliding-window rate limiting, and circuit-breaker decorators. | `C# 12` · `Concurrency` · `Design Patterns` · `xUnit` |

---

### Engineering Principles
- **End-to-End Ownership:** Designing cohesive contracts between type-safe frontend clients, versioned REST APIs, and relational schemas.
- **Privacy & Performance by Design:** Leveraging client-side WebAssembly execution, idempotent endpoints, and atomic database operations to eliminate unnecessary server exposure and race conditions.
- **Verifiable Quality:** Backing business rules, concurrency primitives, and edge cases with automated **xUnit** test suites.
