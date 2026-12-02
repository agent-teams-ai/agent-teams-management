---
id: architecture.vision
type: architecture
status: proposed
owner: "management/maintainers"
summary: Product-neutral administration, authority, and reuse boundaries.
---

# Management vision and ownership boundaries

**Status:** product direction accepted by the owner on 2026-12-02. Tactical
context ownership, public contracts, packages, process topology, UI stack and
migration are not yet accepted. This is the initial Management owner record,
not a superseding Platform ADR.

## Product boundaries

Management is a product-neutral open administration foundation for Agent
Teams and other independent applications. SaaS and self-hosted reuse the same
qualified capabilities. Group repositories by cohesive semantic responsibility;
Product Authority is a Management capability, not an extra mandatory repository
or service. This owner-selected direction (2026-12-02) extends the earlier
Agent Teams reuse decision; it changes no accepted tactical owner or contract.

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
| Tenant administration, lifecycle and coarse admission; optional common project administration | Management candidates; product-specific project preparation stays with the product; reconcile current Platform and Orchestration Scope ownership before transfer |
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

## Product-neutral foundation and product distribution

The owner selects product neutrality and foundation-first design, not just
reuse between two Agent Teams shells. Agent Teams is the intended product
consumer, not the domain on which reusable Management depends. Other projects
must be able to select only the common features they need without bringing
agents, tasks, projects, runtime, billing, a global account service or an
Agent Teams-specific database model into their dependency closure.

| Boundary | Owns | Must not own |
| --- | --- | --- |
| Neutral Management | Cohesive common administration semantics: authority-realm principal bindings, explicit membership/invitations, scoped grants/roles/delegation/revocation, applicable administrative owner and tenancy lifecycle, their durable state, SDKs and optional UI | Agent Teams Team/Task/Run/AgentProfile or product-specific project lifecycle, billing, provider execution, product placement, universal policy language |
| Consumer contract and adapters | Feature-owned action/resource vocabulary, scope bindings, business restrictions, product-specific administration and UI contributions | A second common membership/grant ledger, or a bypass of server-side authorization |
| Product frontend | Agent Teams Workspace, shared product UI and Web/Desktop/Mobile shells | Backend business state, duplicated neutral administration features or commercial-only policy |
| Product distribution/composition | Final release composition, compatible artifacts, selected infrastructure, install/update/backup and deployment configuration | A second frontend source tree, copies of domain state or a duplicate Orchestrator or Management implementation |

Management may own a real shared domain where its semantics are genuinely
the same, not just helpers. A consumer supplies opaque typed resource/scope
references and the narrowly defined action vocabulary under explicit
versioned contracts. The common mechanism owns grants and evaluates their
applicable facts; the consuming product owns resource existence, lifecycle,
business meaning and operation invariants. Do not export an unbounded
generic entity/CRUD/policy engine or force every consumer into one tenant,
project, employee or organization model. Separate independent capabilities
and qualify their dependency closure. If a feature is Agent Teams-specific,
keep its implementation/adapter in its product owner or the product
integration; use a separate public extension only where a real reusable
boundary is demonstrated.

The existing proposal to move common administrative ownership and potentially
ProductProject from Platform needs this neutrality filter. A portable
administrative project feature is optional and only justified by equivalent
semantics and concrete independent consumers; Agent Teams-specific project
preparation and Orchestrator scope mapping remain product-owned integration.
Any actual transfer preserves current invariants, one mutation owner, atomic
creation, migration and accepted successor ADRs. No universal mandatory
Project aggregate, no speculative abstraction, and no duplicated owner.

### Product assembly (proposed repository boundary)

Prefer a dedicated open Agent Teams distribution/composition owner, with
working name `agent-teams-self-hosted` (or a wider product distribution
repository if the same owner also assembles Fully Local clients). This is a
proposed boundary/name, not authorization to create or rename a repository.
Reuse the existing client and deployment-profile decisions before selecting
the exact path. It owns default self-hosted setup, exact compatible release
manifest, deployment wiring, installation, upgrades and product E2E. It
packages the common Web artifact or reproducibly composes the same public
frontend modules owned by Agent Teams Frontend. It consumes compatible
Management, Orchestrator, Runtime and foundation artifacts, but does not
implement a second frontend shell or those products' domain logic. Native Fully Local remains separately qualified; no mandatory
enterprise IAM or cloud fallback.

