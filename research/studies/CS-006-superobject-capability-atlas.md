# CS-006 — SUPEROBJECT Capability Atlas

- **Status:** Active
- **Area:** Capability discovery and infrastructure intelligence
- **Owner:** SUPEROBJECT research
- **Created:** 2026-11-28
- **Canonical home:** `research/capability-atlas/`
- **Evidence discipline:** observed, user-stated, inferred, hypothesis, unknown

## Mission

Continuously discover, evaluate, connect, and preserve the world's useful computing capabilities so the SUPEROBJECT can turn high-level intentions into verified outcomes with minimal user intervention.

This is not a vendor directory. It is a map of capabilities, resources, interfaces, dependencies, constraints, evidence, combinations, and opportunities.

## Core question

What can be made possible for the user by combining currently accessible and newly discoverable computation, software, services, data, models, protocols, devices, and autonomous processes—and what is the lowest-friction, safest, most economical way to make it real?

## Working definition

A **capability** is an outcome-producing function or resource that can be invoked, composed, or made available to the SUPEROBJECT. A product is only one possible provider of a capability. The same capability may be available from multiple providers, protocols, devices, open-source projects, or combinations.

Examples:
- Execute code in an isolated Linux environment.
- Operate a browser with authenticated or anonymous sessions.
- Maintain durable state and resume work after interruption.
- Discover and invoke tools through MCP or ordinary APIs.
- Run a task on local hardware, a cloud computer, or an edge runtime.
- Search, crawl, index, and retrieve external knowledge.
- Create and deploy a website without manual file handling.
- Monitor a service and repair a known failure under policy.
- Coordinate independent agents and reconcile their findings.
- Verify that an intended external change actually happened.

## What we are looking for

We seek more than AI products. The search space includes:

1. **Compute and execution:** CPUs, GPUs, NPUs, TPUs, cloud VMs, containers, microVMs, sandboxes, serverless functions, browser runtimes, edge compute, local devices, remote desktops, notebooks, batch jobs, queues, and persistent workers.
2. **Operating environments:** Linux, Android, Windows, macOS, browser sandboxes, mobile runtimes, shells, filesystems, package managers, virtual machines, and device APIs.
3. **Interfaces and protocols:** REST, GraphQL, OpenAPI, MCP, A2A, CLI, SSH, WebSocket, gRPC, webhooks, OAuth, event streams, SDKs, browser DOM/CDP, filesystem interfaces, and emerging interoperable standards.
4. **Actions and integrations:** create, read, update, delete, execute, publish, deploy, communicate, search, transform, schedule, observe, approve, reconcile, and recover operations across services.
5. **Models and intelligence:** hosted and local LLMs, multimodal models, speech, vision, embedding, reranking, code models, small models, specialized models, inference servers, routing, caching, evaluation, and fine-tuning.
6. **Agents and orchestration:** single agents, subagents, multi-agent systems, workflow engines, event-driven automation, schedulers, planners, memory systems, agent registries, delegation, and task protocols.
7. **Memory and knowledge:** relational databases, object stores, vector databases, graph stores, search engines, files, Git, event logs, knowledge graphs, caches, durable object state, and backup systems.
8. **Data and information:** public datasets, APIs, indexes, search engines, crawlers, feeds, scientific papers, code repositories, telemetry, user-owned records, and live operational data.
9. **Communication and collaboration:** email, messaging, notifications, voice, video, meetings, remote collaboration, shared workspaces, and agent-to-agent communication.
10. **Creation and production:** websites, applications, documents, images, audio, video, 3D assets, software packages, datasets, simulations, and publishing pipelines.
11. **Devices and physical-world interfaces:** phones, tablets, PCs, home servers, sensors, cameras, microphones, printers, robots, IoT, local networks, and physical automation—subject to explicit safety and authorization boundaries.
12. **Security and trust infrastructure:** identity, credentials, authorization, secrets, policy engines, sandboxing, network controls, supply-chain provenance, signatures, audit logs, vulnerability intelligence, and incident response.
13. **Observability and verification:** logs, traces, metrics, screenshots, browser state, API readbacks, health checks, test suites, provenance, attestations, diffs, and reproducible experiments.
14. **Economics and access:** free tiers, credits, open-source licenses, quotas, pricing, egress, storage, idle time, concurrency, rate limits, regional availability, payment requirements, and hidden costs.
15. **Human interaction surfaces:** natural-language interfaces, chat, voice, dashboards, command centers, mobile interfaces, notifications, and approval checkpoints.
16. **Research and emerging capabilities:** papers, benchmarks, open-source prototypes, standards drafts, new hardware, new protocols, newly released APIs, and techniques that combine existing systems in novel ways.

