# Agent Teams Management

Product-neutral, reusable management and administration foundation for
applications, including Agent Teams SaaS, Agent Teams self-hosted and other
independent consumers.

## Product direction

Management provides independently consumable product-administration
capabilities, contracts, SDKs and optional UI. Agent Teams is a consumer, not a
mandatory domain, deployment, identity, or dependency. A consumer selects only
its required capabilities. Management is a logical capability owner, not a
requirement for another always-running microservice. See the [product-neutral
foundation and distribution boundary](docs/architecture/vision.md#product-neutral-foundation-and-product-distribution).

The Agent Teams integration uses the following product boundaries:

- **Platform:** commercial customer relationships, subscriptions, entitlements,
  billing and managed delivery.
- **Management:** common administration, product authority, membership,
  invitations, roles, grants, revocation and tenant administration.
- **Orchestrator:** collaboration, organizational structures, Teams, Tasks,
  Runs, operational policies and consumption governance.
- **Runtime:** provider execution, technical permissions and containment.
- **Identity:** account identity and authentication integration.
- [UI Foundation](https://github.com/agent-teams-ai/ui-foundation): neutral UI
  primitives and optional renderer adapters; Management consumes only the
  relevant qualified packages.
- [Agent Teams Frontend](https://github.com/agent-teams-ai/agent-teams-frontend):
  product Web/Desktop/Mobile clients, Workspace and host composition; consumes
  Management SDK and functional admin UI without a reverse dependency.

Managed and self-hosted compositions should reuse the same open modules,
contracts, SDKs, headless client logic and compatible administrative UI.
A product-owned self-hosted distribution is the intended composition route;
it assembles the open capabilities and product adapters into a default
customizable shell and supported installation. The commercial shell adds
only SaaS-specific capabilities. Neither shell defines a second authority.

## Start here

- [Documentation catalog](docs/README.md)

- [Architecture vision and ownership boundaries](docs/architecture/vision.md)
- [Authority and product boundary review (proposed)](docs/architecture/authority-and-product-boundary.md)
- [Research and qualification plan](docs/research/management-reuse-plan.md)
- [Agent instructions](AGENTS.md)
- [Repository bootstrap and Docs Protocol](BOOTSTRAP.md)
- [Organization engineering rules](https://github.com/agent-teams-ai/.github/blob/main/docs/engineering-quality-standard.md)
- [Organization ecosystem vision](https://github.com/agent-teams-ai/.github/blob/main/docs/architecture/ecosystem-vision.md)

## Status

Architecture-definition phase. Product direction was selected by the owner on
2026-12-02; this repository has no production implementation or qualified
deployment profile yet. Detailed ownership changes, IAM contracts, exact package
layout, UI technology and deployment topology remain subject to research and
owning decisions. Existing accepted Platform and Orchestrator decisions remain
in force until explicitly superseded.

Production bootstrap must follow the organization
[new repository admission policy](https://github.com/agent-teams-ai/.github/blob/main/docs/repository-admission.md#new-repository-bootstrap).
Do not treat this documentation checkpoint as completed admission, a license
selection, a stable public API or an implementation assignment.

## Paradev implementation reference (2026-12-02; advisory)

[Central source-pinned research dossier](https://github.com/agent-teams-ai/engineering-research/blob/bac02d07ee3bce3a0b4b2efd318ce0510c9597e7/docs/competitors/competitor-watchlist.md#paradev-targeted-source-audit-2026-12-02) (PD-04–06/09/11/15/16). Remote-host and installation UX, operational visibility, administration and cross-device access. Compare existing product-neutral Management and independent end-user client boundaries; do not introduce a mandatory process, provider or UI stack.

Reference only: inspected source and documented claims, no executed competitor benchmark or adoption. Reconcile current owner evidence, existing contracts and counterexamples before considering a change; no new implementation is authorized by this link.
