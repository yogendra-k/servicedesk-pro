# ADR-009: Database Approach

## Status
Accepted

## Context
Choice between Code First and DB First affects how 
the schema is designed, how it evolves, and how 
domain entities are structured.

## Options Considered

### Option A — DB First
Schema designed in SQL, EF models generated from it.

Pros:
- Familiar for developers comfortable with SQL design
- DBA owns the schema independently of application code
- Full control over SQL Server specific features

Cons:
- Regenerating models overwrites custom domain behavior
- Workaround via partial classes is fragile and splits 
  domain logic across two files
- Schema changes are not versioned in git
- Generated classes are anemic POCOs — 
  no behavior, just properties

### Option B — Code First with EF Core Migrations
C# entity classes drive the schema. EF migrations 
generate and version every schema change.

Pros:
- Domain entities can have rich behavior — 
  private setters, state machine methods
- Every schema change produces a migration file 
  checked into git — full versioned history
- Schema evolution is tracked alongside the 
  code that required the change
- No model regeneration — domain behavior 
  is never overwritten

Cons:
- Fluent API configuration has a learning curve
- Less direct control over raw SQL compared to 
  writing DDL manually

## Decision
Option B — Code First with EF Core Fluent API 
configuration.

Design thinking happens in SQL — tables, columns, 
relationships, and indexes are designed conceptually 
as if writing DDL. That design is then expressed as 
C# entity classes and Fluent API configuration.

SQL Server is the only supported database. 
No multi-database abstraction is required or planned.

Fluent API configuration lives in:
Infrastructure/Persistence/Configurations/
One file per entity.

## Consequences
- Entity classes are not auto-generated — 
  domain behavior is preserved across schema changes
- Every schema change produces a migration file 
  checked into git
- SQL Server specific features (sequences for 
  TicketNumber, filtered indexes) are expressed 
  via Fluent API or raw SQL in migrations
- Rich domain model is fully supported — 
  Ticket.Cancel(), Ticket.Submit() etc. 
  are never overwritten by model regeneration
- Schema design thinking happens in SQL — 
  Code First is the implementation mechanism, 
  not the design tool