# Deliverable 1: Problem statement and requirements (technical report)

**Status:** Outline for discussion at the WG2 interim call, 15 December 2026. Not agreed text.
**Editors:** Artur Hecker, Cyril Gorlla (co-chairs). Co-authors welcome.
**Target:** First draft for the second FG-TIDA meeting, Geneva, January 2027 (charter section 6).

D1 sets the terms, environment, threat cases and requirements that every solution path is assessed against. D2 turns the enforcement requirements into a technical specification. D3 and D4 assess the identity and intent-based policy paths against D1. D5 holds the fixtures that test D1 and D2 requirements on shared cases.

How to contribute: open an issue on this repository naming the clause your text targets, or submit a contribution through the Datatracker. Input is considered against the charter scope; text folded into D1 stays attributed at clause level (charter section 9).

---

## 1. Scope

What D1 covers: the enforcement decision for one action, taken at an enforcement point against the policy in force, when the subject or the object of the action is an AI agent. Sequences, delegation chains and long-running tasks are treated as series of such decisions.

What D1 does not cover: encodings, schemas, wire formats and protocols; the record that carries a decision (themes#1); the provenance of authority (themes#5); release of escalated actions (themes#16); remote attestation mechanisms (WG1).

## 2. References

Normative and informative references, starting from charter section 2 and goal 5: ITU-T X.1285, X.402, OASIS XACML, IRTF RFC 9315, IETF RATS and EAT, IETF WIMSE, IETF AgentProto, IETF DAWN, W3C Agentic Web.

## 3. Terms and definitions

3.1 Terms from the charter: security policy, enforcement point, enforcement decision, stated absence of a decision.
3.2 Terms defined elsewhere in FG-TIDA and used as defined there.
3.3 New terms proposed by WG2, to be communicated to the FG-TIDA terminology working group.

## 4. Environment and reference model

4.1 Actors: agent, principal, delegator, relying party, enforcement point, policy author, observer.
4.2 The enforcement point and what it reads at decision time (input from FG-TIDA/themes#60).
4.3 Reference layering of enforcement concerns, so each solution path can be placed by the layer it addresses (input: issue #5).
4.4 Where the agent is the subject of an action, where it is the object, and where it is both.
4.5 Points of coordination with neighbouring work, as listed in charter section 7.

## 5. Problem statement

One subclause per problem in charter section 2, each stated with a short worked example:

5.1 Identity does not determine behaviour.
5.2 Security policy is not written for agents.
5.3 Revocation does not reliably stop conduct.
5.4 Enforcement decisions are not portable.

## 6. Threat cases

6.1 Action outside granted authority by an authenticated, authorized agent.
6.2 Behaviour change between runs, and after changes to model, tools or guardrails, under an unchanged identity.
6.3 Action taken after revocation, or on status the enforcement point cannot confirm.
6.4 Policy collision where the decision depends on which policy prevails.
6.5 Injected instructions aimed at the agent or at the enforcement point itself.
6.6 Suppressed decision presented as no check, or no check presented as permission.
6.7 Disclosure through the decision or the policy.

## 7. Use cases

Mapping of FG-TIDA use cases submitted to WG0 that fall primarily to WG2, with the threat cases each one exercises.

## 8. Requirements set

Requirements are grouped so that every solution path is assessed against the same list. Each requirement carries an identifier, a statement, its rationale, its source and the D5 fixtures that test it. Contributed text keeps its attribution.

8.1 Policy expression: what a policy must state so that it can be enforced when an agent is subject or object.
8.2 Decision outcomes: permit, remediate, block, escalate, indeterminate, and what each one commits the enforcement point to.
8.3 Stated absence of a decision: when it is used, who states it, and that it is never read as permission.
8.4 Policy collision: how a decision is reached when applicable policies disagree, and what is recorded about it.
8.5 Change between authorization and execution: revocation, expiry, delegation change and stale status at the moment of the action.
8.6 Escalation pending release: the state of an action while it awaits release.
8.7 Evidence at decision time: what the enforcement point relied on, and what it could not establish.
8.8 Portability: what another party needs to recompute or rely on a decision (secondary property, with WG1).
8.9 Security and privacy requirements (charter section 10).

## 9. Assessment method for solution paths

9.1 How a path states which requirements it meets, partly meets or does not address.
9.2 Use of D5 fixtures as common evidence, including negative controls.
9.3 Template used by D3 (identity based on design invariants) and D4 (intent-based policy) and by further paths such as least-agency enforcement and cryptographic enforcement boundaries.

## 10. Open questions

Carried from issues and the 15 December call, each with an owner.
