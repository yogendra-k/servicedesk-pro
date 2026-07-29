# ADR-004: Ticket Routing Rules

## Status
Accepted

## Context
When a ticket is submitted, the system must determine 
who reviews and approves it. Routing must be deterministic,
auditable, and derived automatically from the org hierarchy.
Manual routing decisions at submission time introduce 
human error and inconsistency.

The IC submitting a ticket should not need to know or 
decide where it goes. The system owns that decision.

## Decision

### Core Principle
Routing is based on who submits the ticket — 
not who created it. The submitter's position in the 
org hierarchy determines the approval chain.

This means:
- If L2 creates a ticket and assigns it to an IC, 
  and the IC submits it — it routes based on the IC's 
  position, not the L2's
- The approval chain is captured at submission time 
  as a snapshot — org changes after submission do not 
  affect in-flight tickets

### Submission Routing Table

| Submitter Role | Routes To | Notes |
|---|---|---|
| IC | IC's Team's L1 | Standard path |
| L1 | L1's assigned L2 | Skips L1 review — they are L1 |
| L2 | Auto-approved | Highest authority in workflow |
| Admin | Auto-approved | Outside the workflow chain |

### Edge Case Routing Table

| Scenario | Routes To | Notes |
|---|---|---|
| Team has no L1 assigned | Department L2 | L1 vacancy, Admin alerted |
| L1 is on leave, has delegate | L1's delegate | Delegate acts as L1 |
| L1 is on leave, no delegate | Department L2 | L2 acts as fallback |
| L2 unavailable | No automatic fallback | Another L2 self-assigns or Admin reassigns |
| All L2s unavailable | Blocked, Admin alerted | Admin is safety net of last resort |

### Auto-Approve Behavior
When L2 or Admin submits a ticket, the system 
immediately transitions the ticket to Approved.
This is not a silent approval — it is explicitly 
recorded in TicketHistory:
Action: AutoApproved
Actor: System
Reason: Submitted by highest approval authority
(L2 or Admin)
Timestamp: UTC timestamp of submission

The ticket creator receives a notification that their 
ticket was auto-approved with the reason recorded.

### Approval Chain Snapshot
At the moment of submission the system captures the 
approval chain as columns on the Ticket entity:

- L1ApproverId      → nullable Guid, captured at submission
- L2ApproverId      → nullable Guid, captured at submission
- SubmitterRole     → enum, role of submitter at submission time
- SubmittedByUserId → who triggered the submission

These columns are written once at submission and never 
updated. They are nullable because L2 is not always 
known at submission time (e.g. team has no L1, routes 
directly to L2, so L1ApproverId would be null).

Org changes after submission do not affect these values.
If an L1 or L2 leaves the org after submission, the 
audit trail remains accurate because it references who 
was responsible at the time of submission — not who 
holds that role today.

### IC Visibility Into Routing
The IC is deliberately blind to routing details.

When a ticket is submitted the IC sees:
Status: Under Review
The IC does not see:
- Which level is reviewing (L1 or L2)
- Who the specific reviewer is
- Why it routed to L2 instead of L1

This is intentional. Exposing routing details to ICs 
creates two problems:
1. ICs may try to time submissions to route around 
   specific reviewers
2. It adds unnecessary complexity to the IC experience 
   without adding value

Supervisors and Admins can see full routing details 
including which level is active and who the reviewer is.

### Return Routing
When a ticket is returned it always goes back to 
the submitter at that review level.
The return target is looked up from the approval 
chain snapshot — not recalculated from current org data.

| Returned From | Returns To | Next Submission Routes To |
|---|---|---|
| L1 returns | IC | L1 again — full chain |
| L2 returns to IC | IC | L1 first, then L2 — full chain |
| L2 returns to L1 | L1 | L2 again directly |

When L2 returns a ticket to IC, the full approval 
chain runs again from L1. This ensures L1 is aware 
of all changes before L2 sees the revised ticket.
When L2 returns to L1 directly, L1 re-reviews and 
resubmits to L2 without IC involvement.

### Delegation Rules
Delegation is resolved at routing time, 
not at submission time:

1. System determines the target reviewer 
   from org hierarchy
2. System checks if target is on leave
3. If on leave and delegate assigned → 
   route to delegate
4. If on leave and no delegate → 
   apply edge case routing rules
5. Delegation is one level only — if the delegate 
   is also on leave, apply edge case routing rules,
   do not chain delegates further

**Why one level only:**
Chaining delegates creates circular chain risk, 
makes audit trails hard to follow, and handles 
an edge case of an edge case. The L2 fallback 
handles unavailability cleanly without the complexity.

### Routing Is Always System-Driven
No user can manually select where their ticket routes.
Routing is fully automatic, derived from:
- Submitter's role
- Submitter's org position (team, L1, L2)
- L1 availability at time of submission
- Delegation assignments at time of submission

The only human intervention in routing is:
- Admin reassigning a ticket blocked due to 
  all L2s being unavailable
- Another L2 self-assigning from an absent 
  L2's queue

## Consequences

**Routing is predictable and auditable**
Given any ticket, the system can always explain 
exactly why it routed where it did — from the 
approval chain snapshot and the org data at 
time of submission.

**Approval chain columns on Ticket entity**
L1ApproverId, L2ApproverId, SubmitterRole, and 
SubmittedByUserId are stored as columns on the 
Ticket table. A separate TicketApprovalChain table 
was considered but rejected — the chain is captured 
once and never changes, so normalization adds joins 
without adding value.

**Org changes do not affect in-flight tickets**
The approval chain snapshot insulates active tickets 
from org restructuring. A ticket submitted before 
a reorg completes its original approval chain 
unchanged.

**Delegation chains are intentionally shallow**
One level of delegation only. If the delegate is 
also unavailable the system applies edge case rules 
rather than chaining indefinitely. This prevents 
hard-to-debug routing chains and eliminates the 
risk of circular delegation loops.

**IC experience is intentionally simple**
ICs submit and wait. They do not manage or see 
routing details. This reduces cognitive load for 
the most common system user and prevents gaming 
of the approval chain.

**Auto-approve is transparent, not silent**
L2 and Admin submissions are immediately approved 
but always with an explicit system-generated audit 
entry. Compliance and reporting can identify 
auto-approved tickets and their justification 
at any time.

**Full chain on L2 return to IC**
When L2 returns a ticket to IC, the IC resubmits 
and the full chain runs again — L1 first, then L2. 
L1 is never bypassed on resubmission. This ensures 
L1 is always aware of what L2 is reviewing and 
maintains accountability at every level.