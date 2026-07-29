# ADR-002: Ticket Statuses and Transitions

## Status
Accepted

## Context
A ticket moves through multiple states from creation to 
resolution. Status names must be intuitive to both technical 
and non-technical stakeholders. Transitions must be explicit 
and enforceable — no ticket should be able to reach an 
invalid state through any code path.

## Decision

### Statuses

| Status | Description |
|---|---|
| New | Ticket created, not yet started. Can be unassigned or assigned. Assignment alone does not change status. |
| InProgress | IC has explicitly started working on it by clicking Accept or Start |
| OnHold | IC is blocked waiting on external input. SLA timer paused. |
| Submitted | IC has submitted the ticket. Awaiting system routing. |
| UnderReviewL1 | Active with L1 supervisor for approval |
| UnderReviewL2 | Active with L2 supervisor for approval |
| Approved | Fully approved. Terminal state. |
| Rejected | Rejected by L1 or L2. Terminal state. |
| Canceled | Canceled by ticket owner. Terminal state. |

### Important Distinctions
- Returned is NOT a status. It is a transition action that 
  moves a ticket back to InProgress. A ticket never persists 
  in a Returned state.
- Assignment does not change status. A New ticket that gets 
  assigned remains New until the IC explicitly starts it 
  by clicking Accept or Start.
- Terminal states (Approved, Rejected, Canceled) cannot 
  transition to any other state.

### Valid Transitions

| From | To | Trigger | Actor |
|---|---|---|---|
| New | InProgress | IC clicks Accept or Start button | IC or assignee |
| New | Canceled | Cancel action | Ticket owner |
| New | New | Reassigned | L1, L2, Admin |
| InProgress | OnHold | Hold action | Assignee |
| InProgress | Submitted | Submit action | Assignee |
| InProgress | Canceled | Cancel action | Ticket owner |
| OnHold | InProgress | Resume action | Assignee or L1 |
| OnHold | Canceled | Cancel action | Ticket owner |
| Submitted | UnderReviewL1 | System routing | System |
| Submitted | UnderReviewL2 | System routing — L1 unavailable | System |
| Submitted | Approved | System auto-approve — L2 or Admin submitted | System |
| UnderReviewL1 | UnderReviewL2 | L1 approves, L2 exists | L1 |
| UnderReviewL1 | Approved | L1 approves, no L2 exists | L1 |
| UnderReviewL1 | InProgress | L1 returns to submitter | L1 |
| UnderReviewL1 | Rejected | L1 rejects | L1 |
| UnderReviewL2 | Approved | L2 approves | L2 |
| UnderReviewL2 | InProgress | L2 returns to submitter | L2 |
| UnderReviewL2 | UnderReviewL1 | L2 returns to L1 | L2 |
| UnderReviewL2 | Rejected | L2 rejects | L2 |

### Status Trigger Clarifications
- New → InProgress is triggered by an explicit Accept or 
  Start button click by the IC. Simply opening or viewing 
  a ticket does not trigger it. The timestamp of this 
  action is recorded as WorkStartedAt on the ticket and 
  is used for measuring time-to-start metrics.

### OnHold Rules
- Requires a mandatory reason
- Optional WaitingOn field — free text, can reference 
  a person, team, or vendor
- System records OnHoldSince timestamp automatically
- If a ticket remains OnHold beyond a configurable 
  threshold (default 5 business days, set by Admin), 
  L1 is notified automatically
- SLA timer pauses when ticket enters OnHold
- SLA timer resumes when ticket returns to InProgress
- Total OnHold time is tracked in TotalOnHoldMinutes 
  on the ticket, updated on each OnHold → InProgress 
  transition

### SLA and OnHold
The purpose of pausing SLA during OnHold is not deadline 
enforcement — it is accurate measurement of actual work 
time.

Actual Resolution Time = Total Age − Total Time On Hold

This metric surfaces in Phase 3 analytics to distinguish 
genuine team performance from external dependency delays.
In Phase 4 the AI layer uses actual work time — not total 
age — to generate time-to-completion predictions.

### Cancellation Rules
- Valid from New, InProgress, and OnHold states only
- Submitted or active workflow tickets cannot be canceled 
  by the IC — the workflow engine owns them at that point
- Mandatory cancellation reason required — no reason, 
  no cancel
- L1 supervisor is notified on cancellation
- If L1 is also the ticket creator, they are notified 
  once in their supervisor capacity only — not twice
- Canceled tickets are reportable

### Return Count
- Every return action increments ReturnCount on the ticket
- No hard limit on the number of returns
- Tickets returned 3 or more times are visually flagged 
  in the UI as a signal that communication between the 
  IC and supervisor needs attention
- ReturnCount is a reportable metric
- Return is always initiated by a supervisor — 
  never by the IC

### OnHold Queue Visibility
The OnHold queue is a dedicated page separate from the 
main inbox:

| Role | Visibility |
|---|---|
| IC | Their own OnHold tickets only |
| L1 | All OnHold tickets across their ICs |
| L2 | All OnHold tickets across their entire department |
| Admin | Org-wide OnHold tickets |

The queue displays: Ticket Title, Assignee, On Hold Since, 
Reason, WaitingOn, Days On Hold.

For L1 and L2 the queue also shows Days Overdue — 
how many days past the configurable threshold the ticket 
has been sitting OnHold without resolution.

### Ticket Timestamps
The following timestamps are captured on the Ticket entity 
for operational reporting and Phase 4 AI predictions:

| Timestamp | Captured When |
|---|---|
| CreatedAt | Ticket created |
| AssignedAt | Ticket first assigned to a user |
| WorkStartedAt | IC clicks Accept or Start (New → InProgress) |
| SubmittedAt | IC submits ticket |
| FirstReviewAt | L1 first acts on the ticket |
| ApprovedAt | Ticket reaches Approved status |
| RejectedAt | Ticket reaches Rejected status |
| CanceledAt | Ticket reaches Canceled status |
| TotalOnHoldMinutes | Running total updated on each OnHold → InProgress transition |

These timestamps enable:
- Phase 3: operational metrics, SLA reporting, 
  and cycle time analysis
- Phase 4: AI-driven time-to-completion predictions 
  based on ticket type, priority, team, and 
  historical patterns

## Consequences
- State machine enforced in the Domain layer — 
  Ticket entity exposes named transition methods only. 
  No code path can set Status directly via a public setter.
- Every transition is recorded in TicketHistory with 
  actor, timestamp, from status, to status, 
  and optional comment.
- Returned tickets land in InProgress — same inbox 
  experience as a freshly started ticket, 
  full history intact.
- The system, not the IC, decides whether a submitted 
  ticket routes to L1 or L2 based on L1 availability. 
  The IC sees only UnderReview — the level is not 
  exposed to them.
- OnHold is a first-class status with its own dedicated 
  queue, visibility scoping, and automated alerting — 
  not a workaround or informal state.
- All timestamps are nullable — they are only populated 
  when the relevant event occurs. A canceled ticket 
  will have CanceledAt populated but not ApprovedAt.