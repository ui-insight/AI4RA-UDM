# UDM Schema Specification

**Version:** 5.4.0. See [CHANGELOG.md](CHANGELOG.md) for the full version history. The companion JSON serialization lives at the repository root as [udm_schema.json](../udm_schema.json); its `metadata.version` is the version of record.

## Goal

The Unified Data Model (UDM) is a vendor-neutral data specification for research administration. It defines the entities, relationships, constraints, and patterns an institution uses to track the lifecycle of sponsored work: from funding opportunity, through proposal preparation and submission, through award management and compliance, to closeout.

The specification is **deliberately implementation-agnostic**. It does not prescribe a database engine, SQL dialect, or storage technology. Concepts are expressed as abstract rules (*"is required"*, *"is unique"*, *"is constrained to a set of values"*, *"must reference an existing record"*) that any relational store can implement using its native mechanisms. An institution adopts the UDM by mapping its source systems (ERP, eRA, HR, and custom systems) to the entities and constraints described here, then runs queries, dashboards, and integrations against a common shape.

**What this spec covers:**

- Entities, attributes, and primary keys.
- Relationships and foreign keys.
- Cross-row constraints: invariants the data must satisfy.
- Semantic conventions: which mechanism to use when more than one would fit.
- Allowed-value vocabularies and canonical codes for cross-institution interop.

**What this spec does not cover:**

- Storage engine, SQL dialect, indexing, partitioning, materialization.
- Enforcement mechanism for any rule (trigger, application logic, deferrable constraint, scheduled check) — only the rule that must hold.
- Query patterns, performance tuning, caching, denormalization for read efficiency.
- Numeric precision, rounding, and tolerance.
- UI, ETL pipelines, integration code, data-quality remediation workflows.

Where the spec says "is unique," "must reference," "sums to N," or "is required," those are abstract rules the data must satisfy. How a deployment enforces them is the institution's choice.

---

## Architecture

**The UDM is the data model of the System of Record.** That single claim anchors what belongs in the model and what does not.

| Layer | Standard term | Holds | Tech profile | Examples |
|---|---|---|---|---|
| 1 | System of Record | UDM source-of-truth research administration data | Versioned OLAP storage with transaction metadata capture | Apache Iceberg + Nessie, Dolt, PostgreSQL temporal tables |
| 2 | System of Engagement | Non-UDM application infrastructure: authentication, session state, in-flight drafts, observability | OLTP, transactional, user-facing | PostgreSQL or equivalent |
| 3 | System of Insight | Derived data: review findings, dashboards, reports, computed aggregates | View / projection layer inside the System of Record's query engine | Trino views, materialized views |
| 4 | System of Action | Automated work and its run state: workflow runs, scheduled jobs, submission tooling, notifications, automated agents | Event-driven or scheduled, with run logs and human approval where needed | Workflow engines, job schedulers, integration tools, AI agents |

ETL or streaming pipelines carry finalized application data from the System of Engagement into the System of Record. The System of Insight requires no data movement; it lives entirely inside the System of Record's query engine. It reads only from the System of Record, by design, so its views can be rebuilt at any time. The System of Action reads from the System of Record and the System of Insight to decide what to do, works within limits people set, and keeps a record of what it did. Results that are research administration facts, such as a SubmissionAttempt, go back into the System of Record; its run state stays in the System of Action.

**The regeneration test.** Data belongs in UDM only if it is source-of-truth research administration data that cannot be regenerated from other UDM data plus engine logic. Derived data (review findings, requirement-satisfaction checklists, computed aggregates) lives in the System of Insight. Infrastructure data (sessions, telemetry) lives in the System of Engagement. Automation run state (submission tooling artifacts, workflow and job runs) lives in the System of Action. Row history lives in the storage layer's versioned history; UDM has no audit-log entity for this reason.

**Where logic lives.** Logic follows the same layering as data. The UDM fully specifies the logic the System of Record owns, ships reference implementations for the System of Insight, and deliberately leaves workflow logic to the institution.

| Kind of logic | Examples | Where it lives | How the UDM specifies it |
|---|---|---|---|
| Invariants (validation) | Two-FK exclusive-or, lifecycle chain rules, conditional-required columns | System of Record enforcement; mechanism (constraint, trigger, scheduled check) is the institution's choice | Typed cross-row constraints, machine-readable |
| Derivation | Current_End_Date, Current_Total_Funded, lineage roots | Write-path recompute against the System of Record | Derived-value rules with documented recompute triggers |
| Business / analytical | Active awards, overdue deliverables, requirement satisfaction, review findings | System of Insight views over UDM data | Example views as reference implementations; finding and checklist shapes documented as patterns |
| Workflow / process | Approval gating, reviewer auto-assignment, escalation | System of Action, reading Insight views | Deliberately unspecified; the spec documents the data the workflow reads, never the workflow itself |
| Usage conventions | Modification vs new Award, role-bearer changes, submission events | Consumers and integrators | Semantic conventions |

**The module taxonomy.** Everything specified is a module: a named, fully specified, versioned slice of research administration capability. An implementation is described by what it adopts.

- **Core modules** — the universal capabilities, required of every implementation. Each is named for the sentence every institution can say: Actors ("we track the people and organizations involved"), Funding Cycle ("we pursue and manage funded agreements, opportunity through closeout"), Effort ("we commit and certify effort on funded work"), Finance ("we manage the money"), Compliance ("we meet regulatory and policy obligations"), Records ("we keep the records that accumulate around the work"). Outputs ("we report what the work produced") joins the core at its release.
- **Optional modules** — capabilities only some institutions exercise, adopted by declaration, e.g. "UDM 5.1 core + modules: compliance_protocols, human_subjects, governance." Available as of v2.3: Compliance Protocols (the spine), Animal Research, Human Subjects, Biosafety, Governance, and Committee Protocol Review; each is specified in `vignettes/modules/` and serialized under `modules.optional` in the JSON artifact. Planned: IP (requires the Outputs core module).
- **Local extensions** — institution-specific additions outside the specification. The *Local extensions* section documents common cases and where they belong.

Two laws govern every module, core or optional:

1. **The capability criterion.** A module must be a capability an institution recognizably exercises: the adopter can finish the sentence "we do X." Universality decides the tier. Modules are carved by story, never by abstraction depth; a "detail pack" is not a module.
2. **The encapsulation rule.** A module may add its own tables, which may reference core tables (and declared module dependencies) by foreign key, and nothing else. It may not add columns to, alter constraints of, or extend the closed vocabularies of the core or of other modules. Two sanctioned extension points exist by design: (1) the Records target registry — a module declares which of its tables are attachable, and the core Records tables honor declared targets; (2) AllowedValues — a module may define its own value groups. Anything a module needs beyond that is either a core change (shipped in a core minor release, justified on its own merits, harmless without the module) with the module declaring a minimum core version, or it isn't core's business.

---

## Core modules

| Core module | Tables |
|---|---|
| **Actors** | Personnel, PersonnelCredential, PersonnelIdentifier, Organization, OrganizationCapability, OrganizationIdentifier, OrganizationRole, ContactDetails |
| **Funding Cycle** | RFA, RFARequirement, Proposal, SubmissionAttempt, PreAwardAuthorization, Award, Modification, Subaward, Negotiation, Terms, Deliverable, Report, Closeout |
| **Effort** | TeamRole, Effort |
| **Finance** | Budget, Fund, Account, FinanceCode, Transaction, RateAgreement, IndirectRate, Payment, CostShare, Equipment |
| **Compliance** | ComplianceRequirement, ComplianceCoverage, ProtocolRole, ConflictOfInterest, OtherSupport, OtherSupportDisclosure, PolicyException |
| **Records** | Document, Communication, Restriction, Deadline, Classification, Action, Approval, CommunicationResponse |

Core modules are the universal capabilities of research administration; every implementation carries all of them. Two additional tables — **AllowedValues** and **BudgetCategory** — are implementation tables that support the model's mechanics (controlled vocabularies and shared reference codes) and are intentionally not a core module. They are documented at the end of the Table reference.

---

## Universal patterns

These patterns recur throughout the schema. Recognizing them is the fastest path to reading the table reference.

### Identifier convention

Every table has a primary key named `TableName_ID`. The primary key is opaque (no business meaning is implied by the value) and unique across the table. One deliberate exception: `AllowedValues` uses the singular `AllowedValue_ID`, since each row is a single allowed value.

### Hierarchy

Self-referencing parent/child relationships use a `Parent_TableName_ID` column: an organization's parent unit, an account's parent, an award's prime segment, a cascading subaward's parent, a team's parent team, a two-level vocabulary's parent value. Used by Organization, Account, Award, Subaward, Team, AllowedValues. A chain to an earlier row of the same table uses `Previous_TableName_ID` instead: the earlier-stage row (Budget, Effort, CostShare, Payment; see *Lifecycle_Stage discriminator*), the predecessor in a renewal cycle (ComplianceRequirement), the prior version (Document), the proposal-stage role an award-stage role was copied from (TeamRole), or the predecessor in a lineage (Proposal, Award). A reporting line between positions uses `Reports_To_Position_ID`, since people report along lines that can differ from how organizations nest. A hierarchy and a chain are different relationships and carry different names.

### Role-named foreign keys

A foreign key whose name carries the *role* of the relationship rather than just the target table. Used on tables that reference the same target table in multiple roles. Examples:

- `Award.Sponsor_Organization_ID`
- `Award.Prime_Sponsor_Organization_ID`
- `Award.Administering_Organization_ID`
- `Proposal.Submitting_Organization_ID`
- `Subaward.Subrecipient_Organization_ID`

### Polymorphic attachment

Seven tables in the Records core module can attach to *any* listed parent table via two columns:

- `Related_Entity_Type`: the name of the table being attached to, constrained to a per-attachment list of allowed table names.
- `Related_Entity_ID`: the primary key value in that table.

The Records core module generalizes the everyday RA concept of "attaching a document to an award" to all the things that accumulate around a record: files, correspondence, restrictions, deadlines, tags, work items, and structured responses.

The model requires that the referenced record exists. See *Implementation guidance* for enforcement options.

### Lifecycle_Stage discriminator

Four tables carry a `Lifecycle_Stage` column that distinguishes records of the same shape at different points in their lifecycle:

| Table | Stages (in order) |
|---|---|
| Budget | Proposed → Approved → Current → Actual |
| Effort | Proposed → Approved → Charged → Certified |
| CostShare | Proposed → Committed → Met / Waived |
| Payment | Scheduled → Invoiced → Paid → Reconciled |

Later-stage rows store a `Previous_*_ID` value pointing at the earlier-stage row they descend from. The stage order is canonical; stages may be skipped (e.g., Effort may jump from Proposed straight to Charged if no separate Approved record exists). When a stage is skipped, the later-stage row's `Previous_*_ID` points at the nearest existing earlier row. A row with no earlier-stage predecessor has `Previous_*_ID` set to null.

**Chain immutability.** Once a row at stage S has a later-stage descendant row referencing it through `Previous_*_ID`, the row at stage S is immutable in the business sense; its primary fields (amount, dates, mode-specific columns) do not change. Corrections after a descendant exists are made by inserting a new row at stage S (with its own descendant chain forward) rather than by editing the existing row. The superseded row is retained for history and is marked `Is_Active = false`. The `Updated_At` and audit columns on a frozen row may still be touched (e.g., to record a tombstone or a re-classification of `Is_Active`); those columns are metadata and not subject to the immutability rule.

**No chain branching.** At any given time, a parent row has at most one descendant via `Previous_*_ID` with `Is_Active = true`. If a correction creates a same-stage or later-stage sibling pointing at the same parent, the prior sibling is marked `Is_Active = false` (superseded). When a same-stage row descends directly from its predecessor (a correction, or an Effort recertification), the predecessor is marked `Is_Active = false`; the per-stage non-overlap rules apply to active rows, so the superseded row no longer counts. This makes "the latest leaf" unambiguous: it is the unique active descendant chain ending at a row with no active descendant. Multiple concurrent active siblings are a data error.

### Two-FK exclusive-or attachment

Some tables attach to one of two possible parents. The pattern is most commonly used for Award or Subaward, but also for Personnel or Organization on ContactDetails and Proposal or Award on Negotiation. The pattern uses two nullable foreign key columns and a constraint that exactly one is non-null. Used by:

- ContactDetails (Personnel_ID or Organization_ID)
- TeamRole (Award_ID or Subaward_ID; only once the proposal is funded, both null on a proposal-stage row)
- ComplianceCoverage (Award_ID or Subaward_ID)
- Terms (Award_ID or Subaward_ID)
- Budget (Award_ID or Subaward_ID; only when Lifecycle_Stage is Approved, Current, or Actual)
- CostShare (Award_ID or Subaward_ID; only when Lifecycle_Stage is Committed, Met, or Waived)
- Payment (Award_ID or Subaward_ID)
- Modification (Award_ID or Subaward_ID)
- Transaction (Award_ID or Subaward_ID)
- Equipment (Award_ID or Subaward_ID)
- Deliverable (Award_ID or Subaward_ID)
- Closeout (Award_ID or Subaward_ID)

The pattern keeps Award and Subaward symmetrical (an Award is an inbound funded agreement, a Subaward is outbound) without requiring duplicate satellite tables.

### Extensibility via AllowedValues

The AllowedValues table holds institution-specific enumerated values. Tables that reference institution-defined enums use a `*_Value_ID` foreign key. Tables that need *universal* enumerations (federal standards, GAAP categories, lifecycle states) use a fixed value list whose allowed values are enforced by the database's enumeration mechanism (CHECK constraint, ENUM type, lookup table, whichever the platform provides).

**When to use a fixed Status enum vs an AllowedValues FK:** A field is a fixed Status enum when (a) the value set is standardized across institutions (regulatory, GAAP, or industry standard), AND (b) the model's correctness (including cross-row constraints and cross-institution interop) depends on stable, known values. A field is an AllowedValues FK when (a) institutions need to add or retire local values, OR (b) no canonical interop list exists, OR (c) the field is local classification not consulted by the model's constraints. New fields added in future revisions follow the same rule.

### Boolean naming

Boolean columns are prefixed `Is_` (e.g. `Is_Active`, `Is_Flow_Through`, `Is_Key_Personnel`), or use a similarly interrogative form where it reads more naturally (`Subject_To_Federal_Funding`, `Requires_Prior_Approval`).

### Audit and provenance pattern

Every table includes the following columns. They are not repeated in the per-table reference; assume them present everywhere unless explicitly overridden.

| Column | Type | Required | Purpose |
|---|---|---|---|
| `Created_At` | Timestamp | required | Row creation time |
| `Updated_At` | Timestamp | required | Last modification time |
| `Created_By_Personnel_ID` | ID | optional | → Personnel; nullable for system-initiated rows |
| `Updated_By_Personnel_ID` | ID | optional | → Personnel; nullable for system-initiated rows |
| `Source_System` | ShortCode | optional | The originating source system (ERP financial system, eRA platform, HR system, etc.) |
| `Source_Record_ID` | ID | optional | The originating record's identifier in the source system; preserves provenance for downstream reconciliation |
| `Is_Active` | Boolean | required | Default true; used for soft-delete and to distinguish currently-valid records from historical ones. Tables with their own lifecycle/status fields may rely on those instead and treat Is_Active as always true |

### Audit authority: Updated_At vs versioned storage

Two mechanisms touch the question "when did this change?" and each answers a different scope:

- `Updated_At` marks the moment of the most recent write to the row. Single timestamp, overwritten on every update; preserves no history.
- **Versioned storage** (Dolt, Trino on Apache Iceberg, temporal tables in Postgres / SQL Server) handles the raw-column-history layer when needed. Time-travel queries reconstruct any field's prior value at any past point in time without application instrumentation. The UDM assumes this layer for deployments that need full row history (see *Local extensions > Field-level audit / history tables*).

So: `Updated_At` answers "is this row stale." Versioned storage answers "what did column X look like on date D, and which business events touched this row." Any history question deeper than the latest write resolves at the storage layer; the "Audit record shape" pattern (vignettes/udm-patterns.md) documents the canonical projected shape.

### Is_Active vs status-field authority

Tables that carry their own primary lifecycle/status field (Award_Status, Subaward_Status, Requirement_Status, Action_Status, Restriction_Status, Deadline_Status, Payment_Status, Negotiation_Status, RFA_Status) treat that status field as authoritative for "what state is this record in," and use `Is_Active` only to hide rows from operational queries (without losing them).

A row may be `Is_Active = false` while its status field still records a meaningful state (e.g., a soft-deleted Award still carries `Award_Status = 'Closed'`). When the two conflict, operational consumers use `Is_Active`; auditors use the status field.

### Semantic conventions

Rules that the schema can't express as a column constraint but that consumers should follow for the model to be queryable consistently.

**Modification vs Parent_Award_ID vs Previous_Award_ID.** The discriminator is *whether the sponsor issues a new Award_Number*.

- If the sponsor action does **not** issue a new Award_Number, it is a **Modification** on the existing Award (no-cost extension, administrative supplement, budget revision, scope change, PI change, rebudget).
- If the sponsor action issues a **new Award_Number** that is part of an incremental segment under the same prime (e.g., separately-numbered annual increments under one funded program), it is a **new Award** with `Parent_Award_ID` set to the predecessor.
- If the sponsor action issues a **new Award_Number** through a **competing renewal** that supersedes a prior award identity, it is a **new Award** with `Previous_Award_ID` set to the predecessor (parallel to `Proposal.Previous_Proposal_ID`).

The same rule applies to Subaward: Modification vs new Subaward with `Parent_Subaward_ID` (cascading or amended subawards under the same prime). Subaward competing-renewal lineage flows through the Prime Award chain — when the prime renews to a new Award, a new Subaward at the same subrecipient is created under the new Prime; the predecessor Subaward is end-dated on the old Prime. No `Previous_Subaward_ID` column is needed.

**Group_ID and Originating_Proposal_ID.** Two independent mechanisms answer "what group does this Award or Proposal belong to":

- `Proposal.Originating_Proposal_ID` is the derived root of the `Previous_Proposal_ID` lineage chain. It auto-updates if the lineage is corrected.
- `Proposal.Group_ID` is a user-maintained grouping label. The institution sets it deliberately and lineage edits do not change it.

These can agree or disagree, and the disagreement is informative: lineage may continue while the institution chooses to fork the Group identity (or vice versa). On Award insert, `Award.Group_ID` is pre-filled from the originating Proposal's `Group_ID` as a default; it may be overridden afterward and is not constrained to remain equal to its Proposal's value. On Subaward insert, `Subaward.Group_ID` is pre-filled from the Prime Award's `Group_ID` when a Prime exists, otherwise from the originating Proposal's `Group_ID`.

**Lineage mechanisms overview.** Twelve lineage-adjacent columns exist across Proposal (3), Award (5), and Subaward (4). They answer different questions; pick the column that matches the query:

| Question | Use |
|---|---|
| "What proposal originated this Award?" | `Award.Proposal_ID` (required FK) |
| "What proposal originated this planned Subaward?" | `Subaward.Proposal_ID` (persists past Prime_Award_ID) |
| "What is the Prime Award for this Subaward?" | `Subaward.Prime_Award_ID` |
| "What is this Proposal a resubmission / renewal of?" | `Proposal.Previous_Proposal_ID` |
| "What is the root Proposal of a renewal chain?" | `Proposal.Originating_Proposal_ID` (derived) |
| "What is this Award a competing renewal of?" | `Award.Previous_Award_ID` |
| "What is the root Award of a renewal chain?" | `Award.Originating_Award_ID` (derived) |
| "What other Awards are incremental segments under the same prime?" | walk `Award.Parent_Award_ID` |
| "What is the predecessor Subaward in a renewal?" | walk `Subaward.Prime_Award_ID → Award.Previous_Award_ID`, then find Subaward with matching `Subrecipient_Organization_ID`. No dedicated `Previous_Subaward_ID` column |
| "What other Subawards cascade or were amended under the same prime?" | walk `Subaward.Parent_Subaward_ID` |
| "What institutional research-line group does this belong to?" | `*.Group_ID` (Proposal / Award / Subaward, all user-maintained) |

Structural mechanisms (`Previous_*_ID`, `Parent_*_ID`, `Proposal_ID`, `Prime_Award_ID`) and user-maintained mechanisms (`Group_ID`) are independent. Where they disagree, the institution has deliberately forked or merged a group identity even though the lineage chain continues. Both readings remain meaningful for separate query purposes.

**Originating_*_ID semantics for root rows.** `Originating_Proposal_ID` and `Originating_Award_ID` are derived stored columns that point at the root of the `Previous_*_ID` chain. They are **null when the row is itself the root** (i.e., `Previous_*_ID` is null). Queries for "all rows in this lineage chain" use `COALESCE(Originating_*_ID, *_ID)` to handle both cases uniformly. Example: `SELECT * FROM Award WHERE COALESCE(Originating_Award_ID, Award_ID) = COALESCE(:x_originating, :x_award_id)`.

**Modification effect on the Budget chain.** A Modification creates a new Current-stage Budget row when it changes any Budget column. The discriminator is which Modification column is non-null, not the event type: `Funding_Change_Amount` marks a funding change, `New_End_Date` marks an end-date change. The exception is a Rebudget, or a Budget_Revision that does not change the total, which has neither and still changes category amounts. A Modification with both non-null gets both behaviors.

- **Funding-changing Modifications** (`Funding_Change_Amount` non-null; typically Incremental_Funding, Supplement, Budget_Revision) change `Amount`-class columns. The new Current row chains via `Previous_Budget_ID` to the prior Current row (or to the Approved row if no Current exists yet) for the affected period; `Period_End_Date` matches the predecessor.
- **End-date-changing Modifications** (`New_End_Date` non-null; typically No_Cost_Extension, Sponsor_Transfer, a Supplement that extends the period) change `Period_End_Date` on the **last existing budget period** of the affected anchor. The new Current row chains from the prior latest Current row for that last period, `Period_End_Date` is set to match the new `Award.Current_End_Date` (or `Subaward.Current_End_Date`), and amounts stay unchanged.
- **Category-moving Modifications** (event type Rebudget, or a Budget_Revision that does not change the total; `Funding_Change_Amount` null) change `Amount` on the Current rows of the categories they move money between, with the changes netting to zero. New Current rows chain via `Previous_Budget_ID` as for a funding change, and `Current_Total_Funded` does not change.
- **Award-state-only Modifications** (both columns null and not category-moving; typically PI_Change, Scope_Change) change no Budget column. They do not create a new Budget row; they change Award/Subaward state only (TeamRole row history for PI_Change, Award metadata for Scope_Change).

**Reversal.** When a Modification's `Approval_Status` becomes `Reversed`, the Current-stage Budget rows it created are marked `Is_Active = false`, and the prior Current row for each affected period becomes the active leaf again. No row is edited. The derived Award and Subaward columns already exclude a Reversed Modification, so the chain and the derivations agree.

`Version_Number` increments per revision on the same `(Proposal_ID, post-award anchor, Period_Start_Date)` key for funding-changing, category-moving, and end-date-changing events. Because `Budget.Proposal_ID` is required at every Lifecycle_Stage, the chain identity is stable across Proposed → Approved → Current → Actual; `Award_ID` / `Subaward_ID` is added at Approved+ as the post-award disambiguation anchor without invalidating the Proposal anchor. Chain immutability extends to same-stage parenting on Current: once a Current row has a Current descendant via `Previous_Budget_ID`, the predecessor's amounts and period dates are frozen.

**TeamRole role-bearer changes.** When a role-bearer on an Award or Subaward changes (a `PI_Change` Modification, a coordinator handoff, an off-boarding), the predecessor's TeamRole row is end-dated and a new TeamRole row is inserted for the successor. The predecessor's `End_Date` is the day **before** the successor's `Start_Date` (no day-of-transition overlap); the successor's `Start_Date` is the first day in role. TeamRole rows are not mutated in place; the row history is the canonical record of "who held this role on date D" (`Start_Date <= D AND (End_Date IS NULL OR End_Date >= D)`). Because predecessor.End_Date < successor.Start_Date, exactly one row matches a given date and the active-rows sum-to-100 constraint holds across the transition without double-counting. Because TeamRole is the canonical source for the PI on an Award, the same insert-and-end-date pattern applies to PI changes. On award creation every active proposal-stage TeamRole row for the proposal is copied as a new row carrying `Award_ID` or `Subaward_ID` and pointing back through `Previous_TeamRole_ID`; the proposal-stage row is not mutated and remains the record of the proposed team.

