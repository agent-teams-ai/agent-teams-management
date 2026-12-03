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
| Shell composition and deployment-specific presentation | Agent Teams Frontend owns the common product shell; open product integration/distribution and commercial Platform compose it; exact release owner and layout under research |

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

Prefer one open Agent Teams product integration and distribution owner,
with separate product-specific feature packages and thin composition roots.
The [convergence review](#cross-product-architecture-convergence-review--2026-12-03)
refines the earlier working name `agent-teams-self-hosted` toward a shared
product owner, e.g. `agent-teams` or `agent-teams-product`. This is a proposed
boundary/name, not authorization to create or rename a repository.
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

## Cross-product architecture convergence review — 2026-12-03

Status: consolidated owner-selected strategic direction plus reviewed candidate
refinements. This is not a claim of implemented, qualified or superseding
tactical contracts. The existing
[organization ecosystem vision](https://github.com/agent-teams-ai/.github/blob/main/docs/architecture/ecosystem-vision.md)
and [evolution-readiness guide](https://github.com/agent-teams-ai/.github/blob/main/docs/architecture/evolution-readiness.md)
remain the organization-level routes. This section closes ambiguities at the
Management/product/frontend composition seam; do not create another global
architecture standard or repeat the existing
[decade-scale follow-through](https://github.com/agent-teams-ai/engineering-research/blob/main/docs/studies/decade-scale-architecture-follow-through-2026-11-28.md).

### Consolidated target and the missing product-integration owner

The selected direction is independently consumable foundations, one semantic
owner and one authority for each fact, public contracts and composition at
the consuming host. Avoid both a monolith and mandatory distributed services.
A repository boundary is not a process, an availability dependency or an
authorization boundary. Optional means a capability/implementation is not
needed for a particular profile; it never means a required permission check
may be omitted or fail open.

| Boundary | Owns | Must not depend on / own |
| --- | --- | --- |
| UI Foundation | Neutral reusable interactions, accessibility, tokens and renderer-compatible primitives | Any product domain, auth provider or backend SDK |
| Identity | Authentication and provider-neutral account/binding mechanisms; independently deployable account service where selected | Membership/grant or commercial authority; compulsory hosted accounts for standalone |
| Management | Neutral scoped administration, membership/grant lifecycle, optional server-side OpenFGA adapter and admin UI/SDK | Agent Teams-specific ProductProject preparation, Orchestrator/Runtime internals, private Platform, product shell |
| Orchestrator | Semantic organization, collaboration, Work/Run and operational policy, realized orchestration scope; consumer-owned replaceable authority ports | A mandatory commercial or Management service, product identity/grant ledger, UI renderer |
| Runtime | Technical execution, permission/custody, fencing and physical outcome | Human membership, commercial or orchestration business policy |
| Frontend | Common Agent Teams feature UI, Web/Desktop/Mobile shells and target-bound client state | Backend business truth, provider admin credentials, private Platform dependencies |
| Open Agent Teams product integration/distribution (recommended new logical owner; repository name not yet accepted) | Product-specific shared lifecycle and integration modules, typed cross-product adapters, product composition, compatible distribution release and end-to-end journey | Neutral foundation implementation, duplicated Orchestrator/Runtime state, SaaS-only business policy |
| Platform | Commercial account/agreement, entitlements, managed placement, hosted infrastructure and SaaS-only UI | A second open product lifecycle or shared admin/frontend implementation |

The earlier preference for a thin self-hosted distribution remains valid for
the installer/release composition itself. Source review of Platform's
ProductProject slice reveals a distinct need: Agent Teams-specific product
administration that is required by both hosted and standalone compositions.
It is not a generic Management capability and cannot live exclusively in
closed Platform. Prefer **one open Agent Teams product owner** with separate
cohesive product-administration feature and composition/distribution entrypoints,
rather than create a repository per profile or bury business authority in an
installer. Working repository name `agent-teams` (or `agent-teams-product`).
This is a recommendation for a logical owner, not repository creation or a
transfer of existing authority. The later [physical placement review](../research/management-reuse-plan.md#product-repository-placement-and-user-entrypoint--2026-12-03)
compares retaining the selected separate Frontend repository plus an open
product repo with broadening the still documentation-only Frontend into one
open Agent Teams product workspace. Prefer the latter if the owner agrees;
keep the existing repository identities until explicit selection. Both keep
separate feature/SDK/client/composition boundaries and the independent neutral
foundations. Split a physical repository later only for demonstrated
ownership, release, toolchain or trust needs; no duplicate implementation.

A pure standalone Orchestrator remains a separate useful product and does
not require this Agent Teams application layer. A standalone **Agent Teams
product** is a composition that includes the common product lifecycle,
Frontend and the selected applicable backend modules. Distinguish the two
in UX, documentation and package dependency closure. Do not require all
independent consumers of Management to adopt the Agent Teams composition.

Preserve the current accepted Platform ADR-0007/0008 and Orchestrator ADR-0080
until reviewed successor decisions identify the single ProductProject owner.
Keep the existing atomic project/denied admission/receipt/process/outbox
commit, stable IDs, explicit readiness and retirement evidence together.
Move the cohesive capability only after compatible mapping, ownership transfer
and conformance are agreed. Do not scaffold a competing registry now.
See the [source-based comparison](authority-and-product-boundary.md#productproject-concrete-boundary-review-of-the-existing-first-slice).

### Critical convergence checks (delta to existing owner plans)

| Priority | Risk / required invariant | Owner and next falsifier |
| --- | --- | --- |
| P0 | Cross-product lifecycle gap: no common open ProductProject owner yet; do not copy Platform's admitted slice into Management or the distribution | Platform/Orchestrator owners + open product integration candidate; preserve atomic creation, idempotent replay, independent local realized scope and composite readiness; prove same common product package in managed and standalone |
| P0 | Adapter choice vs authority continuity: same hostname, model version, revision number or valid login is not proof of same authority incarnation. No automatic switch to another authority on outage | Identity D3/D8, OD-012, Management; separate issuer changes, implementation/replica changes, realm/store/model binding and actual authority transfer; freeze affected new admission on unresolved continuity |
| P0 | Authorization consistency across independent owners: current resource life/epoch and grant evidence must match at the actual receiving operation, not just at UI or ingress. A revoked grant is not a runtime stop receipt | Management M2, Orchestrator ADR-0079/0080, Runtime; real delayed projection, revoke/regrant, lost reply, actor/target binding, restored state and late effect scenarios; product owns admission and cutoff |
| P0 | Tenant isolation at all disclosure paths: list/count/search/realtime, memory/retrieval, exports and cached/offline data, not merely mutations | Existing OD-012/019 and Sync Foundation/feature owners; application checks and qualified scoped persistence defense in depth; no data to browser/model before authorization; close affected streams and invalidate scoped projections |
| P0 | One independently usable artifact is not one mandatory installation; provider-specific code, renderer types and managed commercial packages must not enter neutral closure | M1–M6, frontend/UI owners; pack/install without workspace links into two different consumers; no hosted network for standalone/local qualification; prove supported renderer and authority choices separately |
| P0 | Upgrade compatibility is semantic and operational, not only semver or TypeScript types | Product distribution + existing SDK/LMU/GM/Extension Foundation owners; exact compatible release composition; old client/new server and supported inverse, pending commands/outbox, rollback without reviving revoked or erased state; no fleet-wide lock |
| P1 | Common UI must not require one native renderer, nor grow into a second plugin framework | Frontend/UI Foundation/LMU; start with real dialog/form and protected admin flow, Web + compatible Desktop first; native Mobile headless/transport separately; explicit bounded typed UI contributions, host controls trust |
| P1 | Operator-facing usability: desired versus observed/applicable settings, partial readiness, unavailable authority and unknown operation outcomes must remain distinct | Owner SDK and product shell; one actionable status view per owner fact, stable typed outcomes and safe recovery; no global mutable Settings or audit truth |
| P1 | Portability of data and install: public source is not a complete self-hosted offering. Explicit licensing, supported exact release, dependency/license closure, backup/restore and upgrade ownership | Actual product distribution and library release owners; choose licenses before production publication, test public-only installation and restore; no claim of current license or supported deployment |

Existing architecture already explicitly addresses most of these invariants:
OD-012's 18 selected IAM directions, ADR-0079/0080's authority/cutoff and
scope/disposition boundaries, product/owner idempotent operations, and
Central evolution readiness. The audit does **not** establish that the
current implementation is broken in all these places, nor that these
invariants are already demonstrated. The specific current ownership
inconsistency and unassigned assembly owner are documented deltas; other
rows are acceptance risks to close within the existing owner routes.

### Two critical reviews and growth strategy

1. **Architecture/DX:** a dedicated product integration owner avoids leaking
   Agent Teams resource types into Management or building separate SaaS and
   standalone lifecycle implementations. Conversely it can become a catch-all
   if it absorbs neutral mechanisms, collaboration or commercial policy.
   Keep its first feature narrow, separate feature packages from assembly,
   use real public contracts, and preserve independently useful products.
   Do not establish an abstract global admin API, compulsory service mesh,
   plugin DSL or universal frontend renderer. A shared package for actual
   common semantics is better than multiple wrappers; a process boundary
   requires real isolation, lifecycle or load justification.
2. **Security/failure/evolution:** a replaceable provider must not silently
   replace logical authority; OpenFGA consistency is only within its own
   store, PostgreSQL RLS is not a complete application isolation guarantee
   (including privileged/table-owner access), offline edits cannot authorize
   themselves, and a deployment receipt is not a proof of all owner
   readiness. Specify receiving-side semantics and preserve exact effect
   identity, scoped invalidation, receipt continuity and independent update
   compatibility. Start bounded: one supported server composition and one
   minimal personal local profile as already planned; add scale/cells,
   enterprise SSO/custom roles, alternate providers, and live replacement
   only after the relevant profile has measured needs and conformance.
   Do not add a 100k-agent scale promise from an architecture diagram.

Primary external references checked 2026-12-03:
[OpenFGA query consistency](https://openfga.dev/blog/query-consistency-options-announcement)
(cache bypass is not external projection continuity);
[PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
(privileged and owner exceptions matter);
[Backstage frontend architecture](https://backstage.io/docs/frontend-system/architecture/)
(shell wires features; useful reference, not an adoption or replacement for GM).
Existing Research and owner decisions retain the broader source-backed
comparisons; this review does not claim executed product or competitor tests.

### Evidence and next sequence

Inspected main source snapshots: Central
[84af4b1](https://github.com/agent-teams-ai/.github/tree/84af4b1c47f30cb58cf42002495819fa5289d57d),
Platform [3fcfb91](https://github.com/agent-teams-ai/agent-teams-platform/tree/3fcfb91afdf6a66967f1130887fe2279af601576),
Orchestrator [a66e4da](https://github.com/agent-teams-ai/agent-teams-orchestrator/tree/a66e4da133044c835217fa7f573d8df6f860f2ad),
Runtime [2e4d132](https://github.com/agent-teams-ai/agent-runtime/tree/2e4d132ada51aaaf6a8e6c62e7b9f29408d88acb),
Identity [09ab944](https://github.com/agent-teams-ai/identity/tree/09ab9443ea5e12416000c7f4e3d68b21fe459e55),
Management [54e0713](https://github.com/agent-teams-ai/agent-teams-management/tree/54e0713926dfa166eb1046e9c3d5619ef782f13e),
Frontend [724e452](https://github.com/agent-teams-ai/agent-teams-frontend/tree/724e4527f31b2ee83cce7ab1388d4680d57acf40),
UI Foundation [dae72ad](https://github.com/agent-teams-ai/ui-foundation/tree/dae72ad999321b6a68c497c388ac4b247a0a1cf0).
Review is of selected owner documents, interfaces and repository trees,
not an exhaustive code audit. All three new repos at those revisions have
portable Docs Protocol 0.7.1 and successful main Documentation runs
([Management](https://github.com/agent-teams-ai/agent-teams-management/actions/runs/46974651767),
[Frontend](https://github.com/agent-teams-ai/agent-teams-frontend/actions/runs/46974630238),
[UI Foundation](https://github.com/agent-teams-ai/ui-foundation/actions/runs/46974617400)).
No production TS/TSX source observed in those three trees. Docs success
does not qualify production code, IAM, native rendering or managed adoption.

Prioritize the [joined first capability](../research/management-reuse-plan.md#joined-first-product-journey--2026-12-03)
through existing M1–M6 and owner decisions. Independently qualify real
foundations first, but do not make the first useful product path wait for
all possible foundations or all target/platform combinations. Stop adding
research layers where an actual bounded fixture can falsify the remaining
claim. No new global gate, blanket migration, production implementation,
repository creation or license selection is authorized by this record.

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
