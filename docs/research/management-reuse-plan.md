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
