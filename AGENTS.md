# Agent navigation and hard boundaries

Read [vision](docs/architecture/vision.md) and
[research plan](docs/research/management-reuse-plan.md), then the central
[Engineering Quality Standard](https://github.com/agent-teams-ai/.github/blob/main/docs/engineering-quality-standard.md),
[ecosystem vision](https://github.com/agent-teams-ai/.github/blob/main/docs/architecture/ecosystem-vision.md)
and [repository bootstrap](https://github.com/agent-teams-ai/.github/blob/main/docs/repository-admission.md#new-repository-bootstrap).

- No duplicate SaaS/self-hosted common frontend, SDK, logic, modules or
  authority store. One semantic owner per capability.
- Open Management must not depend on private Platform code, hosted accounts,
  commercial entitlements or SaaS endpoints.
- Reconcile any overlapping accepted Platform/Orchestrator ownership before
  implementing that slice. Use explicit successor decisions and migration;
  preserve independent accepted work and historical ADRs.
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
