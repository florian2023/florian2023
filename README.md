### Hi, I'm Florian Gomes 👋

**Senior .NET & SQL Server Consultant** specializing in resilient backend architectures, high-throughput data engineering, and enterprise AI integrations.

I design and build fault-tolerant backend systems, scalable RESTful APIs, and data pipelines using **C# (.NET 8)**, **ASP.NET Core**, **SQL Server**, **Azure**, and **Semantic Kernel**.

---

### Core Technical Stack

- **Backend & Architecture:** C# 12, .NET 8, ASP.NET Core Web API, Clean Architecture, Repository & Unit of Work, SOLID & Enterprise Design Patterns
- **Data & Persistence:** SQL Server (T-SQL, Query Optimization, `SqlBulkCopy`, `MERGE`), Entity Framework Core, Dapper
- **Resilience & Concurrency:** Idempotent APIs, Circuit Breakers, Sliding-Window Rate Limiting, Multi-Threading (`SemaphoreSlim`, `Lazy<T>`, `ConcurrentDictionary`)
- **Cloud, DevOps & AI:** Microsoft Azure, Docker, Docker Compose, Azure OpenAI, Microsoft Semantic Kernel, xUnit, Moq

---

### Featured Portfolio Repositories

| Repository | Architectural Focus | Key Technologies |
| :--- | :--- | :--- |
| **[Enterprise Order API](https://github.com)** | Production-oriented RESTful Web API with Clean Architecture, server-side pricing rules, JWT auth, and Docker support. | `ASP.NET Core 8` · `EF Core` · `SQL Server` · `xUnit` |
| **[.NET Resilience & Patterns](https://github.com)** | Thread-safe implementations of idempotent payment processing, sliding-window rate limiting, and circuit-breaker decorators. | `C# 12` · `Concurrency` · `Design Patterns` · `xUnit` |
| **[.NET & SQL Bulk ETL Engine](https://github.com)** | Constant-memory CSV streaming pipeline (`IAsyncEnumerable`) with `SqlBulkCopy` staging, atomic T-SQL `MERGE`, and dead-letter isolation. | `.NET 8` · `T-SQL` · `SqlBulkCopy` · `SHA-256` |
| **[Semantic Kernel Copilot](https://github.com)** | Enterprise Generative AI blueprints and a multi-plugin .NET copilot integrating Azure OpenAI, Bing Search, Azure Maps, and custom IoT plugins. | `Semantic Kernel` · `Azure OpenAI` · `C#` · `Python` |

---

### Engineering Principles
- **Predictability Under Load:** Designing idempotent endpoints and atomic database operations to eliminate race conditions and duplicate side effects.
- **Set-Based Data Performance:** Leveraging SQL Server staging tables, composite indexing, and streaming I/O rather than memory-heavy row-by-row processing.
- **Verifiable Quality:** Backing business rules, concurrency primitives, and edge cases with automated **xUnit** test suites.