## Evaluation criteria

Evaluate every candidate on these dimensions. Unknown values remain unknown; never silently substitute estimates.

### A. Capability and outcome
- What concrete outcomes can it produce?
- What operations are exposed, and what inputs/results do they support?
- Is it a resource, interface, protocol, model, agent, integration, or complete workflow?
- Can it act on external systems or only simulate/describe?
- Can it create new capabilities, tools, or workflows?
- What can it do that our current environment cannot?
- Does it remove a real bottleneck or duplicate an existing capability?
- What is its ceiling: one narrow action, a broad toolkit, or general execution?

### B. Access and friction
- Is it already connected and authorized?
- Can we use it through existing credentials or existing account connections?
- Is access anonymous, OAuth, API key, SSH, local install, or manual approval?
- Does it require the user to create an account, install software, copy code, configure a server, or perform recurring maintenance?
- Can the assistant perform setup and operation independently?
- What is the exact unavoidable user-intervention point?
- Is there another provider or route that avoids that intervention?
- Does it work from our existing cloud or connected environment?
- Can it be called programmatically and headlessly?

### C. Compute and execution
- CPU architecture, vCPU, RAM, GPU/NPU/TPU, VRAM, disk, I/O, network, and region.
- Supported runtimes, languages, operating systems, package managers, and system dependencies.
- Startup latency, execution duration, idle behavior, concurrency, queueing, and timeout.
- Persistent versus ephemeral filesystem and process state.
- Browser, desktop, shell, filesystem, device, and network access.
- Ability to snapshot, fork, checkpoint, resume, and recover.
- Workload suitability: lightweight automation, builds, scraping, inference, media, simulation, training, or long-running services.
- Performance under actual tests, not marketing descriptions.

### D. Connectivity and interoperability
- API/SDK/CLI/MCP/A2A/OpenAPI/webhook support.
- Input/output schemas and type safety.
- Authentication and authorization standards.
- Event delivery, streaming, callbacks, polling, and asynchronous jobs.
- Integration with GitHub, Cloudflare, Vercel, Netlify, WordPress, Android, email, storage, and existing tools.
- Can it expose its capabilities to other systems?
- Can it consume capabilities from other providers?
- Portability across models, agents, runtimes, and vendors.
- Export/import and migration paths.
- Rate limits, payload limits, pagination, and versioning.

### E. Persistence and continuity
- Durable identity and state.
- Long-running jobs and scheduled execution.
- State survival across restarts, deployments, and chat closure.
- Memory retention, search, retrieval, and provenance.
- Versioning, snapshots, backups, replication, and restore tests.
- Idempotency, retry behavior, deduplication, and transaction boundaries.
- Can an interrupted task resume without starting over?
- Can multiple agents share a durable task record safely?

### F. Intelligence and adaptability
- Model independence and model choice.
- Tool discovery and dynamic invocation.
- Planning, decomposition, delegation, and replanning.
- Memory and context management.
- Self-evaluation and result verification.
- Ability to learn from previous outcomes without corrupting trusted records.
- Ability to create or compose new actions.
- Human-readable and machine-readable operating contracts.
- Support for multiple models, specialized agents, and independent research branches.

### G. Reliability and quality
- Availability/SLA, status history, incident history, and support.
- Error handling, retries, timeouts, observability, and recovery.
- Testability and deterministic behavior where needed.
- Documentation quality and examples.
- API stability, versioning, deprecation policy, and changelog.
- Reproducibility, auditability, and evidence quality.
- Real-world performance and independent evaluations.
- Failure modes and blast radius.
- Ability to verify an operation through an independent readback.

### H. Security, privacy, and governance
- Authentication, authorization, least privilege, and scoped tokens.
- Secret storage and rotation.
- Tenant isolation, sandboxing, filesystem boundaries, and network egress controls.
- Data ownership, retention, deletion, training use, and jurisdiction.
- Encryption in transit and at rest.
- Prompt injection, tool poisoning, credential leakage, memory poisoning, and supply-chain risks.
- Human approval requirements for sensitive or irreversible actions.
- Audit trail, provenance, incident response, and revocation.
- Whether untrusted content can influence actions or policies.
- Trustworthiness of provider, source, maintainer, package, and dependencies.

