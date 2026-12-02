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
