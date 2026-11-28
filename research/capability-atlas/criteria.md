# Capability Atlas — Evaluation Framework

This document is the operational checklist for evaluating any provider, project, tool, API, model, protocol, dataset, device, runtime, or infrastructure resource.

## 1. First classify what we found

Select all that apply:
- Provider / organization
- Product / hosted service
- Open-source project
- Capability / outcome
- Action / callable operation
- API / SDK / CLI / protocol
- Agent / workflow / orchestrator
- Model / inference service
- Compute / execution environment
- Data / memory / storage
- Device / physical resource
- Standard / specification / registry
- Research / benchmark / dataset
- Integration / adapter
- Security / governance / observability component

Record the parent/child relationships. One provider can have multiple products; one product can expose many capabilities; one capability can be offered by multiple providers; one action can depend on multiple services.

## 2. Hard gates

A candidate is not eligible for deployment until these are resolved:
1. Access is legal and authorized.
2. The intended data and action are within its security/privacy boundaries.
3. Costs and billing behavior are known enough for the intended test.
4. Required user intervention is explicitly identified.
5. The capability is technically feasible for the workload.
6. There is a way to verify the outcome.

A failed gate does not mean discard the research record. It means blocked, unsafe, too costly, or not currently usable.

## 3. Evaluation dimensions (0–5, or unknown)

| Dimension | What a high score means |
|---|---|
| Outcome leverage | Unlocks meaningful tasks we cannot currently complete |
| Capability breadth | Provides multiple useful operations |
| Composability | Connects cleanly to other resources |
| Access simplicity | Already available or callable without user chores |
| Automation depth | Can be fully invoked and managed programmatically |
| Compute adequacy | Enough CPU/RAM/GPU/storage/network for the workload |
| Latency | Fast enough for the intended use |
| Throughput | Handles the required volume/concurrency |
| Persistence | Survives process/session restarts and interruptions |
| Recoverability | Checkpoints, retries, snapshots, backups and restore |
| Interoperability | Uses open/common interfaces and schemas |
| Portability | Can migrate across providers and models |
| Reliability | Documented and observed stable behavior |
| Verifiability | Independent readback, tests, logs, traces, evidence |
| Security | Least privilege, isolation, secrets, audit and revocation |
| Privacy | Data ownership, retention, deletion, jurisdiction, training policy |
| Cost efficiency | Low total cost per useful verified outcome |
| Cost predictability | Limits, overages, idle charges and usage visible |
| Extensibility | New actions, adapters, scripts and agents can be added |
| Ecosystem | Healthy integrations, maintainers, docs, community |
| Maturity | Stable release, maintenance and support appropriate to use |
| Strategic fit | Advances the model-independent SUPEROBJECT |
| User burden | Minimal account setup, manual work and recurring attention |
| Resilience | Alternatives and graceful degradation if unavailable |
| Uniqueness | Adds a capability not already covered |
| Time-to-value | Can be tested and useful quickly |

Unknown must remain unknown; it is not a zero.

## 4. Required record fields

Minimum:
- stable ID, name, classification, summary;
- provider and official URL;
- capabilities and supported actions;
- interfaces and protocols;
- access state and authorization method;
- pricing plan, limits, overages and billing risk;
- technical requirements and supported regions;
- persistence and execution model;
- security/privacy notes;
- dependencies and integration candidates;
- current status;
- evidence label and source links;
- last checked, next review, confidence;
- test status, test method, actual result;
- limitations and failure modes;
- user intervention required;
- alternatives and combinations;
- decision and next action.

## 5. Test protocol

For promising candidates, run the smallest test that distinguishes useful capability from marketing:
1. Discover and inspect official docs and API schema.
2. Check plan limits and billing before invoking.
3. Use a harmless read-only or disposable test.
4. Test one representative operation.
5. Test error handling and timeout behavior.
6. Verify the result independently.
7. Check cleanup and resource deletion.
8. Record actual time, resource usage, cost, and manual steps.
9. State exactly what was not tested.

Never claim a test passed because the provider's documentation says it should.

## 6. Decision outcomes

- **Adopt:** verified and useful; integrate into the system.
- **Pilot:** promising; limited test needed.
- **Watch:** valuable but not currently accessible or mature.
- **Defer:** useful but lower priority or dependent on another capability.
- **Reject:** fails a hard gate or is clearly inferior for the intended use.
- **Replace:** superseded by a better option.
- **Unknown:** insufficient evidence.

Preserve rejected and replaced records. Their conditions may change.

## 7. Review triggers

Re-check when:
- pricing, limits, free tiers or terms change;
- a new API, protocol, model, runtime or integration is released;
- a security advisory or incident appears;
- provider access or connected-account permissions change;
- a project becomes unmaintained or changes license;
- a test fails or performance materially changes;
- a new combination makes an old candidate useful.