Commercial Platform composes the same feature-level UI and public client
packages, adding SaaS billing, customer and managed-service features. A common
shell mechanism or design system can be shared when renderer/semantics fit;
keep its owner separate from product-specific navigation, branding, runtime
privileges and host state. The initial template should be usable with minimal
configuration; a customer can customize declared contributions without
forking modules. Get Modular handles applicable composition; Extension
Foundation and LMU own their qualified extension/update concerns. Management
must not invent parallel composition, plugin, installation or update systems.

Other products can embed only membership/roles or another cohesive Management
capability, or compose a separate qualified authority host and admin UI under
their own trust/storage. Neither adoption style requires the Agent Teams
distribution, Platform, Orchestrator or Runtime. Examples such as Review
Router and GetTok are candidate consumers, not an instruction to migrate
them. Existing independent owner libraries, including
[Application Primitives](https://github.com/agent-teams-ai/application-primitives),
[Sync Foundation](https://github.com/agent-teams-ai/sync-foundation),
[Identity](https://github.com/agent-teams-ai/identity) and
[Get Modular](https://github.com/agent-teams-ai/get-modular), retain their
responsibilities; reuse their qualified mechanisms rather than absorb them.

Keep the existing `agent-teams-management` repository identity for now.
A neutral public name (e.g. `management-foundation`) and namespace may be
evaluated before first public release. No rename, license selection,
package identity or frontend technology is decided by this direction.

### Owner-selected frontend repository boundaries (2026-12-02)

The owner selects `agent-teams-frontend` (replacing the earlier working name
`agent-teams-clients`) and a separate, product-neutral `ui-foundation`.
The repository boundaries are strategic decisions. Both public repositories
now exist and contain their own initial documentation; neither is admitted or
qualified for production by this record.

- [**UI Foundation**](https://github.com/agent-teams-ai/ui-foundation/blob/main/docs/architecture/vision.md): independent reusable presentation primitives, accessible
  interaction behavior, design tokens and compatible renderer adapters.
  Consumers can select only the packages they need. No dependency on Agent
  Teams, Management, a specific product backend, business entities or private
  packages. Prefer qualified existing libraries; do not recreate a general
  component framework or universal renderer.
- **Management:** common administration semantics, SDKs, optional headless
  interaction logic and compatible functional admin UI modules, using UI
  Foundation where appropriate. Do not absorb generic widgets or Agent Teams
  Workspace screens.
- [**Agent Teams Frontend**](https://github.com/agent-teams-ai/agent-teams-frontend/blob/main/docs/architecture/vision.md): product-owned shared feature UI and client logic,
  Workspace, target selection and Web/Desktop/Mobile application shells.
  Consume public owner SDKs and the optional neutral UI/Management modules;
  backend products do not import the frontend. One shared Web source base for
  managed and standalone; desktop/mobile rendering and native privileges have
  separate compatibility evidence. Keep CLI ownership unchanged.
- **Platform:** commercial UI contributions and SaaS composition; never fork
  common frontend features. The self-hosted distribution packages the common
  frontend and selected compatible backend artifacts; it does not own another
  product UI.

The exact package graph, existing UI libraries, renderer(s), design system,
navigation/extension contracts and distribution name remain M3–M6 research.
Qualify the same neutral artifact in independent consumers with no Agent Teams
dependency and prove actual supported renderer compatibility; a common
headless contract does not imply a shared binary or identical native rendering.
See the [client and settings research refinement](../research/management-reuse-plan.md#client-settings-and-distribution-boundary).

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

OpenFGA is an optional server-side adapter beside Management's domain, not
an imported dependency of its core or client SDK. Deploy the upstream server
under the installation owner's infrastructure boundary. Product owners own
their resource/action contributions; composition binds the qualified model
and store. See [OpenFGA placement](authority-and-product-boundary.md#openfga-placement--adapter-external-engine-and-model-ownership-2026-12-02).
No separate repository or compulsory FGA process is selected.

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