### I. Economics and sustainability
- Free tier and exact limits.
- Monthly baseline cost and marginal cost per task.
- CPU/GPU time, memory time, storage, bandwidth, requests, tokens, egress, and idle charges.
- Credits, expiry, trial restrictions, and overage behavior.
- Billing thresholds and accidental-spend risks.
- Minimum paid tier and required payment method.
- Open-source/self-hosting costs and maintenance burden.
- Cost predictability under retries, loops, and agent concurrency.
- Opportunity cost compared with existing resources.
- Whether the service can be used only when needed and stopped afterward.

### J. Extensibility and leverage
- Can we add tools, adapters, plugins, scripts, skills, and agents?
- Can we expose one universal interface over many operations?
- Can capabilities be chained into workflows?
- Can it generate or register new actions?
- Does it have an ecosystem, marketplace, registry, community, or reusable modules?
- Can we fork, modify, self-host, or replace it?
- Does it become more useful as we add other components?
- Does it create a reusable foundation or a one-off solution?

### K. Strategic fit
- Does it support the model/provider-independent SUPEROBJECT?
- Does it reduce dependence on one platform or account?
- Does it advance intention → execution → verification?
- Does it minimize user involvement?
- Does it use resources already paid for or connected?
- Does it preserve the user's control over data, code, and infrastructure?
- Can it support future phone, cloud, local, and edge nodes?
- Is it a foundational capability, an optional module, or a distraction?
- Does it unlock combinations that are more valuable than the component alone?

## Search strategy: avoid tunnel vision

Every research cycle should use multiple search directions:

- **Outcome-first:** start with things the user wants done; find all ways to accomplish them.
- **Capability-first:** discover what new operations and resources exist, then identify uses.
- **Interface-first:** search APIs, MCP servers, CLIs, SDKs, registries, and protocol adapters.
- **Infrastructure-first:** search compute, storage, networking, browsers, runtimes, devices, and deployment.
- **Open-source-first:** inspect GitHub projects, licenses, self-hosting paths, releases, issues, and community health.
- **Commercial-first:** inspect hosted services, free tiers, trials, and managed infrastructure.
- **Standards-first:** follow protocols, standards bodies, security guidance, and interoperability work.
- **Research-first:** inspect papers, benchmarks, labs, technical reports, and prototypes.
- **Failure-first:** identify our current bottlenecks and search for alternative mechanisms, not just alternative vendors.
- **Combination-first:** find systems that become powerful when composed.
- **Analogical:** look at how adjacent fields solve similar problems—distributed systems, operating systems, robotics, databases, security, networking, and industrial automation.
- **Contrarian:** actively seek overlooked, unfashionable, small, local, low-cost, and non-AI technologies.
- **Change-first:** monitor releases, pricing changes, free-tier changes, deprecations, acquisitions, outages, and new integrations.

## Discovery workflow

1. Define the desired outcome or capability gap.
2. Search across multiple source types and providers.
3. Record candidates before ranking them.
4. Resolve each candidate into its underlying capabilities and interfaces.
5. Inspect primary documentation, API schemas, pricing, terms, changelogs, and repository health.
6. Identify the lowest-friction access route.
7. Check for an already-connected route before proposing new setup.
8. Compare alternatives and combinations.
9. Run a bounded, reversible test when access permits.
10. Verify the result independently.
11. Record cost, limits, failures, and actual user intervention.
12. Update the registry, evidence, confidence, and next review date.
13. Revisit rejected candidates when their constraints or our needs change.

## Evidence and freshness model

Every claim must carry:
- evidence label: observed / user-stated / inferred / hypothesis / unknown;
- source URL or exact local artifact;
- source type and publisher;
- date published or updated, when known;
- date checked;
- verification method;
- scope and limitations;
- confidence;
- next review date;
- supersedes / superseded-by links when applicable.

Use primary sources first: official documentation, API references, pricing pages, terms, release notes, repositories, standards, and benchmark artifacts. Independent tests and community reports add context but do not replace primary evidence.

