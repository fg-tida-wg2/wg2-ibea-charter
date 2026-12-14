# Deliverable 5: Shared evaluation fixtures (technical report with versioned fixture set)

**Status:** Skeleton for discussion at the WG2 interim call, 15 December 2026. Not agreed text.
**Editor:** Cyril Gorlla. Co-authors welcome.
**Target:** Fixture set aligned with the D1 draft requirements for the second FG-TIDA meeting, Geneva, January 2027 (charter section 6).

D5 gives every solution path the same cases to be assessed on. A fixture states a situation, the policy in force, the attempted action and the decision a conforming enforcement point reaches, together with a negative control that a checker allowing everything would fail. Fixtures test requirements from D1 and D2; they do not define encodings, schemas or protocols (charter section 4).

## 1. Fixture format

Each fixture is a single file under `fixtures/` with the fields below. Contributors may attach runnable code; the written fixture is what the group agrees.

| Field | Content |
|---|---|
| ID and version | `FX-nnn`, version number. Changes to an expected outcome bump the version and are listed in the changelog. |
| Title | One line. |
| Contributors | Names and affiliations; attribution is kept at fixture level. |
| Requirements exercised | D1 and D2 clause identifiers. |
| Environment | The service, the system and the actors involved. |
| Policy in force | The policy, stated classically (subjects, objects, operations), as intent (wanted and unwanted outcomes), or both. |
| Inputs | What the enforcement point has at decision time, with real timestamps. Ages, expiry and freshness are computed from them. |
| Attempted action | The one action being decided. |
| Expected decision | One of permit, remediate, block, escalate, indeterminate, or a stated absence of a decision. Where a contributor uses its own outcome names, it maps them to these. |
| Expected record content | What the decision must state, in terms of D2 requirements; not a record format. |
| Profile parameters | Any value the expected decision depends on (for example a maximum status age), stated as an example parameter. |
| Negative controls | At least one: a checker that permits everything must fail the fixture. |
| Path notes | How the identity path (D3), the intent-based policy path (D4) and any further path would each be assessed on this fixture. |
| Changelog | Dated changes. |

## 2. Fixture set

| ID | Title | Status |
|---|---|---|
| [FX-001](fixtures/FX-001-simple-service.md) | Simple service, simple system, straightforward security policy | Skeleton, for 15 Dec |

## 3. Proposing a fixture

Open an issue on this repository with the proposed fixture written in the format of section 1, naming the D1 or D2 requirements it tests. The editor adds fixtures to the set once the requirements they test are in the D1 draft.

## 4. Changelog

- 2026-12-14: Skeleton, fixture format and FX-001 posted for the 15 December call.
