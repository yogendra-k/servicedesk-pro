# ADR-005: Soft Delete and Deactivated Users

## Status
Accepted

## Context
Users leave organizations, take extended leave, or get 
deactivated for various reasons. The system must handle 
user deactivation without breaking historical audit trails,
ticket history, or reporting. Hard deleting users would 
orphan historical records and destroy audit integrity —
a core requirement of this system.

Additionally, employees sometimes rejoin an organization 
after leaving. The system must distinguish between 
tenures while maintaining a complete historical record 
across both.

## Decision

### Soft Delete
Users are never hard deleted from the database.
Deactivation is handled via an IsActive flag on the 
User entity:
User

IsActive → bool, default true
TenureStartDate → DateTime, set on account creation
TenureEndDate → DateTime?, set on deactivation
DateOfBirth → DateTime, used for identity
resolution only — Admin access only
EmployeeId → string, stable across tenures
When a user is deactivated:
- IsActive is set to false
- TenureEndDate is set to the deactivation date
- The user record remains fully intact in the database
- All historical references to this user remain valid

### EF Core Global Query Filter
A global query filter is applied to the User entity 
in ApplicationDbContext:

```csharp
modelBuilder.Entity<ApplicationUser>()
    .HasQueryFilter(u => u.IsActive);
```

This automatically appends WHERE IsActive = true to 
every user query in the system. No developer needs 
to remember to filter deactivated users manually.

When historical data requires deactivated users 
(audit trails, reporting, cross-tenure queries), 
the filter is explicitly ignored:

```csharp
_dbContext.Users
    .IgnoreQueryFilters()
    .Where(u => u.EmployeeId == employeeId)
    .ToListAsync();
```

### Deactivated Users in Audit Trail
Historical records are never altered. A ticket approved 
by John Smith before he left the company will always 
show John Smith as the approver.

The display layer appends a (deactivated) label when 
rendering a user who has IsActive = false:

When a user is deactivated:
- IsActive is set to false
- TenureEndDate is set to the deactivation date
- The user record remains fully intact in the database
- All historical references to this user remain valid

### EF Core Global Query Filter
A global query filter is applied to the User entity 
in ApplicationDbContext:

```csharp
modelBuilder.Entity<ApplicationUser>()
    .HasQueryFilter(u => u.IsActive);
```

This automatically appends WHERE IsActive = true to 
every user query in the system. No developer needs 
to remember to filter deactivated users manually.

When historical data requires deactivated users 
(audit trails, reporting, cross-tenure queries), 
the filter is explicitly ignored:

```csharp
_dbContext.Users
    .IgnoreQueryFilters()
    .Where(u => u.EmployeeId == employeeId)
    .ToListAsync();
```

### Deactivated Users in Audit Trail
Historical records are never altered. A ticket approved 
by John Smith before he left the company will always 
show John Smith as the approver.

The display layer appends a (deactivated) label when 
rendering a user who has IsActive = false:
Approved by: John Smith (deactivated)
Returned by: Sarah Chen (deactivated)

This label is applied at the display layer only — 
it is never stored in the database. The database 
always stores the UserId. The label is derived at 
query time by checking IsActive on the referenced user.

### Rehire Scenario
When an employee leaves and rejoins the organization 
a new User record is created for the new tenure. 
Both records share a stable EmployeeId that persists 
across tenures.

User (first tenure)

Id: guid-001
EmployeeId: "EMP-042"
FirstName: Sarah
LastName: Jane
DateOfBirth: 1990-04-15
IsActive: false
TenureStartDate: 2020-01-15
TenureEndDate: 2024-03-15

User (second tenure)

Id: guid-002
EmployeeId: "EMP-042"
FirstName: Sarah
LastName: Parker
DateOfBirth: 1990-04-15
IsActive: true
TenureStartDate: 2025-06-01
TenureEndDate: null

**Why a new record rather than reactivating the old one:**
Actions taken during the first tenure and actions 
taken during the second tenure may be under different 
roles and different organizational contexts. A new 
record with a shared EmployeeId gives a clean slate 
for the new tenure while preserving full history 
from the first.

Cross-tenure queries use EmployeeId:
Show all tickets ever associated with EMP-042
→ join on EmployeeId across both User records
→ union of tickets from guid-001 and guid-002
### EmployeeId Assignment
EmployeeId is Admin-assigned — not system-generated 
on every account creation.

**First-time employee:**
Admin creates the account. System suggests the next 
available EmployeeId (e.g. "EMP-043") but Admin 
can override it. Admin confirms and saves.

