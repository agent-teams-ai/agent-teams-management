# Management vision and ownership boundaries

**Status:** product direction accepted by the owner on 2026-12-02. Tactical
context ownership, public contracts, packages, process topology, UI stack and
migration are not yet accepted. This is the initial Management owner record,
not a superseding Platform ADR.

## Product boundaries

Management is the open administration layer common to the commercial hosted
product and independent self-hosted installations. Group repositories by
cohesive semantic responsibility; Product Authority is a Management capability,
not an extra mandatory repository or service.

```mermaid
flowchart TB
  SaaS["Commercial SaaS shell / Platform"] --> M["Open Management modules"]
  Self["Open self-hosted shell"] --> M
  M --> ID["Identity / configured authentication"]
  M --> A["Configured product authority"]
  O["Orchestrator"] --> A
  SaaS --> O
  Self --> O
  O --> R["Agent Runtime"]
  A --> F["Owner-local PostgreSQL / OpenFGA projection"]
```

The diagram denotes capability use, not a mandatory synchronous call chain.
Management may expose libraries, modules and qualified host compositions;
a module, package, process and product are different boundaries. Orchestrator
retains independent use via its replaceable Authority Provider and narrow
consumer-owned ports. No global proxy, shared business database or second
mutation authority is introduced.

| Concern | Intended owner |
| --- | --- |
| Global account and authentication integration | Identity; independently configured IdP for standalone |
| Common product principals, membership, invitations, access roles, direct grants, bounded delegation and revocation | Management candidates; one configured authority writer per realm |
| Tenant administration, lifecycle, admission and common project administration | Management candidates; reconcile current Platform and Orchestration Scope ownership before transfer |
| Commercial customer relationships, subscriptions, entitlements, payments integration, managed placement and delivery | Platform |
| Semantic organizations, departments, Team topology and mixed human/AI participation | Orchestrator |
| Tasks, Runs, approvals, agent/tool/workspace policy, risk, operational usage and budgets | Orchestrator owning contexts |
| Technical execution, permissions, custody, containment and recovery | Agent Runtime |
| Common admin UI, headless logic, SDK and contracts | Respective capability owner; Management owns its own administrative surfaces |
| Shell composition and deployment-specific presentation | Open self-hosted and commercial SaaS shells; exact owner and layout under research |

Platform ADR-0007 currently accepts seven strategic contexts: Customer
Ownership, Tenancy, Platform Identity, Access and Authority, Project Management,
Commercial Access and Deployment Management. The admitted first Project
Management slice remains in its existing scope. For any proposed change,
identify its current and target mutation owner, state, lifecycle, invariants,
API, existing code, migration and qualification. The old owner remains
authoritative until an explicit successor decision and cutover. No shadow
ledger, silent ADR supersession or duplicate implementation.

Keep CustomerOrganization, PersonalSpace, Tenant, semantic Organization,
Project, Team, Account, Principal, AgentProfile, workload actor and delegated
subject distinct. Membership, hierarchy, Team participation and Task
assignment never imply extra resource access. A person can belong to A and B;
ending A must not revoke B. A standalone customer administers its organization
without commercial onboarding. Exact standalone membership and project
administration semantics need research; do not copy the commercial customer
model blindly.

## Authentication and authority

Keycloak + OpenFGA is the existing owner-selected IAM direction pending OD-012
qualification. Keycloak authenticates; OpenFGA projects relationships for
access checks; the configured product authority's owner-local PostgreSQL is
canonical for memberships, grants, revisions and revoke history. Neither
provider owns business or commercial state. Feature owners retain operation
invariants; stale, unavailable or indeterminate required authority evidence
fails closed. Reconcile projection lag, lost responses and restore before
protected admission reopens.

Identity remains separate. SaaS operates managed infrastructure; self-hosted
uses independently configured trust, data and qualified provider adapters.
The standalone baseline has no dependency on hosted Identity or Platform.
Fully Local preserves the protected personal single-owner direction, without
mandatory enterprise IAM infrastructure. Exact IdP, FGA, role catalog,
delegation and freshness contracts remain owning decisions.

## Deployment and mandatory reuse

| Profile | Shared administration | Commercial capabilities |
| --- | --- | --- |
| Managed SaaS | Open modules with managed authority and SaaS shell | Platform |
| Standalone Self-Hosted | Same compatible open modules with customer data/trust and default customizable shell | Not required |
| Fully Local | Applicable local capabilities, no unused enterprise services | Not required |
| Future connected/BYOC/hybrid | Explicit qualified placement and authority contracts | Optional or managed per profile |

Existing owner manifests define actual profile maturity; this table adds no
qualified deployment.

**Mandatory Platform reuse gate:** before planning, coding or reviewing any
capability, identify its semantic owner and inspect Management and other
existing public contracts, SDKs, frontend modules and backend mechanisms.
Common SaaS/self-hosted semantics must have one open, independently consumable
implementation from the start. No copied domain, forked UI, duplicate SDK/client
logic, second authority or temporary SaaS-only implementation pending extraction.
Commercial policy and presentation stay in Platform. Resolve overlapping
ownership/contracts before implementing that slice; independent accepted work
may continue. Use the existing architecture/CI checks and conformance evidence,
not a new universal enforcement system.

## Reusable administration frontend

Compose reusable open feature UI modules and headless client logic against owner
SDKs: members, roles, security, settings, and relevant Orchestrator organization,
policy, budget and audit views. A default supported self-hosted template provides
useful navigation/layout defaults and evaluated branding, placement and plugin
customization. SaaS composes the same artifacts, adding commercial billing,
subscription and managed-service features only.

UI follows semantic ownership, not a rule that every UI component belongs in
Management. The server authorizes every protected operation and disclosure;
a hidden UI route is not a permission check. Open modules must not import the
commercial shell, private packages or SaaS credentials/endpoints. Reuse Web and
Desktop presentation where compatible and headless behavior/contracts for
Mobile where appropriate. Evaluate existing UI and accessibility primitives;
no universal renderer or custom plugin framework by default.

## Research and reconciliation

See [authority and product boundary review](authority-and-product-boundary.md) for the
proposed current-to-target ownership matrix, IAM and lifecycle decisions. See
[research and qualification plan](../research/management-reuse-plan.md) for
qualification work.

- [Platform ADR-0007](https://github.com/agent-teams-ai/agent-teams-platform/blob/main/docs/decisions/0007-platform-strategic-context-map-and-first-project-management-slice.md)
- [Platform-Orchestrator boundary](https://github.com/agent-teams-ai/agent-teams-platform/blob/main/docs/architecture/platform-orchestrator-boundary.md)
- [Orchestrator deployment profiles](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/architecture/deployment-profiles.md)
- [OD-012 IAM](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/open-decisions/OD-012-identity-authorization-tenant-isolation.md)
- [OD-023 organization model](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/open-decisions/OD-023-agent-organization-model.md)
- [OD-048 mixed participation](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/open-decisions/OD-048-mixed-human-and-ai-team-participation.md)
- [Identity implementation plan](https://github.com/agent-teams-ai/identity/blob/main/docs/plans/identity-service-implementation-plan.md)
- [Central direction PR #511](https://github.com/agent-teams-ai/.github/pull/511)
- [Platform reuse boundary PR #73](https://github.com/agent-teams-ai/agent-teams-platform/pull/73)

The PR links record delivery provenance, not proof of merge or separate sources
of Management tactical contracts.
