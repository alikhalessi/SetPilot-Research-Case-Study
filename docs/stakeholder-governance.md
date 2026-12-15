# Stakeholder management and sustainable governance

All interests and tensions below are **analytical hypotheses**, not findings from interviews or observed user behavior.

| Stakeholder | Potential interests | Potential tensions |
| --- | --- | --- |
| Athletes | Accessible, affordable, useful coaching; privacy and autonomy | Pricing versus coach compensation; personalization versus data minimization |
| Coaches | Fair compensation, visibility, autonomy and manageable workload | Ranking incentives versus equitable access; availability versus demand |
| Gym operators | Member engagement, reliable coordination and viable operations | Operational demands versus trainer flexibility; platform fees versus perceived benefits |
| Platform owner | Viability, growth, trust, compliance and manageable costs | Revenue versus affordability; optimization versus stakeholder welfare |

## Stakeholder management

The proposed process identifies affected groups, documents their goals and decision rights, maps tensions and power asymmetries, and defines mechanisms for feedback, negotiation and review. It distinguishes stakeholder voice (input can be expressed) from influence (input demonstrably affects a decision). A rejected proposal should be distinguishable from feedback that was never considered.

## Governance design

Potential artifact components include transparent rules, a stakeholder feedback register, documented trade-off decisions, revision history and human review of consequential proposals. Candidate AI support could summarize feedback, identify recurring tensions and compare policy alternatives, with source traceability and uncertainty disclosure. These are research design candidates; they are not claims of currently implemented SetPilot functions. AI should not independently decide what constitutes fairness or override human governance.

## Sustainable value creation

| Dimension | Candidate evaluation indicators (not results) |
| --- | --- |
| Economic | Participation costs, retention, viable service delivery, distribution of revenue where appropriate |
| Social | Perceived fairness, trust, meaningful influence, accessibility |
| Governance | Response to changing needs, traceable decisions, quality of explanations, unresolved conflicts |
| Environmental | Relevant impacts if a defensible link and measurement method can be established |
| Technical | Reliability, privacy, maintainability and security |

Balancing interests does not mean equal outcomes or eliminating conflict. Trade-offs require explicit criteria, justification and evaluation over time. Short-term growth alone does not demonstrate sustainable value creation.

## Conceptual stakeholder ecosystem

```mermaid
flowchart TD
  A[Athletes] <-->|Participation and services| P[Platform]
  C[Coaches] <-->|Service provision| P
  G[Gym operators] <-->|Coordination| P
  O[Platform owner] <-->|Rules and resources| P
  A --> R[Stakeholder input]
  C --> R
  G --> R
  O --> R
  R --> H[Human-governed trade-off review]
  H --> D[Documented decision and reasons]
  D --> E[Evaluate effects and revisit]
  E --> R
```

This is a conceptual stakeholder map and governance feedback loop. Relationships are proposed analytical categories, not verified commercial arrangements or implemented software features.

[Research foundations and selected reading](research-foundations.md).
