# Agent Teams Management

Open management and administration layer shared by Agent Teams SaaS and
independent self-hosted installations.

## Product direction

Management provides the common product-administration capabilities that must
not be duplicated between the commercial Agent Teams Platform and standalone
deployments. It is a logical product boundary, not a requirement for another
always-running microservice.

- **Platform:** commercial customer relationships, subscriptions, entitlements,
  billing and managed delivery.
- **Management:** common administration, product authority, membership,
  invitations, roles, grants, revocation and tenant administration.
- **Orchestrator:** collaboration, organizational structures, Teams, Tasks,
  Runs, operational policies and consumption governance.
- **Runtime:** provider execution, technical permissions and containment.
- **Identity:** account identity and authentication integration.

Managed and self-hosted compositions should reuse the same open modules,
contracts, SDKs, headless client logic and compatible administrative UI.
A configurable self-hosted shell is provided by the target product direction;
the commercial shell adds only SaaS-specific capabilities.

## Start here

- [Architecture vision and ownership boundaries](docs/architecture/vision.md)
- [Authority and product boundary review (proposed)](docs/architecture/authority-and-product-boundary.md)
- [Research and qualification plan](docs/research/management-reuse-plan.md)
- [Agent instructions](AGENTS.md)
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