A `PI_Change` Modification (`Modification.Event_Type` resolving to `PI_Change`) **documents the sponsor-side approval or notice** of a PI change when the change requires sponsor prior approval or formal documentation. It is not required for every PI change (a routine internal coordinator handoff or a sub-PI swap may not need one), and the TeamRole row history remains authoritative for "who held the role on date D" regardless of whether a Modification row exists. When both exist, the Modification's `Effective_Date` should equal the successor TeamRole's `Start_Date`; if they disagree, TeamRole is authoritative for the role state and the Modification is interpreted as a documentation artifact only.

When an end-date-changing Modification (No_Cost_Extension, etc.) advances `Award.Current_End_Date`, **open TeamRole rows** (`End_Date` null) remain open and are not modified. The role's effective span extends to the new Award end date implicitly via the row's null End_Date. End-dating an TeamRole row happens only at an explicit role-bearer change or at Award_Status closure (see *Lifecycle closure*), not at a Modification that extends the period.

**Budget Proposed-stage revisions.** During proposal preparation or in response to a JIT request, a revised Proposed-stage Budget row is inserted chained via `Previous_Budget_ID` to the prior Proposed row on the same `(Proposal_ID, Period_Start_Date)` key, with `Version_Number` incremented. The prior Proposed row becomes immutable once a Proposed descendant exists. Same-stage chain immutability on Proposed mirrors the Current-stage rule above; Proposed rows are not mutated in place.

When the Proposal is awarded and the Approved-stage Budget row is created, its `Previous_Budget_ID` points at the **latest active Proposed row** for that period (the one with no Proposed descendant). This is how the Approved-stage row automatically picks up the most recent JIT or proposal-preparation revision without explicit selection logic.

**Just-In-Time (JIT) cycle.** Sponsor JIT requests arrive between Proposal submission and Award. The exchange is captured by composition rather than by a dedicated entity:

- The sponsor's request is an `Action` row with `Action_Type` resolving to `JIT_Request`, attached to the Proposal. The Action's `Outcome_Description` records the resolution; `Linked_Document_ID` points at the formal JIT response when one is filed.
- The sponsor's correspondence transmitting the request and the institution's reply are `Communication` rows attached to the same Proposal.
- Updated Other Support is an `OtherSupportDisclosure` row with `Disclosure_Type = 'JIT'` and `Triggering_Proposal_ID` set to the Proposal.
- An updated budget at JIT follows the *Budget Proposed-stage revisions* rule above.
- JIT-driven compliance approvals (an IRB approval letter the sponsor wants before issuing the NoA, an export-control determination, etc.) are recorded as a `ComplianceRequirement` row of the appropriate `Requirement_Type` with `Submitted_Date` and `Approved_Date` populated. The approval document attaches to the ComplianceRequirement as a Document. The JIT_Request Action's `Linked_Document_ID` may also point at the same document so the approval surfaces directly from the JIT context.

**ComplianceCoverage on protocol renewal.** When a ComplianceRequirement is renewed (a new ComplianceRequirement row is created with `Previous_ComplianceRequirement_ID` pointing at the predecessor), the predecessor's open ComplianceCoverage rows are end-dated (`Coverage_End_Date` set to the renewal date) and new ComplianceCoverage rows are created pointing at the renewed ComplianceRequirement with `Coverage_Start_Date` equal to the renewal date. Each Award's coverage is thus continuous in queries; the ComplianceRequirement row identity advances on every annual renewal cycle.

**Removing one Award from a multi-Award ComplianceCoverage.** When a protocol amendment drops coverage of one Award (the requirement still covers the others, no renewal is happening), end-date the specific ComplianceCoverage row only: set `Coverage_End_Date` to the amendment date and mark `Is_Active = false`. The ComplianceRequirement and the other Coverage rows are untouched. This is distinct from the renewal cascade above: renewal advances the ComplianceRequirement row identity and rebuilds the entire Coverage set; amendment-removal touches a single Coverage row.

**Lifecycle_Stage vs *_Status.** The criterion for choosing between the patterns is whether the **row's shape changes between states**:

- **Lifecycle_Stage** is used when different stages require **different columns** to be populated (Budget at Modular vs Approved-with-period, Effort at Charged adds Charged_Amount, Effort at Certified adds Statement/Signature, Payment at Invoiced adds Invoice_Number). The Previous_*_ID chain plus chain immutability is justified by the row's shape changing as the stage advances.
- **A bare Status enum** is used when the row carries the **same columns** at every state (Award_Status, Subaward_Status, ComplianceRequirement.Requirement_Status, Deliverable.Deliverable_Status, Modification.Approval_Status). No chain immutability is required because corrections at a status point don't conflict with later rows of different shape.

New tables added to the spec follow the same rule.

**TeamRole vs OrganizationRole vs ProtocolRole.** Three parallel "person-in-role" tables, each answering a different question:

- **TeamRole** answers "who is on the team performing this Award" (PI, Co_I, Coordinator, etc., with effort and credit allocation).
- **OrganizationRole** answers "who holds a role at this Organization" (committee member, program officer at the sponsor, Authorized Official at the subrecipient, financial contact at the vendor, institutional Sponsored Programs liaison). Optionally scoped to a Proposal, Award, Subaward, or RFA.
- **ProtocolRole** answers "who is on the team for this compliance protocol" (Primary_Investigator, Co_Investigator, study coordinator, lab manager, TCP-cleared personnel).

An external Co-Investigator at a subrecipient institution is recorded as **both** an TeamRole row (their scientific role on the Award or Subaward, with credit allocation) and an OrganizationRole row scoped to the Subaward (their administrative role at the subrecipient organization for that subaward). Queries about "the science" use TeamRole; queries about "the administrative contact" use OrganizationRole. A person who is the responsible PI on an IRB protocol covering an Award has both an TeamRole row (PI on the Award) and a ProtocolRole row (Primary_Investigator on the protocol).

**ConflictOfInterest vs OtherSupport vs ComplianceRequirement(COI).** Three tables touch outside-relationship facts; each answers a different question:

- **ConflictOfInterest** answers "what did this person disclose to the institution's COI office, and what was the review outcome." Personal disclosure with `Relationship_Type` (Financial / Consulting / Employment / Equity / Royalty / Board_Membership) and `Review_Outcome`.
- **OtherSupport** answers "what active and pending support does this person have in an other-support disclosure, beyond what is already recorded as a Proposal or Award." A complete disclosure combines these rows with the person's own proposals and awards. Sponsor-facing, with `Support_Type` (Current / Pending / In_Kind) and effort commitment.
- **ComplianceRequirement** with `Requirement_Type = 'COI'` answers "what is the institutional COI compliance regime under which the disclosures are filed" (the annual attestation cycle, the training requirement, the policy artifact).

A single consulting arrangement or equity holding can be all three: a disclosed conflict (ConflictOfInterest row), active outside support if the engagement provides research funding (OtherSupport row + OtherSupportDisclosure rows as it is reported to sponsors), and an instance under the institutional COI regime (ComplianceRequirement row of type COI). When ConflictOfInterest and OtherSupport describe the same engagement, the `ConflictOfInterest.OtherSupport_ID` FK links them so that "the COI disclosure for this Other Support entry" is a single join rather than a heuristic match by Personnel + Organization. The link is optional; many COI disclosures (royalties, board memberships without active support) have no OtherSupport counterpart, and many OtherSupport rows (purely sponsored work at another institution that the COI policy treats as non-conflicting) have no COI counterpart.

Foreign-engagement disclosures (foreign affiliations, foreign appointments, foreign talent-program participation, foreign funding sources) are not modeled in the canonical ConflictOfInterest table; institutions subject to NSPM-33 or comparable research-security regimes add a local extension (see *Local extensions*).

**Sponsor decision artifacts (NoA, decline letter, modification notice).** Sponsor-issued decision documents have three independent representations:

