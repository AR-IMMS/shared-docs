# Agent lifecycle — recovery and maintenance contracts

Companion to Flow 02 (Agent Registration & Management) and Flow 05
(Incident-driven Maintenance). Target behavior; acceptance tests pending.

## Enrollment

```mermaid
flowchart TD
  A([IT Admin selects Node]) --> B{Eligible and authorized?}
  B -->|No| C[Reject]
  B -->|Yes| D[Create invitation]
  D --> E[Agent redeems invitation]
  E --> F{Gate open and invitation valid?}
  F -->|No| C
  F -->|Yes| G[Commit technical enrollment]
  G --> H[Synchronize business binding]
  H -->|Temporary failure| I[Automatic retry]
  I --> H
  H -->|Confirmed conflict| J[Needs reconciliation]
  H -->|Success| K([Linked Agent visible])
```

Technical enrollment and Core binding are separate milestones. Repeated delivery
of the same completed generation must not create another binding or audit fact.
An enrollment already committed before gate closure can still synchronize.

## Enter / exit maintenance

```mermaid
flowchart TD
  A([Authorized maintenance request]) --> B[Record original intent]
  B --> C[Acquire exclusive enrollment gate]
  C --> D{Exact technical and business binding agree?}
  D -->|No| E[Reject and restore safe previous gate state]
  D -->|Yes| F[Commit lifecycle and audit]
  F --> G{Outcome known?}
  G -->|No| H[Keep gate fenced; recover]
  H --> G
  G -->|Rollback confirmed| E
  G -->|Committed| I{ACTIVE and valid placement?}
  I -->|Yes| J[Open gate]
  I -->|No| K[Keep gate closed]
  J --> L([Complete])
  K --> L
```

Maintenance does not revoke the existing Agent or stop its telemetry. If a
technical enrollment is not yet synchronized, the transition is rejected safely;
retry after synchronization. A pending operation is recovered using its identity,
not by submitting a different lifecycle command to bypass it.

## Unlink

```mermaid
flowchart TD
  A([IT Admin requests unlink]) --> B[Accept operation]
  B --> C[Acquire gate and validate exact binding]
  C --> D[Revoke technical binding and credentials]
  D --> E[Finalize Core binding and audit]
  E -->|Unknown outcome| F[Recover and retry]
  F --> E
  E -->|Confirmed| G[Complete safe gate state]
  G --> H[Retain terminal outcome]
  H --> I([Completed])
```

Unlink targets one immutable binding generation. Credentials already revoked
are never restored as compensation. Maintenance state is not changed by unlink.

## Gate policy

| Lifecycle | Placement | Gate owner | Policy |
|---|---|---|---|
| ACTIVE | Valid | None | May open after confirmed safe completion |
| ACTIVE | Missing | None | Closed |
| MAINTENANCE | Any | None | Closed |
| RETIRED | Any | None | Closed |
| Any | Any | Pending operation | Closed and fenced |
| Unknown | Any | Any | Fail closed |

An open gate is not proof of enrollment success: invitation validity and binding
uniqueness still apply. An existing closure is not overridden by unrelated unlink.

## Frontend operation contract

Existing Core Fleet APIs remain the entrypoint. Existing Asset lifecycle retry
contract remains responsible for maintenance recovery.

| Status | Meaning |
|---|---|
| ACCEPTED | Submission acknowledged |
| RUNNING | Execution or retry in progress |
| COMPLETED | Confirmed business and gate outcome |
| REJECTED | Definitive rejection |
| REQUIRES_ATTENTION | Unresolved conflict or unavailable outcome |

Do not submit another mutation just because polling is slow. Pause visibility
requires separate runtime verification. An already retained terminal outcome can
be read after execution journal expiry. Legacy expired outcomes may remain unknown.
