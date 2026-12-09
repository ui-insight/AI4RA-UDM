# Optional module: Governance

**Story:** "Our committees convene, vote, and keep minutes."
**Requires:** core >=2.3.0, no module dependencies
**Records targets declared:** Committee, Meeting
**AllowedValues groups declared:** none

This module is governed by the module taxonomy's two laws (capability criterion, encapsulation rule); see the Architecture section of the core specification. Canonical machine-readable definition: `modules.optional.governance` in `udm_schema.json`. Module tables carry the universal audit columns; they are omitted below as in the core spec.

Convened-body infrastructure reused by any capability that needs committees: compliance review, COI deliberation, internal-award review panels. A committee is an Organization with the Committee capability; Committee extends that Organization with what convening needs. Its members are core OrganizationRole rows at the committee's Organization. Seats can be Positions, and alternates name the seat they stand in for through `Alternate_For_Position_ID`. A member on leave has their role row ended and a new one started on return. Regime-specific member classifications (PHS Policy IV.A.3 scientist / nonscientist / unaffiliated designations, IRB community-member status) attach as core Classification rows rather than columns, keeping OrganizationRole generic. Quorum data lives here; quorum logic is application code.

## Table reference

#### Committee

A convened body: an IACUC, an IRB, an IBC, a COI committee, a research-security review board, an internal-award review panel. One-to-one with the committee's own Organization, adding what convening needs. Whether the committee is convening is its Committee capability's `Capability_Status`, where Terminated means disbanded.

| Column | Type | Required | Notes |
|---|---|---|---|
| Committee_ID | ID | required | PK |
| Organization_ID | ID | required | → Organization. The committee's own Organization, which holds its name, its Committee capability and status, and its members as OrganizationRole rows. The body that convenes the committee is that Organization's parent. Unique |
| Committee_Type | Status | required | Constrained: IACUC / IRB / IBC / COI / Research_Security / Internal_Award_Review / Policy_Board / Other |
| Charter_Description | LongText | optional | The committee's mandate |
| Established_Date | Date | optional | When the committee was established |

#### Meeting

A convened meeting of a Committee with quorum tracking and minutes.

| Column | Type | Required | Notes |
|---|---|---|---|
| Meeting_ID | ID | required | PK |
| Committee_ID | ID | required | → Committee. The committee |
| Meeting_Date | Date | required | Scheduled date |
| Meeting_Type | Status | required | Constrained: Regular / Special / Emergency / Subcommittee |
| Meeting_Status | Status | required | Constrained: Scheduled / Convened / Cancelled / Adjourned |
| Quorum_Required | Count | required | Members required for a quorum |
| Quorum_Met | Boolean | optional | Required when Meeting_Status reaches 'Convened' or later |
| Location_Description | MediumName | optional | Physical, video, or hybrid |
| Convened_Time | Timestamp | optional | When the meeting actually started |
| Adjourned_Time | Timestamp | optional | When the meeting ended |
| Minutes_Document_ID | ID | optional | → Document. Approved meeting minutes when available |

#### MeetingAttendance

Per-member attendance for a Meeting, with arrival and departure for quorum verification. Unique per (Meeting_ID, OrganizationRole_ID).

| Column | Type | Required | Notes |
|---|---|---|---|
| MeetingAttendance_ID | ID | required | PK |
| Meeting_ID | ID | required | → Meeting. The meeting |
| OrganizationRole_ID | ID | required | → OrganizationRole. The member: their role row at the committee's Organization |
| Attendance_Status | Status | required | Constrained: Present / Absent / Excused / Partial |
| Arrival_Time | Timestamp | optional | Required when Attendance_Status is 'Present' or 'Partial' |
| Departure_Time | Timestamp | optional | Recorded when a member leaves before adjournment |

## Cross-row constraints

- **Committee**: Organization_ID is unique: one Committee row per Organization.
- **Committee**: The referenced Organization has Organization_Type Committee and an OrganizationCapability row whose Capability_Value_ID resolves to Committee.
- **MeetingAttendance**: One attendance row per member per meeting: (Meeting_ID, OrganizationRole_ID) is unique.
- **MeetingAttendance**: The OrganizationRole's Organization_ID is the Organization of the Meeting's Committee.
- **Meeting**: Quorum_Met is required when Meeting_Status is 'Convened' or 'Adjourned'.