- The **document** itself (the NoA PDF, the modification notice email) is a `Document` row with the appropriate Document_Type (NOA / MOU / MOA / Modification_Notice / Decline_Letter / etc.) attached to the relevant entity (Proposal, Award, Modification).
- The **decision's effect on schema state** is captured by updating the relevant status field (Proposal.Decision_Status='Awarded', Modification.Approval_Status='Approved') with the transition preserved by the storage layer's versioned history.
- The **accompanying correspondence** (program officer's email transmitting the decision) is a `Communication` row attached to the same parent.

No single entity captures "the decision" abstractly; the three representations together do.

**Committee membership vs ProtocolRole.** Membership on a *reviewing committee* (the IRB board, the IACUC committee) is an OrganizationRole row on the committee Organization with `Role_Value_ID` resolving to `Member`, `Head`, etc. Personnel on a *submitted protocol* (the PI's study team, coordinators, lab manager) are ProtocolRole rows on the ComplianceRequirement. The same person may appear in both contexts (an IRB board member can also be a Co_Investigator on someone else's protocol); the rows are independent.

**Deadline vs first-class due dates.** Several entities carry their own due-date columns (Deliverable.Due_Date, Closeout milestones, RFA.Submission_Deadline, RFA.LOI_Deadline, ComplianceRequirement.Expiration_Date). The Deadline attachment is for *ad-hoc obligations that don't have a first-class entity*. If the obligation is already modeled by a first-class entity with a due date, the due date lives on that entity and is not duplicated as a Deadline row. Use Deadline only for obligations that don't otherwise have a structured home (a one-off reporting commitment from a sponsor letter; an internal milestone tied to an Award; a reminder attached to an RFA that isn't a sponsor deadline).

**Recurring compliance renewals.** Annual continuing reviews (IRB), annual COI attestations, annual export-control reaffirmations, and similar recurring obligations live on the current ComplianceRequirement row itself: `Expiration_Date` is the date the current approval lapses, and the next continuing review must complete before that date. Consumers compute "what's due next" by querying for ComplianceRequirements with upcoming `Expiration_Date` values. When the renewal completes, a new ComplianceRequirement row is created with `Previous_ComplianceRequirement_ID` pointing at the predecessor (per the chain pattern). For ComplianceRequirements that don't expire (an Export Control Fundamental_Research determination), `Expiration_Date` is null and the row remains active until facts change and a new determination supersedes it.

**Attachments vs row properties.** Restriction and Classification look like properties of the parent entity but are modeled as polymorphic attachments because they recur across many parent types (an ITAR Restriction can attach to an Award, a Subaward, a Proposal, or a Personnel record). Promoting them to per-parent property columns would require duplicating the same columns on five or more parent tables and maintaining them in lockstep. The polymorphic attachment is the relational compromise: one table, one set of columns, attaching anywhere it makes sense. Treat them as "first-class records that happen to attach polymorphically" rather than as system metadata.

**Internal funding represented as an Award.** An internally-funded pilot is modeled as an Award row whose `Sponsor_Organization_ID` is the internal sponsor (the VPR's office, the dean's office, etc.). Budget, Transaction, Payment, CostShare, Equipment, FinanceCode, Modification, and Closeout all attach to that Award using the same structures as for an externally-funded Award. The funding instrument is always an Award (or Subaward) regardless of whether the sponsor is external or internal.

**Action.Outcome_Description.** When an Action records a structured workflow with a substantive result (Subrecipient_Risk_Review, Modification_Approval, Cost_Transfer_Approval), the outcome lives in `Outcome_Description` plus an optional `Linked_Document_ID` for the formal report.

**Submission attempts.** The *fact* that a proposal went to a sponsor is research-administration data; the *mechanics* of how the submission tooling assembled and transmitted it are not.

- Each transmission is one `SubmissionAttempt` row. Re-submissions add attempts; the attempt history is the row sequence by `Attempt_Number`.
- `Proposal.Submission_Status` is the `Attempt_Status` of the newest attempt that has left Unsubmitted, as long as it is sent and not returned or the current package still matches it; before that it is Unsubmitted or Signed_Off. `Proposal.Submission_Date` and `Submission_Version` derive from the attempts.
- Sponsor tracking and confirmation identifiers live on the attempt, indexed, not in free text.
- Package assembly artifacts, connection profiles, and retry mechanics are submission-tooling internals and live in the System of Action. The transmitted package itself is a `Document` attached to the attempt; its hash is `Package_Hash`.

---

## Data type vocabulary

The specification uses an abstract vocabulary for column types. Each institution maps these to its database engine's native types.

| Abstract type | Intent | Platform mapping (example) |
|---|---|---|
| `ID` | Opaque primary or foreign key identifier | VARCHAR(50), UUID, or BIGINT depending on platform and ID strategy |
| `ShortCode` | Short institutional code | VARCHAR(50) |
| `ShortName` | Short personal or unit name | VARCHAR(100) |
| `MediumName` | Organization name, file name, short title | VARCHAR(255) |
| `LongName` | Title of a proposal, award, or opportunity; long name | VARCHAR(500) |
| `URL` | URL, file path, long identifier | VARCHAR(500) |
| `LongText` | Description, narrative, requirement text | TEXT / CLOB |
| `Status` | Enumerated state value | VARCHAR(50) with platform enumeration enforcement |
| `Date` | Calendar date with no time component | DATE |
| `Timestamp` | A point in time with its zone preserved. An engine whose mapped type carries no zone (MySQL DATETIME) stores UTC | TIMESTAMP WITH TIME ZONE / DATETIME2 |
| `Money` | Monetary amount; institutions select currency convention | DECIMAL(18,2) |
| `Percent` | 0.00 through 100.00 | DECIMAL(5,2) |
| `Quantity` | A plain decimal quantity: months, units | DECIMAL(9,2) |
| `Count` | Small integer | INT |
| `Boolean` | True / false | BOOLEAN / BIT |
| `Hash` | Cryptographic hash (SHA-256) | VARCHAR(64) or BYTEA |
| `LargeCount` | Large integer (file sizes) | BIGINT |

Length and precision are guidelines; institutions may widen them. Narrowing them risks losing valid data and is discouraged. The JSON artifact carries one mapping per engine under `types.dialects`, and `scripts/generate_ddl.py` resolves a mapping into CREATE TABLE statements.

---

## Constraint vocabulary

Constraints are expressed abstractly in this specification. Each phrase maps to the equivalent native mechanism on the implementing platform.

| Constraint phrase | Meaning |
|---|---|
| **Required** | Column must always have a value (NOT NULL) |
| **Optional** | Column may be null |
| **Unique within X** | Column value is unique within the scope X (whole table, parent, institution) |
| **Constrained to a value set** | Column value must come from a fixed list of allowed values |
| **References** (→ TableName) | Column value must match an existing row in TableName's primary key |
| **Exactly one of X or Y non-null** | One and only one of two columns may be non-null |
| **At least one of X or Y non-null** | One or both of two columns must be non-null |
| **Derived** | Column value is computed from other data; see Implementation guidance for recomputation timing |
| **Conditional-required** | Column is required only when a stated condition on other columns holds |
| **Sums to N across rows** | The sum of the column's value across a logical group of rows equals N |

Implementations enforce these abstractly-stated rules using whatever mechanisms the platform provides (NOT NULL constraints, unique indexes, CHECK constraints, foreign keys, triggers, application logic). The *Implementation guidance* section catalogs the rules that typically require enforcement beyond simple column declarations.

---

## Status taxonomy reference

Universal status taxonomies are listed here in one place. The JSON artifact carries, on each column, a definition for every value and, for lifecycle values, who sets it and which values may follow. Each is enforced wherever the column appears. Institution-specific enums use AllowedValues and are described in their consuming table's reference.

| Field | Allowed values |
|---|---|
| `Award.Acceptance_Status` | Terms_Review, Negotiating, On_Hold, Accepted, Not_Accepted |
| `Award_Status` | In_Setup, Active, Suspended, Closing, Closed, Adjusting, Terminating, Terminated |
| `Subaward_Status` | Proposed, In_Setup, Active, Suspended, Closing, Closed, Adjusting, Terminated, Not_Issued |
| `Proposal.Internal_Approval_Status` | Draft, In_Review, Returned, Approved, Rejected |
| `Proposal.Submission_Status` | Unsubmitted, Signed_Off, Submitting, Submitted, Received, Validated, Invalid, Accepted, Failed, Recalled, Sent_Back (derived) |
| `Proposal.Decision_Status` | Unrequested, Pending, Changes_Requested, Intent_to_Award, Awarded, Declined, No_Decision, Not_Reviewed, Withdrawn |
| `SubmissionAttempt.Attempt_Status` | Unsubmitted, Submitting, Submitted, Received, Validated, Invalid, Accepted, Failed, Recalled, Sent_Back |
| `RFA_Status` | Active, Closed, Superseded, Cancelled |
| `Negotiation_Status` | Pending, Active, On_Hold, Resolved, Abandoned |
| `Modification.Approval_Status` | Requested, Approved, Rejected, Withdrawn, Not_Required, Reversed (an Approved or Not_Required Modification that was later withdrawn by sponsor or invalidated by institutional correction; excluded from derivations of `Award.Current_End_Date` and `Award.Current_Total_Funded`) |
| `Payment_Status` | Clear, Disputed, Cancelled (see note below) |
| `Requirement_Status` (Compliance) | Draft, Submitted, In_Review, Approved, Expired, Conditional_Approval, Disapproved, Terminated, Suspended, Not_Applicable, Closed, Withdrawn |
| `Risk_Level` (Award, Proposal, Subaward) | Low, Medium, High |
| `Restriction_Status` | Active, Expired, Lifted, Pending_Review |
| `Deadline_Status` | Open, Approaching, Overdue, Met, Waived |
| `Action_Status` | Open, In_Progress, Blocked, Completed, Cancelled, Unsuccessful |
| `Exception_Status` (PolicyException) | Pending, Approved, Denied, Withdrawn, Expired |
| `Response_Status` (CommunicationResponse) | Pending, Responded, Declined_To_Respond, Timed_Out, Withdrawn |

**Lifecycle_Stage vs *_Status (Payment).** Lifecycle_Stage says how far a payment has gone (Scheduled → Invoiced → Paid → Reconciled). Payment_Status says whether anything is wrong with it (Clear, Disputed, Cancelled). The two are independent: a Payment at Lifecycle_Stage = 'Invoiced' may carry Payment_Status = 'Disputed' or 'Cancelled'. Query writers filter by Lifecycle_Stage to select a row shape and by Payment_Status to separate healthy rows from problem rows. Every row also states `Payment_Direction`.

CostShare has no separate `*_Status` column; CostShare.Lifecycle_Stage is authoritative for its state.

---

## Polymorphic attachment enforcement

The seven polymorphic Records tables (Document, Communication, Restriction, Deadline, Classification, Action, Approval) use a polymorphic foreign key (`Related_Entity_Type` + `Related_Entity_ID`) that no single declarative reference can fully enforce.

The model requires two enforcement properties:

1. **`Related_Entity_Type` is constrained** to a per-attachment allowed list of target table names (enumerated in each attachment's table reference). Optional modules extend a list only through the Records target registry: a module declares which of its tables are attachable, and implementations honor declared targets. A declared target is accepted by every Records attachment table (Document, Communication, Restriction, Deadline, Classification, Action, Approval).
2. **`Related_Entity_ID` references an existing row** in the table named by `Related_Entity_Type`.

Implementations satisfy (1) using the platform's enumeration mechanism. Implementations satisfy (2) using whatever the platform provides: database triggers, application-layer hooks, scheduled integrity checks, or other mechanisms appropriate to the institution's stack. The *Implementation guidance* section discusses common approaches; the schema does not prescribe one. Removal behavior (what happens to attached rows when the parent is removed) is an institutional choice and is not specified.

---

## Implementation guidance

This section documents the rules in the schema that require enforcement beyond simple column declarations, and describes how to satisfy them platform-agnostically. The specification does not include SQL DDL; implementers translate these rules to their platform's mechanisms.

### Polymorphic FK existence

For every Attachment table and every allowed target type, the implementation must verify that `Related_Entity_ID` refers to an existing row in the target table. Approaches:

- **Database triggers** that branch on `Related_Entity_Type` and verify existence in the matching table.
- **Application-layer enforcement** in every code path that writes to an Attachment table.
- **Per-target join tables** (one bridge table per Attachment × target pair), at the cost of more tables and more join paths.
- **Scheduled integrity checks** that detect and report orphan Attachment rows.

The institution chooses the mechanism, but every conforming implementation must satisfy the following minimum behavior so that data semantics are consistent across deployments:

- **No dangling references on write.** INSERT or UPDATE that would set `Related_Entity_ID` to a non-existent row in the table named by `Related_Entity_Type` must be rejected.
- **Parent removal preserves attachments.** A parent row is removed by soft delete (`Is_Active = false`) rather than hard delete. Attached rows remain in place and retain their FK; the parent row is retained for historical traceability. Hard delete of a parent row is discouraged because it loses the attachment lineage and creates orphan attachments that no conforming consumer can interpret.
- **Type-stable references.** `Related_Entity_Type` is not edited after insert. Re-pointing an Attachment at a different parent is done by inserting a new Attachment row, not by mutating an existing one's type.

These three rules are minimum conformance; institutions are free to enforce additional integrity beyond them.

### Derived values

Some columns are derived from other data. The model specifies the rule; the implementation chooses recomputation timing.

| Derived column | Rule | Recomputation triggers |
|---|---|---|
| `Award.Subject_To_Federal_Funding` | True if the Award's Sponsor has Sponsor_Type='Federal', OR Is_Flow_Through is true and the Prime Sponsor has Sponsor_Type='Federal' | On insert/update of Award, Sponsor's Sponsor_Type, Prime Sponsor's Sponsor_Type |
| `Award.Current_End_Date` | The Award's `Original_End_Date` adjusted by the latest Approved or Not_Required Modification that changes the end date. Computed as: among Modifications where `Award_ID` = the Award, `Approval_Status` is Approved or Not_Required, `Is_Active = true`, and `New_End_Date` is non-null, take the one with the latest `Effective_Date`, breaking ties by the highest `Modification_Number`, and use its `New_End_Date`. If no such Modification exists, use the Award's `Original_End_Date`. | On insert/update of any Modification on the Award, including a change to its `Is_Active`; on insert/update of Award |
| `Subaward.Current_End_Date` | Symmetric to Award.Current_End_Date but scoped to Modifications where `Subaward_ID` = the Subaward. Falls back to the Subaward's `Original_End_Date` when no qualifying Modification exists. | On insert/update of any qualifying Modification, on insert/update of Subaward |
| `Award.Current_Total_Funded` | The Award's `Original_Total_Funded` plus the sum of `Funding_Change_Amount` across Modifications where `Award_ID` = the Award, `Approval_Status` is Approved or Not_Required, and `Is_Active = true`. Modifications with null Funding_Change_Amount (non-financial event types) contribute 0. | On insert/update of any Modification on the Award, including a change to its `Is_Active`; on insert/update of Award |
| `Award.Originating_Award_ID` | Walk the `Previous_Award_ID` chain back from this Award until reaching an Award with null `Previous_Award_ID`; that Award's `Award_ID` is the originating Award. Null when this Award is itself the root (its own `Previous_Award_ID` is null). Parallels `Proposal.Originating_Proposal_ID`. | On insert/update of Award.Previous_Award_ID |
| `Award.Current_PI_Personnel_ID` | The `Personnel_ID` of the unique active TeamRole row on this Award where `Role_Value_ID` resolves (via Canonical_Value_Code) to `PI` and the row is active on today's date (`Start_Date <= today AND (End_Date IS NULL OR End_Date >= today)`). Null when no such row exists — either the Award is in Multi_PI mode (one or more active rows resolving to `Multi_PI`) or no PI/Multi_PI rows are active (community-partner Subaward case). The exclusivity rule on TeamRole (PI vs Multi_PI is exclusive) guarantees at most one active PI row in single-PI mode | On insert/update of any TeamRole row on this Award; on the daily rollover that may change which rows are active on today's date |
| `Subaward.Current_PI_Personnel_ID` | Symmetric to Award.Current_PI_Personnel_ID but scoped to TeamRole rows where `Subaward_ID` equals this Subaward. | On insert/update of any TeamRole row on this Subaward; on the daily rollover |
| `Proposal.Submission_Status` | Unsubmitted while `Internal_Approval_Status` is not Approved. When Approved: the `Attempt_Status` of the newest SubmissionAttempt made since the latest approval that has left Unsubmitted, if it is sent and not returned (Submitting, Submitted, Received, Validated, or Accepted) or the current package matches its `Package_Hash`, unless it is Sent_Back and a newer Final_Sign_off is Approved; otherwise Signed_Off when a Final_Sign_off on the current package is Approved, with any Release_to_Submit that follows it; otherwise Unsubmitted | On insert/update of `Proposal.Internal_Approval_Status`; on insert/update of any SubmissionAttempt or Approval row for the Proposal; when the current package changes |
| `Proposal.Submission_Version` | The count of SubmissionAttempt rows for the Proposal whose `Attempt_Status` has left Unsubmitted; 0 before the first attempt is sent | On insert/update of a SubmissionAttempt for the Proposal |
| `Proposal.Submission_Date` | The date of `Submitted_At` on the newest SubmissionAttempt whose `Attempt_Status` is Submitted, Received, Validated, Invalid, Accepted, Recalled, or Sent_Back; null when no attempt has reached Submitted | On insert/update of any SubmissionAttempt for the Proposal |
| `Proposal.Internal_Approval_Status` | Draft when no Approval row exists for the Proposal; otherwise, over the rows of the highest `Approval_Round`: Rejected if any row is Rejected; Returned if any row other than Final_Sign_off and Release_to_Submit is Returned_for_Revision; Approved if every row other than Final_Sign_off and Release_to_Submit is Approved or Bypassed; In_Review otherwise | On insert/update of any Approval row on the Proposal |

Common implementation choices: generated column, trigger that maintains the value, view that computes it, or application-layer compute on read. The model accepts any approach that produces the correct value at the moment a consumer reads it.

### Cross-row constraint catalog

The following rules require enforcement beyond what a single column declaration can express. Each implementation chooses a mechanism (trigger, application logic, deferrable constraint, scheduled check). The schema's correctness depends on these holding.

| Location | Rule |
|---|---|
| Organization | `Sponsor_Type` is required when the Organization has an OrganizationCapability row with `Capability_Value` resolving to `Sponsor` or `Subrecipient` |
| Personnel | `Primary_Email` is unique across the table when not null |
| Personnel | `(Home_Organization_ID, Home_Organization_Identifier)` is unique when `Home_Organization_Identifier` is not null |
| PersonnelIdentifier | `Issuing_Authority_Organization_ID` is not null when `Identifier_Type` is `Sponsor_Login_ID` or `Other` |
| PersonnelIdentifier | `(Identifier_Type, Identifier_Value)` is unique when `Is_Active = true`, except for `Sponsor_Login_ID` and `Other`, where `(Identifier_Type, Issuing_Authority_Organization_ID, Identifier_Value)` is unique when `Is_Active = true` |
| OrganizationIdentifier | `(Identifier_Type, Identifier_Value)` is unique within the institution when `Is_Active = true` |
| ContactDetails | Exactly one of `Personnel_ID` or `Organization_ID` is non-null |
| Communication | Exactly one of `External_Personnel_ID` or `External_Party_Name` is non-null. Every Communication row identifies its external party either via FK to Personnel or via free-text name |
| Communication | `Sets_Status` is null unless `Related_Entity_Type = 'Proposal'` |
| Communication | `Sets_Status = 'Withdrawn'` only when `Direction = 'Outbound'`; every other `Sets_Status` value only when `Direction = 'Inbound'` |
| ContactDetails | At most one row per (referenced entity, `Contact_Type_Value_ID`) has `Is_Primary = true` |
| Proposal | `Decision_Status` is Unrequested while no SubmissionAttempt made since the latest approval has `Attempt_Status` Accepted, or while the newest attempt is Recalled or Sent_Back, unless a sponsor request, a sponsor outcome, or a withdrawal is recorded (Changes_Requested, Intent_to_Award, Awarded, Declined, No_Decision, Not_Reviewed, or Withdrawn); otherwise it is Pending or one of those recorded values. A recorded outcome stays when the proposal is re-approved |
| Proposal | Each recorded `Decision_Status` (Changes_Requested, Intent_to_Award, Awarded, Declined, Not_Reviewed, or Withdrawn, and Pending when Intent_to_Award is walked back) has a Communication attached to the Proposal whose `Sets_Status` is that value. While the decision is recorded, `Decision_Status` equals the `Sets_Status` of the newest such Communication. No_Decision is the institution's own record and has no sponsor Communication |
| Proposal | `Decision_Status = 'Withdrawn'` only when at least one SubmissionAttempt for the Proposal was sent. When a withdrawn proposal is revised, a Returned_for_Revision Approval row returns `Internal_Approval_Status` to Returned and `Decision_Status` becomes Unrequested |
| Proposal | `Decision_Status = 'Awarded'` only when `Internal_Approval_Status = 'Approved'` |
| SubmissionAttempt | `Attempt_Number` is unique within the Proposal and consecutive from 1 |
| SubmissionAttempt | `Submitted_At` is required when `Attempt_Status` is any value other than Unsubmitted |
| SubmissionAttempt | `Package_Hash` is required when `Attempt_Status` is any value other than Unsubmitted |
| SubmissionAttempt | An attempt assembled and never sent stays at Unsubmitted as history, and the newest attempt is current |
| SubmissionAttempt | A SubmissionAttempt is created only while the Proposal's `Internal_Approval_Status` is Approved and, when its chain has a Final_Sign_off, the current package is signed off. Earlier attempts stay as history if the proposal later leaves Approved |
| SubmissionAttempt | An attempt becomes Recalled only while the Proposal's `Decision_Status` is Unrequested or Pending |
| SubmissionAttempt | An attempt moves from Accepted to Sent_Back only while the Proposal's `Decision_Status` is Pending |
| PreAwardAuthorization | `Authorization_Date` and `Authorizing_Personnel_ID` are required when `Authorization_Status` is Approved, Converted_To_Award, or Expired_Unused, and kept if an approved authorization is later Revoked |
| PreAwardAuthorization | While `Authorization_Status` is Requested or Approved, the Proposal referenced by `Proposal_ID` has `Decision_Status` Pending, Changes_Requested, Intent_to_Award, or Awarded, and an Awarded proposal's Award is not yet accepted |
| PreAwardAuthorization | When `Authorization_Status` is Converted_To_Award, the Proposal referenced by `Proposal_ID` has `Decision_Status` Awarded |
| Approval | `Approver_Personnel_ID` and `Action_At` are required when `Approval_Status` is Approved, Rejected, Bypassed, or Returned_for_Revision |
| Approval | A Review names exactly one of `Reviewing_Position_ID`, or `Approval_Role_Value_ID` together with `Reviewing_Organization_ID`. On every other `Step_Type`, those columns and `Review_Topic_Value_ID` are null |
| Approval | Personal_Certification: the person whose certification it is (`On_Behalf_Of_Personnel_ID` when set, otherwise `Approver_Personnel_ID`) holds an active TeamRole on the record, or on the Award or Subaward the record belongs to; it need not be a key-person role, and each institution decides which team roles certify. It is never Bypassed, `Certification_Statement_Text` is required when it is Approved, and a Document recording the person's decision is attached when `On_Behalf_Of_Personnel_ID` is set |
| Approval | On a Review, `On_Behalf_Of_Personnel_ID` is set only when an alternate acts: the person named holds the position the step goes to, and `Approver_Personnel_ID` holds an active OrganizationRole whose `Alternate_For_Position_ID` is that position |
| Approval | `Approval_Status` is Bypassed only when `Step_Type` is Review, and `Notes` is required when it is Bypassed |
| Approval | A Discontinue is recorded only with `Approval_Status` Rejected, and `Notes` is required. It may be recorded at any time, including while the record is Draft or after approval, and the blocks rule does not hold it |
| Approval | `Signed_Package_Hash` is required when `Step_Type` is Final_Sign_off and the step is Approved; `Delegate_Personnel_ID` when it is Release_to_Submit and the step is Approved |
| Approval | Blocks: within one (`Related_Entity_Type`, `Related_Entity_ID`, `Approval_Round`), no row leaves Pending while a row with a lower `Approval_Step_Order` is Pending |
| Approval | Rounds: a step that is Returned_for_Revision is not reopened; the rerun steps are new rows with `Approval_Round` one higher, consecutive from 1 within the record |
| Approval | Voiding: a Final_Sign_off whose `Signed_Package_Hash` no longer equals the record's current package hash becomes Voided, and any Release_to_Submit that followed it in the same round becomes Voided with it. The same happens to the latest sign-off when an attempt on that package becomes Sent_Back |
| Approval | Returning a sign-off: a Final_Sign_off that is Returned_for_Revision sends back only the package. `Internal_Approval_Status` stays Approved, and the next round holds only a new Final_Sign_off. To send the proposal itself back, the return is recorded on a Review in the same round and block as the Final_Sign_off, such as one naming the authorized organizational representative's position, and the Final_Sign_off, with any Release_to_Submit after it, is also marked Returned_for_Revision so no row of the round stays Pending. `Internal_Approval_Status` becomes Returned and the earlier steps are rerun |
| Approval | Replacing a release: a new Release_to_Submit can be recorded after an Approved Release_to_Submit on the same Final_Sign_off, and the earlier one becomes Voided, with the reason in `Notes`. At most one Release_to_Submit per Final_Sign_off is Approved |
| Proposal | The `Previous_Proposal_ID` chain is acyclic: following it from any row reaches a row whose `Previous_Proposal_ID` is null |
| Award | `Research_Character` is null unless `Activity_Type = 'Organized_Research'` |
| Award | `FAIN` is required when the Sponsor's `Sponsor_Type = 'Federal'` and `Instrument_Type` is Grant or Cooperative_Agreement; other instruments do not need one. `FAIN` is unique within the institution when not null |
| Award | Referenced `Sponsor_Organization_ID` has an OrganizationCapability with Capability resolving to `Sponsor` |
| Award | Referenced `Prime_Sponsor_Organization_ID` has an OrganizationCapability with Capability resolving to `Sponsor` (or `Prime_Sponsor`) |
| Award | The Proposal referenced by `Proposal_ID` has `Decision_Status = 'Awarded'`. Award rows exist only after the originating Proposal has been Awarded by the sponsor |
| Award | The `Previous_Award_ID` chain is acyclic: following it from any row reaches a row whose `Previous_Award_ID` is null |
| Award | `Award_Status` is Closed only when every Subaward whose `Prime_Award_ID` is the Award has `Subaward_Status` Closed, Terminated, or Not_Issued |
| Award | An Award at Adjusting returns to the `Award_Status` it came from, Closed or Terminated |
| Award | `Termination_Basis` is required when `Award_Status` is Terminating or Terminated, and null otherwise |
| Award | `Award_Status` is Active, Suspended, Closing, Closed, or Adjusting only when `Acceptance_Status` = 'Accepted'. An award that is not accepted can only stay In_Setup or end through Terminating |
| Subaward | `Termination_Basis` is required when `Subaward_Status` is Terminated, and null otherwise |
| Subaward | A Subaward at Adjusting returns to the `Subaward_Status` it came from, Closed or Terminated |
| Modification | `Prior_Approval_Granted_Date` is required when `Requires_Prior_Approval = true` and `Approval_Status = 'Approved'` |
| Modification | `Action_Date` is required when `Funding_Change_Amount` is not null and `Approval_Status` is Approved or Not_Required |
| Modification | `Carryover_Amount` is required when the Event_Type value resolves to a carryover event |
| Modification | `Termination_Basis` is required when Event_Type resolves to Partial_Termination, and null otherwise |
| Modification | `Requires_Peer_Review` is set only when Event_Type resolves to Supplement |
| Modification | `Funding_Change_Amount` is required for Incremental_Funding and Supplement, and for a Budget_Revision that changes the total; null is permitted for non-financial event types (No_Cost_Extension, PI_Change, Scope_Change), Rebudget, and a Budget_Revision that does not change the total. When the modification does not change funding, the value is null (not zero) |
| Modification | Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Modification | `Modification_Number` is unique within the parent agreement (Award or Subaward) |
| Subaward | Referenced `Subrecipient_Organization_ID` has an OrganizationCapability with Capability resolving to `Subrecipient` |
| Negotiation | At least one of `Proposal_ID`, `Award_ID`, or `Subaward_ID` is non-null |
| Negotiation | `Negotiation_End_Date` is required when `Negotiation_Status` is `Resolved` or `Abandoned` |
| Terms | Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Terms | One Terms row per parent agreement |
| TeamRole | At most one of `Award_ID` or `Subaward_ID` is non-null; both are null while the row is proposal-stage |
| TeamRole | `Team_ID`, when set, references a Team with the same `Proposal_ID` |
| TeamRole | A row whose `Role_Value_ID` resolves to Team_Lead has `Team_ID` set, and that Team has no `Organization_ID` |
| Team | `Parent_Team_ID`, when set, references a Team with the same `Proposal_ID`, and the `Parent_Team_ID` chain is acyclic |
| TeamRole | When `Award_ID` is set, `Award.Proposal_ID` equals this row's `Proposal_ID`; when `Subaward_ID` is set, `Subaward.Proposal_ID` equals it |
| TeamRole | `Previous_TeamRole_ID`, when set, references a row with the same `Proposal_ID` whose `Award_ID` and `Subaward_ID` are both null |
| TeamRole | For a given (proposal or agreement, `Personnel_ID`, `Role_Value_ID`), the `(Start_Date, End_Date)` ranges are non-overlapping (null `End_Date` is treated as +infinity) |
| TeamRole | `FTE_Percent` is between 0.00 and 100.00 |
| TeamRole | **PI vs Multi_PI mode is exclusive.** For a given proposal or agreement at any active date, either exactly one active TeamRole row has `Role_Value_ID` resolving to canonical `PI` (single-PI mode), or two-or-more active rows have `Role_Value_ID` resolving to canonical `Multi_PI` (multi-PI mode under NIH MPI policy or equivalent), or zero of either (e.g., community-partner Subaward). An Award or Subaward cannot simultaneously have an active `PI` row and active `Multi_PI` rows. Credit-bearing roles for institutional credit-allocation purposes are those whose `Role_Value_ID` resolves (via `Canonical_Value_Code`) to one of: `PI`, `Co_PI`, `Co_I`, `Multi_PI`; institutions extend the set by populating `Canonical_Value_Code` on their local Role values |
| TeamRole | **At most one Contact PI per Multi_PI agreement.** For a given parent agreement in Multi_PI mode and any date D, at most one row covering D has `Is_Contact_PI = true`. `Is_Contact_PI` is null for rows resolving to `PI` (single-PI mode) or other non-Multi_PI roles |
| Transaction | `CostShare_ID` is required when `Transaction_Type_Value_ID` resolves to canonical `Cost_Share`; null otherwise |
| Effort | `Effort_Percent` is between 0.00 and 100.00 |
| Effort | `Charged_Amount` and `Over_Cap_Amount` are required when `Lifecycle_Stage = 'Charged'` |
| Effort | `Certification_Method`, `Certifier_Personnel_ID`, `Certification_Date` are required when `Lifecycle_Stage = 'Certified'` |
| Effort | `Person_Months` equals `Effort_Percent` / 100 multiplied by 12 when `Calendar_Type = 'Calendar'`, by 9 when `'Academic'`, by 3 when `'Summer'` |
| Effort | For a given (`TeamRole_ID`, `Lifecycle_Stage`) and active rows only (`Is_Active = true`), the `(Period_Start_Date, Period_End_Date)` ranges are non-overlapping |
| Budget | `Proposal_ID` is required at every Lifecycle_Stage; exactly one of `Award_ID` or `Subaward_ID` is non-null when `Lifecycle_Stage` is Approved, Current, or Actual |
| Budget | Mode-specific required columns: `Module_Count` and `Module_Size_Amount` when `Budget_Mode = 'Modular'`; `Budget_Category_ID` and `Amount` when `Budget_Mode = 'Itemized'` |
| Budget | At most one row per (`Proposal_ID`, post-award anchor, `Team_ID`, `Lifecycle_Stage`, `Period_Start_Date`, `Version_Number`, `Budget_Category_ID`), where the post-award anchor is the non-null one of `Award_ID` or `Subaward_ID` (or null at the Proposed stage). For the uniqueness key, null `Team_ID` and `Budget_Category_ID` values are each treated as a single distinct value |
| Budget | `Team_ID`, when set, references a Team with the same `Proposal_ID` |
| Budget | For a given (`Proposal_ID`, post-award anchor, `Lifecycle_Stage`) and active rows only (`Is_Active = true`), the `(Period_Start_Date, Period_End_Date)` ranges are non-overlapping |
| Budget | **Outer-edge coverage.** For an Award (or Subaward), the MAX `Period_End_Date` across active Current-stage Budget rows for that anchor equals the Award's `Current_End_Date` (or Subaward's `Current_End_Date`). When an end-date-changing Modification advances `Current_End_Date`, a new Current-stage Budget row is created (per *Modification effect on the Budget chain*) so this equality is restored. Intermediate period rows may have earlier `Period_End_Date` values by design — the invariant binds only the latest period |
| Budget | **Inner-edge coverage.** For an Award (or Subaward), the MIN `Period_Start_Date` across active Current-stage Budget rows for that anchor equals the Award's `Original_Start_Date` (or Subaward's `Original_Start_Date`). The chain rules above keep this equality stable across Modifications |
| Budget | **No gaps between periods.** For a given (Proposal_ID, post-award anchor, Lifecycle_Stage) and active rows only, consecutive periods (ordered by `Period_Start_Date`) have no gap: the next period's `Period_Start_Date` equals the prior period's `Period_End_Date + 1 day`. Together with the inner- and outer-edge invariants, this means the active Budget rows cover `[Original_Start_Date, Current_End_Date]` continuously |
| Payment | Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Payment | `Scheduled_Date` and `Scheduled_Amount` are required when `Lifecycle_Stage = 'Scheduled'` |
| Payment | `Invoice_Number` is required when `Lifecycle_Stage = 'Invoiced'` and later; unique within the parent agreement (Award or Subaward) |
| Payment | `Actual_Date` and `Actual_Amount` are required when `Lifecycle_Stage = 'Paid'` and later |
| CostShare | `Proposal_ID` is required at every Lifecycle_Stage; exactly one of `Award_ID` or `Subaward_ID` is non-null when `Lifecycle_Stage` is Committed, Met, or Waived |
| CostShare | `Amount_Actual` is required when `Lifecycle_Stage = 'Met'` |
| Transaction | Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Transaction | `Income_Treatment` is required when `Transaction_Type` resolves to project income |
| Equipment | Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Equipment | `Disposition_Date` is required when `Equipment_Status` is one of: Surplused, Transferred, Disposed, Lost |
| Deliverable | Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Deliverable | `Submitted_Date` and `Submitted_By_Personnel_ID` are required when `Deliverable_Status` ∈ {Submitted, Fulfilled, Returned_for_Revision}; `Acceptance_Date` is required when `Deliverable_Status = 'Fulfilled'` |
| Deliverable | Every Deliverable with `Deliverable_Type` = Report has one Report row |
| Report | `Deliverable_ID` is unique: one Report per Deliverable, and the referenced Deliverable has `Deliverable_Type` = Report |
| Closeout | Exactly one of `Award_ID` or `Subaward_ID` is non-null; one Closeout per parent agreement |
| Closeout | `Final_Closeout_Date` is required when `Closeout_Status = 'Complete'` |
| Subaward | `Proposal_ID` required when `Subaward_Status = 'Proposed'`; `Prime_Award_ID` required when `Subaward_Status` is any value other than 'Proposed' or 'Not_Issued'. Both columns may be non-null at the same time after transition so the originating-proposal link persists alongside the prime-award link |
| Effort | When `Lifecycle_Stage = 'Certified'`, all of: `Certification_Method`, `Certifier_Personnel_ID`, `Certification_Date`, `Certification_Statement_Text` are required |
| Effort | Effort at `Lifecycle_Stage` Proposed references a TeamRole row whose `Award_ID` and `Subaward_ID` are null; Effort at Approved, Charged, or Certified references a TeamRole row with an agreement |
| ComplianceRequirement | `Approved_Date` is required when `Requirement_Status = 'Approved'` |
| ComplianceRequirement | `Reviewing_Authority_Organization_ID` is required when `Requirement_Type` is `IRB`, `IACUC`, or `IBC`; optional otherwise. When non-null, the referenced Organization has an OrganizationCapability appropriate to the Requirement_Type: `Committee` for IRB/IACUC/IBC; `Program_Office` (or other institution-defined capability) for Export_Control/Radiation/etc. |
| ComplianceCoverage | Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| ComplianceCoverage | A given (`ComplianceRequirement_ID`, parent anchor) pair appears at most once with a null `Coverage_End_Date`, where the parent anchor is the non-null one of `Award_ID` or `Subaward_ID` |
| ProtocolRole | At most one of `Award_ID` or `Subaward_ID` is non-null. Both null indicates the person's responsibility spans all agreements the requirement covers (the default and most common case) |
| ConflictOfInterest | `Management_Plan_Description` is required when `Review_Outcome` is `Manageable_Conflict` or `Management_Plan_Required` |
| AllowedValues | `Value_Code` is unique within `Value_Group` |
| OrganizationRole | At most one of `Award_ID`, `Subaward_ID`, `RFA_ID`, `Proposal_ID` is non-null. All null indicates a role at the Organization not scoped to a specific funding artifact |
| OrganizationRole | When `Position_ID` is set, `Organization_ID` and `Role_Value_ID` equal those of the referenced Position |
| OrganizationRole | `Alternate_For_Position_ID` is required when `Role_Value_ID` resolves to Alternate and null otherwise; the referenced Position is at the same `Organization_ID` as the row |
| OrganizationRole | `Alternate_Order` is required when `Alternate_For_Position_ID` is set, and unique among rows for the same `Alternate_For_Position_ID` whose `Start_Date` to `End_Date` ranges overlap |
| Position | The `Reports_To_Position_ID` chain is acyclic: following it from any row reaches a row whose `Reports_To_Position_ID` is null |
| PersonnelCredential | `Position_ID` is required when `Credential_Type` is Authorized_Organizational_Representative or Signatory_Delegate, may be set when it is Empowered_Official, and is null for every other `Credential_Type` |
| OtherSupport | `External_Sponsor_Name` is required when `External_Sponsor_Organization_ID` is null |
| ConflictOfInterest | `Entity_Name` is required when `Entity_Organization_ID` is null |
| Document | `Version_Number` is 1 when `Previous_Document_ID` is null, and equals the predecessor's `Version_Number` + 1 when `Previous_Document_ID` is non-null |
| Attachment tables | The polymorphic-FK rules listed in *Polymorphic attachment enforcement* |


| CommunicationResponse | `Response_Value_Value_ID` references an AllowedValues row whose `Parent_AllowedValue_ID` = `Response_Type_Value_ID` |

### Lifecycle closure

What happens to a parent's children when its status becomes `Closed` or `Terminated`. Work and obligations survive closure, because closeout is what generates them; coverage and sub-agreements do not, because they describe what is active. The institution chooses the mechanism (trigger, scheduled job, application workflow); the schema records the resulting state.

| When | Then |
|---|---|
| `Award_Status` or `Subaward_Status` becomes Closed or Terminated | Open TeamRole rows on the agreement (`End_Date` null) are end-dated on the date of the status change |
| `Award_Status` or `Subaward_Status` becomes Closed or Terminated | Active Restrictions on the agreement become Expired when they lapse by date or Lifted when removed by decision; a closed agreement carries no Active restriction |
| `Award_Status` or `Subaward_Status` becomes Closed or Terminated | Open ComplianceCoverage rows for the agreement (`Coverage_End_Date` null) are end-dated on the date of the status change |
| `Award_Status` becomes Closed | Every Subaward whose `Prime_Award_ID` is the Award is already Closed, Terminated, or Not_Issued. The prime closes last; this is a constraint on Award |
| `Award_Status` becomes Terminated | Every Subaward whose `Prime_Award_ID` is the Award and whose `Subaward_Status` is Active or Suspended becomes Terminated on the same date |
| `Award_Status` or `Subaward_Status` returns to Active from Closed or Terminated | Nothing ended by the closure comes back automatically. The institution creates new TeamRole and ComplianceCoverage rows as needed, so the earlier rows stay as history, and reinstates or leaves terminated each Subaward that ended with the Award |
| `Award_Status` or `Subaward_Status` becomes Closed or Terminated | Actions, Deadlines, and Deliverables attached to the agreement are unchanged. They complete, are met, waived, or cancelled on their own terms; final reports and closeout work are due after the status change |

A child not named here is unchanged by its parent's status change.

### Source-system mapping

The provenance columns (`Source_System`, `Source_Record_ID`) preserve the link from each UDM row back to its originating record. The schema does not prescribe a system-of-record per field; each institution decides which source system is authoritative for each piece of data. When two sources hold the same logical entity, the institution chooses one as authoritative and either represents the others as historical/informational copies or relies on integration logic to reconcile.

Recommended identifier strategy for UDM IDs: institutions choose either opaque UUIDs (preserves no source meaning) or source-prefixed identifiers (e.g., `BANNER_<source_id>`, `CAYUSE_<source_id>`) for traceability. The schema accepts either approach; ID values are opaque from the model's perspective.

### Application status mapping

Applications often track more statuses than the UDM, because many of them are queue positions that belong to the System of Engagement. `Award_Status` stays coarse. An application maps its statuses this way when it exports to the UDM:

| What the application tracks | UDM representation |
|---|---|
| Proposal dropped before it was sent, including a missed deadline | A `Rejected` `Approval` row from the PI or the office, in a new `Approval_Round` if the proposal was already approved, with the reason in `Notes`. `Internal_Approval_Status` becomes `Rejected` |
| Any setup step before the award is open for spending | `Award_Status = In_Setup` |
| Award open for spending | `Award_Status = Active` |
| Modification or no-cost extension in progress | `Award_Status = Active` plus a `Modification` with `Approval_Status = Requested` |
| Prior approval in progress | A `Modification` with `Approval_Status = Requested` and `Requires_Prior_Approval = true` |
| Advance funding | A `Modification` with event type `Advance_Funding` |
| Award terms under review | `Acceptance_Status = Terms_Review`, with `Award_Status = In_Setup` |
| Negotiation of the award's terms | `Acceptance_Status = Negotiating` (or `On_Hold` while paused) plus an open `Negotiation` row |
| Negotiation during the award, such as a modification | The current `Award_Status` (`Active`) plus an open `Negotiation` row |
| Sponsor never decided | `Decision_Status = No_Decision`, set by the office after its own cutoff |
| Suspended | `Award_Status = Suspended` |
| Part of an award suspended or terminated | `Award_Status` stays `Active`, plus a `Modification` with event type `Partial_Suspension` or `Partial_Termination`. `Description` says which part, a cut in funding goes in `Funding_Change_Amount` as a negative number, and a lifted suspension or overturned termination moves to `Reversed` |
| Closeout in process | `Award_Status = Closing`; `Closeout.Final_Invoice_Status` records the final invoice |
| Termination in process | `Award_Status = Terminating` |
| Closed or terminated | `Award_Status = Closed` or `Terminated` |
| Late correction after closure or termination | `Award_Status = Adjusting`, returning to the status it came from |
| Waiting on an internal unit or the sponsor | Open `CommunicationResponse` rows with `Response_Status = Pending`, which say why and on whom |
| Rush processing | `Priority = Critical` on the `Award` or `Modification` |
| Early setup | A `PreAwardAuthorization` row, which carries the ceiling, authorizer, window, and status |
| Subaward invoice | `Payment` with `Payment_Direction = Outgoing`. `Lifecycle_Stage`: received, under review, or approved is `Invoiced`; paid is `Paid`; matched to the ledger is `Reconciled`. `Payment_Status`: rejected is `Disputed`, or `Cancelled` once no payment will occur; otherwise `Clear` |
| Deliverable | `Deliverable.Deliverable_Status`: not started is `Not_Started`, in progress is `Drafted`, then `Submitted`, `Fulfilled`, or `Waived` |
| Monitoring exception | `Action` with `Action_Type = Monitoring_Exception`. `Action_Status`: `Open`, `In_Progress`, resolved is `Completed`, dismissed is `Cancelled` |

### Deployment scope and the "institution"

UDM is **single-tenant per institution by default**: each deployment serves one operating Organization (the university, medical center, or research lab that runs the database). The word "institution" in scoped-uniqueness annotations (`Award_Number`, `FAIN`, `Asset_Tag`, `Fund_Code`, `Proposal_Number`, `Disclosure_Number`, etc.) refers to that operating Organization. UDM does not carry an explicit `Institution_ID` discriminator; the scope is the deployment itself.

The operating Organization is modeled as an Organization row (typically the root of the Organization hierarchy via `Parent_Organization_ID` self-reference). Sub-units (colleges, departments, institutes, centers) hang below it.

Cross-institution analytics happen at a **federation layer above the database**, not in shared physical storage. Each participating deployment publishes its data through the same UDM schema; aggregators query across deployments and reconcile values through `Canonical_Value_Code` on AllowedValues. The schema does not prescribe the federation mechanism.

### Cross-institution value normalization

For vendor-neutral cross-institution queries to work, `Value_Group` names in AllowedValues are canonical (see the list in the AllowedValues table reference). Individual institutions populate their own `Value_Code` rows. Where cross-institution queries need to compare codes (e.g., "show all travel-category transactions across institutions"), the spec recommends:

- A `Canonical_Value_Code` column on AllowedValues that institutions populate with the canonical code their local `Value_Code` maps to (when one exists).
- Queries that aggregate across institutions group by `Canonical_Value_Code` rather than `Value_Code`.

A `*_Value_ID` column **resolves to** canonical code X when the AllowedValues row it references has `Canonical_Value_Code = X`, or `Value_Code = X` when `Canonical_Value_Code` is null. Every constraint, convention, and derivation rule that says "resolves to" means this.

Semantic contract:

- A null `Canonical_Value_Code` means the local code has no canonical equivalent. Cross-institution queries that group on `Canonical_Value_Code` exclude such rows.
- A `Value_Code` marked `Is_Active = false` is retired. Existing rows that reference a retired code retain their FK (historical accuracy is preserved); the schema does not require historical rows to be re-coded.
- The spec ships canonical codes for values that load-bearing constraints depend on (the *Recommended values* lists in each AllowedValues column reference, plus any canonical codes named in the *Cross-row constraint catalog*). Adopters extend the canonical set for additional analytics dimensions (travel sub-categories, transaction sub-types, etc.) through external coordination such as a consortium or working group; the schema records the mappings but does not publish a separate canonical reference list beyond what is named in the constraints and column references themselves.

The spec includes `Canonical_Value_Code` in the AllowedValues table reference below.

---

## Table reference

Tables are listed alphabetically within each domain. Every table, in core and optional modules alike, also includes the universal audit columns described in *Audit and provenance pattern*; they are not repeated per table.

### Actors

#### Personnel

Individuals involved in research administration: faculty, staff, students, postdocs, fellows, external collaborators, and sponsor-side contacts.

| Column | Type | Required | Notes |
|---|---|---|---|
| Personnel_ID | ID | required | PK |
| Honorific | ShortCode | optional | Dr., Prof., etc. |
| First_Name | ShortName | required | PII |
| Middle_Name | ShortName | optional | PII |
| Last_Name | ShortName | required | PII |
| Suffix | ShortCode | optional | |
| Primary_Email | MediumName | optional | PII; unique when not null |
| Home_Organization_ID | ID | required | → Organization. The Organization the person primarily affiliates with: their academic department for internal Personnel; their employing institution for external Personnel (a program officer at NSF references NSF; an industry collaborator references the company). Renamed from Department_Organization_ID to clarify that the field covers both internal departmental affiliation and external employer affiliation |
| Home_Organization_Identifier | ShortCode | optional | The identifier this person carries at their `Home_Organization` (the institutional person identifier, NetID, or EmpID for an internal employee; NSF's internal PO identifier for an NSF program officer; the vendor's internal contact ID for a vendor contact). Unique within `Home_Organization_ID` when not null. The institution's primary deduplication key for Personnel rows |
| Person_Type | Status | required | Constrained: Faculty / Staff / Student / Postdoc / Resident / Fellow / External |

**Disambiguating "External" personnel.** A sponsor program officer, an industry collaborator, and an external committee member all carry `Person_Type = 'External'`. Their affiliation is disambiguated by the Organization their `Home_Organization_ID` points at. That Organization's OrganizationCapability rows declare its functional role. A sponsor PO's Home_Organization points at an Organization with Capability = 'Sponsor'; an industry collaborator's points at an Organization with Capability = 'Vendor' (or just an external Organization with `Organization_Type = 'External'`); an external committee member's points at an Organization with Capability = 'Committee'. The Personnel row does not duplicate this classification.

**Deduplicating sponsor-side and external Personnel.** External Personnel rarely carry an institutional identifier the operating institution knows. The recommended dedup keys, in priority order: an ORCID in PersonnelIdentifier when available; `Primary_Email` when available; `(Home_Organization_ID, Home_Organization_Identifier)` when the external organization's internal ID for the person is known and the institution chooses to store it. When none of these is populated (a common case for sponsor program officers known only by name and agency), the institution accepts that duplicate Personnel rows may accumulate and reconciles via batch matching as part of its data-quality workflow.

#### PersonnelCredential

A person-level credential the institution needs to hold itself: something issued or verified that can expire or be revoked.

- **HR-domain credentials** (Citizenship, Visa_Status, training history, security clearances): in scope only for non-employee Personnel where HRIS does not apply (external Co-Investigators, sponsor program officers, subrecipient PIs, visiting scholars, community-partner contacts). For employees, these live in HRIS and the UDM does not duplicate.
- **Standing authorities** (Authorized_Organizational_Representative, Signatory_Delegate, Empowered_Official): what a person is registered or certified to do, independent of any record.

A person's IDs in other systems, such as ORCID or an eRA Commons ID, are in PersonnelIdentifier.

| Column | Type | Required | Notes |
|---|---|---|---|
| PersonnelCredential_ID | ID | required | PK |
| Personnel_ID | ID | required | → Personnel |
| Credential_Type | Status | required | Constrained: Citizenship / Visa_Status / Permanent_Resident_Status / CITI_Training / IRB_Training / IACUC_Training / Biosafety_Training / Export_Control_Training / Security_Clearance / Background_Check / Authorized_Organizational_Representative / Signatory_Delegate / Empowered_Official / Other |
| Credential_Value | MediumName | required | PII. The credential's value (ISO 3166 country code for Citizenship, a clearance level, the AOR registry identifier, etc.) |
| Position_ID | ID | conditional | → Position. The position the standing authority is held under; its `Position_Title` is the title printed beside the person's signature. Required for Authorized_Organizational_Representative and Signatory_Delegate, optional for Empowered_Official, null for every other type |
| Issuing_Authority_Organization_ID | ID | optional | → Organization. The issuing or attesting authority |
| Issued_Date | Date | optional | |
| Expiration_Date | Date | optional | Null when the credential does not expire |
| Verification_Date | Date | optional | When the institution last verified this credential |
| Credential_Status | Status | required | Constrained: Active / Expired / Revoked / Pending_Verification |
| Notes | LongText | optional | |

#### PersonnelIdentifier

A person's ID in another system: ORCID, eRA Commons ID, NSF ID, or a login at another sponsor system. One row per identifier; a person may carry several. Parallels OrganizationIdentifier. These are research administration identifiers that HRIS does not hold, so they are in scope for any Personnel, employee or external.

| Column | Type | Required | Notes |
|---|---|---|---|
| PersonnelIdentifier_ID | ID | required | PK |
| Personnel_ID | ID | required | → Personnel |
| Identifier_Type | Status | required | Constrained: ORCID / eRA_Commons_ID / NSF_ID / Sponsor_Login_ID / Other. `NSF_ID` is the ID NSF assigns to each user of its systems, such as Research.gov |
| Identifier_Value | ShortCode | required | PII. The identifier value; an ORCID iD takes the form 0000-0000-0000-000X |
| Issuing_Authority_Organization_ID | ID | optional | → Organization. The organization that issued or maintains this identifier. Required for `Sponsor_Login_ID` and `Other` |
| Notes | LongText | optional | |

#### Organization

Institutional entities that participate in research funding flows: sponsors, academic units, subrecipients, vendors, committees.

| Column | Type | Required | Notes |
|---|---|---|---|
| Organization_ID | ID | required | PK |
| Organization_Name | MediumName | required | |
| Organization_Type | Status | required | Structural classification. Constrained: Department / College / School / Institute / Center / Committee / External. Committee is a convened body of the institution, such as an IRB, IACUC, or IBC; an outside committee, such as a sponsor's review panel, is External. Functional roles (sponsor, subrecipient, vendor, committee) are recorded as OrganizationCapability rows, not as Organization_Type values |
| Parent_Organization_ID | ID | optional | → Organization (self-referencing) |
| Sponsor_Type | Status | conditional | Constrained when present: Federal / State / Local / Nonprofit / Industry / Higher_Ed / Foreign_Government / Tribal / Internal / Other. It says what kind of organization this is. How money reached the institution is on the Award (`Is_Flow_Through`). Required when the Organization has an OrganizationCapability row with Capability = 'Sponsor' or 'Subrecipient' |
| Is_Foreign | Boolean | optional | Whether the organization is outside the United States and its territories. Foreign_Government organizations are always foreign |
| Is_Academic | Boolean | optional | Whether this organization is organized for teaching, research, or scholarship by faculty, as opposed to an administrative or service office. Set on each organization separately, by what it is rather than where it sits, since academic and non-academic organizations can sit inside each other. Each institution decides which of its organizations are academic |
| Is_Medical_School | Boolean | optional | Whether this organization is the institution's medical school or inside it, as HERD counts medical school R&D. Set on the school and on every organization within it, whatever their function |

#### OrganizationCapability

The functional roles an Organization plays. An Organization may carry multiple capabilities (NIH is both a Sponsor and, in some contexts, a Committee for inter-agency review). The capability set is what cross-table constraints check; `Organization.Organization_Type` is the structural classification and is not consulted for these constraints.

| Column | Type | Required | Notes |
|---|---|---|---|
| OrganizationCapability_ID | ID | required | PK |
| Organization_ID | ID | required | → Organization |
| Capability_Value_ID | ID | required | → AllowedValues with `Value_Group = 'OrganizationCapability'`. Recommended values: Sponsor / Prime_Sponsor / Subrecipient / Vendor / Committee / Program_Office / Pass_Through_Entity |
| Capability_Status | Status | required | Constrained: Active / Suspended / Terminated / Probationary. Distinguishes a capability that is currently in good standing from one that has been suspended (e.g., a subrecipient suspended for risk reasons) or terminated. Distinct from `Is_Active` row-level soft delete |
| Risk_Level | Status | optional | See Status taxonomy. Standing risk of this Organization in this capacity (subrecipient general risk profile, vendor performance risk, sponsor payment risk). Distinct from per-Subaward risk captured on `Subaward.Risk_Level` |
| Effective_Start_Date | Date | optional | When the organization began playing this role (used for historical orgs no longer active in this capability) |
| Effective_End_Date | Date | optional | When the organization stopped playing this role |
| Notes | LongText | optional | |

A given (Organization, Capability) pair appears at most once with no Effective_End_Date (an organization is not concurrently two of "the same" capability).

#### OrganizationIdentifier

External identifiers an Organization carries: UEI, EIN, DUNS, CAGE, IPF, IPEDS_ID, sponsor-issued codes. One row per identifier; an Organization usually carries several across federal and institutional registries. Parallels PersonnelIdentifier for people.

| Column | Type | Required | Notes |
|---|---|---|---|
| OrganizationIdentifier_ID | ID | required | PK |
| Organization_ID | ID | required | → Organization |
| Identifier_Type | Status | required | Constrained: UEI / EIN / DUNS / CAGE / IPF / IPEDS / Sponsor_Code / Other |
| Identifier_Value | ShortCode | required | The actual identifier value |
| Issuing_Authority_Organization_ID | ID | optional | → Organization. The agency that issued or maintains this identifier (SAM.gov, IRS, NIH, NCES, the local sponsor's office, etc.) |
| Notes | LongText | optional | |

#### ContactDetails

Email, phone, fax, mobile, and address records. Each record attaches to exactly one of a Personnel or an Organization.

| Column | Type | Required | Notes |
|---|---|---|---|
| ContactDetails_ID | ID | required | PK |
| Personnel_ID | ID | optional | → Personnel. Exactly one of `Personnel_ID` or `Organization_ID` is non-null |
| Organization_ID | ID | optional | → Organization. Exactly one of `Personnel_ID` or `Organization_ID` is non-null |
| Contact_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'ContactType'`. Recommended values: Email / Phone / Mobile / Fax / Mailing_Address |
| Contact_Value | LongName | required | PII. The actual email / phone / address text |
| Is_Primary | Boolean | required | At most one primary per (referenced entity, Contact_Type) |

#### OrganizationRole

A person's role at an Organization. Generalizes the committee-member and external-party contact patterns: an IRB committee member, a program officer at NSF, an Authorized Official at a community-partner subrecipient, a financial contact at a vendor, an institutional Sponsored Programs liaison. Distinct from TeamRole (institutional staff on an Award) and ProtocolRole (personnel on a compliance protocol). When the role is a standing seat, `Position_ID` names it, so a handoff is one row ending and another starting.

| Column | Type | Required | Notes |
|---|---|---|---|
| OrganizationRole_ID | ID | required | PK |
| Personnel_ID | ID | required | → Personnel |
| Organization_ID | ID | required | → Organization. The Organization the person holds a role at |
| Role_Value_ID | ID | required | → AllowedValues with `Value_Group = 'OrganizationRole'`. Recommended values include the leadership and committee roles (Head / Delegate / Member / Ex_Officio / Alternate / Observer) and the external-party-contact roles (Program_Officer / Grants_Management_Specialist / Contract_Officer / Scientific_Review_Officer / Authorized_Official / Signing_Official / Technical_Contact / Financial_Contact / Compliance_Contact / Subrecipient_PI_Contact / Subrecipient_Project_Lead). Staff assignments at the institution's own office are roles too: Sponsored_Programs_Administrator / Award_Administrator / Administrative_Contact, scoped to the record. `Head` is the person who leads the organization; local titles such as chair, dean, director, or committee chair map to it through `Canonical_Value_Code`. `Delegate` acts for the organization in their own name, such as a vice chair or associate dean. `Alternate` stands in for the holder of a position when that person is unavailable |
| Position_ID | ID | optional | → Position. The position the person holds, when the role is a standing seat. When set, `Organization_ID` and `Role_Value_ID` equal the position's. Record-scoped assignments have no position |
| Alternate_For_Position_ID | ID | conditional | → Position. The position this person stands in for when its holder is unavailable, with the same authority. Required when `Role_Value_ID` resolves to Alternate; null otherwise. Someone who covers several positions holds one row for each |
| Alternate_Order | Count | conditional | The order alternates for the same position are called on: 1 for the first, 2 for the next. Required when `Alternate_For_Position_ID` is set |
| Award_ID | ID | optional | → Award. Scoping when the role applies to a specific Award |
| Subaward_ID | ID | optional | → Subaward. Scoping when the role applies to a specific Subaward |
| RFA_ID | ID | optional | → RFA. Scoping when the role applies to a specific funding opportunity |
| Proposal_ID | ID | optional | → Proposal. Scoping when the role applies to a specific proposal: the sponsored programs administrator shepherding it, the department's administrative contact |
| Start_Date | Date | optional | |
| End_Date | Date | optional | Null while current. A committee member on leave has the row ended and a new one started on return |

#### Position

A standing seat at an organization that exists whoever holds it: a department head, the director of sponsored programs, the authorized organizational representative's seat, or any job someone holds in research administration. A person holds a position through an OrganizationRole row with `Position_ID` set. HR attributes of a position, such as a position number, FTE, or funding lines, belong to an HR module that extends this table.

| Column | Type | Required | Notes |
|---|---|---|---|
| Position_ID | ID | required | PK |
| Organization_ID | ID | required | → Organization. The organization the position sits at |
| Position_Title | MediumName | required | The position's title, as printed beside its holder's signature on sponsor forms and agreements, for example Director, Office of Sponsored Programs. It can differ from the holder's HR job title. When the title changes, it is edited here, since the position is the same; signed packages keep the title they were signed under |
| Role_Value_ID | ID | required | → AllowedValues with `Value_Group = 'OrganizationRole'`. The general role the position fills at its organization, such as Head, Delegate, or Sponsored_Programs_Administrator |
| Reports_To_Position_ID | ID | optional | → Position. The position this one answers to. A person's supervisor is whoever holds the position theirs reports to. An institution without reporting lines leaves it empty and routes by organization heads |

Reporting lines and the organization hierarchy are different facts. Walking up `Reports_To_Position_ID` often gives the same chain as walking up `Parent_Organization_ID` and taking each Head, but joint appointments and staff who report across organizations are where they differ. The lead on a particular project comes from TeamRole, not from Position.

---

### Funding Cycle

#### RFA

A funding opportunity announcement (program announcement, solicitation, BAA, RFP).

| Column | Type | Required | Notes |
|---|---|---|---|
| RFA_ID | ID | required | PK |
| RFA_Number | ShortCode | required | Sponsor-issued opportunity number |
| RFA_Title | LongName | required | |
| Sponsor_Organization_ID | ID | required | → Organization. Referenced Organization has an OrganizationCapability with Capability = 'Sponsor' |
| Mechanism_Value_ID | ID | optional | → AllowedValues with `Value_Group = 'FundingMechanism'`. The funding mechanism / activity code the opportunity usually takes. It is the default for each proposal's own `Proposal.Mechanism_Value_ID`, since one opportunity can take proposals under several mechanisms |
| Funding_Mechanism_Description | MediumName | optional | Free-text description for mechanisms not in the canonical taxonomy |
| Assistance_Listing_Number | ShortCode | optional | Federal program identifier (formerly CFDA) |
| Announcement_Date | Date | optional | |
| LOI_Deadline | Date | optional | |
| Pre_Proposal_Deadline | Date | optional | |
| Submission_Deadline | Date | required | |
| Funding_Floor_Amount | Money | optional | |
| Funding_Ceiling_Amount | Money | optional | |
| Expected_Award_Count | Count | optional | |
| Maximum_Duration_Months | Count | optional | |
| RFA_Status | Status | required | See Status taxonomy |
| Submission_Portal_URL | URL | optional | |

#### RFARequirement

A specific requirement extracted from an RFA. Acts as a template; per-proposal completion is tracked via an Action.

| Column | Type | Required | Notes |
|---|---|---|---|
| RFARequirement_ID | ID | required | PK |
| RFA_ID | ID | required | → RFA |
| Requirement_Code | ShortCode | required | Unique within an RFA |
| Requirement_Text | LongText | required | |
| Requirement_Category | Status | required | Constrained: Eligibility / Budget / Format / Compliance / Reporting / Personnel / Document / Review_Criterion / Submission / Deadline / Special_Condition / PAPPG_Deviation / Other |
| Page_Reference | ShortName | optional | Where in the RFA the requirement appears |
| Format_Specification | MediumName | optional | |
| Structured_Rule_Type | ShortCode | optional | For machine-checkable rules |
| Structured_Rule_Value | LongText | optional | Rule expression in the Type's format |

#### Proposal

A formal request for funding submitted to a sponsor.

| Column | Type | Required | Notes |
|---|---|---|---|
| Proposal_ID | ID | required | PK |
| Proposal_Number | ShortCode | required | Unique within the institution |
| Proposal_Title | LongName | required | |
| RFA_ID | ID | optional | → RFA. Not all proposals respond to a formal RFA |
| Sponsor_Organization_ID | ID | required | → Organization (the funder) |
| Submitting_Organization_ID | ID | required | → Organization (the unit preparing the proposal) |
| Administering_Organization_ID | ID | required | → Organization (the unit managing finances) |
| Previous_Proposal_ID | ID | optional | → Proposal. Lineage for resubmissions, renewals, continuations |
| Originating_Proposal_ID | ID | optional | → Proposal. The root of this Proposal's `Previous_Proposal_ID` chain. Derived, stored. Null when this Proposal is itself the root (no predecessor). Auto-updates if `Previous_Proposal_ID` is ever corrected. Used for lineage queries without recursive CTE traversal |
| Group_ID | ShortCode | optional | A user-maintained grouping label that ties related Proposals together under one longitudinal scientific or scholarly identity. Independent of the lineage chain: the institution may persist a Group across renewals or fork to a new Group while lineage continues, deliberately. Not auto-updated by lineage edits |
| Submission_Version | Count | derived | The number of times this proposal has been sent. Attempts never sent do not count. Derived from SubmissionAttempt; 0 before the first attempt is sent |
| Proposed_Start_Date | Date | required | |
| Proposed_End_Date | Date | required | |
| Total_Proposed_Direct | Money | optional | |
| Total_Proposed_Indirect | Money | optional | |
| Total_Proposed_Budget | Money | optional | |
| Submission_Deadline | Date | optional | The sponsor deadline this proposal targets |
| Submission_Date | Date | derived | The date the proposal last went to the sponsor: `Submitted_At` of the newest SubmissionAttempt that reached Submitted or later; null before then |
| Internal_Approval_Status | Status | required | Where the proposal stands in the institution's decision to pursue the opportunity: Draft, In_Review, Returned, Approved, Rejected. Rejected covers a refusal by a step or the PI, or an opportunity that closed before it was sent. Approved counts every step except Final_Sign_off and Release_to_Submit. A changed package voids only the sign-off, a separate gate tracked in `Submission_Status` |
| Submission_Status | Status | derived | Where the proposal stands with the sponsor's submission system: Unsubmitted until the current package is signed off, which requires internal approval; Signed_Off once it is ready to send; then the newest SubmissionAttempt's `Attempt_Status` |
| Decision_Status | Status | required | The outcome of the funding request: Unrequested, Pending, Changes_Requested, Intent_to_Award, Awarded, Declined, No_Decision, Not_Reviewed, Withdrawn. No_Decision means the sponsor never decided and the institution stopped waiting; a late decision still moves it on. Unrequested and Pending follow the submission stage; the rest are recorded by the institution. Withdrawn means a submitted proposal was pulled from the sponsor's consideration; the institution then stops there, or revises it, and internal approval returns to Returned and the decision to Unrequested |
| Decision_Date | Date | derived | The date of the proposal's current outcome (Intent_to_Award, Awarded, Declined, Not_Reviewed, or Withdrawn): `Communication_Date` of the newest Communication on the Proposal whose `Sets_Status` set it; null while the decision is Unrequested, Pending, Changes_Requested, or No_Decision. Kept on the Proposal because most reports want this one date |
| Risk_Level | Status | optional | See Status taxonomy |
| Proposal_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'ProposalType'`. Recommended values: New / Resubmission / Renewal / Continuation / Revision / Task_Order |
| Mechanism_Value_ID | ID | optional | → AllowedValues with `Value_Group = 'FundingMechanism'`. The funding mechanism / activity code the proposal targets. Pre-filled at Proposal insert from the RFA's `Mechanism_Value_ID` when the RFA has one. May be changed afterward |
| Activity_Type | Status | required | What kind of work this funds, using the major functions in 2 CFR 200 Appendix III. Constrained: Organized_Research / Instruction / Other_Sponsored_Activity. Organized_Research is what the HERD survey counts as sponsored research |

#### SubmissionAttempt

One transmission of a proposal to a sponsor's submission system. `Proposal.Submission_Status` shows the `Attempt_Status` of the newest attempt that has left Unsubmitted, as long as it is sent and not returned or the current package still matches it. The attempt records what was sent, by whom, when, and what the sponsor's system said; package assembly, connection profiles, and retry mechanics stay in the System of Action.

While an attempt is Submitting, no new attempt is made for the Proposal and the attempt can't be recalled. Someone first confirms with the sponsor's system whether it arrived; the attempt then becomes Submitted, Received, or Failed, and only a Failed attempt is resent.

| Column | Type | Required | Notes |
|---|---|---|---|
| SubmissionAttempt_ID | ID | required | PK |
| Proposal_ID | ID | required | → Proposal. The proposal transmitted |
| Attempt_Number | Count | required | 1 for the first attempt; consecutive within the Proposal |
| Channel_Value_ID | ID | optional | → AllowedValues with `Value_Group = 'SubmissionChannel'`. Recommended values: Federal_Portal / Sponsor_Portal / Email / Paper / Other |
| Submitted_By_Personnel_ID | ID | required | → Personnel. Who transmitted the attempt: the authorized organizational representative, or the person they released it to |
| Submitted_At | Timestamp | conditional | When the transmission was sent. Required when `Attempt_Status` is any value other than Unsubmitted |
| Attempt_Status | Status | required | Constrained: Unsubmitted / Submitting / Submitted / Received / Validated / Invalid / Accepted / Failed / Recalled / Sent_Back. The attempt's state as reported by the submission tooling or the sponsor's system; Submitting means it was sent and no answer has come back; Submitted means the sponsor's system took it; Recalled means it was pulled back to be corrected and resent; Failed means it did not reach the sponsor's system; Sent_Back means it came back before the sponsor considered it, because it was lost or rejected as incomplete |
| Tracking_Identifier | ShortCode | optional | The identifier the sponsor's system assigned to this transmission |
| Sponsor_Acknowledged_At | Timestamp | optional | When the sponsor's system acknowledged receipt |
| Package_Hash | Hash | conditional | SHA-256 of the assembled package as transmitted, so a sign-off can be matched to what went out. Required when `Attempt_Status` is any value other than Unsubmitted |
| Notes | LongText | optional | Validation messages, the reason for a recall |

#### Team

A part of one proposal, and of the award it becomes, that the sponsor treats as its own unit, with its own lead, people, and budget: the overall project, an administrative core, a core, or a research project in a center or program project grant. It is not a separate award, a funding segment (`Award.Parent_Award_ID`), or a subaward. Rows exist only when the sponsor recognizes parts; a single-project proposal has none. The award reaches its teams through `Award.Proposal_ID`, with no copy step.

| Column | Type | Required | Notes |
|---|---|---|---|
| Team_ID | ID | required | PK |
| Proposal_ID | ID | required | → Proposal. The proposal the team is part of |
| Parent_Team_ID | ID | optional | → Team. The team this one sits under, such as a project under the overall team. Null at the top |
| Team_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'TeamType'`. Recommended values: Overall / Administrative_Core / Core / Project / Other |
| Team_Name | MediumName | required | The team's name, for example Core B: Biostatistics |
| Sponsor_Team_Identifier | ShortCode | optional | The sponsor's identifier for the team, such as an NIH sub-project number |
| Organization_ID | ID | optional | → Organization. The standing organization a core is, when it exists apart from this proposal. Its lead is then the holder of the organization's Head position, so the team has no Team_Lead TeamRole. Null for a team that exists only for this proposal |
| Is_Funded | Boolean | optional | Whether the sponsor funded this team. Null until the decision; false when the sponsor funded the award without it |

People join a team through `TeamRole.Team_ID`, and budget lines through `Budget.Team_ID`; both are null for the whole proposal. Members report to their team's lead, and a team's lead reports to the lead of its parent team, or to the PI at the top.

#### PreAwardAuthorization

An institutional pre-award authorization to spend at-risk on a Proposal that has been favorably reviewed but not yet officially awarded. The institution accepts the financial risk in exchange for not delaying the work. Distinct from a Modification with `Pre_Award_Costs_Amount` (which captures retrospective pre-award costs on an executed Award).

| Column | Type | Required | Notes |
|---|---|---|---|
| PreAwardAuthorization_ID | ID | required | PK |
| Proposal_ID | ID | required | → Proposal |
| Maximum_Amount | Money | required | The institution-approved at-risk spending ceiling |
| Authorization_Date | Date | conditional | When the at-risk spending was authorized. Required when `Authorization_Status` is Approved, Converted_To_Award, or Expired_Unused; kept if an approved authorization is later Revoked |
| Effective_Start_Date | Date | required | |
| Effective_End_Date | Date | required | |
| Authorizing_Personnel_ID | ID | conditional | → Personnel. The institutional officer who authorized the at-risk spending. Required when `Authorization_Status` is Approved, Converted_To_Award, or Expired_Unused; kept if an approved authorization is later Revoked |
| Authorization_Status | Status | required | Constrained: Requested / Approved / Revoked / Converted_To_Award / Expired_Unused |
| Converted_To_Award_ID | ID | conditional | → Award. Required when `Authorization_Status = 'Converted_To_Award'`; otherwise null. Populated once the Award is accepted and the pre-award authorization is folded into the executed funding |
| Notes | LongText | optional | |

#### Award

A funded grant, contract, or cooperative agreement. The central post-award entity. Award represents inbound funding (your institution receives money); Subaward represents the outbound symmetric case.

| Column | Type | Required | Notes |
|---|---|---|---|
| Award_ID | ID | required | PK |
| Award_Number | ShortCode | required | The sponsor-issued award number. Unique within the institution |
| Internal_Award_Number | ShortCode | optional | The institution's own internal award/project identifier when the institution issues one (ERP project string, internal grant number, etc.). Distinct from Award_Number, which is sponsor-issued |
| Award_Title | LongName | required | |
| Group_ID | ShortCode | optional | A grouping label that ties related Awards together under one longitudinal scientific or scholarly identity. Pre-filled at Award insert from the originating Proposal's `Group_ID` as a convenience. The institution may override afterward; there is no enforced equality with the Proposal's value after insert |
| Proposal_ID | ID | required | → Proposal. Every Award originates from a Proposal |
| Sponsor_Organization_ID | ID | required | → Organization. Referenced Organization has an OrganizationCapability with Capability = 'Sponsor' |
| Prime_Sponsor_Organization_ID | ID | optional | → Organization. The original funder for pass-through awards |
| Administering_Organization_ID | ID | required | → Organization. The institutional unit managing finances |
| Parent_Award_ID | ID | optional | → Award (self-referencing). Incremental segments or supplements under the same prime. Distinct from Previous_Award_ID: Parent_Award_ID groups segments under one award identity |
| Previous_Award_ID | ID | optional | → Award (self-referencing). Competing renewal lineage: when a new award supersedes an earlier award through a competing renewal, the new award references its predecessor. Parallels Proposal.Previous_Proposal_ID |
| Originating_Award_ID | ID | optional | → Award. The root of this Award's `Previous_Award_ID` chain. Derived, stored. Null when this Award is itself the root (no predecessor). Auto-updates if `Previous_Award_ID` is ever corrected. Parallels `Proposal.Originating_Proposal_ID`. Used for lineage queries without recursive CTE traversal |
| RFA_ID | ID | optional | → RFA |
| FAIN | ShortCode | conditional | Federal Award Identification Number. Required when the Sponsor has Sponsor_Type = 'Federal' and `Instrument_Type` is Grant or Cooperative_Agreement; other instruments do not need one. Unique within the institution when not null |
| Assistance_Listing_Number | ShortCode | optional | Federal program identifier (formerly CFDA) |
| Mechanism_Value_ID | ID | optional | → AllowedValues with `Value_Group = 'FundingMechanism'`. The sponsor's funding mechanism, for example R01, R21, P01, T32. A major analytics dimension. Institutions keep the sponsor's code as `Value_Code` and set `Canonical_Value_Code` to a recommended value: `Research_Project`, `Center_Or_Program`, `Career_Development`, `Fellowship`, `Training`, `Small_Business`, `Equipment_Infrastructure`, `Conference`, `Planning`, `Construction`, `Other`. These categories are grouped from NIH's and NSF's funding categories. We found no government-wide list |
| Instrument_Type | Status | required | The legal kind of agreement. Constrained: Grant / Cooperative_Agreement / Contract / Other_Transaction / Other. `Mechanism_Value_ID` holds the sponsor's funding category |
| Activity_Type | Status | required | What kind of work this funds, using the major functions in 2 CFR 200 Appendix III. Constrained: Organized_Research / Instruction / Other_Sponsored_Activity. Organized_Research is what the HERD survey counts as sponsored research |
| Research_Character | Status | optional | The kind of research, as the HERD survey defines it. Applies only when `Activity_Type` = Organized_Research. Constrained when present: Basic_Research / Applied_Research / Experimental_Development |
| Is_Clinical_Trial | Boolean | optional | Whether the award funds a Phase I, II, or III clinical trial with human patients. Phase IV post-market studies do not count |
| Funding_Mechanism_Description | MediumName | optional | Free-text description for mechanisms not in the canonical taxonomy |
| Award_Date | Date | required | The date the sponsor signed the award or a binding agreement was reached, following the federal award date in 2 CFR 200.1. Places the initial funding in a reporting period. Frozen |
| Original_Start_Date | Date | required | Start of the originally authorized Period of Performance at award execution. Frozen; not adjusted by Modifications |
| Original_End_Date | Date | required | End of the originally authorized Period of Performance at award execution. Frozen; not adjusted by Modifications. To query the live end date after extensions, use `Current_End_Date` |
| Current_End_Date | Date | derived | Current end after Modifications. Derivation rule documented in *Derived values* |
| Original_Total_Funded | Money | required | The funded amount at award execution. Frozen; not adjusted by Modifications |
| Current_Total_Funded | Money | derived | Originally funded amount plus the sum of Approved or Not_Required funding-changing Modifications. Derivation rule documented in *Derived values* |
| Current_PI_Personnel_ID | ID | derived | → Personnel. The current PI on this Award when the agreement is in single-PI mode; null when in Multi_PI mode (multiple Multi_PI rows are active) or when no PI is active (community-partner Subaward case). Derivation rule documented in *Derived values*. The canonical source for "who is on this team" remains TeamRole; this column is a query-convenience denormalization parallel to Current_End_Date and Current_Total_Funded |
| Total_Anticipated_Funding | Money | optional | |
| Acceptance_Status | Status | required | Whether the institution has accepted the award and its terms: Terms_Review, Negotiating, On_Hold, Accepted, Not_Accepted. The Negotiation table keeps each round of bargaining |
| Award_Status | Status | required | The award's lifecycle state: In_Setup, Active, Suspended, Closing, Closed, Adjusting, Terminating, Terminated. In_Setup lasts until the award is accepted and setup completes. Terminating means termination is being processed; Adjusting is a late correction after Closed or Terminated, not open for spending |
| Termination_Basis | Status | conditional | Why the award was terminated: Noncompliance / Mutual_Agreement / Recipient_Request / Sponsor_Priorities. Required when `Award_Status` is Terminating or Terminated; cleared on reinstatement |
| Risk_Level | Status | optional | See Status taxonomy |
| Priority | Status | required | Constrained: Low / Medium / High / Critical. Processing priority the office assigned, Medium unless set; Critical is a rush under the office's rush criteria |
| Is_Flow_Through | Boolean | required | True when money flows from a prime sponsor through the direct sponsor |
| Subject_To_Federal_Funding | Boolean | derived | Whether federal funding rules apply to the award, either because the sponsor is federal or because a federal prime funds it through a pass-through. Derivation rule and recomputation triggers in *Implementation guidance* |

#### Modification

A change to an Award or Subaward after initial funding. Modification is XOR-attached to either Award or Subaward (one of `Award_ID` or `Subaward_ID` is non-null), so the same table covers prime-award modifications (NCE, supplement, budget revision, PI change on the prime) and subaward modifications (subaward NCE, scope change at the subrecipient, budget realignment at the sub) symmetrically. Sub-side amendments do not require a separate table.

| Column | Type | Required | Notes |
|---|---|---|---|
| Modification_ID | ID | required | PK |
| Award_ID | ID | optional | → Award. Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Subaward_ID | ID | optional | → Subaward. Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Modification_Number | ShortCode | required | Unique within the parent agreement |
| Effective_Date | Date | required | When the modification takes effect |
| Action_Date | Date | conditional | The date the sponsor, or the institution on a subaward, signed the modification or a binding agreement was reached, following the federal spending data standards. Places a funding change in a reporting period. Required when `Funding_Change_Amount` is not null and `Approval_Status` is Approved or Not_Required |
| Is_In_Effect | Boolean | derived | True when `Approval_Status` is Approved or Not_Required and `Effective_Date` has arrived. The award's current totals and dates do not use it |
| Event_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'ModificationEventType'`. Recommended values: Incremental_Funding / No_Cost_Extension / Budget_Revision / PI_Change / Scope_Change / Carryover / Rebudget / Sponsor_Transfer / Supplement / Cost_Transfer_Authorization / Advance_Funding / Partial_Suspension / Partial_Termination |
| Approval_Status | Status | required | Requested, Approved, Rejected, Withdrawn, Not_Required, Reversed. Withdrawn before a decision; Reversed after approval or after being recorded as Not_Required, and excluded from the derived award totals and dates |
| Priority | Status | required | Constrained: Low / Medium / High / Critical. Processing priority the office assigned, Medium unless set; Critical is a rush |
| Requires_Prior_Approval | Boolean | required | |
| Requires_Peer_Review | Boolean | optional | Whether a supplement goes through peer review. Set only when Event_Type resolves to Supplement. False matches NIH's administrative supplement and true its competitive revision; null means the sponsor doesn't distinguish or it isn't known |
| Prior_Approval_Granted_Date | Date | conditional | Required when Requires_Prior_Approval is true and Approval_Status is Approved |
| Funding_Change_Amount | Money | conditional | Positive for adds, negative for reductions. Required for Incremental_Funding and Supplement, and for a Budget_Revision that changes the total; null for non-financial event types, Rebudget, and a Budget_Revision that does not change the total |
| New_End_Date | Date | conditional | The revised end date of the parent agreement after this Modification takes effect. Non-null exactly when the Modification changes the end date; null when it does not. Required when `Event_Type` resolves to No_Cost_Extension. Used by the derived `Award.Current_End_Date` and `Subaward.Current_End_Date` rules |
| Carryover_Amount | Money | conditional | Required when the Event_Type resolves to Carryover |
| Pre_Award_Costs_Amount | Money | optional | Costs incurred before the award's start date that this modification covers; at the institution's risk until the award is made |
| Description | LongText | optional | Free-text description of the change |
| Termination_Basis | Status | conditional | Why part of the agreement was terminated: Noncompliance / Mutual_Agreement / Recipient_Request / Sponsor_Priorities / Prime_Terminated. Required when Event_Type resolves to Partial_Termination; null otherwise |

#### Subaward

A subaward agreement between the institution and a subrecipient. Subaward exists at two scopes: a *planned* subaward referenced from a Proposal at the pre-award stage, and an *executed* subaward referenced from the Prime Award post-award. The transition is a status change on the same row when the prime award is received; the Subaward row identity is preserved and the originating Proposal_ID persists alongside the new Prime_Award_ID. Subaward is a first-class parent for Terms, Budget, Payment, Modification, Transaction, CostShare, Equipment, and all Attachment tables.

| Column | Type | Required | Notes |
|---|---|---|---|
| Subaward_ID | ID | required | PK |
| Proposal_ID | ID | conditional | → Proposal. The proposal that planned this subaward. Required when Subaward_Status = 'Proposed'. Persists after the transition to In_Setup/Active so the originating-proposal link is preserved across the subaward lifecycle |
| Prime_Award_ID | ID | conditional | → Award (the parent inbound award). Required when Subaward_Status is any value other than 'Proposed' or 'Not_Issued', that is, once the prime award has been received. Null while Subaward_Status = 'Proposed'; a Not_Issued subaward keeps whatever it had |
| Parent_Subaward_ID | ID | optional | → Subaward (self-referencing). For cascading or amended subawards where one subaward succeeds another under the same prime |
| Group_ID | ShortCode | optional | A grouping label that ties related Subawards together under one longitudinal identity. Pre-filled at Subaward insert from the Prime Award's `Group_ID` (or from the originating Proposal's `Group_ID` at the Proposed stage when no Prime_Award_ID is set yet). The institution may override afterward; no enforced equality with the Prime or originating-Proposal value. Parallels `Award.Group_ID` and `Proposal.Group_ID`. Subaward renewal lineage flows through the Prime Award chain (`Subaward.Prime_Award_ID → Award.Previous_Award_ID + same Subrecipient_Organization_ID`); no dedicated `Previous_Subaward_ID` column is needed |
| Subrecipient_Organization_ID | ID | required | → Organization. Referenced Organization has an OrganizationCapability with Capability = 'Subrecipient' |
| Administering_Organization_ID | ID | required | → Organization. The institutional unit responsible for monitoring this subaward |
| Subaward_Number | ShortCode | required | Unique within the institution |
| Subaward_Title | LongName | required | |
| Total_Subaward_Amount | Money | required | Current obligated amount (planned amount at Proposed stage) |
| Total_Anticipated_Amount | Money | optional | |
| Original_Start_Date | Date | required | |
| Original_End_Date | Date | required | |
| Current_End_Date | Date | derived | Current end after modifications. Derivation rule documented in *Derived values* |
| Current_PI_Personnel_ID | ID | derived | → Personnel. The current PI on this Subaward when the agreement is in single-PI mode; null when in Multi_PI mode or when no PI is active (community-partner Subaward case). Derivation rule documented in *Derived values*. Parallels Award.Current_PI_Personnel_ID |
| Risk_Level | Status | required | See Status taxonomy |
| Subaward_Status | Status | required | Proposed, In_Setup, Active, Suspended, Closing, Closed, Adjusting, Terminated, Not_Issued. Proposed while planned in the proposal; In_Setup once the prime award exists and the agreement is being issued; Closing once closeout has begun; Not_Issued when the agreement was never issued; Adjusting is a late correction after Closed or Terminated |
| Termination_Basis | Status | conditional | Why the subaward was terminated: Noncompliance / Mutual_Agreement / Recipient_Request / Sponsor_Priorities / Prime_Terminated. Required when `Subaward_Status` is Terminated; cleared on reinstatement |
| Monitoring_Frequency_Months | Count | optional | How often subrecipient monitoring is performed |

#### Negotiation

The contract or agreement bargaining lifecycle between the institution and a counterparty before final terms are accepted. Covers three counterparty cases uniformly: sponsor on a Proposal (pre-NoA terms), sponsor on an Award (mid-stream modifications and supplements being negotiated), and subrecipient on a Subaward (subaward terms negotiation with the subrecipient). Distinct from Terms (the agreed result).

| Column | Type | Required | Notes |
|---|---|---|---|
| Negotiation_ID | ID | required | PK |
| Proposal_ID | ID | optional | → Proposal. At least one of `Proposal_ID`, `Award_ID`, or `Subaward_ID` is non-null |
| Award_ID | ID | optional | → Award. For modifications or terms being negotiated mid-award |
| Subaward_ID | ID | optional | → Subaward. For subaward terms being negotiated with the subrecipient |
| Counterparty_Organization_ID | ID | required | → Organization. The party the institution is negotiating with. For sponsor-side negotiations, the referenced Organization has an OrganizationCapability with Capability = 'Sponsor' or 'Prime_Sponsor'. For subaward-side negotiations, the referenced Organization has Capability = 'Subrecipient' |
| Institutional_Lead_Personnel_ID | ID | required | → Personnel. The institution's lead negotiator |
| Counterparty_Contact_Personnel_ID | ID | optional | → Personnel. The counterparty's lead negotiator |
| Negotiation_Start_Date | Date | required | |
| Negotiation_End_Date | Date | conditional | Required when Negotiation_Status is Resolved or Abandoned |
| Negotiation_Status | Status | required | See Status taxonomy |
| Outcome_Description | LongText | optional | |

#### Terms

The contractual terms and conditions of a funded agreement. One Terms row per parent agreement (Award or Subaward).

| Column | Type | Required | Notes |
|---|---|---|---|
| Terms_ID | ID | required | PK |
| Award_ID | ID | optional | → Award. Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Subaward_ID | ID | optional | → Subaward. Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Payment_Method | Status | required | Constrained: Reimbursement / Advance / Cost_Reimbursement / Fixed_Price / Letter_of_Credit / Payment_Request |
| Invoicing_Frequency | Status | required | Constrained: Monthly / Quarterly / Semi_Annual / Annual / Upon_Request / Milestone |
| Invoice_Submission_Days | Count | optional | Days after period close that invoices are due |
| Reporting_Requirements | LongText | optional | |
| Special_Conditions | LongText | optional | |
| Property_Requirements | LongText | optional | Equipment, property, and inventions provisions |
| Publication_Requirements | LongText | optional | Pre-publication review windows, attribution |
| Closeout_Requirements | LongText | optional | Final reports, equipment disposition, records retention |
| Record_Retention_Years | Count | optional | |

#### Deliverable

Something owed to the sponsor under an award: a report, or a work product such as a prototype, dataset, software, or samples. Tracks what is due and where it stands. Kinds of deliverable with their own details have child tables, such as Report. Distinct from Action (generic work item) and Deadline (calendar metadata) because a deliverable has a submission record, a sponsor confirmation, and a defined acceptance state.

| Column | Type | Required | Notes |
|---|---|---|---|
| Deliverable_ID | ID | required | PK |
| Award_ID | ID | optional | → Award. Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Subaward_ID | ID | optional | → Subaward. Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Deliverable_Type | Status | required | Constrained: Report / Work_Product / Other |
| Description | LongText | required | What is owed to the sponsor |
| Due_Date | Date | required | |
| Submitted_Date | Date | conditional | Required when Deliverable_Status is 'Submitted', 'Fulfilled', or 'Returned_for_Revision': the deliverable has reached the sponsor |
| Submitted_By_Personnel_ID | ID | conditional | → Personnel. Required when Deliverable_Status is 'Submitted', 'Fulfilled', or 'Returned_for_Revision' |
| Sponsor_Confirmation_Number | ShortName | optional | Sponsor-issued upon receipt |
| Deliverable_Status | Status | required | Constrained: Not_Started / Drafted / Submitted / Fulfilled / Returned_for_Revision / Late / Waived |
| Acceptance_Date | Date | conditional | Required when Deliverable_Status = 'Fulfilled' |
| Linked_Document_ID | ID | optional | → Document. The deliverable's file or transmittal, when there is one |

#### Report

The report details of a Deliverable: which kind of report it is and the period it covers. Progress report, RPPR, federal financial report (FFR), final report, invention statement, or data-sharing report. Status and due date are on the Deliverable.

| Column | Type | Required | Notes |
|---|---|---|---|
| Report_ID | ID | required | PK |
| Deliverable_ID | ID | required | → Deliverable. One Report per Deliverable, and the Deliverable has `Deliverable_Type` = Report |
| Report_Type | Status | required | Constrained: Progress / RPPR / Financial / FFR_SF425 / Final_Progress / Final_Financial / Invention_Statement / Data_Sharing / Equipment_Inventory / Audit_Response / Other |
| Reporting_Period_Start_Date | Date | required | |
| Reporting_Period_End_Date | Date | required | |

#### Closeout

The closeout workflow object for an Award or Subaward. Each closeout coordinates several subworkflows (final invoice, equipment disposition, IP closeout, COI closeout, records retention start). Closeout is structured rather than narrative because federal closeout reporting requires a defined end state.

| Column | Type | Required | Notes |
|---|---|---|---|
| Closeout_ID | ID | required | PK |
| Award_ID | ID | optional | → Award. Exactly one of `Award_ID` or `Subaward_ID` is non-null. One Closeout row per parent agreement |
| Subaward_ID | ID | optional | → Subaward. Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Closeout_Initiated_Date | Date | required | |
| Final_Invoice_Status | Status | required | Constrained: Not_Required / Not_Started / Submitted / Paid |
| Equipment_Disposition_Status | Status | required | Constrained: Not_Applicable / In_Progress / Complete |
| IP_Closeout_Status | Status | required | Constrained: Not_Applicable / In_Progress / Complete |
| COI_Closeout_Status | Status | required | Constrained: Not_Applicable / In_Progress / Complete |
| Records_Retention_Start_Date | Date | optional | Beginning of the retention window (typically the date the final financial report is submitted) |
| Records_Retention_End_Date | Date | derived | When the records retention obligation ends. Derived: `Records_Retention_Start_Date` plus `Terms.Record_Retention_Years` for the agreement this Closeout belongs to; null while the start date is null |
| Final_Closeout_Date | Date | conditional | Required when Closeout_Status = 'Complete' |
| Closeout_Status | Status | required | Constrained: In_Progress / Awaiting_Sponsor / Complete / Reopened |

### Effort

#### TeamRole

A person's role on a proposal and, once funded, on the award or subaward, with effort allocation, date range, and credit attribution. Anchored like Budget: `Proposal_ID` is always set; `Award_ID` or `Subaward_ID` is set once the proposal is funded. On award creation the proposal-stage rows are copied as new rows that carry the agreement and point back through `Previous_TeamRole_ID`; the proposal-stage rows remain as the record of the proposed team. Limited to award-side staffing roles (PI, Co_PI, Co_I, Multi_PI, Coordinator, Key_Personnel, Cohort_Participant, Coach, Mentor, Trainee). Other Person-on-Thing relationships have their own homes:

- Committee membership, sponsor program officers, subrecipient AOs, vendor contacts, institutional liaisons → **OrganizationRole**
- Protocol staff (including the protocol PI) on a compliance protocol → **ProtocolRole**
- Trainee appointment metadata (slot, eligibility, payback) lives outside this model; see Local extensions

Roles attach to the proposal first and to the funding instrument (Award or Subaward) once funded. Cross-Award team queries (the persistent research team across competing renewals) join through `Award.Group_ID` to aggregate TeamRole rows whose parent Awards share a Group.

| Column | Type | Required | Notes |
|---|---|---|---|
| TeamRole_ID | ID | required | PK |
| Personnel_ID | ID | required | → Personnel |
| Proposal_ID | ID | required | → Proposal. The proposal the role was proposed on. Always set; stable across the proposal-stage row and the award-stage rows copied from it |
| Award_ID | ID | conditional | → Award. Set once the proposal is funded. At most one of `Award_ID` or `Subaward_ID` is non-null; both null while the row is proposal-stage |
| Subaward_ID | ID | conditional | → Subaward. Set once the proposal is funded. At most one of `Award_ID` or `Subaward_ID` is non-null; both null while the row is proposal-stage |
| Team_ID | ID | optional | → Team. The team the role is on, when the proposal has teams. Null means the whole proposal |
| Previous_TeamRole_ID | ID | optional | → TeamRole. Chain pointer: an award-stage row points at the proposal-stage row it was copied from; null on proposal-stage rows and on roles added after funding |
| Role_Value_ID | ID | required | → AllowedValues with `Value_Group = 'TeamRole'`. Recommended values: PI / Co_PI / Co_I / Multi_PI / Coordinator / Cohort_Participant / Coach / Mentor / Trainee / Team_Lead. Team_Lead leads one team and is set with `Team_ID` |
| Coach_Personnel_ID | ID | optional | → Personnel. For cohort participation |
| FTE_Percent | Percent | optional | Committed effort percentage (0.00–100.00). The authoritative "what was promised" figure. Institutions typically arrange a person's concurrent FTE commitments not to exceed 100%, but this is a data invariant the institution maintains; the spec does not enforce a per-person sum constraint |
| Credit_Percent | Percent | optional | Investigator credit allocation. Institutions that allocate credit typically arrange `Credit_Percent` to sum to 100 across active credit-bearing roles on the parent agreement, but this is a data invariant the institution maintains; the spec does not enforce a sum-to-100 constraint. Some institutions skip credit allocation, allow tolerances during transitions, or apply waivers |
| Credit_Unit_Organization_ID | ID | optional | → Organization. Unit receiving the credit |
| Is_Key_Personnel | Boolean | required | |
| Is_Contact_PI | Boolean | conditional | Required (defaulting to false) when `Role_Value_ID` resolves to canonical `Multi_PI`; null otherwise. Identifies the NIH MPI Contact PI on a multi-PI Award — the single point of contact the sponsor communicates with. At most one active Multi_PI row per parent agreement has `Is_Contact_PI = true` |
| Start_Date | Date | required | |
| End_Date | Date | optional | |

**Authoritative source for effort questions:** `TeamRole.FTE_Percent` is the authoritative committed-effort figure for an Award. The `Effort` table carries per-period, per-stage detail and is authoritative for actual effort questions (Charged, Certified). Queries for "committed effort" use `TeamRole.FTE_Percent`. Queries for lifecycle-stage detail use `Effort`.

#### Effort

Per-stage effort detail for a TeamRole. The Lifecycle_Stage column distinguishes proposed, approved, charged, and certified effort numbers.

| Column | Type | Required | Notes |
|---|---|---|---|
| Effort_ID | ID | required | PK |
| TeamRole_ID | ID | required | → TeamRole (the assignment). Proposed-stage Effort references the proposal-stage row; Approved and later stages reference the award-stage row |
| Lifecycle_Stage | Status | required | Constrained: Proposed / Approved / Charged / Certified |
| Previous_Effort_ID | ID | optional | → Effort. The chain pointer. Later-stage rows point at the nearest existing earlier-stage row (Proposed → Approved → Charged → Certified). Same-stage recertification (a Certified row corrected by a later Certified row) also chains via this column to the predecessor it supersedes; the *No chain branching* rule (Universal patterns) keeps the chain linear |
| Period_Start_Date | Date | required | |
| Period_End_Date | Date | required | |
| Effort_Percent | Percent | required | Authoritative for this Lifecycle_Stage |
| Person_Months | Quantity | derived | Person-months of effort in the period: `Effort_Percent` / 100 times the months in the `Calendar_Type` (12 Calendar, 9 Academic, 3 Summer). Stored because sponsors report effort in person-months |
| Calendar_Type | Status | required | Constrained: Calendar / Academic / Summer |
| Charged_Amount | Money | conditional | Required when Lifecycle_Stage = 'Charged' |
| Over_Cap_Amount | Money | conditional | Required when Lifecycle_Stage = 'Charged' (zero when not over cap) |
| Certification_Method | Status | conditional | Constrained when present: PAR / Activity_Report / Timesheet / Other. Required when Lifecycle_Stage = 'Certified' |
| Certifier_Personnel_ID | ID | conditional | → Personnel. Required when Lifecycle_Stage = 'Certified' |
| Certification_Date | Date | conditional | Required when Lifecycle_Stage = 'Certified' |
| Certification_Statement_Text | LongText | conditional | The legal attestation text the certifier accepted. Required when Lifecycle_Stage = 'Certified'. Recorded verbatim because the legal force of effort certification depends on what the certifier saw and accepted |
| Certification_Statement_Version | ShortCode | optional | The institution's version of the statement template the text came from, so certifications under older wording can be found without comparing texts |
| Certification_Signature_Reference | URL | optional | Reference to a stored signature artifact (signed PDF, e-signature service record, IDP claim). Optional but expected when audit traceability of the signature event matters |

---

### Finance

#### Budget

Detailed line items for a budget at a specific lifecycle stage. Each Budget row carries a `Proposal_ID` at every stage (the stable chain identity) and a post-award `Award_ID` or `Subaward_ID` at Approved and later stages (per-Award disambiguation when one Proposal yields multiple Awards).

| Column | Type | Required | Notes |
|---|---|---|---|
| Budget_ID | ID | required | PK |
| Lifecycle_Stage | Status | required | Constrained: Proposed / Approved / Current / Actual |
| Budget_Mode | Status | required | Constrained: Itemized / Modular |
| Previous_Budget_ID | ID | optional | → Budget. Later-stage rows point back to earlier-stage rows (revisions chain) |
| Proposal_ID | ID | required | → Proposal. The originating Proposal; stable across all Lifecycle_Stages. The `Previous_Budget_ID` chain spans the Proposed → Approved → Current → Actual progression without changing anchor |
| Award_ID | ID | conditional | → Award. Exactly one of Award_ID or Subaward_ID is non-null when Lifecycle_Stage is Approved, Current, or Actual |
| Subaward_ID | ID | conditional | → Subaward. Exactly one of Award_ID or Subaward_ID is non-null when Lifecycle_Stage is Approved, Current, or Actual |
| Team_ID | ID | optional | → Team. The team this line belongs to, when the sponsor asks for the budget by team. Null for a budget of the whole proposal |
| Period_Start_Date | Date | required | |
| Period_End_Date | Date | required | |
| Version_Number | Count | required | Revision number within (`Proposal_ID`, post-award anchor, `Lifecycle_Stage`, `Period_Start_Date`). Starts at 1 in each stage and increments per revision |
| Module_Count | Count | conditional | Required when Budget_Mode = 'Modular' |
| Module_Size_Amount | Money | conditional | Required when Budget_Mode = 'Modular' (typically $25,000 for NIH modular) |
| Budget_Category_ID | ID | conditional | → BudgetCategory. Required when Budget_Mode = 'Itemized'; one Budget row per line item |
| Amount | Money | conditional | The line-item amount. Required when Budget_Mode = 'Itemized' |
| IndirectRate_ID | ID | optional | → IndirectRate. The F&A (indirect-cost) rate that applies to this Budget period. Set at the Budget granularity because multi-year Awards may use different rates per period (a renegotiated rate mid-Award, an off-campus rate for a specific period, etc.). Null when no F&A rate applies (Modular budgets that bundle F&A into modules, sub-budgets where indirect is waived, or proposal-stage rows where the rate is undecided) |

#### Fund

Fund codes from the institutional accounting system.

| Column | Type | Required | Notes |
|---|---|---|---|
| Fund_ID | ID | required | PK |
| Fund_Code | ShortCode | required | Unique within the institution |
| Fund_Name | MediumName | required | |
| Organization_ID | ID | required | → Organization (owning unit) |
| Fund_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'FundType'`. Recommended values: Restricted / Unrestricted / Endowment / Sponsored_Program |

#### Account

Chart-of-accounts entry for general ledger coding.

| Column | Type | Required | Notes |
|---|---|---|---|
| Account_ID | ID | required | PK |
| Account_Code | ShortCode | required | Unique within the institution |
| Account_Name | MediumName | required | |
| Parent_Account_Code | ShortCode | optional | → Account.Account_Code (self-referencing) |
| Account_Type | Status | required | Constrained: Asset / Liability / Equity / Revenue / Expense |

#### FinanceCode

The institutional accounting string that connects an Award to fund and account codes.

| Column | Type | Required | Notes |
|---|---|---|---|
| FinanceCode_ID | ID | required | PK |
| Award_ID | ID | required | → Award |
| Fund_ID | ID | required | → Fund |
| Account_ID | ID | required | → Account |
| Purpose_Value_ID | ID | required | → AllowedValues with `Value_Group = 'FinanceCodePurpose'`. Recommended values: Direct_Costs / Cost_Share / Indirect_Costs / Subcontract |
| Finance_Code_String | ShortName | required | The full FOAP (or equivalent) string as represented in the institutional accounting system |

#### Transaction

An individual financial entry charged to an Award or Subaward.

| Column | Type | Required | Notes |
|---|---|---|---|
| Transaction_ID | ID | required | PK |
| Award_ID | ID | optional | → Award. Exactly one of Award_ID or Subaward_ID is non-null |
| Subaward_ID | ID | optional | → Subaward. Exactly one of Award_ID or Subaward_ID is non-null |
| Budget_ID | ID | optional | → Budget (the budget period the transaction lands in) |
| Fund_ID | ID | optional | → Fund |
| Account_ID | ID | optional | → Account |
| FinanceCode_ID | ID | optional | → FinanceCode |
| CostShare_ID | ID | conditional | → CostShare. Required when `Transaction_Type` resolves to `Cost_Share`. Identifies which cost-share commitment this transaction satisfies. Null for all other Transaction_Type values |
| Transaction_Date | Date | required | |
| Transaction_Amount | Money | required | Sign convention: positive for charges/encumbrances, negative for reversals/transfers-out |
| Transaction_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'TransactionType'`. Recommended values: Expense / Revenue / Encumbrance / Transfer / Adjustment / Reversal / Cost_Share / Project_Income / Cost_Transfer_In / Cost_Transfer_Out |
| Income_Treatment | Status | conditional | Constrained when present: Offset / Additive / Cost_Sharing. Required when Transaction_Type resolves to project income |
| Activity_Description | LongText | optional | |

#### RateAgreement

The negotiated F&A (indirect cost) rate agreement (NICRA) between an institution and its cognizant federal agency. Each agreement covers a span of time and contains one or more IndirectRate rows (the rate line items). The agreement is the negotiated artifact; the rate is the line.

| Column | Type | Required | Notes |
|---|---|---|---|
| RateAgreement_ID | ID | required | PK |
| Institution_Organization_ID | ID | required | → Organization (the institution the agreement covers) |
| Cognizant_Agency_Organization_ID | ID | required | → Organization (the federal agency that negotiated the agreement, typically DHHS or ONR). Referenced Organization has Capability = 'Sponsor' |
| Agreement_Number | ShortCode | required | The agreement reference number |
| Agreement_Date | Date | required | Date the agreement was executed |
| Effective_Start_Date | Date | required | First date the agreement's rates apply |
| Effective_End_Date | Date | optional | Last date the agreement's rates apply; null for open-ended agreements |
| Agreement_Status | Status | required | Constrained: Active / Expired / Superseded / Provisional |

#### IndirectRate

A single negotiated rate within a RateAgreement (one agreement typically contains several rates: on-campus, off-campus, MTDC, etc.).

| Column | Type | Required | Notes |
|---|---|---|---|
| IndirectRate_ID | ID | required | PK |
| RateAgreement_ID | ID | required | → RateAgreement (the parent agreement) |
| Rate_Type | Status | required | Constrained: On_Campus / Off_Campus / MTDC / TDC / Clinical_Trial / Fringe_Benefits / Facilities / Administrative |
| Base_Type | Status | required | Constrained: MTDC / TDC / Salaries_and_Wages / Direct_Salaries |
| Rate_Percent | Percent | required | |
| Effective_Start_Date | Date | required | When this rate becomes effective (may be a sub-period of the agreement) |
| Effective_End_Date | Date | optional | Null for open-ended current rates |

#### Equipment

A sponsor-purchased or institution-acquired capital asset associated with an Award or Subaward. Tracked through acquisition, in-use, and disposition (sponsor closeout requires title disposition and asset transfer records).

| Column | Type | Required | Notes |
|---|---|---|---|
| Equipment_ID | ID | required | PK |
| Asset_Tag | ShortCode | required | Institution-issued asset tag. Unique within the institution |
| Equipment_Name | MediumName | required | |
| Award_ID | ID | optional | → Award. Exactly one of Award_ID or Subaward_ID is non-null |
| Subaward_ID | ID | optional | → Subaward. Exactly one of Award_ID or Subaward_ID is non-null |
| Acquisition_Date | Date | required | |
| Acquisition_Amount | Money | required | |
| Title_Vesting | Status | required | Constrained: Institution / Sponsor / Vendor / Shared / To_Be_Determined |
| Location_Organization_ID | ID | optional | → Organization (the unit physically housing the equipment) |
| Custodian_Personnel_ID | ID | optional | → Personnel (the responsible custodian) |
| Description | LongText | optional | |
| Equipment_Status | Status | required | Constrained: In_Use / In_Storage / Surplused / Transferred / Disposed / Lost |
| Disposition_Date | Date | conditional | Required when Equipment_Status is Surplused, Transferred, Disposed, or Lost |

#### Payment

Payment records covering scheduled, invoiced, received, and reconciled stages. Each Payment row attaches to an Award or a Subaward.

| Column | Type | Required | Notes |
|---|---|---|---|
| Payment_ID | ID | required | PK |
| Lifecycle_Stage | Status | required | Constrained: Scheduled / Invoiced / Paid / Reconciled |
| Payment_Direction | Status | required | Incoming or Outgoing, relative to the institution. An Outgoing payment on an Award is a refund to the sponsor; an Incoming payment on a Subaward is a refund from the subrecipient |
| Previous_Payment_ID | ID | optional | → Payment. Later-stage rows point at the earlier-stage row they descend from |
| Award_ID | ID | optional | → Award. Exactly one of Award_ID or Subaward_ID is non-null |
| Subaward_ID | ID | optional | → Subaward. Exactly one of Award_ID or Subaward_ID is non-null |
| Budget_ID | ID | optional | → Budget. Optional period reference |
| Scheduled_Date | Date | conditional | Required when Lifecycle_Stage = 'Scheduled' |
| Scheduled_Amount | Money | conditional | Required when Lifecycle_Stage = 'Scheduled' |
| Invoice_Number | ShortCode | conditional | Required when Lifecycle_Stage = 'Invoiced' or later; unique within the parent agreement |
| Submission_Date | Date | conditional | Required when Lifecycle_Stage = 'Invoiced' |
| Actual_Date | Date | conditional | Required when Lifecycle_Stage = 'Paid' or later |
| Actual_Amount | Money | conditional | Required when Lifecycle_Stage = 'Paid' or later |
| Payment_Status | Status | required | See Status taxonomy |

#### CostShare

Cost-sharing commitments across the lifecycle (proposed → committed → met / waived). Each CostShare row carries `Proposal_ID` at every stage (the stable chain identity) and a post-award `Award_ID` or `Subaward_ID` at Committed and later stages.

| Column | Type | Required | Notes |
|---|---|---|---|
| CostShare_ID | ID | required | PK |
| Lifecycle_Stage | Status | required | Constrained: Proposed / Committed / Met / Waived |
| Previous_CostShare_ID | ID | optional | → CostShare. Later-stage rows point back to earlier ones |
| Proposal_ID | ID | required | → Proposal. The originating Proposal; stable across all Lifecycle_Stages. The `Previous_CostShare_ID` chain spans the Proposed → Committed → Met/Waived progression without changing anchor |
| Award_ID | ID | conditional | → Award. Exactly one of Award_ID or Subaward_ID is non-null when Lifecycle_Stage is Committed, Met, or Waived |
| Subaward_ID | ID | conditional | → Subaward. Exactly one of Award_ID or Subaward_ID is non-null when Lifecycle_Stage is Committed, Met, or Waived |
| Commitment_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'CostShareCommitmentType'`. Recommended values: Cash / In_Kind / Third_Party / Waived_IDC / Effort_Only |
| Amount_Committed | Money | required | |
| Amount_Actual | Money | conditional | Required when Lifecycle_Stage = 'Met' |
| Waiver_Reason | Status | conditional | Constrained: Effort_Not_Materialized / Sponsor_Approved_Removal / Sponsor_Removed_Requirement / Recategorized_To_Other_Funding / Other. Required when `Lifecycle_Stage = 'Waived'`; null otherwise. Distinguishes commitments waived because the work never happened vs commitments waived by sponsor or institutional decision |

---

### Compliance

#### ComplianceRequirement

A regulatory approval required for research: IRB, IACUC, IBC, radiation safety, export control, etc. ComplianceRequirement is a standalone entity with its own lifecycle (submission, approval, expiration, renewal), independent of any particular Award that may use it. The Awards a requirement covers are recorded in the `ComplianceCoverage` junction; the same requirement may cover multiple Awards (one PI's IRB protocol supporting three related grants). Personnel on the requirement (the responsible PI, study coordinators, lab staff, TCP-cleared personnel) are recorded as ProtocolRole rows.

The table is intentionally generic across regulatory regimes. AllowedValues-backed Review_Pathway and Classification_Level carry regime-specific vocabularies (per-Requirement_Type values listed in the column notes below).

| Column | Type | Required | Notes |
|---|---|---|---|
| ComplianceRequirement_ID | ID | required | PK |
| Previous_ComplianceRequirement_ID | ID | optional | → ComplianceRequirement (self-referencing). A renewal or amendment references the predecessor; null for an initial requirement |
| Requirement_Type | Status | required | Constrained: IRB / IACUC / IBC / COI / Radiation / Export_Control / Other. Determines which Reviewing Authority pattern applies (committee vs Empowered Official vs other) |
| Compliance_Number | ShortCode | optional | The authority-issued identifier (IRB protocol number, IACUC protocol number, Export Control determination number, radiation registration number, etc.). Unique within (`Issuing_Authority_Organization_ID`, `Requirement_Type`) when not null. Scope of uniqueness is the issuing authority, not the institution: two different IRBs at the same institution might issue the same protocol number |
| Issuing_Authority_Organization_ID | ID | optional | → Organization. The body that issues the Compliance_Number. May be the same as `Reviewing_Authority_Organization_ID` (the IRB issues its own protocol numbers) or different (DOE issues a radiation materials license while the internal Radiation Safety Committee reviews specific uses) |
| Reviewing_Authority_Organization_ID | ID | conditional | → Organization. The body that reviews and approves this requirement. Required when `Requirement_Type` is `IRB`, `IACUC`, or `IBC` (these are board-reviewed by definition). Optional for `Export_Control`, `Radiation`, `COI`, or `Other` where a self-certification or no formal reviewing body applies. Referenced Organization carries an OrganizationCapability appropriate to the Requirement_Type (Committee for IRB/IACUC/IBC; Program_Office or similar for export control and radiation safety) |
| Review_Pathway_Value_ID | ID | optional | → AllowedValues with `Value_Group = 'ComplianceReviewPathway'`. The pathway/category that classifies how the requirement was determined or processed. Recommended values vary by Requirement_Type. For IRB: Exempt / Expedited / Full_Board / Not_Human_Subjects / Administrative. For Export Control: Fundamental_Research_Exclusion / Determination_Only / TCP_Required / License_Required. For COI: Annual / Event_Based. For IBC: Exempt / BL1 / BL2 / BL3 / BL4 (containment level functions as the pathway). Each Requirement_Type's reviewer brings its own vocabulary |
| Submitted_Date | Date | optional | |
| Approved_Date | Date | conditional | Required when Requirement_Status = 'Approved' |
| Expiration_Date | Date | optional | The date the approval expires. Null when the requirement is non-expiring (e.g., an Export Control Fundamental_Research determination remains valid until the underlying facts change). Null Expiration_Date with `Is_Active = true` means "in force indefinitely" |
| Requirement_Status | Status | required | See Status taxonomy |
| Compliance_Classification_Level_Value_ID | ID | optional | → AllowedValues with `Value_Group = 'ComplianceClassificationLevel'`. Recommended values vary by Requirement_Type. For IRB (Common Rule): Minimal / More_Than_Minimal / High. For Export Control: Fundamental_Research / EAR_Controlled / ITAR_Controlled / OFAC_Restricted. For IBC: BL1 / BL2 / BL3 / BL4 (overloads with Review_Pathway when containment is the principal classifier). For Radiation: Sealed_Source / Unsealed_Source / Open_Beam_Device. Distinct from the Low/Medium/High Risk_Level used on funding entities |

#### ComplianceCoverage

The M:N relationship between a ComplianceRequirement and the Awards (or Subawards) it covers. A single requirement may cover multiple Awards (one IRB protocol supporting three related grants from different sponsors, one export-control determination spanning a center's awards). A single Award may require multiple requirements (an R01 needing both IRB and IACUC, plus an Export_Control determination for a foreign collaborator). Each Award carries its own compliance documentation; an Award is "IRB-covered" by virtue of having one or more ComplianceCoverage rows linking it to an active IRB ComplianceRequirement.

| Column | Type | Required | Notes |
|---|---|---|---|
| ComplianceCoverage_ID | ID | required | PK |
| ComplianceRequirement_ID | ID | required | → ComplianceRequirement |
| Award_ID | ID | optional | → Award. Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Subaward_ID | ID | optional | → Subaward. Exactly one of `Award_ID` or `Subaward_ID` is non-null |
| Coverage_Start_Date | Date | optional | When the protocol began covering this Award (or Subaward) |
| Coverage_End_Date | Date | optional | When the protocol stopped covering this Award (or Subaward); null while still in effect |

A given (ComplianceRequirement_ID, Award_ID) pair (or (ComplianceRequirement_ID, Subaward_ID) pair) appears at most once with a null Coverage_End_Date.

#### ProtocolRole

Personnel listed on a specific ComplianceRequirement (the PI on the protocol, IRB study staff, IACUC personnel, IBC investigators, cleared personnel under a Technology Control Plan). Scoped primarily to the requirement; optional Award / Subaward scoping narrows a row's responsibility to a specific covered agreement when the protocol covers more than one. Parallels TeamRole (people on an Award) and OrganizationRole (people at an Organization).

| Column | Type | Required | Notes |
|---|---|---|---|
| ProtocolRole_ID | ID | required | PK |
| ComplianceRequirement_ID | ID | required | → ComplianceRequirement |
| Personnel_ID | ID | required | → Personnel |
| Award_ID | ID | optional | → Award. Scopes this person's protocol responsibility to a specific Award when the requirement covers multiple Awards (multi-PI multi-Award case: "Smith is the responsible PI on the protocol for Awards 1 and 2; Jones is responsible for Award 3"). Null means the person's responsibility spans **every** Award the requirement currently covers via ComplianceCoverage. Mixing modes is allowed: a blanket null-Award row for a person whose responsibility spans the whole protocol can coexist with another person's per-Award scoped rows. A consumer asking "who is responsible on Award X" returns the union of (rows scoped to X) and (blanket rows scoped to no specific Award) |
| Subaward_ID | ID | optional | → Subaward. Same as Award_ID but for Subaward scoping. At most one of `Award_ID` or `Subaward_ID` is non-null |
| Role_Value_ID | ID | required | → AllowedValues with `Value_Group = 'ProtocolRole'`. Recommended values: Primary_Investigator / Co_Investigator / Study_Coordinator / Research_Staff / Consenting_Personnel / Lab_Manager / Veterinary_Staff / Biosafety_Officer / Radiation_Worker / TCP_Cleared_Personnel / Other. `Primary_Investigator` is the responsible person on the requirement (study PI for IRB, principal investigator for IACUC, responsible PI for Export Control determinations); multi-PI protocols carry multiple `Primary_Investigator` rows |
| Training_Completion_Date | Date | optional | The date required compliance training (CITI, etc.) was completed |
| Start_Date | Date | required | |
| End_Date | Date | optional | |

#### ConflictOfInterest

Personal disclosures covering conflicts of interest and conflicts of commitment. The Relationship_Type discriminates the disclosure category. Foreign-engagement disclosures and the broader research-security workflow (NSPM-33 reporting, foreign-component flags, foreign-affiliation / talent-program / funding details) are out of scope; see *Local extensions*.

| Column | Type | Required | Notes |
|---|---|---|---|
| ConflictOfInterest_ID | ID | required | PK |
| Personnel_ID | ID | required | → Personnel |
| Award_ID | ID | optional | → Award. Required for project-specific disclosures; null for annual general disclosures |
| Relationship_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'COIRelationshipType'`. Recommended values: Financial / Consulting / Employment / Equity / Royalty / Board_Membership |
| Entity_Name | MediumName | conditional | The entity the personnel has the relationship with, as free text. Required when Entity_Organization_ID is null; optional when an Organization FK is set (the Organization.Organization_Name is the canonical source) |
| Entity_Organization_ID | ID | optional | → Organization. Set when the entity is tracked as an Organization in the model; null when it is an outside party not otherwise tracked |
| OtherSupport_ID | ID | optional | → OtherSupport. Set when this COI disclosure describes the same engagement that is also recorded as Other Support in a sponsor disclosure. Null when the two are not the same engagement (a Royalty stream from a past patent, a Board_Membership without active support, etc.) |
| Financial_Interest_Amount | Money | optional | |
| Disclosure_Date | Date | required | |
| Disclosure_Period_Start_Date | Date | optional | The period the disclosure covers (annual disclosures span the prior year) |
| Disclosure_Period_End_Date | Date | optional | |
| Review_Outcome | Status | required | Constrained: Under_Review / No_Conflict / Manageable_Conflict / Unmanageable_Conflict / Management_Plan_Required / Cleared |
| Management_Plan_Description | LongText | conditional | Required when Review_Outcome is Manageable_Conflict or Management_Plan_Required |

#### OtherSupport

A Personnel record's research support in an other-support disclosure (current, pending, in-kind) that isn't already recorded as a Proposal or Award. A complete disclosure combines these rows with the person's own proposals and awards. The row captures the *fact* of the support: who has it, where, what, when, how much. The same OtherSupport row is disclosed across many Proposals and Awards over time; each disclosure event is recorded in `OtherSupportDisclosure`. Required by NIH and other sponsors for Other Support pages and for research-security reporting.

| Column | Type | Required | Notes |
|---|---|---|---|
| OtherSupport_ID | ID | required | PK |
| Personnel_ID | ID | required | → Personnel |
| External_Sponsor_Name | MediumName | conditional | The funding source for the disclosed support, as free text. Required when External_Sponsor_Organization_ID is null; optional when an Organization FK is set (the Organization.Organization_Name is the canonical source) |
| External_Sponsor_Organization_ID | ID | optional | → Organization. Set when the external sponsor is tracked as an Organization in the model |
| External_Project_Title | MediumName | required | The title of the externally-funded project as known at the external sponsor (the *other* institution's vocabulary) |
| Support_Type | Status | required | Constrained: Current / Pending / In_Kind |
| Annual_Effort_Months_Calendar | Quantity | optional | Months per year of committed effort, expressed on the calendar (12-month) basis |
| Total_Award_Amount | Money | optional | The total funded amount of the disclosed support |
| Effective_Start_Date | Date | required | |
| Effective_End_Date | Date | optional | Null when the support is open-ended |

#### OtherSupportDisclosure

A single disclosure event of an OtherSupport row. The same outside appointment is typically disclosed many times across a researcher's career: at each proposal submission, at each annual report, at each JIT request, at each research-security reaffirmation. Each disclosure is its own row.

| Column | Type | Required | Notes |
|---|---|---|---|
| OtherSupportDisclosure_ID | ID | required | PK |
| OtherSupport_ID | ID | required | → OtherSupport |
| Disclosure_Date | Date | required | When this specific disclosure event occurred |
| Disclosure_Type | Status | required | Constrained: Initial / Annual / JIT / Progress_Report / Research_Security_Reaffirmation / Other |
| Triggering_Proposal_ID | ID | optional | → Proposal. The proposal whose submission triggered this disclosure event (null when the disclosure is not proposal-triggered) |
| Triggering_Award_ID | ID | optional | → Award. The award whose reporting cycle triggered this disclosure event (null when the disclosure is not award-triggered) |
| Disclosed_To_Sponsor_Organization_ID | ID | optional | → Organization. The sponsor that received this disclosure |
| Notes | LongText | optional | |

---

#### PolicyException

An institutionally granted exception to a sponsor or institutional policy rule: a PI-eligibility waiver, a COI management exception, a cost-share waiver, an indirect-rate exception. Scoped to a person, to one Proposal, Award, or Subaward, or to a person within one of those; a person with all three scope FKs null means a blanket exception for that person (e.g., a reduced effort minimum for a sabbatical year). At least one of the four is set. An exception about people has one row per person, even when several personnel on one proposal need the same waiver.

| Column | Type | Required | Notes |
|---|---|---|---|
| PolicyException_ID | ID | required | PK |
| Personnel_ID | ID | optional | → Personnel. The person to whom the exception is granted; null when the exception belongs to a Proposal, Award, or Subaward rather than a person |
| Policy_Rule_Code | ShortCode | required | Identifies the rule being excepted. Recommended values: PI_Eligibility_Appointment_Type / PI_Eligibility_Degree / PI_Eligibility_Years_Since_Degree / Co_PI_Eligibility / COI_Disqualifying_Engagement / COI_Management_Plan_Required / Cost_Share_Minimum / Indirect_Rate_Minimum / Foreign_Collaboration_Restriction / Sponsor_Specific_Other |
| Requested_Action | LongText | required | What the exception enables |
| Justification | LongText | required | Why the exception is requested |
| Proposal_ID | ID | optional | → Proposal. At most one of Proposal_ID / Award_ID / Subaward_ID is non-null |
| Award_ID | ID | optional | → Award |
| Subaward_ID | ID | optional | → Subaward |
| Requested_Date | Date | required | |
| Requested_By_Personnel_ID | ID | required | → Personnel. Who submitted the request |
| Exception_Status | Status | required | Constrained: Pending / Approved / Denied / Withdrawn / Expired |
| Decided_By_Personnel_ID | ID | conditional | → Personnel. Required when Exception_Status reaches a terminal value |
| Decision_Date | Date | conditional | Required when Exception_Status reaches a terminal value |
| Decision_Notes | LongText | optional | Decision authority's rationale |
| Effective_Start_Date | Date | optional | Often equals Decision_Date |
| Effective_End_Date | Date | optional | Null means indefinite or until policy changes |

A policy exception is a substantive regulatory event, not a work item: `Action`'s assigned / completed lifecycle does not map to requested / approved / denied / withdrawn / expired. Exception grants are also independent of proposal-routing approvals; an exception may be granted before any proposal exists. Multi-step exception review, where wanted, attaches `Approval` rows; supporting letters attach as Documents.

### Implementation tables

Not a domain: these tables support the model's mechanics (controlled vocabularies and shared reference codes) rather than a research-administration organizational concept.

#### AllowedValues

Institution-specific controlled vocabularies. The `Value_Group` column names a family; tables that reference institution-defined enums point at rows in this table via `*_Value_ID` foreign keys with an implicit filter on the appropriate `Value_Group`.

| Column | Type | Required | Notes |
|---|---|---|---|
| AllowedValue_ID | ID | required | PK |
| Value_Group | ShortCode | required | The lookup family name. Canonical groups listed below. Institutions may add new groups; cross-institution interop depends on using shared `Value_Group` names |
| Value_Code | ShortCode | required | Unique within Value_Group. Stable code used in queries |
| Value_Label | MediumName | required | Human-readable label |
| Value_Description | LongText | optional | |
| Parent_AllowedValue_ID | ID | optional | → AllowedValues. Self-referencing. Set when the vocabulary is two-level: this row is a member of the value set that its parent row defines. CommunicationResponseValue rows carry the CommunicationResponseType row they answer as parent |
| Canonical_Value_Code | ShortCode | optional | The canonical code (across institutions) that this local code maps to. Null when the local code has no canonical equivalent. Used by cross-institution queries to normalize values |

**Canonical Value_Group names:** ContactType, OrganizationCapability, TeamRole, OrganizationRole, ProtocolRole, FundType, TransactionType, ModificationEventType, ActionType, DocumentType, FinanceCodePurpose, COIRelationshipType, CostShareCommitmentType, RestrictionType, DeadlineType, ProposalType, FundingMechanism, ComplianceReviewPathway, ComplianceClassificationLevel, CommunicationResponseType, CommunicationResponseValue, SubmissionChannel, TeamType, ReviewTopic.

#### BudgetCategory

Standardized budget line item categories (SF-424 R&R standard).

| Column | Type | Required | Notes |
|---|---|---|---|
| BudgetCategory_ID | ID | required | PK |
| Category_Code | ShortCode | required | Unique. Examples: SR_PERSONNEL, OTH_PERSONNEL, EQUIPMENT, TRAVEL, PARTICIPANT_SUPPORT, OTHER_DIRECT |
| Category_Name | MediumName | required | |
| Category_Order | Count | required | Display order |
| Is_Direct_Cost | Boolean | required | True for direct-cost categories; false for indirect-cost categories |
| HERD_Cost_Type | Status | optional | The HERD survey's type of cost for this category. Constrained when present: Salaries_Wages_Fringe / Noncapitalized_Software / Capitalized_Software / Capitalized_Equipment / Pass_Through / Other_Direct / Indirect |

---

### Records

Seven of the Records tables share the polymorphic columns `Related_Entity_Type` and `Related_Entity_ID`; CommunicationResponse attaches to Communication by direct foreign key. Enforcement rules are described in *Polymorphic attachment enforcement* above. Each table's allowed `Related_Entity_Type` values are listed in its Notes column.

**Deadline vs Action.** Both Deadline and Action carry a due date, a responsible person, and a status. They differ in what they primarily describe:

- **Deadline** is a calendar entry: a date by which an obligation comes due. The Deadline tells you *when*. Use it for miscellaneous future-dated obligations that do not need worklist tracking (annual COI disclosure due, IRB renewal due, F&A rate expiration).
- **Action** is a worklist item: a discrete piece of work that needs to be done. The Action tells you *what* and *who*. Use it for things you assign and track to completion (checklist items, service requests, modification approvals).
- Many real workflows have both: a sponsor report has a structured **Deliverable** row with its **Report** details, an associated Deadline (the calendar entry), and an Action (the worklist item to draft and submit it). The three are independent attachments on the same parent.

#### Document

Files associated with any entity.

| Column | Type | Required | Notes |
|---|---|---|---|
| Document_ID | ID | required | PK |
| Related_Entity_Type | Status | required | Constrained: Award / Subaward / Proposal / SubmissionAttempt / Approval / PreAwardAuthorization / Personnel / PersonnelCredential / ComplianceRequirement / Modification / Action / Restriction / Budget / Negotiation / Terms / Deliverable / Closeout / Equipment |
| Related_Entity_ID | ID | required | The PK value in the table named by Related_Entity_Type |
| Document_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'DocumentType'`. Recommended values: NOA / MOU / MOA / Biosketch / DMP / Budget_Justification / Other_Support / Public_Access_Plan / LOI / Sponsor_Agreement / Subaward_Agreement / Modification_Notice / Approved_Items_Schedule / Closeout_Document / Compliance_Approval_Letter / Restriction_Authority_Document / Training_Certificate |
| File_Name | MediumName | required | |
| File_Path | URL | required | Path or URI to the file in object storage / content management |
| File_Hash | Hash | required | SHA-256 of the file content |
| File_Size_Bytes | LargeCount | required | |
| Version_Number | Count | required | 1 for the first version of a logical document. Each later version, chained to its predecessor through `Previous_Document_ID`, carries the predecessor's `Version_Number` + 1 |
| Previous_Document_ID | ID | optional | → Document (self-referencing). When a new version of the same logical document is uploaded, the new row chains via this column to the predecessor; `Version_Number` increments. The chain is per-logical-document; the "no chain branching" rule (Universal patterns) keeps it linear. The latest version is the row at the end of the active chain (no active child). Used for document revisions where file_hash and content change but the logical document persists |
| Uploaded_By_Personnel_ID | ID | required | → Personnel |
| Uploaded_Timestamp | Timestamp | required | |

#### Communication

Inbound or outbound correspondence between the institution and an external party (sponsor program officer, subrecipient, committee, regulator). Distinct from Document (which is a file). A Communication may have one or more Document rows attached when the correspondence includes file attachments.

| Column | Type | Required | Notes |
|---|---|---|---|
| Communication_ID | ID | required | PK |
| Related_Entity_Type | Status | required | Constrained: Award / Subaward / Proposal / SubmissionAttempt / RFA / Modification / Negotiation / Terms / ComplianceRequirement / Personnel / Closeout / Deliverable |
| Related_Entity_ID | ID | required | |
| Communication_Type | Status | required | Constrained: Email / Phone_Call / Meeting / Letter / Portal_Message / Other |
| Direction | Status | required | Constrained: Inbound / Outbound |
| Communication_Date | Timestamp | required | The moment the communication occurred (or the email's sent-at timestamp) |
| Subject | MediumName | optional | The subject line for emails, the topic for meetings |
| Body_Text | LongText | optional | The full text of the correspondence; null when the body lives only in an attached Document |
| Internal_Personnel_ID | ID | optional | → Personnel. The institution-side participant (sender for outbound, recipient for inbound) |
| External_Personnel_ID | ID | optional | → Personnel. The external participant when tracked in Personnel. Use this whenever the external party already exists as a Personnel row; prefer this over `External_Party_Name` |
| External_Party_Name | MediumName | optional | Free-text name of the external party when no Personnel record exists. Use only when the external party is a one-off contact, a sponsor mailbox / correspondence team (e.g., "NIH Grants Management"), or someone the institution does not maintain as a Personnel row. When the external party is later promoted to a Personnel row, the institution may update prior Communication rows to set `External_Personnel_ID` and null `External_Party_Name` |
| External_Organization_ID | ID | optional | → Organization. The external party's organization |
| Sets_Status | Status | optional | Constrained: Pending / Changes_Requested / Intent_to_Award / Awarded / Declined / Not_Reviewed / Withdrawn. The status this communication moved its record to. On a Proposal, the `Decision_Status` value, so the sponsor's own date for each decision is kept as `Communication_Date`. Null for correspondence that changed no status, and on every record type other than Proposal |

#### Approval

One step in an approval chain on a record: who was asked to decide what, in which block and round, and what they decided. Each step names what is decided (its step type), never only the office. Steps sharing an order number form a block and run in parallel; a block waits on the previous one. A return reruns the affected steps as new rows in the next round. A sign-off records the hash of the package it approved and is Voided when that package changes. Attaches to Proposal, Modification, Subaward, PreAwardAuthorization, Closeout, and Deliverable.

| Column | Type | Required | Notes |
|---|---|---|---|
| Approval_ID | ID | required | PK |
| Related_Entity_Type | Status | required | Constrained: Proposal / Modification / Subaward / PreAwardAuthorization / Closeout / Deliverable |
| Related_Entity_ID | ID | required | The row in the table named by Related_Entity_Type |
| Step_Type | Status | required | Constrained: Review / Personal_Certification / Final_Sign_off / Release_to_Submit / Discontinue. What is decided at this step. A fixed list, because each value carries its own rules; the variety between institutions is in who reviews and on what topic |
| Reviewing_Position_ID | ID | optional | → Position. For a Review that goes to a seat: the position whose holder decides, such as the dean of Engineering |
| Approval_Role_Value_ID | ID | optional | → AllowedValues with `Value_Group = 'OrganizationRole'`. For a Review that goes to a role: the role a person must hold at `Reviewing_Organization_ID` to act, such as Head or Sponsored_Programs_Administrator |
| Reviewing_Organization_ID | ID | optional | → Organization. For a Review that goes to a role: the part of the institution reviewing. A proposal with a team across organizations carries one Review per organization |
| Review_Topic_Value_ID | ID | optional | → AllowedValues with `Value_Group = 'ReviewTopic'`. Recommended values: Budget / Export_Control / Cost_Share / Indirect_Rate_Waiver / Conflict_Of_Interest / Human_Subjects / Animal_Use / Biosafety / Data_Management / Subrecipient / Other. What a Review looks at, when it looks at one topic: one step per topic that applies |
| Approval_Step_Order | Count | required | Position in the chain. Rows sharing an order number form a block and run in parallel |
| Approval_Round | Count | required | 1 for the first routing; a return reruns the affected steps as new rows in the next round |
| Assigned_Personnel_ID | ID | optional | → Personnel. The person expected to act; a queue label, not a gate. Anyone holding the step's position, or its role at the reviewing organization, may act, and an alternate may act on behalf of the position's holder |
| Assigned_At | Timestamp | optional | When the step was placed with `Assigned_Personnel_ID`, or most recently reassigned |
| Approver_Personnel_ID | ID | conditional | → Personnel. Who acted. Required when Approval_Status is Approved, Rejected, Bypassed, or Returned_for_Revision. For a Bypassed step, the person who bypassed it |
| On_Behalf_Of_Personnel_ID | ID | optional | → Personnel. The person whose decision this was, when someone else acted on the step: the position holder an alternate stood in for, or a team member whose certification staff recorded from a decision made outside the system. Null when the approver acted in their own name, as a delegate does |
| Delegate_Personnel_ID | ID | conditional | → Personnel. For Release_to_Submit: the person the signed package was released to. Required when that step is Approved |
| Approval_Status | Status | required | Constrained: Pending / Approved / Rejected / Bypassed / Returned_for_Revision / Voided. Bypassed is for Reviews only: skipped without the reviewer's decision by a person the institution authorizes to bypass reviews. Voided means no longer in effect though the decision stood: a sign-off whose package changed, a release that rode on it, or a release replaced by a later one |
| Signed_Package_Hash | Hash | conditional | SHA-256 of the package a Final_Sign_off approved. Required when that step is Approved; the step is Voided when the current package hash no longer matches |
| Action_At | Timestamp | conditional | When the step was acted on. Required when Approval_Status is not Pending |
| Certification_Statement_Text | LongText | conditional | The statement the person accepted, in full, as shown. Required when `Step_Type` is Personal_Certification and the step is Approved; optional on other steps that showed one, such as a Final_Sign_off |
| Certification_Statement_Version | ShortCode | optional | The institution's version of the statement template the text came from |
| Notes | LongText | optional | Conditions, or the reason for a return or rejection. Required for a Bypassed step and for a Discontinue |

**Step types.** A Review is part of the institution deciding whether to support the record. A Personal_Certification is a person on the record's team certifying statements about themselves and their own part in the work, whether or not they are key personnel; only that person can give it. A Final_Sign_off is the authorized organizational representative's approval of an assembled package. A Release_to_Submit hands the signed package to a named person to send. A Discontinue stops the record from going forward outside the normal chain, when the PI decides not to submit, the deadline passes, or the request is no longer needed.

**Acting for someone else.** A delegate acts in their own name. An alternate acts on behalf of the position's holder, and the step names both people. A Review the reviewer decided outside the system is Approved on their behalf, with evidence attached; a Bypassed Review went ahead without the reviewer's decision.

**When a step opened** is worked out, not stored: for the first block of a round, when the round was routed; for a later block, the latest `Action_At` in the blocks before it. Turnaround time runs from then to `Action_At`.

#### CommunicationResponse

A per-recipient structured response to a Communication. Several workflows collect structured responses to a notification within a deadline: designated-member-review polling, RPPR co-PI sign-off, COI annual disclosure reminders, Just-in-Time component collection, effort-certification reminders. The Communication carries the message; a Deadline attached to the Communication carries the response window; each recipient's response is one row here. This table attaches to Communication by direct foreign key, not polymorphically.

| Column | Type | Required | Notes |
|---|---|---|---|
| CommunicationResponse_ID | ID | required | PK |
| Communication_ID | ID | required | → Communication. The originating notification |
| Respondent_Personnel_ID | ID | required | → Personnel. One row per respondent per communication |
| Response_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'CommunicationResponseType'`. Recommended values: DMR_FCR / RPPR_Signoff / COI_Annual / IRB_Concurrence / JIT_Component / Effort_Certification |
| Response_Value_Value_ID | ID | conditional | → AllowedValues with `Value_Group = 'CommunicationResponseValue'`. The referenced row's `Parent_AllowedValue_ID` equals `Response_Type_Value_ID`: each response type defines its own value set as its child rows. Required when Response_Status = 'Responded' |
| Responded_At | Timestamp | conditional | Required when Response_Status = 'Responded' |
| Notes | LongText | optional | Free-text comment from the respondent |
| Response_Status | Status | required | Constrained: Pending / Responded / Declined_To_Respond / Timed_Out / Withdrawn |

The cycle: the sender creates a Communication attached to the parent entity the notification is about, attaches a Deadline to the Communication for the response window, and pre-creates one Pending row per intended recipient. Rows update to Responded as recipients act; remaining Pending rows transition to Timed_Out when the Deadline passes; a recipient removed mid-cycle transitions to Withdrawn. Workflow logic for the originating cycle reads the rows and acts.

#### Restriction

Operational constraints attached to an entity (CUI, CMMC, export control, publication holds, foreign-personnel limits).

| Column | Type | Required | Notes |
|---|---|---|---|
| Restriction_ID | ID | required | PK |
| Related_Entity_Type | Status | required | Constrained: Award / Subaward / Proposal / Personnel / Equipment |
| Related_Entity_ID | ID | required | |
| Restriction_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'RestrictionType'`. Recommended values: CUI / CMMC_Level_1 / CMMC_Level_2 / CMMC_Level_3 / EAR / ITAR / Publication_Hold / Foreign_Personnel_Limit / Site_Restriction |
| Restriction_Level | ShortCode | optional | Free-form qualifier (e.g., a specific ITAR category) |
| Effective_Start_Date | Date | required | |
| Effective_End_Date | Date | optional | Null for restrictions in effect indefinitely |
| Authority_Document_Reference | URL | optional | The regulation or contract clause this restriction comes from |
| Certified_By_Personnel_ID | ID | optional | → Personnel (the OSP or compliance officer who certified the restriction) |
| Restriction_Status | Status | required | See Status taxonomy |

**Active restriction query rule:** A restriction is considered currently active when Restriction_Status = 'Active' and Effective_Start_Date is on or before the query date and (Effective_End_Date is null or on or after the query date).

#### Deadline

Future-dated obligations attached to an entity.

| Column | Type | Required | Notes |
|---|---|---|---|
| Deadline_ID | ID | required | PK |
| Related_Entity_Type | Status | required | Constrained: Award / Subaward / Proposal / Approval / ComplianceRequirement / Modification / RFA / Closeout / Deliverable / Communication |
| Related_Entity_ID | ID | required | |
| Deadline_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'DeadlineType'` |
| Due_Date | Date | required | |
| Reminder_Lead_Days | Count | optional | Default 14; the number of days before Due_Date that a reminder fires |
| Responsible_Personnel_ID | ID | optional | → Personnel |
| Deadline_Status | Status | required | See Status taxonomy |
| Description | LongText | optional | |

#### Classification

Subject tags and research-area codes attached to entities.

| Column | Type | Required | Notes |
|---|---|---|---|
| Classification_ID | ID | required | PK |
| Related_Entity_Type | Status | required | Constrained: Proposal / Award / Subaward / ComplianceRequirement |
| Related_Entity_ID | ID | required | |
| Scheme | Status | required | Constrained: NSF_Science_Code / HERD_Field / NIH_MeSH / Institution_Research_Area / Free_Tag |
| Value_Code | ShortName | required | The code or term within the scheme (e.g., NSF science code 40101) |
| Value_Label | MediumName | optional | Human-readable label |
| Sort_Order | Count | optional | When the entity carries multiple classifications, the order to display them |
| Allocation_Percent | Percent | optional | The share of the entity in this classification, for prorating across fields. Values for one entity and scheme total 100 when present |

#### Action

Work items attached to entities: checklist items, service requests, modification approvals, compliance renewals, training requirements.

| Column | Type | Required | Notes |
|---|---|---|---|
| Action_ID | ID | required | PK |
| Related_Entity_Type | Status | required | Constrained: Award / Subaward / Proposal / Approval / PreAwardAuthorization / Personnel / ComplianceRequirement / Modification / Negotiation / Terms / Closeout / Deliverable / Equipment |
| Related_Entity_ID | ID | required | |
| Action_Type_Value_ID | ID | required | → AllowedValues with `Value_Group = 'ActionType'`. Recommended values: Checklist_Item / Service_Request / Modification_Approval / Compliance_Renewal / Training_Required / Training_Completion / Subrecipient_Risk_Review / Cost_Transfer_Approval / JIT_Request / Other |
| Title | MediumName | required | |
| Description | LongText | optional | |
| Assignee_Personnel_ID | ID | optional | → Personnel |
| Requestor_Personnel_ID | ID | optional | → Personnel |
| Due_Date | Date | optional | |
| Action_Status | Status | required | See Status taxonomy |
| Priority | Status | required | Constrained: Low / Medium / High / Critical |
| Completed_Date | Date | conditional | The date the action reached its terminal outcome. Required when Action_Status is 'Completed' or 'Unsuccessful' |
| Origin | Status | required | Constrained: Sponsor_Required / Internal / System_Generated / Manual |
| Outcome_Description | LongText | optional | Free-text outcome when the Action records a structured workflow with a result (subrecipient risk review outcome, modification approval rationale, training completion notes). Used together with `Linked_Document_ID` when the formal outcome lives in an attached document |
| Linked_Document_ID | ID | optional | → Document (e.g., the deliverable file, training certificate when Completed, the formal subrecipient risk review report) |

## Worked examples

### Encoding an approval chain on Approval

`Approval` is a configurable chain, not a fixed one. An institution whose routing is: central office finalizes (a budget Review and a compliance Review in parallel), then signatures (the PI's Personal_Certification, one Review per department, one per college, in parallel), then the sponsored programs office's Review, then Final_Sign_off by the AOR, encodes it as:

- Rows per Proposal created at routing time, with `Approval_Step_Order` 1 for the central block, 2 for the signature block, 3 for the sponsored programs office's Review, 4 for Final_Sign_off. Rows sharing an order run in parallel; a block waits on the previous one.
- `Step_Type` names what is decided. A Review names who decides it, either a Position (`Reviewing_Position_ID`, such as the dean of Engineering) or a role at an organization (`Approval_Role_Value_ID` Head with `Reviewing_Organization_ID` the department). `Review_Topic_Value_ID` names the topic of the central Reviews, such as Budget or Cost_Share.
- Auto-assignment is application logic: the application resolves each position or role to a person through OrganizationRole and sets `Assigned_Personnel_ID` and `Assigned_At`. Whoever holds the position or role may act, an alternate may act on behalf of its holder, and `Approver_Personnel_ID` records who did.
- A return reruns the affected steps as new rows in `Approval_Round` 2; nothing is overwritten.
- If the AOR returns only the package, such as for a wrong attachment, the Final_Sign_off is Returned_for_Revision, internal approval stays Approved, and round 2 holds only a new Final_Sign_off. If the proposal itself must change, the AOR's return is recorded on a Review in the sign-off's block, the Final_Sign_off is marked Returned_for_Revision too, internal approval becomes Returned, and the earlier steps are rerun.
- If the person a package was released to is away, the AOR records a new Release_to_Submit to someone else, and the earlier release becomes Voided.
- If the PI decides not to submit, or the deadline passes first, a Discontinue row is recorded as Rejected with the reason in `Notes`, whatever block the chain is in.
- Final_Sign_off records `Signed_Package_Hash`. If the package changes afterward, that row and any Release_to_Submit that followed it become Voided, and a new sign-off is needed. Transmitting the package is a SubmissionAttempt. Approval to pursue the opportunity and sign-off to submit are separate gates: a voided sign-off returns `Submission_Status` to Unsubmitted and leaves `Internal_Approval_Status` at Approved.
- "This step is always third" is data, not schema: the chain is a row template the application applies. Which block comes first is institutional configuration; the standard does not prescribe it.

### Correspondence with follow-up: Communication + Action

An inbound sponsor letter requires a response by a date and ultimately drives a Modification:

1. The letter is a `Communication` row attached to the Award (`Direction` inbound, `External_Personnel_ID` = the program officer) with the letter itself as an attached Document.
2. The follow-up obligation is an `Action` row attached to the same Award: assignee, `Due_Date`, `Action_Status`. The Action's `Description` names the Communication it answers.
3. When the response drives a Modification, the resulting `Modification` row carries the substantive change; the Action's `Outcome_Description` records the resolution and its `Linked_Document_ID` points at the response document.
4. "Action required / action resolved" reads off the Action's lifecycle; the correspondence trail reads off Communication rows attached to the Award; the contractual effect reads off the Modification.

Convention: attachments reference other attachments by attaching to the same parent entity and naming each other in text fields, not by FK. The one structured cross-link is `Action.Linked_Document_ID`. If adopter experience shows an indexed Communication-to-Action link is needed, that is a column addition in a later minor release, not a modeling change.

---

## Local extensions

Areas the UDM deliberately does not model. Institutions that need these capabilities add local extension tables and reference them from the canonical entities listed below. These are not gaps in the model; they are scope decisions.

**Detailed Export Control workflow.** ComplianceRequirement.Requirement_Type = 'Export_Control' captures the determination as a regulated approval. The model does not include dedicated entities for Technology Control Plans (the TCP document lives as a Document attachment on the ComplianceRequirement), per-shipment determinations, ECCN / commodity classification details, BIS or DDTC license records, foreign-national screening events, or visit-by-visit foreign national clearances. Institutions running active export control programs layer those records on top of ComplianceRequirement.

**Foreign-engagement and research-security disclosures (NSPM-33).** Foreign affiliations, foreign appointments, foreign talent-program participation, foreign funding sources, country codes on COI entities, Award-level foreign-component flags, and senior/key personnel research-security disclosure state machines are not modeled. The canonical ConflictOfInterest table covers traditional domestic conflicts (Financial / Consulting / Employment / Equity / Royalty / Board_Membership). Institutions subject to NSPM-33, NSF research-security reporting, or DoD foreign-engagement review add a local extension with foreign-engagement subtypes, country codes, and the disclosure state machine; the extension references Personnel, ConflictOfInterest, and Award via FK as needed.

**Publications and research outputs.** Publications, presentations, datasets, software releases, and research outputs are not modeled. The output portfolio (NSPM-33 reporting, public access mandates, RPPR publication lists, institutional bibliographic systems) is left to specialized publication and research-information systems (CRIS platforms, institutional repositories). Cross-references to those systems live in Document attachments or in local extensions keyed to Personnel.

**Invention disclosures and tech transfer.** Invention disclosures (the disclosure record, the inventor roster) and downstream patent prosecution, licensing, royalty distribution, and spinout / equity tracking live in specialized tech transfer management systems. UDM does not include InventionDisclosure / InventionDisclosureInventor entities. The institutional touchpoints that the canonical UDM does cover are Bayh-Dole reporting via a Deliverable with `Report.Report_Type = 'Invention_Statement'` and federal-funding source identification via the Award's sponsor metadata; institutions that need to cross-reference the tech transfer system attach the disclosure as a Document or link via local extension.

**Unfunded agreements.** Material transfer agreements, data use agreements, non-disclosure agreements, teaming agreements, and memoranda of understanding follow their own negotiation and lifecycle processes outside the funding cycle; `Negotiation` covers award-related negotiation only. Institutions track unfunded agreements in contract management processes or a local extension. Candidate for a future standard addition if adopter demand warrants.

**HR / payroll data.** Academic rank, institutional base salary (IBS), appointment calendar type, joint appointments, benefits, tax withholdings, leave balances, performance reviews, supervisory chains. All of this lives in the institution's HR information system (HRIS) and is not duplicated in UDM. RA queries needing rank, IBS, or calendar type pull from HRIS via integration. UDM does not include a PersonnelAppointment entity. For non-employee Personnel where HRIS does not apply (external Co-Is, visiting scholars, community-partner contacts), institutional credentials can be captured in `PersonnelCredential`.

**Detailed accounting / general ledger.** Fund, Account, FinanceCode, and Transaction connect UDM to the institutional ledger. Full GL detail (chart of accounts hierarchies beyond Account, automated journal entry rules, period-close workflows, multi-entity consolidation) lives in the institutional ERP and is not duplicated in UDM.

**Cost transfer workflow.** The financial movement is a Transaction with `Transaction_Type = 'Cost_Transfer_In'` or `'Cost_Transfer_Out'`. The institutional approval workflow (justification text, late-transfer flag, approver routing, signed forms) is captured as an Action with `Action_Type = 'Cost_Transfer_Approval'`, `Outcome_Description` carrying the justification, and `Linked_Document_ID` pointing at the signed form. UDM does not include a dedicated CostTransfer entity; institutions running heavy cost-transfer operations may add a local extension.

**Data management plan compliance.** The DMP document lives as a Document attachment with `Document_Type = 'DMP'`. Ongoing public-access / data-sharing compliance status is tracked as an Action with `Action_Type` indicating the compliance check. Repository, license, retention details are not modeled as a first-class DataManagementPlan entity; institutions with active public-access compliance programs may add a local extension.

**IT inventory / application catalog.** Catalog of operational systems, portals, and tools used by the RA office. This data lives in the IT inventory or service-management system, not in UDM. UDM does not include an ApplicationSystem entity.

**Service tickets and request tracking.** Service requests, tickets, and operator workload tracking from institutional ticketing systems related to research administration operations. UDM does not include a ServiceRequest entity in the canonical model.

The recommended pattern for institutions that want to surface ticket activity inside RA queries: capture each ticket as an `Action` row with `Action_Type` resolving to `Service_Request`, attached to the relevant Proposal / Award / Subaward / ComplianceRequirement via the polymorphic `Related_Entity_Type` + `Related_Entity_ID`. The Action's `Title`, `Description`, `Assignee_Personnel_ID`, `Requestor_Personnel_ID`, `Due_Date`, `Action_Status`, `Priority`, `Origin`, and `Outcome_Description` columns carry the ticket's structured fields; the system the ticket lives in is named in the title or description. The ticket's external ID is preserved in the `Source_Record_ID` audit column and the originating system in `Source_System`. Per-ticket operational state (assigned queue, escalation level, SLA timers, internal comments) stays in the ticketing system; UDM surfaces only the RA-relevant facts.

Institutions with substantial ticket volume that need structured analysis beyond Action's columns may add a local TicketDetail extension keyed by the Action_ID with platform-specific fields. There is no need for a separate ApplicationSystem catalog; the system identifier is a string in the ticket's title or in `Source_System`.

**Audit and findings tracking.** Sponsor audits, Uniform Guidance single audits, DCAA audits, internal audits, and IG audits carry fieldwork lifecycles, findings, and resolution timing. Institutions running active audit functions add a local extension entity (Audit with notification date, fieldwork dates, draft / final report dates, lead liaison Personnel, findings summary) plus per-finding rows for response tracking. UDM does not include an Audit entity in the canonical model.

**Field-level audit / history tables.** The UDM is designed to run on versioned storage (Dolt, Trino on Apache Iceberg, temporal tables in Postgres / SQL Server, or similar) where row history is queryable at the storage layer. Time-travel queries against past commits or snapshots reconstruct any field's prior value without application-level audit infrastructure. Institutions deploying UDM on storage that does not support row versioning add their own field-level audit tables (one history row per change, with the old value, new value, change timestamp, and changing actor) and link them by record ID to the canonical UDM tables. UDM does not include these audit tables in the canonical model.

**Clinical trial management.** ClinicalTrials.gov / ISRCTN registration records, NCT numbers, IND / IDE numbers, DSMB structures, trial phase, enrollment counts, per-participant case report forms, adverse event reports, protocol deviations, drug accountability logs, monitoring visit reports, eCRF builds. The full clinical trial management workflow lives in dedicated clinical trial management systems. Institutions that need to surface a few headline identifiers (the NCT number for sponsor reporting) typically attach the CT.gov registration as a Document on the Award. UDM does not include a ClinicalTrialRegistration entity.

**Human subjects participant payments.** Per-participant compensation records (anonymized participant IDs, payment dates and amounts, IRB-approved payment structures, cumulative-by-participant tax-reporting thresholds) live in study-team-managed participant payment systems. The institutional ledger sees only the bulk drawdown as a Transaction. UDM does not include a ParticipantPayment entity; institutions that centrally track participant payments add a local extension that links to Transaction and ComplianceRequirement.

**Multi-currency awards and subawards.** All Money-typed columns carry a single institutional currency convention; there is no per-row currency code. Institutions with sponsor activity in non-base currencies (foreign sponsors paying in Euros, international subrecipients invoicing in local currency) add a local extension to track per-row currency, exchange rate at posting, and reporting-currency conversion. UDM does not include currency-code columns in the canonical model.

---

## Summary

- Six core modules: Actors, Funding Cycle, Effort, Finance, Compliance, Records. AllowedValues and BudgetCategory are implementation tables, not a module.
- 7 universal patterns: identifier convention, hierarchy, role-named foreign keys, polymorphic attachment, two-FK exclusive-or attachment, Lifecycle_Stage discriminator, AllowedValues extensibility.
- Audit and provenance columns (Created_At, Updated_At, Created_By_Personnel_ID, Updated_By_Personnel_ID, Source_System, Source_Record_ID, Is_Active) are universal across every table.
- Hub entities: Personnel, Organization, Proposal, Award, AllowedValues.
- Lifecycle_Stage tables: Budget, Effort, CostShare, Payment. Lifecycle_Stage is authoritative for these tables' state; once a row has a later-stage descendant, its primary fields are immutable.
- Polymorphic Attachment tables: Document, Communication, Restriction, Deadline, Classification, Action, Approval. These generalize the everyday "attach a document to an award" idea to all the records that accumulate around an entity. Deadline tracks *when* an obligation is due; Action tracks *what* work to do.
- Subaward spans pre-award (Proposal_ID, Subaward_Status='Proposed') and post-award (Prime_Award_ID, any Subaward_Status other than Proposed or Not_Issued) on a single row identity. Subaward is a first-class parent for Terms, Budget, Payment, Modification, Transaction, CostShare, Equipment, Deliverable, Closeout, and all Attachment tables via the two-FK exclusive-or attachment pattern. Subaward carries Administering_Organization_ID and Parent_Subaward_ID to match Award's structure.
- Award.Parent_Award_ID groups incremental segments under one award identity; Award.Previous_Award_ID points at the predecessor on a competing renewal (parallel to Proposal.Previous_Proposal_ID). Award.Originating_Award_ID is a derived stored column pointing at the root of the Previous_Award_ID chain (parallel to Proposal.Originating_Proposal_ID), so lineage queries do not require recursive CTE traversal. Subaward renewal lineage flows through the Prime Award chain (no dedicated `Previous_Subaward_ID`); Subaward.Parent_Subaward_ID handles within-prime cascading/amended subawards. The discriminator between Modification, Parent_Award_ID, and Previous_Award_ID is documented in *Semantic conventions*.
- Organization_Type carries structural classification (Department / College / School / Institute / Center / Committee / External). Functional roles (Sponsor, Subrecipient, Vendor, Committee, Prime_Sponsor, Program_Office, Pass_Through_Entity) are recorded as OrganizationCapability rows so a single Organization can play multiple roles across contexts.
- Three parallel "person-in-role" tables capture personnel relationships: TeamRole (institutional staff on an Award or Subaward), OrganizationRole (anyone playing a role at an Organization: committee member, sponsor program officer, subrecipient AO, vendor contact, institutional liaison), and ProtocolRole (personnel on a compliance protocol, including the responsible PI). Each uses a Role_Value_ID FK to AllowedValues with its own canonical Value_Group.
- TeamRole is limited to award-side staffing (PI / Co_PI / Co_I / Multi_PI / Coordinator / Cohort_Participant / Coach / Mentor / Trainee). Protocol staff and the protocol PI live in ProtocolRole. Sponsor-side, subrecipient-side, vendor-side, and committee roles live in OrganizationRole. Trainee appointment metadata (slot, eligibility, payback obligations) is in Local extensions.
- Compliance covers regulatory requirements across regimes (ComplianceRequirement is intentionally generic across IRB / IACUC / IBC / COI / Radiation / Export_Control / Other, with renewal chaining via Previous_ComplianceRequirement_ID, AllowedValues-backed Review_Pathway and Classification_Level vocabularies that vary by Requirement_Type, separate Issuing_Authority and Reviewing_Authority Organization references, and nullable Expiration_Date for non-expiring determinations). ComplianceCoverage is the M:N junction between requirements and Awards (or Subawards); ProtocolRole is the protocol-scoped roster (the responsible PI plus study staff). Personal disclosures live in ConflictOfInterest (extended for foreign-engagement disclosures). External research support is split into OtherSupport (the *fact* of outside support, person-anchored) and OtherSupportDisclosure (the *event* of disclosing that fact, with optional triggering Proposal or Award). Invention disclosures and the full tech-transfer pipeline are out of scope; institutions running tech-transfer programs add a local extension or attach disclosures as Documents (see Local extensions).
- Award is the fundamental unit of sponsored work. Every Award originates from a Proposal (`Award.Proposal_ID` is required). The PI on an Award is captured in TeamRole (`Role_Value_ID` resolving to PI), not denormalized onto Award; the same applies to Subaward. `Award.Original_End_Date` and `Award.Original_Total_Funded` are frozen at execution; `Award.Current_End_Date` and `Award.Current_Total_Funded` are derived from approved Modifications (see *Derived values*).
- Grouping of related Awards under one longitudinal identity (a multi-year research line, a center program, a cohort training sequence, alternating-lead joint ventures) is supported by two independent mechanisms on Proposal plus a pre-fill on Award: `Proposal.Originating_Proposal_ID` (derived root of the `Previous_Proposal_ID` chain, auto-updates with lineage edits), `Proposal.Group_ID` (user-maintained label, stable against lineage edits), and `Award.Group_ID` (pre-filled from the originating Proposal's `Group_ID` at Award insert; may be overridden afterward). The two Proposal mechanisms are independent: the disagreement between lineage and Group_ID is informative (it signals a deliberate fork or merge by the institution).
- Funding Cycle includes sponsor deliverables (Deliverable: anything owed to the sponsor, with submission and acceptance tracking; Report: the report details of a deliverable), closeout (Closeout: the multi-subworkflow closeout state object for an Award or Subaward), pre-award authorization (PreAwardAuthorization: the institutional at-risk spending decision before an Award is executed), and the records of routing live in the Records module (Approval: the step-by-step sign-off chain on a Proposal, Modification, Subaward, PreAwardAuthorization, Closeout, or Deliverable). Award and Proposal carry a Mechanism_Value_ID referencing the canonical FundingMechanism vocabulary (R01, R21, P01, T32, Cooperative_Agreement, Contract_BAA, etc.).
- The Finance core module includes RateAgreement (the NICRA) that owns its rate line items (IndirectRate), and Equipment (capital asset attached XOR-style to Award or Subaward for closeout title-disposition tracking).
- Universal status taxonomies enumerated in *Status taxonomy reference*; institution-specific enums extend via AllowedValues with cross-institution normalization through Canonical_Value_Code.
- The specification is database-engine agnostic; constraints are stated abstractly and *Implementation guidance* documents the rules that require enforcement mechanisms beyond simple column declarations.
