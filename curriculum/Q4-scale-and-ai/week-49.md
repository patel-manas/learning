# Week 49: Agent workflows

## Outcomes
Understand and explain Tool calling, approvals, durable execution, auditability. Apply these concepts to the evolving incident management capstone.

## Study and design (2 hours)
- Study Tool calling, approvals, durable execution, auditability.
- Compare at least two approaches; document assumptions, trade-offs and when not to use each.

## Implementation (3 hours)
Propose remediation with human approval. Use Go where applicable; keep changes small and testable. Record a baseline before optimizing.

## Production failure lab (2 hours)
Inject **Duplicate tool call and unauthorized action** in a local or isolated environment. State expected behavior, reproduce the fault, collect evidence, mitigate, then repeat the test. Never target live systems.

## Observability and measurement (1 hour)
Measure Tool failures and approval audit. Record workload, environment, baseline, result and limitations; avoid sensitive data in telemetry.

## AI-assisted review (1 hour)
Ask AI to propose implementation and adversarial tests for this week's failure. Review generated code for correctness, resource bounds, cancellation, security and unnecessary abstractions. Verify claims with tests and documentation.

## Completion (1 hour)
- [ ] No external side effect without approval.
- [ ] Commit code, tests and reproducible lab instructions.
- [ ] Record one design trade-off and one production lesson.
- [ ] Update progress tracker with evidence links.

## Notes
Add findings, unresolved questions and measured results here.