Suggested review cadence:
- Pricing, free tiers, quotas, terms, availability: every 7–30 days, and before use.
- API schemas, integrations, protocols, SDKs: every 30–60 days or after release alerts.
- Security advisories and critical vulnerabilities: as soon as detected.
- Project activity, releases, maintainers, issues: every 30–90 days.
- Stable standards and foundational concepts: every 6–12 months or when a new edition appears.
- Actual deployments and connected-account access: verify at the moment of use.

A review date is a reminder to re-check, not proof that information remains current.

## Scoring and selection

Do not collapse all value into one opaque score. First apply hard gates:
- legal and authorized access;
- security acceptable for the intended data/action;
- user intervention within the agreed operating rule;
- cost within explicit budget;
- minimum technical feasibility.

Then score 0–5 (unknown is not zero) across:
- capability leverage;
- breadth and composability;
- access friction;
- performance;
- reliability;
- persistence;
- interoperability;
- model/provider portability;
- security maturity;
- observability and verification;
- cost efficiency;
- ecosystem and extensibility;
- strategic fit.

Record the evidence behind each score. Use weights only for a specific decision and make weights explicit. A candidate can be valuable even if it is not selected now.

## Registry entities

The atlas should eventually maintain linked records for:
- providers and products;
- capabilities and outcomes;
- actions and tools;
- APIs, protocols, and interfaces;
- execution resources and environments;
- models and agents;
- datasets and knowledge sources;
- integrations and dependencies;
- plans, quotas, and prices;
- experiments and verification evidence;
- risks, constraints, and failure modes;
- decisions, combinations, and opportunities.

Do not treat provider, product, capability, action, and integration as interchangeable concepts.

## Initial hypotheses

1. A small number of composable control-plane, execution, action, persistence, and verification components can provide more leverage than a large collection of disconnected products.
2. Existing connected accounts and tools may already provide enough access to build a first useful system without new subscriptions.
3. The most valuable capability may be the ability to discover and compose capabilities dynamically, not any single model or platform.
4. A portable registry and adapter layer can reduce provider lock-in.
5. User intervention can be minimized by searching for alternate access routes and automating reversible setup, while preserving explicit approval for credentials, payments, sensitive data, and irreversible actions.

These are hypotheses, not findings.

## Initial verified observations

- The existing GitHub Garage repository contains a Research Observatory with a JSON registry, Markdown records, and a static dashboard.
- The connected Vercel account exposed sandbox creation and command execution. A temporary 1-vCPU/2-GB sandbox successfully executed shell commands and read/wrote a file; it was stopped and deleted after the test.
- The existing Workshop Gateway's public `/api/status` and `/api/projects` routes responded, while `/api/mcp` returned 404 in the inspected deployment. The source/deployment discrepancy remains to be reconciled.
- Cloudflare publishes managed MCP endpoints and an Agents SDK documentation ecosystem. Account authorization and actual use remain untested.
- The connected account exposes multiple existing development, hosting, research, and automation integrations. Tool availability is not proof that each provider account or action is authorized.

## Open questions

1. Which capabilities can the current connected accounts provide without new setup?
2. What is the cheapest durable execution environment that can run scheduled work?
3. Should Cloudflare Agents be the control plane, or is an existing runtime simpler?
4. Can Upstash Box or another free agent-computer service be accessed without user setup?
5. Which action ecosystem gives the best breadth, cost, security, and callable interface?
6. What is the best provider-neutral schema for capability and action definitions?
7. How should capabilities be discovered, health-checked, permissioned, and revoked dynamically?
8. How can the system verify external effects rather than trust agent success messages?
9. How should phone, local computer, cloud computer, and edge resources be represented as nodes?
10. What should be automated continuously, and what should remain on-demand?
11. How do we avoid hidden charges, credential sprawl, and dependency lock-in?
12. Which overlooked non-AI systems could solve problems more simply?

## Next actions

1. Populate the capability catalog with all currently connected resources and previously researched candidates.
2. Reconcile the Workshop Gateway deployment with its repository.
3. Compare Cloudflare Agents, Vercel Sandbox, and Upstash Box using the same test workload and cost model.
4. Test one broad action ecosystem, beginning with Activepieces' actual API/MCP availability and free-tier limits.
5. Add source freshness and review dates to every catalog record.
6. Run a weekly capability-discovery scan and update the atlas only when new evidence or material changes appear.

## Decision rule

The goal is not to collect the largest number of services. The goal is to maximize useful, verifiable outcomes per unit of money, time, complexity, risk, and user attention.

**North star: Discover more possibilities; require less from the user; verify what actually works.**
