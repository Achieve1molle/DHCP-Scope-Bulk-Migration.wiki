Welcome to the DHCP-Scope-Bulk-Migration wiki!

# DHCP Scope Bulk Migration Rev 1.0 Wiki

This wiki is the detailed operator and engineering reference for `DHCP_Scope_Bulk_Migration_Rev1.0.ps1` and `DHCP_Scope_Bulk_Migration_Rev1.0.csv`. It expands on the README with design intent, exact phase placement, state detection, CSV planning, execution gates, validation, troubleshooting, and recovery guidance.

## Contents

- [Purpose](#purpose)
- [Terminology](#terminology)
- [Migration Model](#migration-model)
- [Detailed Sequence](#detailed-sequence)
- [CSV Planning Guide](#csv-planning-guide)
- [Phase I Runbook](#phase-i-runbook)
- [Phase II Runbook](#phase-ii-runbook)
- [Resume and Recovery Model](#resume-and-recovery-model)
- [Evidence and Audit Artifacts](#evidence-and-audit-artifacts)
- [Validation and Acceptance Criteria](#validation-and-acceptance-criteria)
- [Troubleshooting Guide](#troubleshooting-guide)
- [Operational Safeguards](#operational-safeguards)
- [Example Change Plan](#example-change-plan)

---

## Purpose

The automation moves Windows DHCP scopes from a legacy failover topology to a new failover topology without requiring all scopes to complete as one indivisible batch. Each scope is validated, backed up, migrated, compared, and recorded independently.

The workflow deliberately uses two phases because the intermediate and final ownership states occur on different servers:

```text
Original:
LegacyHub <-> LegacyEdge

After Phase I:
LegacyEdge <-> NewHub

After Phase II:
NewHub <-> NewEdge
```

The temporary Phase I relationship provides a controlled bridge to the new DHCP environment. Phase II completes the target topology only after New EQB has the scope and lease data.

---

## Terminology

### Legacy Hub

Original central DHCP partner. Identified by `LegacyHub`.

### Legacy Edge

Original edge DHCP partner and Phase I execution server. Identified by `LegacyEdge`.

### New Hub or New EQB

New centralized DHCP server, temporary Phase I standby partner, and Phase II execution server. Identified by `NewHub`.

### New Edge

Final edge DHCP partner established during Phase II. Identified by `NewEdge`.

### Temporary Relationship

Hot Standby relationship between Legacy Edge and New EQB. Identified by `TempRelationship`.

### Final Relationship

Hot Standby relationship between New EQB and New Edge. Identified by `FinalRelationship`. Every enabled Phase II row requires a unique final name.

### Baseline

CSV snapshot of leases used to verify that expected leases remain present after detach and replication actions.

---

## Migration Model

```mermaid
stateDiagram-v2
    [*] --> OriginalLegacyFailover
    OriginalLegacyFailover: LegacyHub and LegacyEdge
    OriginalLegacyFailover: Load Balance relationship

    OriginalLegacyFailover --> DetachedOnLegacyEdge: Remove scope from original relationship
    DetachedOnLegacyEdge: Scope and leases retained on LegacyEdge

    DetachedOnLegacyEdge --> TemporaryEQBFailover: Create or join temporary relationship
    TemporaryEQBFailover: LegacyEdge active
    TemporaryEQBFailover: NewHub standby
    TemporaryEQBFailover: Hot Standby

    TemporaryEQBFailover --> DetachedOnNewHub: Phase II removes temporary scope relationship
    DetachedOnNewHub: Scope and leases retained on NewHub

    DetachedOnNewHub --> FinalNewEdgeFailover: Create or recover final relationship
    FinalNewEdgeFailover: NewEdge active
    FinalNewEdgeFailover: NewHub standby
    FinalNewEdgeFailover: Hot Standby

    FinalNewEdgeFailover --> [*]
```

### Why the workflow is resumable

A DHCP relationship change can succeed even if a later validation or logging operation fails. A nonresumable script would incorrectly assume the original state still exists and could stop or take an unsafe action. The automation therefore interrogates the live scope relationship before continuing.

---

## Detailed Sequence

```mermaid
sequenceDiagram
    autonumber
    actor Operator
    participant CSV as DHCP_Scope_Bulk_Migration_Rev1.0.csv
    participant LE as Legacy Edge
    participant LH as Legacy Hub
    participant EQB as New EQB
    participant NE as New Edge
    participant OUT as Backup and Results

    rect rgb(235,245,255)
        Note over Operator,OUT: Phase I runs locally on Legacy Edge
        Operator->>CSV: Set enabled rows to Phase 1
        Operator->>LE: Start elevated Windows PowerShell 5.1
        LE->>CSV: Import and validate rows
        LE->>LE: Verify local server equals LegacyEdge
        LE->>LE: Validate ScopeId and ScopeName
        LE->>LE: Detect original, detached, or temporary state
        alt Original relationship is present
            LE->>LE: Export local leases and reservations
            LE->>LH: Export partner leases and reservations
            LE->>OUT: Save consolidated baseline
            LE->>OUT: Back up local DHCP database
            LE->>LH: Remove scope from original relationship
        else Original relationship already detached
            LE->>OUT: Load prior baseline
            alt Baseline unavailable
                LE->>LE: Use retained local leases as recovery baseline
                LE->>OUT: Save recovery baseline
            end
        else Temporary relationship already established
            LE->>OUT: Load baseline and continue validation
        end
        LE->>LE: Verify expected leases remain
        alt Temporary relationship does not exist
            LE->>EQB: Create Hot Standby relationship
        else Relationship exists without this scope
            LE->>EQB: Add scope to temporary relationship
        else Scope already belongs to temporary relationship
            LE->>LE: Reuse existing relationship
        end
        LE->>EQB: Validate replicated leases
        LE->>OUT: Save comparisons, relationship details, and summary
    end

    rect rgb(240,255,240)
        Note over Operator,OUT: Phase II runs locally on New EQB
        Operator->>CSV: Change enabled rows to Phase 2
        Operator->>EQB: Start elevated Windows PowerShell 5.1
        EQB->>CSV: Import and validate rows
        EQB->>EQB: Validate unique FinalRelationship names
        EQB->>EQB: Accept temporary, detached, or final live state
        EQB->>EQB: Verify local server equals NewHub
        EQB->>EQB: Load local Phase II baseline
        alt Local Phase II baseline is absent
            EQB->>EQB: Export current local leases
            EQB->>OUT: Save Phase2Baseline ScopeId CSV
        end
        EQB->>OUT: Back up local DHCP database
        alt Scope is still in temporary relationship
            EQB->>LE: Remove scope from temporary relationship
        else Temporary relationship already detached
            EQB->>EQB: Skip detach
        else Final relationship already established
            EQB->>EQB: Skip detach and creation
        end
        EQB->>EQB: Validate leases retained locally
        alt Final relationship is absent
            EQB->>NE: Create final Hot Standby relationship
        else Final relationship exists without scope
            EQB->>NE: Add scope to final relationship
        else Scope already belongs to final relationship
            EQB->>EQB: Reuse final relationship
        end
        EQB->>NE: Validate final scope and lease replication
        EQB->>OUT: Save comparisons, health evidence, and summary
    end
```

---

## CSV Planning Guide

### Release file names

```text
DHCP_Scope_Bulk_Migration_Rev1.0.ps1
DHCP_Scope_Bulk_Migration_Rev1.0.csv
```

### Canonical header

```csv
Enabled,Phase,ScopeId,ScopeName,LegacyHub,LegacyEdge,NewHub,NewEdge,ReservePercent,MCLT,TempRelationship,FinalRelationship,BackupRoot,OutputRoot,StopOnValidationFailure
```

### Planning worksheet

Before editing the CSV, collect the following for every scope:

```text
Scope network address
Exact scope display name
Original Hub server
Original Edge server
New EQB server
New Edge server
Approved reserve percentage
Approved MCLT
Temporary relationship name
Unique final relationship name
Backup directory
Output directory
```

### Relationship naming convention

A recommended convention includes location, server pair, scope identifier, and mode.

Temporary relationship example:

```text
EAG-Legacy-EQB-HS
```

Final relationship examples:

```text
EAG-EQB-2022-Scope10-HS
EAG-EQB-2022-Scope20-HS
```

A temporary name can be shared by multiple scopes if the scopes intentionally belong to the same temporary server pair. Final names must be unique across enabled Phase II rows for this release.

### Complete annotated example

```csv
Enabled,Phase,ScopeId,ScopeName,LegacyHub,LegacyEdge,NewHub,NewEdge,ReservePercent,MCLT,TempRelationship,FinalRelationship,BackupRoot,OutputRoot,StopOnValidationFailure
TRUE,1,192.168.10.0,MigrationTestScope1,2k6EQADHCP02,2k6EdgeDHCP01,2k2EQBDHCP01,2k2EdgeDHCP01,10,00:05:00,EAG-Legacy-EQB-HS,EAG-EQB-2022-HS,C:\DHCPMigration\Backup,C:\DHCPMigration\Results,FALSE
TRUE,1,192.168.20.0,MigrationTestScope2,2k6EQADHCP02,2k6EdgeDHCP01,2k2EQBDHCP01,2k2EdgeDHCP01,10,00:05:00,EAG-Legacy-EQB-HS,EAG-EQB-2022-HS2,C:\DHCPMigration\Backup,C:\DHCPMigration\Results,FALSE
```

Interpretation of row one:

```text
Enabled: Process the row.
Phase: Run Phase I on 2k6EdgeDHCP01.
ScopeId: Migrate the 192.168.10.0 scope.
ScopeName: Confirm the display name is MigrationTestScope1.
LegacyHub: Original partner is 2k6EQADHCP02.
LegacyEdge: Retaining source and Phase I execution server is 2k6EdgeDHCP01.
NewHub: Temporary partner and Phase II execution server is 2k2EQBDHCP01.
NewEdge: Final partner is 2k2EdgeDHCP01.
ReservePercent: Reserve 10 percent for Hot Standby.
MCLT: Use five minutes.
TempRelationship: Use EAG-Legacy-EQB-HS for Phase I.
FinalRelationship: Use unique name EAG-EQB-2022-HS for Phase II.
BackupRoot: Store DHCP backups below C:\DHCPMigration\Backup.
OutputRoot: Store run evidence below C:\DHCPMigration\Results.
StopOnValidationFailure: Continue to later enabled rows after this row fails.
```

### Phase transition procedure

Do not create a second CSV with subtly different scope data unless change control requires separate files. A safer procedure is:

1. Archive the successful Phase I CSV with the run evidence.
2. Copy the CSV to the New EQB staging directory.
3. Change only `Phase` from `1` to `2` for approved rows.
4. Recheck unique `FinalRelationship` names.
5. Run Phase II preflight.
6. Archive the exact Phase II CSV with the Phase II evidence.

---

## Phase I Runbook

### Execution location

Run Phase I locally on the server named in `LegacyEdge`.

### Phase I pre-change checklist

- CSV rows are marked `Phase=1`.
- Script and CSV are present on Legacy Edge.
- PowerShell is elevated.
- DHCP Server service is running.
- Scope ID and name match.
- Original failover relationship is healthy, unless resuming a partial migration.
- Legacy Hub is reachable when the original relationship is present.
- New EQB is reachable.
- Backup and output directories are writable.

### Phase I preflight

```powershell
Set-Location C:\Staging

.\DHCP_Scope_Bulk_Migration_Rev1.0.ps1 `
    -ConfigFile ".\DHCP_Scope_Bulk_Migration_Rev1.0.csv" `
    -PreflightOnly
```

### Phase I execution

```powershell
.\DHCP_Scope_Bulk_Migration_Rev1.0.ps1 `
    -ConfigFile ".\DHCP_Scope_Bulk_Migration_Rev1.0.csv"
```

### Phase I acceptance criteria

For every successful scope:

- Local scope ID and name validation passed.
- Lease baseline contains the expected clients.
- Local DHCP backup exists and contains files.
- Original relationship no longer owns the scope.
- Temporary relationship is Hot Standby.
- Temporary relationship partner is New EQB.
- Lease comparison reports zero missing leases on New EQB.
- Migration summary shows `PASS`.

---

## Phase II Runbook

### Execution location

Run Phase II locally on the server named in `NewHub`, also called New EQB.

### Phase II CSV preparation

Change:

```text
Phase=1
```

to:

```text
Phase=2
```

for every scope approved for Phase II.

Confirm each final relationship is unique:

```text
EAG-EQB-2022-HS
EAG-EQB-2022-HS2
```

### Phase II pre-change checklist

- CSV rows are marked `Phase=2`.
- Script and CSV are present on New EQB.
- PowerShell is elevated.
- New EQB contains each migrated scope.
- New EQB contains expected leases.
- Temporary relationship is present or the script can identify a valid detached resume state.
- New Edge is reachable.
- Final relationship names are unique.
- No scope is assigned to an unrelated relationship.
- Backup and output directories are writable.

### Phase II preflight

```powershell
Set-Location C:\Staging

.\DHCP_Scope_Bulk_Migration_Rev1.0.ps1 `
    -ConfigFile ".\DHCP_Scope_Bulk_Migration_Rev1.0.csv" `
    -PreflightOnly
```

### Phase II execution

```powershell
.\DHCP_Scope_Bulk_Migration_Rev1.0.ps1 `
    -ConfigFile ".\DHCP_Scope_Bulk_Migration_Rev1.0.csv"
```

### Phase II acceptance criteria

For every successful scope:

- A local Phase II baseline exists.
- Baseline comparison reports zero missing EQB leases.
- New EQB DHCP backup exists.
- Temporary relationship no longer owns the scope.
- Final relationship name matches the CSV.
- Final relationship is Hot Standby.
- Final partner is New Edge.
- Scope exists on New Edge.
- Lease comparison reports zero missing leases on New Edge.
- Reservations are exported from New Edge.
- Local DHCP service health validation passed.
- Migration summary shows `PASS`.

---

## Resume and Recovery Model

```mermaid
flowchart TD
    A[Read live failover relationship by ScopeId] --> B{Phase}
    B -->|Phase I| C{Live state}
    C -->|Original Legacy relationship| D[Capture both legacy partners and detach]
    C -->|No relationship| E[Resume as Detached]
    C -->|Expected temporary relationship| F[Resume and validate temporary state]
    C -->|Anything else| X[Stop row as unexpected state]

    B -->|Phase II| G{Live state}
    G -->|Expected temporary relationship| H[Validate backup then detach temporary scope]
    G -->|No relationship| I[Resume as DetachedFromLegacyEdge]
    G -->|Expected final relationship| J[Resume as FinalNewEdgeFailoverEstablished]
    G -->|Anything else| X

    D --> K[Validate retained leases]
    E --> K
    F --> K
    H --> L[Validate EQB leases]
    I --> L
    J --> L
    K --> M[Create, join, or validate temporary relationship]
    L --> N[Create, join, or validate final relationship]
    M --> O[Compare replicated leases]
    N --> O
    O --> P[Record PASS or failure evidence]
```

### Safe rerun guidance

- Do not attempt to reconstruct the prior state manually before rerunning.
- Do not recreate the original relationship solely to satisfy the script.
- Do not delete an existing final relationship solely because a prior validation failed.
- Rerun with the same intended CSV after reviewing the live relationship and evidence.
- The script should identify the live state and continue safely.

---

## Evidence and Audit Artifacts

### Run-level artifacts

```text
Migration.log
MigrationSummary.csv
```

### Scope-level artifacts

Examples include:

```text
LegacyEdge-Leases-Before.csv
LegacyHub-Leases-Before.csv
LegacyEdge-Reservations-Before.csv
LegacyHub-Reservations-Before.csv
LegacyEdge-AfterDetach.csv
EQB-Leases-AfterSync.csv
EQB-Leases-Phase2-Start.csv
EQB-Leases-AfterDetach.csv
NewEdge-Leases-Final.csv
NewEdge-Reservations-Final.csv
Compare-AfterDetach.csv
Compare-EQB.csv
Compare-EQB-Phase2-Start.csv
Compare-EQB-AfterDetach.csv
Compare-NewEdge-Final.csv
TemporaryFailover.txt
FinalFailover.txt
DatabaseSettings.txt
ScopeStatistics.csv
RecentWarningErrorEvents.csv
FAILURE.csv
FAILURE.txt
```

### Baseline files

Phase I baseline:

```text
Baseline_<ScopeId>.csv
```

Phase II local baseline:

```text
Phase2Baseline_<ScopeId>.csv
```

The Phase II baseline is intentionally created locally on New EQB when the Phase I output is not present on the new server.

---

## Validation and Acceptance Criteria

### Lease comparison statuses

- `MATCH`: IP address and client ID exist in both baseline and actual data with the same state.
- `STATE_CHANGED`: Lease exists, but address state differs.
- `MISSING`: Baseline lease is absent from the destination data.
- `NEW_LEASE`: Destination contains a lease that was not in the baseline.

A newly acquired lease is not automatically a failure. A missing baseline lease is treated as a failure during critical retention and replication checks.

### Relationship validation

The workflow checks:

- Relationship name
- Relationship mode
- Partner server
- Scope assignment
- Presence on both partners when state properties are unavailable
- Replicated leases on the destination

---

## Troubleshooting Guide

### Preflight reports the expected temporary relationship as a collision

Verify the current release includes logic that accepts either:

```text
TempRelationship
FinalRelationship
```

An expected temporary relationship is a valid Phase II starting state.

### Final relationship names are duplicated

Change `FinalRelationship` so every enabled Phase II row has a unique value. Rerun preflight before making changes.

### Relationship exists but scope is not assigned

This can be a partial-state residue from an interrupted run. When mode and partner match, the workflow attempts to add the scope to the existing relationship and then verifies assignment.

### Baseline files are absent on New EQB

Phase II creates a local baseline from current EQB leases before changing relationships. Confirm the local scope contains the expected leases before continuing.

### Relationship state property is missing

The DHCP module may expose `State`, `RelationshipState`, or neither in a specific query. The workflow checks properties safely and relies on partner presence, scope assignment, and lease replication for authoritative validation.

### Scope is assigned to an unexpected relationship

Stop and investigate. Do not rename the CSV merely to match an unapproved live condition. Determine whether the relationship belongs to another migration or was manually configured.

### Failure occurs after a detach operation

Review `LastCompletedStep` in `FAILURE.txt`. Confirm leases remain on the retained server. Correct the issue and rerun. The resume detector should skip the completed detach.

---

## Operational Safeguards

- Run only under an approved change.
- Use a dedicated operator account with required DHCP rights.
- Keep the console session open until the run ends.
- Preserve the exact script and CSV used for each phase.
- Archive logs, summaries, comparisons, and backups.
- Protect lease exports as sensitive operational data.
- Never edit baseline files to force a pass.
- Never use a friendly scope name in `ScopeId`.
- Never reuse a final relationship name across enabled Phase II rows.
- Never run Phase I on New EQB or Phase II on Legacy Edge.

---

## Example Change Plan

### Preparation

1. Review the scope inventory.
2. Complete the CSV.
3. Obtain peer review for server names, scope IDs, and relationship names.
4. Confirm final relationship-name uniqueness.
5. Verify DNS and remote management.
6. Confirm backup and output paths.

### Phase I window

1. Copy release files to Legacy Edge.
2. Run Phase I preflight.
3. Resolve validation failures.
4. Run Phase I.
5. Verify relationship and lease counts.
6. Archive Phase I evidence.

### Inter-phase review

1. Confirm every intended scope is on New EQB.
2. Confirm temporary failover is healthy or document valid resume state.
3. Change approved CSV rows to Phase `2`.
4. Copy release files to New EQB.

### Phase II window

1. Run Phase II preflight.
2. Resolve duplicate names or unexpected relationships.
3. Run Phase II.
4. Verify final relationships.
5. Compare New EQB and New Edge lease counts.
6. Archive Phase II evidence.
7. Close the change only after acceptance criteria pass.

---

## Release Notes

### Rev 1.0

- Two-phase scope migration
- Resume-aware live-state detection
- Temporary and final Hot Standby workflows
- Lease and reservation evidence
- Local server backups
- Local Phase II baseline recovery
- Unique final relationship validation
- Existing relationship and scope recovery
- Continue-to-next-row processing
- Detailed logs and failure evidence
