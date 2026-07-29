# ADR-007: Unit of Work Pattern

## Status
Accepted

## Context
Multiple repository operations within a single handler 
must succeed or fail together. The Unit of Work pattern 
is a common solution but adds abstraction over what 
EF Core already provides natively.

## Options Considered

### Option A — Formal IUnitOfWork Interface
A dedicated IUnitOfWork interface wrapping 
BeginTransactionAsync, CommitAsync, RollbackAsync, 
and SaveChangesAsync. Implemented in Infrastructure, 
injected into handlers.

Pros:
- Explicit, testable abstraction
- Consistent transaction management across handlers
- Easy to mock in unit tests

Cons:
- Wraps something EF Core already provides cleanly
- Adds boilerplate — interface, implementation, 
  registration, injection
- Rarely needed if sequential Guids eliminate 
  most double-save scenarios

### Option B — EF Core DbContext as Unit of Work
DbContext natively implements the Unit of Work pattern.
It tracks all changes in memory and commits them 
atomically when SaveChangesAsync is called.

Pros:
- No additional abstraction needed
- One SaveChangesAsync at the end of each handler 
  wraps all changes in a single transaction
- Less boilerplate
- EF Core handles transaction management internally

Cons:
- Developers must follow the one-save-per-handler 
  rule or risk partial saves
- When two saves are genuinely required, explicit 
  transaction code must be written in the handler

## Decision
Option B — EF Core DbContext serves as the Unit of Work.

Rules:
1. One SaveChangesAsync per handler — at the end, 
   after all changes are tracked in memory
2. When two saves are genuinely required, use an 
   explicit transaction:
   DbContext.Database.BeginTransactionAsync()
3. If BeginTransactionAsync appears in more than 
   3 handlers, revisit this decision and extract 
   a formal Unit of Work class

## Consequences
- Less boilerplate — no IUnitOfWork to maintain
- Developers must follow the one-save rule
- Explicit transactions used sparingly and only 
  when genuinely required
- Sequential Guids (ADR-006) eliminate the most 
  common reason for double saves — 
  needing an ID before inserting related entities
- Rule 3 provides a clear trigger to revisit 
  if the codebase grows and the pattern breaks down