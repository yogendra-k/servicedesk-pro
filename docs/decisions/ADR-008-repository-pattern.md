# ADR-008: Repository Pattern

## Status
Accepted

## Context
Whether to use a generic repository, purpose-built 
repositories, or direct DbContext access in handlers.
The choice affects testability, abstraction level, 
and how queries are expressed.

## Options Considered

### Option A — Generic Repository IRepository<T>
A single generic interface covering basic CRUD 
for all entities.

Pros:
- Uniform API across all entities
- Less code duplication for simple CRUD

Cons:
- Breaks down for complex queries — 
  leads to bloated method signatures
- Often ends up leaking IQueryable outside 
  the repository boundary
- Unused methods on every entity's repository

### Option B — Purpose-Built Repositories
Each repository exposes only the queries this 
system actually needs. No unused methods.

Pros:
- Every method on the interface is used
- No IQueryable leaks outside Infrastructure
- Clear, readable method names that express intent
- Easy to mock in unit tests

Cons:
- More interfaces to maintain
- Adding a new query requires adding to 
  the interface and implementation

### Option C — Direct DbContext in Handlers
Handlers query DbContext directly. No repository 
layer at all.

Pros:
- Simplest approach — no abstraction
- Maximum flexibility for complex queries

Cons:
- Handlers are harder to unit test — 
  require in-memory database or real database
- Business logic and data access mixed in handlers
- No clear boundary between Application 
  and Infrastructure layers

## Decision
Option B — Purpose-built repository interfaces 
defined in the Application layer, implemented 
in the Infrastructure layer.

No generic repository. Each interface exposes 
only what the system needs:

```csharp
public interface ITicketRepository
{
    Task<Ticket?> GetByIdAsync(Guid id, CancellationToken ct);
    Task<IEnumerable<Ticket>> GetInboxAsync(
        Guid userId, CancellationToken ct);
    Task<IEnumerable<Ticket>> GetTeamTicketsAsync(
        Guid teamId, CancellationToken ct);
    Task<IEnumerable<Ticket>> GetOrphanedTicketsAsync(
        Guid departmentId, CancellationToken ct);
    Task AddAsync(Ticket ticket, CancellationToken ct);
    Task SaveChangesAsync(CancellationToken ct);
}
```

## Consequences
- Handlers depend on interfaces not concrete classes — 
  fully unit testable with mocks
- No unused CRUD methods
- IQueryable never leaks outside Infrastructure
- Adding a new query is deliberate — 
  interface method + implementation
- Clean boundary between Application and Infrastructure