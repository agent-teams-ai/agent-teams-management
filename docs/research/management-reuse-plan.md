---
id: research.management-reuse-plan
type: study
status: proposed
owner: "management/maintainers"
summary: Research questions and qualification plan for Agent Teams Management.
---

# Management research and qualification plan

Status: planned, no implementation started. [Vision](../architecture/vision.md)
owns the accepted strategic direction. Research evidence and rejected options
belong in [Engineering Research](https://github.com/agent-teams-ai/engineering-research)
and exact decisions at their semantic owner; link them instead of duplicating.

| ID | Question | Required result |
| --- | --- | --- |
| M1 | Common vs managed domain inventory | Map Platform's seven contexts, Standalone Authority and Orchestration Scope. Compare sharing mechanisms vs transferring complete common contexts. Identify single mutation owners, lifecycle, admitted first slice, migration or retention and required successor ADRs. |
| M2 | IAM and governance | Define provider-neutral principal/role/capability and membership/grant/revoke contracts, invitations, separate customer/tenant/team relationships, bounded delegation, admin/workload identity, Keycloak/OpenFGA placement and independent trust. Qualify local single-owner mode. |
| M3 | Frontend composition | Compare reusable feature UI, headless controllers/hooks, framework-compatible vs portable behavior, route/navigation contributions, design tokens, accessibility and existing UI libraries across Web/Desktop/Mobile. Select owners, SDKs, shell and package boundaries; no universal renderer. |
| M4 | Shared mechanisms | Inventory existing SDKs, session/target selection, typed commands and queries, validation/errors, forms, pagination, audit query models, localization, configuration, event/recovery mechanisms. Share proven common semantics only; never share private stores or duplicate domain invariants in clients. |
| M5 | Self-hosted template and plugins | Prototype default admin shell and separate SaaS shell with the same packed modules. Evaluate layout/navigation/branding, extension contributions, upgrade UX, accessibility, trust/admission and permissions. Reuse qualified Get Modular, Extension Foundation and LMU mechanisms; no new framework by default. |
| M6 | Conformance and deployment | Qualify same packed artifacts in independent Hosts, one real protected admin vertical slice, revocation during active work, failure/restore, cloud unavailability, independent release compatibility and SaaS-only billing composition. Verify public dependency closure and single mutation authority. |

The [authority and product boundary review](../architecture/authority-and-product-boundary.md)
contains the initial M1/M2 ownership proposal, alternatives and critique,
primary references and concrete qualification candidates. It is a proposal,
not a tactical admission or a completed spike.

## Product-neutrality and distribution research additions

These are refinements of M1–M6, not a second program or an implementation
assignment. [The owner direction](../architecture/vision.md#product-neutral-foundation-and-product-distribution)
is accepted; exact contracts, product assembly owner and evidence remain open.

- **M1/M2:** distinguish reusable common domain behavior from Agent Teams
  product rules; compare typed resource/action contributions and consumer-owned
  bindings, not a generic entity/policy engine. Inventory exact package and
  public dependency edges. Check whether ProductProject is genuinely reusable
  or product-specific; do not impose it on other applications.
- **M3/M4:** qualify independently consumable headless SDK/UI modules with
  selectable features. Compare existing accessible admin shell/layout patterns
  and UI libraries; reuse Identity, Application Primitives, Sync Foundation,
  Get Modular and existing extension mechanisms only where qualified. Do not
  create competing shared infrastructure or a new universal renderer.
- **M5:** compare a dedicated Agent Teams distribution/composition repository
  with an existing suitable product owner. Specify shell and module wiring,
  exact release manifest, install/configuration/upgrade/recovery ownership,
  Web/Desktop reuse, standalone isolation and SaaS-only composition. Keep
  product-specific integration out of neutral packages. No repository rename,
  creation, technology selection or additional supported deployment profile
  is authorized yet.
- **M6:** test at least two independently wired Hosts with materially different
  resource/action models, at least one with no Agent Teams product code. E.g.
  a project/team-oriented fixture and an independent document/resource app
  selecting only members/roles. Build and install the same packed artifacts;
  check dependency closure, scope isolation, grant/revoke, failure/recovery,
  UI composition with independent shells and the absence of unused product
  features/services. Agent Teams product adoption later proves its actual
  SaaS and self-hosted integration under its own gates. Disposable fixture
  qualification is not real product adoption. Do not migrate Review Router,
  GetTok or other products merely to prove portability.

## Client, settings and distribution boundary

The client surface (Web, Desktop, Mobile, CLI) and backend deployment
(SaaS, Standalone Self-Hosted, Fully Local) are independent axes under the
existing [Orchestrator deployment profiles](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/architecture/deployment-profiles.md).
Do not design a second SaaS or self-hosted frontend simply because the server
is hosted elsewhere. The owner selected the separate `agent-teams-frontend`
and `ui-foundation` boundaries on 2026-12-02; see the [vision](../architecture/vision.md#owner-selected-frontend-repository-boundaries-2026-12-02).
The remaining M3–M6 details are research, not a selected renderer, new
repository authorization, production implementation or qualified profile.

### Ownership and remaining research

| Boundary | Responsibility |
| --- | --- |
| Management | Product-neutral administration SDK/contracts, optional headless member/role/settings behavior and renderer-specific reusable admin UI; no Agent Teams shell or Workspace domain |
| Orchestrator / Runtime / Identity | Owner public contracts, SDKs and qualified mechanisms; Orchestrator remains headless, no renderer dependency |
| Open Agent Teams Frontend (`agent-teams-frontend`, owner-selected) | Product-owned Workspace and orchestration feature UI, client Target selection/session adapter, local presentation state, reusable Agent Teams shell and Web/Desktop/Mobile entrypoints as qualified; consumes Management and owner SDKs |
| Commercial Platform | SaaS-only billing, entitlement and managed-service UI contributions; composes the open shell and common modules without requiring private imports from open packages |
| Open Agent Teams distribution (working name agent-teams-self-hosted or agent-teams-distribution) | Exact compatible release manifest, installation, configuration, packaging and product E2E; serves/packages the common Web artifact or a reproducible composition of the same public packages; no second frontend source or second business owner |
| Independent UI Foundation (`ui-foundation`, owner-selected) | Design tokens, accessible low-level widgets and reusable interaction mechanisms for independent consumers; compare existing libraries first, no product screens, mandatory Agent Teams dependency or universal renderer |

The product frontend and neutral UI foundation are separate selected repository
boundaries. Their owners now maintain [Frontend research](https://github.com/agent-teams-ai/agent-teams-frontend/blob/main/docs/research/frontend-plan.md)
and [UI Foundation research](https://github.com/agent-teams-ai/ui-foundation/blob/main/docs/research/ui-foundation-plan.md).
Keep product shell/renderer research with Frontend, neutral primitive research
with UI Foundation, and authority/functional admin reuse with Management. Product distribution is a distinct responsibility, with its exact
repository/name still proposed. Both public repositories have an initial documentation checkpoint; package and
Docs Protocol admission remain separate work. Do not reopen the selected frontend/foundation separation
merely to reduce repository count. Preserve
the existing CLI and SDK ownership; this is not a request to migrate legacy
desktop or move an accepted CLI. Do not put product-specific UI or a catch-all
component collection in neutral Management. Generic widgets must not depend
on Management business models; shared domain-specific views stay with their
semantic owner or the consuming product's presentation package.

Use one open Web application base for managed and standalone composition.
Desktop may reuse the same browser-compatible presentation when its renderer
and privilege profile qualify. Native mobile may reuse owner SDKs, headless
interaction/state, action semantics, design tokens and assets, while having
its own mobile rendering/navigation and platform adapters. Sharing one
rendered component implementation across all targets is not a requirement
where it weakens accessibility, native UX, security or portability. No
frontend framework, state library, mandatory BFF, micro-frontend or plugin
renderer is selected here. Use existing headless/custom UI research at
[LMU](https://github.com/agent-teams-ai/live-module-updates/blob/main/docs/architecture/headless-plugins-and-ui.md).

### Settings have different authoritative owners

| Scope | Authority and storage |
| --- | --- |
| Installation/operator configuration (storage, placement, secret refs, provider setup, upgrade and recovery) | Actual deployment/installation owner; SaaS operator or customer operator, not arbitrary client or Management as universal installer |
| Organization/tenant membership, roles and access settings | Management authority in the selected target, persisted by backend; server permission checks |
| Agent/team/project policy, operational budget and tools | Relevant Orchestrator/Runtime/product owner; server state, not a client-side policy copy |
| Commercial plan/billing settings | Platform only |
| Synchronized user preferences (where declared) | Explicit user-preference owner scoped to account/target as applicable; no implicit cross-installation sync |
| Device/client-local preferences (theme override, window layout, local keybindings, selected target, notification permission) | Client/device owner; credentials in qualified secure storage, not a shared settings record |

One Settings UI can compose these owner APIs and local preferences, label
the affected scope, and expose permitted contributions. Server-managed
settings changed through Web, Desktop or Mobile affect the same selected
target; client-local preferences do not mutate server state. Capability
availability and UI visibility are not authorization. Bind each session,
request, query cache, event subscription and local draft to the explicit
target and authorized scope; switching or logging out clears/isolate
affected state. Never silently fall back from an unavailable remote
server to another server or local authority. Mobile access to a private
self-hosted network requires a supported reachable endpoint and configured
trust, not mandatory SaaS connectivity. Use owner-defined offline behavior;
do not queue or replay protected settings under stale authority.

### Qualification additions (M3–M6)

Qualify selectively consumable UI Foundation artifacts in at least two
independently wired consumers, including a neutral application without any
Agent Teams or Management dependency. Compare actual framework and renderer
profiles, accessible interaction and independent packaging; do not claim
portable rendering from headless tests alone. Compare same packed admin UI/SDK
in SaaS and standalone Web compositions,
a standalone neutral app without Agent Teams types, and an actual supported
Desktop renderer; test mobile headless/native presentation separately.
Test one server setting changed in one client and read in another, a local
preference that remains local, unauthorized admin mutations, isolated
target-switch state, unavailable cloud, and SaaS billing absent from
standalone. Test configurable navigation/branding without forking common
features, accessibility, and package dependency closure. Record actual
renderer/host compatibility and qualification separately from planned reuse.
Evaluate exact package split, distribution placement, existing UI libraries and scoped LOC
with complexity/reliability/confidence in M3/M5 before owner selection.

M2 additionally evaluates [modular authorization models and installation composition](../architecture/authority-and-product-boundary.md#modular-authorization-models-and-installation-composition--proposed): independent resource/action vocabularies, one writer per fact, native OpenFGA model composition, immutable model binding and controlled activation. This is a bounded research candidate, not a generic policy engine or selected wire contract.

The [IAM implementation decision packet](../architecture/authority-and-product-boundary.md#iam-implementation-decision-packet--2026-12-02) refines M1/M2 with the preferred authentication/authority profiles, comparison scores, scoped implementation estimates, two critique passes and ordered S0–S4 falsifying qualification. Follow its existing owner routes; do not implement a new universal IAM service.

M2 shall prove the [optional OpenFGA adapter boundary](../architecture/authority-and-product-boundary.md#openfga-placement--adapter-external-engine-and-model-ownership-2026-12-02): neutral core/SDK without FGA imports, real adapter conformance, external server placement, distinct model/relationship owners, no compulsory provider infrastructure in Fully Local.

## Joined first product journey — 2026-12-03

See the [convergence review](../architecture/vision.md#cross-product-architecture-convergence-review--2026-12-03).
This is a refinement of M1–M6 and existing S0–S4, not another program.
Do not wait for every future UI, SDK, plugin, deployment and scalability
profile. Parallelize the independently useful foundation slices and join
them at the first real product boundary. No fake implementation or
production-readiness claim from documentation CI.

| Step | Owner / smallest useful evidence | Stop criterion |
| --- | --- | --- |
| 0. Close ownership | Management + Platform/Orchestrator ADR owners: decide open Agent Teams product-integration feature location, identity/tenant mapping and common ProductProject lifecycle; explicitly retain existing admitted Platform ownership until a reviewed handoff | One current and one intended writer per fact; no cyclic source or readiness edge; no duplicated lifecycle |
| 1. Neutral authority | Management M1/M2, Identity and appropriate provider adapters: one organization/tenant, invite, fixed scoped role, protected resource read/mutation and revoke in two independently wired consumers | Same packed common artifact; independent trust; at least one unrelated consumer; real selected persistence and FGA profile; neutral closure without FGA dependency; deny/indeterminate failures and safe local owner profile |
| 2. Neutral UI + product client | UI Foundation first real accessible form/dialog; Management functional member/role feature consumes it; Frontend composes the same feature with owner SDK in two Web hosts | No duplicate form/business validation owner, no private imports; explicit target switch, local preference vs server setting, accessible behavior; no forced Mobile renderer or bespoke plugin framework |
| 3. Joined Agent Teams path | Open product lifecycle feature, Orchestrator scope, Runtime, Frontend and SaaS/standalone composition: create project, reach composite readiness, authorize one bounded real Run, display durable outcomes; revoke during work | Same open product and UI capabilities where semantics match, independently wired hosts; explicit owner receipts, no new admission on revoked basis, actual containment/reconciliation evidence, independent autonomous Run and no cloud dependency for standalone |
| 4. Evolution | Upgrade one applicable common artifact/owner with pending command and old supported client; restore one affected owner and reconcile; test selected offline draft vs protected operation | Compatible behavior, stable command identity, no duplicate effect or resurrected permission/data, truthful unsupported/pending outcomes; exact release manifest and real operator instructions |

The first neutral fixture does not need paid model calls, a complete agent
team, enterprise federation, every UI primitive, multi-region or 100k
agents. Later Agent Teams integration must qualify actual backend/Runtime
effects and target profiles. Only introduce dependencies and mechanisms
that the first accepted capability really needs. Keep existing FMS,
Foundation, native and required CI; the portable documentation workflow is
not a global runtime admission dependency.

For remaining architecture options, use the existing IAM and ProductProject
comparisons, plus this scoped choice of repository ownership (complexity
10 hardest, reliability/confidence 10 strongest; comparative planning
judgments, not measured data):

| Product integration owner | Reliability | Confidence | Complexity | Incremental handwritten TS | Engineer-days |
| --- | ---: | ---: | ---: | ---: | ---: |
| Open Agent Teams product logical owner with feature + composition packages (preferred; physical placement compared below) | 9 | 8 | 5 | 1,200–3,000 | 5–10 |
| Separate product-administration repository plus dedicated distribution repository immediately | 8 | 7 | 7 | 1,700–4,000 | 7–14 |
| Put shared product administration in Orchestrator's core or generic Management | 6 | 7 | 7 | 2,500–6,000 | 8–15 |

Estimates reuse the existing admitted first Platform slice and its ports;
exclude tests, migration of live data, generated code, full product UI,
packaging across all native platforms and production operations. They overlap
the ProductProject comparison, not additional sums. Owner agreement on the
open product feature location and exact handoff is the remaining architecture
decision; do not create a new repository merely from these estimates. Source
review and qualification refine the estimates. No specific calendar delivery
date is claimed.

## Product repository placement and user entrypoint — 2026-12-03

Status: architecture placement recommendation after the owner's request to
minimize unnecessary repositories. The semantic boundaries and the selected
Frontend/UI Foundation separation remain in force. Physical placement of
Agent Teams-specific product integration is an open decision; this review
does not authorize a repository rename, creation, merge, license change,
production package or a transfer of the existing Platform authority.

### Source evidence and the real choice

The visible organization repository inventory currently contains 26 named
repositories (not a count of products or an exhaustive inventory assertion).
The existing [Frontend main e75f4e5](https://github.com/agent-teams-ai/agent-teams-frontend/tree/e75f4e5fbbc4ed5f2a25bfe29590447d0dbdcc4b)
has documentation and its portable development-tool manifest but no observed
production TypeScript/TSX source. The organization profile
[README](https://github.com/agent-teams-ai/.github/blob/84af4b1c47f30cb58cf42002495819fa5289d57d/profile/README.md)
is a short product introduction, not yet a role-oriented repository directory.
No new agent-teams/product/distribution repository was observed in the
preceding exact-name checks.

The existing [Platform Project Management owner](https://github.com/agent-teams-ai/agent-teams-platform/blob/3fcfb91afdf6a66967f1130887fe2279af601576/docs/domain/contexts/project-management/README.md)
owns a real ProductProject lifecycle and atomic preparation transaction,
not just packaging. The intended shared open feature needs its own contracts
and client SDK. Frontend will consume that SDK, while the product distribution
will consume the Frontend artifact. If product integration and distribution
live in a new repository and Frontend remains separate, the repository-level
dependency graph can look circular even when the package graph is a valid
DAG. The concrete risk is coupled release publication and CI, not an
assertion that a source import cycle exists today.

Do not equate semantic ownership, package/public API, repository,
process, trust boundary, deployment and release. The product lifecycle
and client feature/UI remain separately owned capabilities whether
co-located or not. A repository is justified by distinct product mission,
real independent consumers/maintainers, incompatible trust/access/license,
or demonstrated release/toolchain isolation. Distinct folders, clients,
adapters, protocols and runtime processes alone do not require distinct
repositories.

### Physical alternatives

These estimates cover the incremental adaptation of the existing first
ProjectProject slice, public product contract/SDK and minimum composition
integration; overlap the preceding ProductProject/ownership estimates.
No existing production frontend has to be moved. Complexity 10 is hardest;
reliability and confidence 10 strongest. Values are design judgments, not
measurements. Handwritten production TS excludes tests, generated code,
production data migration, full UI/native builds and operations.
Documentation/link/rename effort is separate.

| Candidate | Reliability | Confidence | Complexity | Incremental TS LOC | Engineer-days |
| --- | ---: | ---: | ---: | ---: | ---: |
| A. Keep agent-teams-frontend; add open agent-teams for product lifecycle and assembly | 9 | 8 | 6 | 1,500–3,800 | 6–12 |
| B. Use one open Agent Teams product workspace, preferably broaden/rename the still documentation-only Frontend repository | 9 | 9 | 5 | 1,200–3,000 | 5–10 |
| C. Put the product feature in an optional Orchestrator package, keep assembly elsewhere | 7 | 7 | 7 | 1,800–4,500 | 7–14 |
| D. Recast current Platform as open product and split commercial SaaS into another owner | 8 | 6 | 8 | 1,800–4,500 | 8–15 |

B is the preferred physical arrangement **if the owner agrees to broaden the
previously chosen Frontend repository**. Keep A as an equally legitimate
semantic architecture when a separate Frontend repository is deliberately
desired (e.g. independent release/trust/toolchain ownership). B avoids an
extra repository and cross-repo product-SDK/frontend release coordination
without reducing foundation neutrality. Neither requires a global product
version for every package. A thin installer alone is insufficient because
it does not solve the existing shared product-lifecycle owner problem.
Putting shared product lifecycle into generic Management would violate
neutrality. Moving it into the Orchestrator core would conflate desired
product lifecycle with realized orchestration scope. C is possible only
as an independent outer product package, and is less clear for users.
D disrupts an already admitted owner and the intended commercial boundary.
A single repository containing all neutral foundations and all products is
not recommended; their independent consumers and release/trust boundaries
are real. Do not choose a new build system merely to use a monorepo.

For B, prefer the plain name `agent-teams` within the existing organization
as the canonical **product** entrypoint, rather than a second ambiguous
`agent-teams-product` beside it. Rename/broadening is a proposal only.
Review public links, open work, existing repository ID/registration,
package identities, CI and redirects before changing it. Keep the existing
`agent-teams-frontend` physical boundary unchanged until explicit owner
selection; no new repository or move now.

### Package graph and growth guardrails

Illustrative responsibility graph, not a mandated directory/package scaffold.
Names and exact package count remain subject to FMS and actual first-slice
admission. Create only boundaries that have real code and independent
consumption.

```mermaid
flowchart TD
  Shell["Web / Desktop / Mobile shells"] --> ProductUI["Shared Agent Teams feature UI"]
  ProductUI --> ProductSDK["Product lifecycle SDK"]
  ProductSDK --> Contract["Product lifecycle public contract"]
  Lifecycle["Product lifecycle feature"] --> Contract
  Lifecycle --> OwnerPorts["Consumer-owned ports / approved owner contracts"]
  ProductUI --> NeutralUI["Management UI and UI Foundation"]
  Install["Open product assembly and release manifest"] --> Shell
  Install --> Lifecycle
  SaaS["Commercial Platform composition"] --> ProductUI
  SaaS --> Lifecycle
```

- Application entrypoints and assembly are dependency leaves. Library and
  contract packages must never import application shells, installers,
  private Platform or server-only adapters. Public client SDKs must not
  transitively pull PostgreSQL, OpenFGA, server credentials or runtime
  privilege. Backend entrypoints remain independently useful and headless.
- Preserve existing Foundation/FMS boundary rules, separate independently
  consumed contracts/implementation, and actual owner SDKs. A shared
  workspace does not authorize private imports or a shared database.
  Qualify packed exports outside workspace links.
- One coherent product source workspace does not require a single release
  cadence: Web/Desktop/Mobile are independently built targets with actual
  target qualification; product contract/SDK and feature artifacts may
  evolve independently. Distribution pins exact compatible artifacts
  and owns installation, upgrade and recovery evidence. No global
  ecosystem version lock, new registry or mandatory deployment topology.
- If A is selected, explicitly publish compatible lower-level contracts
  and SDK first, Frontend next, then assemble the product from already
  compatible immutable artifacts. A distribution's dependency on Frontend
  is not permission for Frontend to import distribution or its backend
  implementation. Prove package DAG and independent mixed-version
  installation; do not make every product/SDK/UI change require simultaneous
  cross-repo release. The same compatibility requirement applies to B.
- An actual owner handoff from Platform preserves the existing atomic
  project/denied admission/receipt/process/outbox boundary, stable identities,
  accepted readiness/retirement semantics and current authority. Until then
  Platform remains the actual owner. Do not create the competing state/store
  or break the independent Orchestrator. The release root is not another
  authority for ProductProject, subscription, tenant, Run or runtime effect.
- Keep scoped/affected checks and native target-specific CI under existing
  engineering tooling. Full product E2E belongs to a real joined release
  composition, not every neutral library PR. No new CI bypass or universal
  monorepo framework. Separate the repository later if real evidence shows
  incompatible access/trust/license, toolchain or independently owned release
  needs; preserve public package contracts so extraction does not require a
  rewrite. Avoid speculative split/merge cycles.

### User and developer discovery

The user installs **Agent Teams**, not a list of architecture repositories.
The open product root should eventually own the single primary README,
quickstart, supported downloads/releases, self-hosted installation,
server/desktop/mobile compatibility, upgrades, operator recovery, product
issue triage and links to the actual feature/library owners. No supported
installation, license or release is implied now. Keep SaaS subscription
and hosted service delivery distinct, with the same public product
identity and open common modules. No additional user-facing repository per
platform, custom portal or package registry needed.

Use the existing GitHub organization profile as the public directory,
grouped by audience instead of chronological repo creation:
1. Product: the actual supported entrypoint (once selected), Frontend,
   Orchestrator and Runtime with explicitly different meanings.
2. Reusable foundations: Management, UI Foundation, Identity, Get Modular,
   Sync Foundation, Application Primitives, Extension Foundation and LMU,
   with links to their own READMEs and applicable maturity.
3. Engineering/contributions: Engineering Foundation, Engineering Research,
   architecture standard and central ecosystem map. Clearly distinguish
   project/tooling repositories from end-user products.

Use the existing central ecosystem map as canonical responsibility
navigation; do not maintain a second normative table of version pins or
an independently synchronized catalog service. Product-facing README
links point to release-specific supported install routes only when proven.
Route issues reported by users through the product owner to the real
module owner; keep one canonical issue, link rather than copy. Each library
keeps its independent installation/use instructions and consumer examples,
including unrelated applications without Agent Teams dependencies.

### Two critiques and acceptance discriminators

1. **Development and maintenance:** B reduces cross-repository release
   and review choreography but could become an unstructured product
   monolith. Keep distinct feature and shell/assembly boundaries, scoped
   toolchains and public SDK edges. If an independently maintained
   native-client program cannot be qualified without repeatedly blocking
   unrelated product changes, A becomes preferable. A's cost is real
   coordination, not an inherent code dependency cycle; test an ordinary
   project API change across both source and released packages before
   committing to a more expensive split. Neither alternative justifies
   absorbing independent neutral foundations.
2. **Security, failure, and user operation:** both alternatives must show
   that an open client build contains no backend credential/authority code
   or private SaaS dependency, that standalone installation does not
   require our cloud, and that update/rollback with pending work does not
   revive permissions or duplicate effects. Compare explicit artifact and
   trust boundaries rather than assume repo visibility gives security.
   Keep genuine license/open artifact closure, old-client/new-server
   semantics and source-of-truth ownership; do not put the authority
   model in frontend just because source is co-located. The joined journey
   above remains the acceptance route for IAM/revocation, restore, update
   and deployment. Test actual installed artifacts, not an architecture
   diagram.

Primary reference review (2026-12-03):
[Backstage architecture overview](https://backstage.io/docs/overview/architecture-overview/)
and [project structure](https://backstage.io/docs/contribute/project-structure/)
show the distinction between composition entrypoints, shared libraries and
separately consumable frontend/backend packages within one project.
[Turborepo package types](https://v2-8-11.turborepo.dev/docs/core-concepts/package-types)
illustrates application entrypoints as graph leaves rather than dependencies.
[Kubernetes code organization](https://v1-34.docs.kubernetes.io/blog/2024/04/11/sig-architecture-code-spotlight-2024/)
shows separate module consumption does not necessarily require separate
canonical authoring repositories, but its publishing bot and large-scale
staging model are not proposed for Agent Teams. These are structural
comparators, not stack adoption or measured fit.

The owner decision needed is narrowly physical: retain the already chosen
separate Frontend repo and create an open product repo (A), or broaden the
existing Frontend into the single open Agent Teams product workspace (B).
The common domain, independent libraries and SaaS/self-hosted reuse direction
do not change. No implementation or rename before selection. Then route the
exact ProductProject handoff to its owning ADRs and qualify the joined first
capability. Do not stop unrelated accepted foundation work on this choice.

## Sequence

M1 establishes owner boundaries first. M2, M3 and M4 may research concurrently
where independent. M5 consumes the chosen contracts. For materially different
options record complexity, expected reliability and confidence /10, scoped
hand-maintained production LOC, assumptions/exclusions and uncertainty.
Critique at least twice, resolve substantive findings and retain evidence and
rejected alternatives. Exact decisions require the appropriate owner review.

Follow the organization's new-repository admission policy, FMS v1.1,
Engineering Foundation and applicable Get Modular profile before production
bootstrap. Separate independently consumed contracts and implementations;
do not create speculative packages or copy an entire technology stack.
Qualification precedes dependent product adoption. Start with a bounded
vertical slice (e.g. invitation, scoped role grant, protected access, revoke
and reconcile); define acceptance cases before production implementation.

## Required scenarios

- Same relevant packed admin modules and UI in independently wired SaaS and
  standalone Hosts; no private Platform dependencies, and standalone usable
  without hosted Platform or global account services.
- A/B tenant and membership isolation; revoking A preserves B, fixed role
  meaning remains consistent, no implicit grants from hierarchy or assignment.
- One authoritative grant writer; concurrent mutations, lost responses, stale
  projections, revision fencing, restart and restore. Recheck protected
  disclosure/mutation; distinguish revocation from actual Runtime containment.
- UI layout/navigation/branding and extension admission via public contracts;
  backend rejects unauthorized operations regardless of UI visibility.
- SaaS-only commercial functionality absent from standalone. Fully Local
  single-owner enrollment does not require unused enterprise infrastructure.
- Independent upgrades, migrations and rollback under supported compatibility
  horizons; no unqualified live-update, scale or production-readiness claims.

## Non-goals

No production implementation, licensing selection, extra compulsory
microservice, generic policy engine, universal renderer, shared business
database, new global plugin registry or legacy migration in this research
assignment. Preserve existing release and security gates.

## Paradev implementation reference (2026-12-02; advisory)

[Central source-pinned research dossier](https://github.com/agent-teams-ai/engineering-research/blob/bac02d07ee3bce3a0b4b2efd318ce0510c9597e7/docs/competitors/competitor-watchlist.md#paradev-targeted-source-audit-2026-12-02) (PD-04–06, PD-09, PD-11, PD-15/16). Study remote host lifecycle, installation and environment placement, operational visibility and scoped administration as external examples. Compare the joined first product journey and the existing product-neutral Management/Platform boundaries; do not import Paradev product semantics, hosted dependencies or a second authority/installation registry.

Reference only: inspected source and documented claims, no executed competitor benchmark or adoption. Reconcile current owner evidence, existing contracts and counterexamples before considering a change; no new implementation is authorized by this link.
