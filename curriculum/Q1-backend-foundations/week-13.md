# Week 13: Quarter review

## Outcomes
Understand and explain Integration tests, architecture decisions, recovery. Apply these concepts to the evolving incident management capstone.

## Study and design (2 hours)
- Study Integration tests, architecture decisions, recovery.
- Compare at least two approaches; document assumptions, trade-offs and when not to use each.

## Implementation (3 hours)
Run complete service acceptance suite. Use Go where applicable; keep changes small and testable. Record a baseline before optimizing.

## Production failure lab (2 hours)
Inject **Database restart during traffic** in a local or isolated environment. State expected behavior, reproduce the fault, collect evidence, mitigate, then repeat the test. Never target live systems.

## Observability and measurement (1 hour)
Measure Error rate and recovery time. Record workload, environment, baseline, result and limitations; avoid sensitive data in telemetry.

## AI-assisted review (1 hour)
Ask AI to propose implementation and adversarial tests for this week's failure. Review generated code for correctness, resource bounds, cancellation, security and unnecessary abstractions. Verify claims with tests and documentation.

## Completion (1 hour)
- [ ] Publish ADR and incident report.
- [ ] Commit code, tests and reproducible lab instructions.
- [ ] Record one design trade-off and one production lesson.
- [ ] Update progress tracker with evidence links.

## Notes
Add findings, unresolved questions and measured results here.
