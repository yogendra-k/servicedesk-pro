# ADR-001: Clean Architecture Layer Structure

## Status
Accepted

## Context
ServiceDesk Pro has significant workflow complexity —
multi-level approvals, role-based routing, SLA enforcement,
real-time notifications, and a planned AI layer. We need an
architecture that keeps business logic testable and isolated
from infrastructure concerns, and that can accommodate new
delivery mechanisms (React frontend, future CLI import tool,
future AI layer) without rewriting core logic.

## Options Considered

**Option A — Clean Architecture (Domain / Application / Infrastructure / API)**
Business logic lives in Domain and Application layers with
zero dependency on frameworks or external services.
Infrastructure implements interfaces defined by Application.
API is a thin delivery mechanism.

**Option B — Traditional N-Tier (Presentation / Business / Data)**
Simpler mental model, faster to scaffold. Business layer
typically ends up coupled to the data layer over time.
Harder to unit test without a database.

**Option C — Vertical Slice Architecture**
Each feature is self-contained — its own models, handlers,
and data access in one folder. Scales well for large teams
working in parallel. Less ceremony for simple features.
More duplication across slices for shared concerns like
auth and routing.

## Decision
Option A — Clean Architecture.

The workflow engine is the core of this system. It must be
testable without a database, swappable infrastructure
(S3 vs Azure Blob, SQL Server vs Postgres), and extensible
for new delivery mechanisms. Clean Architecture gives us
that at the cost of more upfront structure.

## Consequences
- Domain layer has zero NuGet dependencies
- Application layer depends only on Domain
- Infrastructure implements Application interfaces — 
  swapping implementations requires no changes to business logic
- API controllers are thin — no business logic, 
  no direct database access
- All workflow logic is unit testable without spinning up
  a database or HTTP server
- New delivery mechanisms (import tool, CLI, AI layer) 
  call Application layer directly — no duplication