**Returning employee:**
Admin searches existing records using previous name 
and date of birth, finds the old EmployeeId, and 
creates the new account with the same EmployeeId.

**Validation rules:**
EmployeeId exists on an active user
→ error, duplicate, cannot proceed

EmployeeId exists on an inactive user
→ allowed, confirmed rehire

EmployeeId is brand new
→ allowed, first-time hire
EmployeeId uniqueness is per active user — not per 
table row. Two rows can share the same EmployeeId 
as long as only one is active at a time.

### Name Changes and Identity Resolution
Employee names can change between tenures due to 
marriage, divorce, or legal name change. Name-based 
search alone is unreliable for finding previous records.

The User entity stores DateOfBirth for identity 
resolution purposes only. It is not displayed in 
ticket views, reports, or exports. Access is 
restricted to Admin role only.

When a returning employee has a different name, 
Admin searches existing records by:
- Previous first name
- Previous last name
- Date of birth

All three fields together provide reliable identity 
resolution without requiring government identifiers.

Admin confirms the match and creates the new account 
with the same EmployeeId as the previous tenure.

**Privacy considerations:**
- DateOfBirth is PII — Admin access only
- Never displayed outside the Admin panel
- Excluded from all CSV exports and reports
- Never written to application logs

### L1 Deactivation
When an L1's account is deactivated:
1. All Teams where SupervisorUserId = this user 
   have SupervisorUserId set to null
2. Tickets from those teams route directly to the 
   department L2 until a new L1 is assigned
3. Admin receives an immediate alert:
   "L1 [Name] has been deactivated. 
   [N] teams have no supervisor assigned."
4. The deactivated L1's open ticket assignments 
   are not automatically reassigned — 
   Admin or L2 handles reassignment manually

### L2 Deactivation
When an L2's account is deactivated:
1. Their pending approval tickets remain in the queue
2. Other L2s in the same department can see and 
   self-assign from the deactivated L2's queue
3. Admin receives an immediate alert:
   "L2 [Name] has been deactivated. 
   [N] tickets are pending their approval."
4. If all L2s in a department are deactivated 
   simultaneously, Admin receives an escalated alert 
   and must reassign or designate a temporary approver

### IC Deactivation
When an IC's account is deactivated:
1. Their open tickets remain assigned to them 
   in the database
2. L1 and L2 receive a notification listing all 
   open tickets belonging to the deactivated IC
3. Open tickets appear in the orphaned ticket queue 
   visible to both L1 and L2
4. L1, L2, or Admin manually reassigns open tickets 
   to active ICs

### What Soft Delete Does Not Cover
Role changes (e.g. IC promoted to L1) are handled 
by updating the user's Role field in place — 
not by deactivating and recreating the user record.
Soft delete applies only to departures from the 
organization, not to internal role or team changes.
This decision is revisited if audit requirements 
demand separating actions taken under different roles.

## Consequences

**Audit trail integrity is guaranteed**
No historical record ever loses its user reference. 
Every action in TicketHistory, every approval, 
every comment is permanently traceable to the 
user who performed it — even after that user 
is deactivated.

**Global query filter eliminates a class of bugs**
Developers cannot accidentally include deactivated 
users in active queries. The filter is applied 
at the DbContext level — not enforced by convention 
or code review.

**EmployeeId enables cross-tenure analytics**
Phase 3 reporting can answer questions like 
"what was the total ticket volume handled by 
this employee across their entire history 
with the organization."

**DateOfBirth is strictly controlled**
Stored for identity resolution only. Never exposed 
outside the Admin panel. Never logged. Never exported.
Access enforced at the API authorization layer — 
not just by UI convention.

**Deactivation triggers immediate Admin alerts**
No vacancy goes unnoticed. L1 and L2 deactivations 
surface immediately with enough context for Admin 
to act — team count for L1, pending ticket count 
for L2.

**Manual reassignment on deactivation**
Open tickets belonging to deactivated users are 
not automatically reassigned. This is intentional — 
automatic reassignment without context could 
distribute work inappropriately. L1, L2, and Admin 
make conscious reassignment decisions with full 
visibility into what they are taking on.

**Orphaned ticket queue visible to L1 and L2**
When an IC is deactivated, their open tickets 
appear in the orphaned queue visible to both 
their L1 and the department L2. This ensures 
no ticket is invisible to the people responsible 
for managing it.

**Display layer owns the (deactivated) label**
The database stores UserId only. The label is 
derived at render time by checking IsActive. 
This means the label can be changed, styled, 
or localized without any database migration.