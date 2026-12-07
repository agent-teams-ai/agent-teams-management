# Agent navigation and hard boundaries

**Live-update-first:** before applicable module design, implementation or review,
read the [organization rule and maintained executable examples](https://github.com/agent-teams-ai/.github/blob/main/docs/engineering-quality-standard.md#live-update-first-start-here).
Check their current source, contracts and qualification before using them.

Read [vision](docs/architecture/vision.md) and
[research plan](docs/research/management-reuse-plan.md), then the central
[Engineering Quality Standard](https://github.com/agent-teams-ai/.github/blob/main/docs/engineering-quality-standard.md),
[ecosystem vision](https://github.com/agent-teams-ai/.github/blob/main/docs/architecture/ecosystem-vision.md)
and [repository bootstrap](https://github.com/agent-teams-ai/.github/blob/main/docs/repository-admission.md#new-repository-bootstrap).

- Product-neutral foundation is the owner direction (2026-12-02). Agent Teams
  is a consumer, not a dependency. Neutral contracts, domain/application code,
  published artifacts, admin UI and examples must not require Agent Teams
  product types, branding, hosted endpoints or business policy. Agent Teams
  integrations and final product composition belong to the consuming owners.
- Use [UI Foundation](https://github.com/agent-teams-ai/ui-foundation) for
  qualified neutral presentation mechanisms; keep administration-specific
  UI and headless behavior here. [Agent Teams Frontend](https://github.com/agent-teams-ai/agent-teams-frontend)
  consumes these optional surfaces; no product shell or reverse dependency.
- Use the portable Docs Protocol and local checks in [BOOTSTRAP](BOOTSTRAP.md).
  Managed organizational admission remains a separate, optional integration;
  never copy another consumer's managed receipt or claim unexecuted evidence.
- No duplicate SaaS/self-hosted common frontend, SDK, logic, modules or
  authority store. One semantic owner per capability. Other applications may
  use only the applicable modules without importing unrelated features.
- Reuse Application Primitives, Identity, Get Modular, Sync Foundation and
  extension mechanisms only where their existing owner contracts fit. No
  second module engine, sync system, identity platform, or catch-all toolkit.
- Qualify portable artifacts in two independently wired consumers with
  materially different resource models; at least one must need no Agent
  Teams-specific code. The Agent Teams self-hosted distribution is a product
  composition candidate, not a dependency of Management.
- Open Management must not depend on private Platform code, hosted accounts,
  commercial entitlements or SaaS endpoints.
- Follow the [cross-product convergence review](docs/architecture/vision.md#cross-product-architecture-convergence-review--2026-12-03) and [joined first product journey](docs/research/management-reuse-plan.md#joined-first-product-journey--2026-12-03). Keep Agent Teams-specific project lifecycle outside neutral Management; the existing Platform owner remains authoritative until a reviewed handoff. Do not create a new distribution/authority registry or block unrelated work on speculative profiles.
- Reconcile any overlapping accepted Platform/Orchestrator ownership before
  implementing that slice. Use explicit successor decisions and migration;
  preserve independent accepted work and historical ADRs.
- OpenFGA is an optional infrastructure adapter, not a Management domain dependency or a compulsory process. Use the official SDK and upstream server; preserve provider-neutral public contracts, product-owned resource semantics and qualified composition. See [OpenFGA placement](docs/architecture/authority-and-product-boundary.md#openfga-placement--adapter-external-engine-and-model-ownership-2026-12-02). Do not create another IAM repository or preemptively split provider mechanics.
- Keep replaceable Authority Provider ports and owner-local business
  invariants; no mandatory global proxy or generic governance engine.
- Identity owns authentication integration, product authority owns grant
  facts, Orchestrator owns collaboration/operational policies, Runtime owns
  technical enforcement. Fully Local requires no unused enterprise services.
- Follow library-first, FMS v1.1 and applicable Get Modular adoption after
  explicit repository admission. Separate independently consumed contracts
  and implementation; private cohesive features need not be separate packages.
- Research existing mechanisms before choosing frontend, plugin, IAM or
  persistence tooling. No speculative empty packages or duplicate framework.
- Compare options with complexity, reliability and confidence /10 and scoped
  LOC; critique at least twice, then qualify exact artifacts and E2E scenarios.
- This documentation checkpoint is not production bootstrap or authorization
  for implementation. License and exact contracts remain undecided.

Research evidence belongs in Engineering Research; decisions belong to the
semantic owner. Do not silently change protected branches, accepted decisions,
dependency pins or qualification status.

<!-- agent-teams-docs:route/v1 begin -->
Use [.agents/skills/docs-authoring/SKILL.md](.agents/skills/docs-authoring/SKILL.md) for documentation.
<!-- agent-teams-docs:route/v1 end -->
