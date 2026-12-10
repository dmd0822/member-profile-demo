---
description: "Dependency-ordered delivery backlog for the profile nickname feature"
---

# Tasks: Profile Nickname

**Input**: [Specification](spec.md), [plan](plan.md), [research](research.md),
[data model](data-model.md), [contract](contracts/profile-nickname.md), and
[validation guide](quickstart.md).

**GitHub Milestone**: [004 Profile nickname](https://github.com/dmd0822/member-profile-demo/milestone/4).
Each checkbox maps to one issue. Update both from actual completion evidence.

**Status**: Plan approved for task breakdown on 2026-12-10. Implementation is
not authorized. No new application project, cloud resource, or deployment is
in scope. Application and test paths below are targets in the existing or
proposed [002 profile foundation](../002-member-profile-demo/plan.md).

## Phase 1: Setup and review

- [ ] T001 Record review decisions in `specs/004-profile-nickname/plan.md`, `data-model.md`, and `contracts/profile-nickname.md`; reconcile `specs/002-member-profile-demo/spec.md`, `data-model.md`, `contracts/`, `quickstart.md`, `tasks.md`, and affected linked issues. [Issue](https://github.com/dmd0822/member-profile-demo/issues/75)
  - Record who approved length, permitted characters, normalization, no-ops,
    schema and rollout, compatibility/versioning, ownership, conditional writes,
    atomic audit, privacy classification, access and telemetry. Preserve:
    "Exact length, allowed characters, Unicode normalization and no-op behavior
    need product, design, security and privacy review before implementation."
    Do not silently truncate. Reconcile 002 FR-007, T008/T009 and the staff
    detail/search projections without broadening staff write or search scope.

## Phase 2: Foundational prerequisites

- [ ] T002 Verify the existing profile and CI prerequisites against `specs/002-member-profile-demo/tasks.md` and record evidence and authorization in `specs/004-profile-nickname/plan.md`. [Issue](https://github.com/dmd0822/member-profile-demo/issues/73)
  - Confirm the member and staff profile journeys, verified ownership, staff
    entitlement, atomic audit and semantic UI foundations from 002 T009 and T015
    and their antecedents. Verify required CI and security enforcement, including
    the plan's prior CodeQL conflict, or record the blocker. Obtain explicit
    authorization before implementation; do not rebuild prerequisites here.

## Phase 3: US1 - Manage my nickname (P1, MVP)

**Independent test**: Using a verified synthetic member, add a nickname, return
to the profile, change it and clear it. Save explicitly edited nickname and
contact fields together, then verify that omitted fields and sign-in identity
are unchanged. Neither a stale save nor an audit failure may overwrite data.

- [ ] T003 [P] [US1] Write fail-first owner GET/PATCH tests in `tests/contract/backend/MemberProfileContractTests.cs` and SQL cases in `tests/integration/backend/MemberProfileTests.cs`. [Issue](https://github.com/dmd0822/member-profile-demo/issues/77)
  - Cover missing/current/stale preconditions; pending, cross-member and
    wrong-trust access; forbidden fields; add/replace/clear/omit; reviewed
    input boundaries and combined saves without partial writes. Verify SQL
    rollback on audit failure, uncertain-save readback and no nickname
    value in audit or telemetry. Keep synthetic fixtures and observe expected
    behavioral failures before implementation, not tool or environment errors.
- [ ] T004 [P] [US1] Write fail-first member form tests in `tests/unit/frontend/member-profile.spec.ts`. [Issue](https://github.com/dmd0822/member-profile-demo/issues/80)
  - Cover the optional field, add/change/clear and revisit, one save of
    explicitly edited fields, omission of untouched fields, and accessible
    labels, errors, focus, outcome and conflict feedback. Record behavioral
    failure before implementation.
- [ ] T005 [US1] Extend `src/backend/Models/MemberProfile.cs`, `src/backend/Services/MemberProfileService.cs`, `src/backend/Api/MemberProfileEndpoints.cs`, `src/frontend/src/app/services/member-profile.service.ts`, and `src/frontend/src/app/pages/member-profile/` to implement member nickname management. [Issue](https://github.com/dmd0822/member-profile-demo/issues/76)
  - Preserve the model: "Optional nullable Unicode string; absent is represented
    by null. Nonblank values are member-selected and need not be unique."
    Apply reviewed bounds and the transition contract: "Existing nickname
    remains unchanged" when omitted; "Nickname becomes absent" on null or
    whitespace-only input; "Nickname is set to the supplied value, subject to
    reviewed normalization" on valid text; "No change; report a safe field
    error without the value" on invalid input.
  - Preserve "The existing proposed row version covers nickname and other
    profile updates." Resolve ownership server-side, compare the version in the
    write, and commit all edited fields and value-free audit atomically. Preserve
    other fields and sign-in identity, handle uncertain saves without a blind
    retry, and make T003/T004 pass. Leave staff response changes to T007.

## Phase 4: US2 - View a member's nickname (P2)

**Independent test**: Seed synthetic profiles with and without nicknames.
Entitled staff see the nickname next to the existing name only on detail;
unentitled accounts see no profile data. Staff cannot write or search by
nickname. The fixture does not need the member UI.

- [ ] T006 [P] [US2] Write fail-first staff detail tests and scope regressions in `tests/contract/backend/StaffProfileTests.cs` and `tests/unit/frontend/staff-profiles.spec.ts`. [Issue](https://github.com/dmd0822/member-profile-demo/issues/78)
  - Test present and absent values, plain-text rendering, entitlement denial,
    staff create/update overposting, unchanged search response and criteria,
    and safe responses. Record changed-behavior failures before any shared
    implementation satisfies those assertions.
- [ ] T007 [US2] Extend `src/backend/Api/StaffProfileEndpoints.cs`, `src/backend/Services/StaffProfileService.cs`, `src/frontend/src/app/services/staff-profile.service.ts`, and `src/frontend/src/app/pages/staff-profiles/` for detail-only visibility. [Issue](https://github.com/dmd0822/member-profile-demo/issues/74)
  - Reuse the optional field and workforce entitlement. Render it as text
    alongside the name when present. Keep nickname out of search, staff write
    inputs and enrollment; preserve safe errors and no-store behavior. Make
    T006 pass.

## Phase 5: Polish and cross-cutting validation

- [ ] T008 Validate both stories against `specs/004-profile-nickname/quickstart.md`; update `README.md`, the delivered nickname contracts and affected `specs/002-member-profile-demo/` documentation in the delivery PR. [Issue](https://github.com/dmd0822/member-profile-demo/issues/79)
  - Capture actual build, test, public contract, SQL rollback, and keyboard and
    assistive-technology evidence; meet at least 80% business-logic line
    coverage and required CI/scanners. Evaluate API p95 under 300 ms only in
    an approved environment at an agreed peak workload. Record blockers
    honestly, keep GitHub and checklist status synchronized, and retain the
    required approving PR review. No deployment.

## Dependencies and execution order

| Task | Direct prerequisites | Additional gate                                                                                                                                                                |
| ---- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| T001 | None                 | Actual named review decisions and 002 scope reconciliation.                                                                                                                    |
| T002 | T001                 | 002 [T009](https://github.com/dmd0822/member-profile-demo/issues/44) and [T015](https://github.com/dmd0822/member-profile-demo/issues/46), including transitive prerequisites. |
| T003 | T002                 | Approved test access for SQL-dependent cases.                                                                                                                                  |
| T004 | T002                 | None.                                                                                                                                                                          |
| T005 | T003, T004           | Explicit authorization recorded in T002; member work only.                                                                                                                     |
| T006 | T002                 | Independent synthetic fixture; preserve fail-first order for staff behavior.                                                                                                   |
| T007 | T005, T006           | Reuse the shared model; do not duplicate it.                                                                                                                                   |
| T008 | T005, T007           | Approved environment and agreed workload before environment-dependent validation.                                                                                              |

Once T002 clears, T003 and T004 can run in parallel. T006 can run alongside
both in separate staff test files; serialize edits to any shared harness.
US2 can be tested independently with seeded profiles but reuses US1's shared
profile field in delivery.

## Implementation strategy

Run the Spec Kit consistency analysis before implementation. First deliver
and independently validate verified-member nickname management (US1). Then
add authorized staff detail visibility (US2) and validate the combined
behavior, existing staff search, access boundaries, and delivery gates.
Neither increment authorizes deployment.
