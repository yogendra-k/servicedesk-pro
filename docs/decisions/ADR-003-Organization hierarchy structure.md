# ADR-003: Organization Hierarchy Structure

## Status
Accepted

## Context
The org hierarchy drives ticket routing, visibility scoping,
workload management, and approval chains. Getting this 
structure wrong early would require painful data migrations 
and routing logic rewrites later. The structure must be 
simple enough to reason about but flexible enough to 
reflect real organizations.

## Decision

### Structure
The hierarchy is flat — three levels, no nesting:

Department → Team → User

No sub-departments. No matrix reporting for teams.
Deliberately simple. A Department represents a product 
line or business unit. A Team represents a functional 
group within that product line (e.g. Backend, Frontend, 
Integration, QA).

### Entities and Their Relationships

**Department**
- Has a unique Name and a short alphanumeric Code
- Code is used for display and reporting (e.g. "PL-A")
- Can have multiple L2 supervisors
- Contains multiple Teams

**Team**
- Belongs to exactly one Department
- Has exactly one L1 Supervisor — nullable, a team can 
  exist temporarily without an L1
- An L1 can supervise multiple Teams
- Contains multiple ICs

**User**
- Belongs to exactly one Team
- Has exactly one Role: IC, L1, L2, or Admin
- Has a stable EmployeeId that persists across tenures
- Each L1 reports to exactly one L2

### Relationship Summary

| Relationship | Cardinality |
|---|---|
| Department → L2 Supervisors | One to Many |
| Department → Teams | One to Many |
| Team → L1 Supervisor | Many to One (nullable) |
| L1 → Teams Supervised | One to Many |
| L1 → L2 | Many to One |
| Team → ICs | One to Many |
| IC → Team | Many to One |

### Routing Rules Derived From Hierarchy

| Scenario | Routes To |
|---|---|
| IC submits | IC's Team's L1 |
| Team has no L1 assigned | L2 of the team's department |
| L1 submits | L1's assigned L2 |
| L2 submits | Auto-approved, audit logged |
| Admin submits | Auto-approved, audit logged |
| L2 unavailable | Another L2 in same department self-assigns, or Admin reassigns |
| All L2s in department unavailable | Admin alerted automatically |

### L2 Queue Visibility
Any L2 can see all L2 queues within their department at 
all times. Visibility is not gated behind on-leave status 
of other L2s. This enables proactive workload management 
and peer coverage without requiring system intervention 
or special permission grants.

When Sarah is on leave, David can see her queue and 
deliberately self-assign tickets from it. This is a 
conscious decision — not an automatic fallback. Full 
audit trail records David as the acting approver.

### L2 Unavailability — No Automatic Fallback
There is no automatic ticket reassignment when an L2 
is unavailable. Two explicit paths exist:

**Path 1 — L2 self-assigns:**
Another L2 in the department reviews the absent L2's 
queue and picks up tickets deliberately.

**Path 2 — Admin reassigns:**
Admin reassigns specific tickets from the unavailable 
L2 to another L2 in the department.

Both paths require a conscious human decision. This is 
intentional — approval is a context-dependent action. 
Automatic reassignment to a random L2 would result in 
approvals made without adequate context.

### Rehire Scenario
When an employee leaves and rejoins the organization:
- The original User record is soft-deleted 
  (IsActive = false, TenureEndDate populated)
- A new User record is created for the new tenure
- Both records share the same stable EmployeeId
- Historical tickets from the first tenure remain 
  linked to the original User record — 
  audit trail is fully preserved
- Cross-tenure queries join on EmployeeId

Example:
User (first tenure)

Id: guid-001
EmployeeId: "EMP-042"
IsActive: false
TenureStartDate: 2020-01-15
TenureEndDate: 2024-03-15

User (second tenure)

Id: guid-002
EmployeeId: "EMP-042"
IsActive: true
TenureStartDate: 2025-06-01
TenureEndDate: null

### Role Changes Within the Organization
Role changes (e.g. IC promoted to L1) are handled by 
updating the user's Role field and org assignments via 
the Admin panel. No new user record is created for role 
changes — only for new tenures following a departure.

This decision is revisited if audit requirements demand 
separating actions taken under different roles.

### L1 Departure
When an L1's account is deactivated:
- Their supervised Teams have SupervisorUserId set to null
- Tickets submitted from those teams route directly to 
  the department's L2 until a new L1 is assigned
- Admin is alerted immediately on L1 deactivation so 
  the vacancy is visible and not silently missed

### Department Code
Department Code is a short alphanumeric identifier 
assigned by Admin (e.g. "PL-A", "PROD-001").

Used for:
- Display — shown in ticket lists, reports, 
  and email notifications for quick reference
- Reporting — group and filter tickets by department 
  in Phase 3 analytics and CSV exports

Not used for integration with external systems at this 
time. External system mapping is a future consideration.

## Consequences

**Routing is fully deterministic**
Given any submitter, the system can always calculate 
the complete approval chain from org data alone. 
No manual routing decisions required at submission time.

**No ticket can be stranded without a route**
L2 is always the fallback when L1 is absent. Admin 
is the final safety net when all L2s are unavailable.

**L1 leading multiple teams**
The supervisory relationship is modeled as 
Team.SupervisorUserId — a foreign key on the Team 
entity pointing to the supervising User. This allows 
one L1 to appear as SupervisorUserId on multiple Teams 
without a junction table.

**User-team relationship**
A user belongs to exactly one team. Modeled as 
User.TeamId — a foreign key on the User entity. 
No junction table required.

**EmployeeId enables cross-tenure reporting**
Phase 3 analytics can query "all tickets ever associated 
with this employee" by joining on EmployeeId across 
multiple User records.

**Department Code enables grouping**
Phase 3 analytics and CSV exports can group and filter 
by department code without relying on department names 
which may change over time.

**L2 visibility requires no special permission logic**
Seeing all L2 queues within a department is the default 
behavior for the L2 role. No per-queue permission grants 
needed. Simplifies authorization logic significantly.

**Soft delete on User entity**
Users are never hard deleted. IsActive flag controls 
visibility. Deactivated users appear in audit trails 
with a (deactivated) label. EF Core global query filter 
applies IsActive = true automatically to all active 
user queries, with explicit override when historical 
data is needed.