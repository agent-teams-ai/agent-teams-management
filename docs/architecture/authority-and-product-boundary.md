# Management: authority and product boundary review

Status: **proposed for owner review**, 2026-12-02. The open Management product
and SaaS/self-hosted reuse direction are already owner-selected in
[vision](vision.md). This packet refines M1/M2 in the
[research plan](../research/management-reuse-plan.md); it does not supersede
accepted ADRs, admit packages, select exact wire contracts or authorize a
production migration. Estimates are provisional. No runtime spike has run.

## Product-neutral scope clarification (2026-12-02)

The later owner direction in [vision](vision.md#product-neutral-foundation-and-product-distribution)
requires Management to support independent non-Agent Teams consumers. Apply
that neutrality filter to every proposed move below. In particular,
ProductProject lifecycle is only an optional common feature candidate if
matching semantics and independent consumers justify it; Agent Teams-specific
Orchestrator readiness/placement integration is not part of the neutral
Management core. The matrix below remains a proposed comparison for the Agent
Teams integration, not the mandatory model of the generic library. Existing
accepted ADRs and actual authority remain unchanged.

## Recommendation

One canonical open implementation of genuinely common administration and
product authority, composed into managed and standalone deployments. Move
cohesive common domain ownership where it is identical, not merely generic
helpers that leave two grant ledgers with the same semantics. Keep genuinely
different commercial policy with Platform. Management is an independent
administration capability and authority provider, not the root of every
request or a universal control plane for all products.

No mandatory extra process follows from a repository boundary. Preserve
Orchestrator's replaceable Authority Provider, context-owned operation ports,
AR technical authority and explicitly admitted profile compositions. Static
Get Modular composition selects compatible implementations; cross-process
transport and lifecycle remain with their existing owners. An independently
deployed authority process is a candidate for hosted/server use where
security, load and failure boundaries require it, not a new default for
personal Fully Local.

## 1. Target ownership matrix and current-to-target transition

| Current Platform context / fact | Proposed target and sole mutation owner | Remains outside Management |
| --- | --- | --- |
| Customer Ownership: CustomerOrganization, PersonalSpace | Common administrative ownership identity/lifecycle, provisionally AdministrativeOrganization or existing successor name, in Management. One administrative org in both managed and standalone; preserve one active owner binding per tenant. | Platform owns customer/commercial account, legal billing identity, agreement and its association with an opaque admin owner reference. No duplicated roster or grant authority. |
| Tenancy | Management owns the administrative tenant identity, owner binding, lifecycle, coarse external admission and retirement intent. | Orchestrator owns distinct realized OrchestrationTenant identity/binding and admission; AR owns technical scopes. Platform owns managed placement. |
| Platform Identity | Management owns common authority-realm principal binding, eligibility and historical authorship, reusing qualified Identity mechanisms. Exact existing PlatformPrincipal migration is a decision. | Identity owns global AccountId, authentication bindings and lifecycle. Platform may own genuinely commercial contact/profile data but no second product-principal registry with the same purpose. Orchestrator's own stable authorship reference remains distinct. |
| Access and Authority | Management owns common organization membership, invitations, explicit scoped grants, role assignments, delegation, revocation and decision evidence. | Each product owns its action vocabulary, operation-specific invariants, approvals and resource facts. Platform-only commercial capabilities remain Platform policy. |
| Project Management | Prefer one common ProductProject identity, tenant binding, desired lifecycle, product admission, retirement intent and owner-local preparation process if shared semantics are proven. Reconcile the current admitted managed-project-scope-admission feature and atomic commit before moving any state or code. | Platform owns commercial restrictions and managed deployment/placement intent. Orchestrator owns stable realized OrchestrationProject, its own admission/runtime bindings, lifecycle/disposition and Work/Run. No third project registry or readiness authority. |
| Commercial Access | Platform: agreements, subscriptions, entitlements, restrictions; GetTok/payments integration under their own contracts. | Orchestrator usage metering, accounting and operational budgets/reservations stay operational. A plan is not a role or permission. |
| Deployment Management | Platform: managed delivery, placement/release policy, desired installation plans and commercial fleet management. | Customer-local installation operation authority stays with its existing owner; standalone host provides lifecycle/health/configuration via qualified deployment mechanisms. Management may present admin status but does not become an installer, fleet manager or runtime supervisor. |

This is a recommended successor direction, not a declaration that these
ownership moves are already accepted. ADR-0007 accepts all seven Platform
strategic contexts and only the first Project Management package slice.
Keep that slice and its independent durability work governed by current
decisions until a reviewed handoff. Do not materialize competing Management
contexts while the current owner remains authoritative. Inventory actual
code/data and scope of the first slice; prefer moving one cohesive owner
with its invariants, transaction and migrations intact if the common model
qualifies. Reject splitting its five-record creation commit into remote
calls. Explicitly map stable IDs, bindings, revisions, tombstones, receipts,
outbox, in-flight intents, replay, restore and rollback; verify one writer
throughout cutover. No forced global migration of unrelated products.

The project boundary needs a specific comparison: (A) common ProductProject
lifecycle in Management with preparation owned by the lifecycle feature and
managed placement restrictions through Platform ports; (B) retain separate
external authority implementations over shared mechanisms when semantics
really differ; (C) collapse ProductProject into Orchestrator's realized
scope only by explicitly superseding the current independent lifecycle
decisions. Prefer A provisionally because standalone and SaaS need the same
administrative operation. Preserve ADR-0007/0008's denied initial state,
durable command/intent/outbox commit and terminal composite Orchestrator
readiness proof plus current authority. No circular readiness. If the common
lifecycle does not fit, retain B with demonstrated distinct invariants rather
than introduce a third writer. C is not a shortcut for reducing entities.

## 2. Organization, tenant, project and role semantics

Do not conflate three business concepts or create an extra organization
registry for a UI label:

- Administrative organization: who administers members and owns product
  tenants, independent of purchase of SaaS. Shared Management candidate.
- Commercial customer: who contracts and pays for managed services.
  Platform references the administrative owner; separate payer/legal data is
  justified by commercial semantics, not a replicated organization directory.
- Semantic organization: how people and agent Teams collaborate (departments,
  structures and placements). Orchestrator owns this within its tenant scope.
  It is not a Keycloak organization or an authorization inheritance tree.

One administrative organization may own multiple tenants; each active
tenant has one owner reference, and each ProductProject one tenant. A tenant
is a security/lifecycle boundary, not a department. In the simple UX one
default organization, tenant and project can be presented without exposing
every internal ID; the records remain distinct. Create only the necessary
working structure; do not infer semantic organization IDs, commercial
accounts or grant relationships from a name. A richer structure or mapping
requires an explicit authorized command and current owner facts.

Management membership is distinct from explicit tenant/resource grants.
A member of A can retain independent membership in B. Ending A preserves
B, account identity and historical authorship. Team Topology owns team
membership and agent roster. Work owns assignment. Neither creates access
implicitly. Agents, service/workload identities, human principals, OAuth
clients, actor, delegated subject and AgentProfile are different concepts.

Start with versioned fixed administrative/project role templates and typed
permissions; exact role names/catalog are proposed, not frozen. Role means
a bounded set of actions at a scope, not an unlimited permission bit. Each
product feature owns the meaning of its permissions and local invariants;
Management owns assignment/grant lifecycle and the qualified projection
model. No generic string-based allow-all AuthorizationService or custom
policy language. Add custom roles, nested authorization groups or new product
catalog contributions only when justified and versioned, not automatic
inheritance or arbitrary plugins granting themselves rights.

Separate product roles, semantic team roles (lead/executor/reviewer),
commercial entitlements, operational budgets and runtime technical
permissions. The conjunction of applicable checks authorizes the operation;
none replaces another. Example: a paid subscription does not allow a user
to edit a project; a team lead is not automatically a tenant administrator;
an AgentProfile is not an authentication credential.

## 3. IAM placement and trust

Maintain the existing OD-012 owner-endorsed Keycloak + OpenFGA direction
pending qualification, not a second IAM stack.

| Component | Responsibility | Managed SaaS | Standalone Server | Fully Local |
| --- | --- | --- | --- | --- |
| Keycloak / approved IdP | Authenticate, credentials, MFA, SSO, broker, OIDC sessions | Managed identity deployment, scoped corporate brokers as qualified | Customer-operated supported Keycloak or explicitly qualified alternative; independent trust | No corporate IdP requirement |
| Identity mechanisms | Stable global account lifecycle where used; verified issuer/subject adapter and account/session integration | Shared hosted Identity account boundary | Reuse qualified local/provider-neutral mechanism without hosted account dependency; exact minimal topology to decide | Protected local enrollment, stable owner identity |
| Management authority | Product principal binding, scoped membership, roles, grants, revocation, audit and decision evidence | Managed composition | Same relevant packed modules with separate owner-local data | Minimal single-owner implementation and applicable common contracts |
| OpenFGA | Relationship evaluation/projection of authoritative facts | Initial measured shared store per authority/environment envelope | Customer-owned store | Not a compulsory process |
| PostgreSQL | Canonical authority facts/revisions, durable receipts, outbox and migration | Owner-local managed store/schema | Owner-local customer store/schema | Profile-owned durable store where needed |

Keycloak supports organizations and managed/unmanaged membership, but
provider membership and token claims are authentication/provisioning inputs,
not our product authority. Provider-managed account deletion can remove
the identity from the realm; use the selected independent-account baseline
for multi-organization users and qualify organization-scoped SSO/recovery
and provisioning before adopting managed membership. Organization admin A
cannot change global credentials or recover access to B by default.
SCIM/enterprise SSO are separate growth slices, not baseline prerequisites.
Reuse the existing Identity D3 independent-proof direction; no automatic
linking by email or corporate domain. A customer-supplied IdP must be
explicitly configured and admitted, not inferred from untrusted tokens.

The supported browser route is product-owned BFF/session custody; native
clients use the accepted OAuth/OIDC code flow with PKCE and explicit Target
binding. Verify issuer, subject, audience, client and session scope through
qualified adapters, not raw role claims. Workload authentication is distinct
from permission to act for a human or tenant. The browser, plugin or agent
does not receive an unrestricted IAM administration credential.

Provider data is isolated by authority realm/environment and exact product
scope. Start with the already selected measured shared OpenFGA store
envelope, not one store/realm/process per customer by default. Separate
stores/cells when measured isolation, residency or capacity requires it;
one narrow routing seam, no speculative fleet manager. Management owns the
FGA model/adapter for its relationships; product action catalogs remain
owner-versioned. Pin the qualified model ID and store binding in composition;
do not use implicit latest. One product authority ledger per fact/scope;
FGA has no independent grant writers. Use owner-local storage and approved
outbox/reconciliation mechanisms, not cross-context SQL or shared Unit of Work.

OpenFGA HIGHER_CONSISTENCY avoids its cache, but cannot prove that the
authoritative PostgreSQL change has reached its projection. A current
decision must establish the relevant source revision/projection continuity,
model and scope. For sensitive operations require current authoritative
evidence; for explicitly eligible reads use only bounded, declared freshness.
Unknown or stale required evidence fails closed. No numerical revocation
SLO or TTL is selected here. Qualify stale, duplicated and reordered updates,
provider failure, regrant, model upgrade and restored backups. Avoid a second
full authorization implementation in SQL; authoritative lifecycle/revision
checks complement the graph rather than creating a competing graph.

### Authority contract refinement — proposed qualification, not a frozen API

The neutral authority layer is not an all-application policy service. Prefer
one reusable typed authority implementation and an optional server adapter;
a consumer owns the protected feature, object identity, resource lifecycle and
action vocabulary. The same implementation can be wired locally or through a
qualified remote boundary. Keep Management's public contract independent of
Keycloak claims, FGA relation names, HTTP/session transports and Agent Teams
types. Do not introduce another IAM repository or universal gateway.

| Owner | Contract responsibility | Explicit exclusion |
| --- | --- | --- |
| Identity | Verified account and issuer-subject binding, authentication/session facts, OIDC/IdP adapters and supported lifecycle | Product organization membership, project role or subscription permission |
| Management | Authority realm, product-principal/membership/grant/role lifecycle, canonical durable facts and evaluated scoped decision evidence; OpenFGA adapter where applicable | Commercial eligibility, runtime containment, product action semantics |
| Product feature | Validates existence, scope binding, operation-specific invariants and current required authority; owns command acceptance | Raw client claims, independent role/grant ledger, provider admin credentials |
| Platform | Commercial entitlements, applicable billing restrictions and managed placement | General product permission or automatic ownership via payment |
| Runtime | Admitted workload/operation identity, technical permissions, custody, cutoff and containment evidence | Human SSO, organization membership or product permission source |
| Frontend | Selected target, appropriate session adapter, client state and permitted presentation | Authorization authority, direct FGA/IdP administration, private Platform dependencies |
| UI Foundation | Neutral accessible interaction and presentation | Identity, permission evaluation or backend data |

Use [Frontend architecture](https://github.com/agent-teams-ai/agent-teams-frontend/blob/main/docs/architecture/vision.md)
for client/target/session responsibility and [UI Foundation](https://github.com/agent-teams-ai/ui-foundation/blob/main/docs/architecture/vision.md)
for neutral UI. Optional Management admin views consume the same public
commands/queries as other clients; a hidden/disabled control is not security.

The key invariant is independent identity and authority lifecycles. A verified
OIDC issuer/subject is an external identity binding, not a business identifier.
A Management product principal belongs to a configured authority realm and is
linked explicitly to an admitted identity; one account can have independent
memberships in A and B. Removing A membership, changing a corporate IdP or
retiring a project must not silently delete the account or B grants. Product
resource identifiers are owner-defined and scoped; do not infer a tenant from
an untrusted header or an email domain. Invitation acceptance and account
linking are separate lifecycle operations. Authentication by a workload is
not delegation from a human. Preserve the existing distinction between
authenticated actor, effective subject, organization-autonomous authority
and target-bound workload. Product role presets may compose fixed capabilities
but a role label is never a cross-product universal permission.

A candidate neutral port separates decision, administration and observation
surfaces:

- Administration owns typed invite, membership and grant commands, expected
  revision and idempotent durable outcomes. Only admitted admin capabilities
  can change them; no UI or product writes OpenFGA relationships directly.
- Decision receives trusted caller/actor and subject binding, authority realm,
  exact scope/resource, owner action, required freshness and purpose. It returns
  a typed allow, deny or indeterminate outcome, bounded evidence of the
  evaluated scope/model/fact revision and validity, without exposing unrelated
  tuple graphs. The consumer interprets only qualified decision evidence;
  provider errors and unknown state cannot become allow.
- Observation supplies a scoped, revisioned change/reconciliation contract
  for affected readers. Not a second permission ledger or a broad subscription
  revealing all tenants. Define cursor/reset and recovery semantics before
  freezing a wire format.

For the first server profile, evaluate the existing selected PostgreSQL
canonical facts + OpenFGA projection approach. The authoritative owner
commits fact changes and the durable publication intent together. Projection
is idempotent and reconciled against the expected source revision/model/scope;
a successful provider write or a cache bypass alone does not prove source
freshness. Compare bounded synchronous decision plus source revision fencing
against qualified revision-aware local decisions for high-volume operations.
Do not implement a second graph evaluator, full SQL copy, per-request
global lock or a global monotonically incremented hot-row requirement.
Partition ownership and revisions by the authority scope whose changes
actually affect the decision; only measure/qualify wider dependencies when
hierarchy or shared grants require them. The profile defines how it proves
all relevant dependencies. A revocation/admission race is settled by the
receiving owner's accepted command/cutoff contract; a previous allow is not
an indefinite lease. Do not claim atomicity between independent stores or
immediate cancellation of a prior external effect. Where freshness is required
and cannot be established, fail closed; restore/rebuild remains closed until
the correct model, facts and relevant revisions are reconciled.

Start with ordinary role/membership and scope checks at admission, a bounded
agent action and its receiver-side recheck, not a network authorization call
for every rendered widget or generated token. Query/list/realtime authorization
must precede disclosure, including counts and cursors. Evaluate provider batch
or list queries, bounded request-level reuse, and safe typed decision evidence
before introducing another cache service. Explicitly qualify grant and
revocation latency, peak checks, hot tenant contention, provider/replica failure,
projection lag and rebuild. Do not select numeric SLOs, broad caching or fail-open
behavior from assumptions about 100k agents. Fully Local may use a minimal
single-owner authority under the same applicable contract with no compulsory
Keycloak/OpenFGA/cloud dependency; prove local enrollment, recovery and
independent target isolation. Enterprise custom roles, federated SSO/SCIM,
multi-region and store-per-tenant remain measured expansion, not baseline
requirements.

First useful qualification: two independently wired authority consumers using
the same packed applicable neutral implementation. Use one generic document
application and one product-like project fixture with different resource/action
vocabularies; neither needs live paid models. Establish two independent
organizations, invite, grant scoped access, read/mutate, revoke/regrant, then
replay duplicate/out-of-order projection, interrupt provider/publication,
restart/rebuild, switch model/target and check deny/indeterminate behavior.
Verify no A-to-B disclosure, scope confusion, stale allow for a protected
mutation, or forged UI capability acceptance. Later actual Agent Teams
integration must qualify its own OD-012, ADR-0079/0080 and Runtime custody
contracts, including subject-bound vs organization-autonomous continuation.
Do not treat fixture success as production approval. Use existing
conformance tools and owner-local deterministic fixtures; no new manager
or mandatory microservice.

### Modular authorization models and installation composition — proposed

OpenFGA already supports modular model files and immutable compiled model
versions. Prefer evaluating that native composition mechanism rather than
building a second policy DSL, model registry or graph evaluator. The neutral
Management authority contract must not expose FGA object type names or require
an Agent Teams model. Distinguish an authorization model from a Get Modular
composition plan: the former defines relationship semantics, the latter wires
qualified implementations; neither grants access on its own.

| Owner | Model/authority contribution |
| --- | --- |
| Management | Neutral membership, scoped grant, role assignment and delegation semantics; canonical grant lifecycle, revision evidence, optional FGA adapter and shared model fragments |
| Consuming feature/product | Typed resource/action vocabulary, allowed grantability, resource existence and lifecycle facts, local operation invariants; its own reviewed authorization model fragment where needed |
| Deployment/authority composition owner | Explicit compatible contributor set, model assembly, validation, store/model binding and controlled activation; no separate product grant ledger |
| Identity | Verified principal/session/issuer bindings; no automatic translation of realm or corporate groups into product grants |
| Frontend/extension host | Authorized commands and views; no graph writer, policy activation authority or permission widening |

In a first profile, compose a small explicitly reviewed model per authority
environment/compatible product composition, not one enormous global model for
all independent consumers. Management may contribute common definitions and
an optional role-administration UI; Agent Teams can contribute project/team
resource and action definitions through its owning product adapters.
An unrelated application can contribute documents/folders or another resource
model without importing Agent Teams types. Do not create one FGA store per
tenant or per installed plugin by default. Measure scope and workload
isolation before changing physical placement.

Each fact has one writer. Management's PostgreSQL owns rich membership/grant
facts, including role version, scope, validity, lifecycle and audit history.
The product owns its resource and relationship lifecycle; its reviewed
projection contribution cannot create a grant outside that lifecycle or
assert a resource owned by another product. Both may publish their own
facts to an authority projection under an explicitly qualified ownership
and reconciliation contract. The model does not become a second mutable
business database. OpenFGA permits direct authoritative storage for some
simple fine-grained sharing or role relations, but that alternative does not
fit the currently selected rich grant lifecycle unless a future narrowly
scoped decision establishes different semantics and a single writer.
Do not duplicate authorization graphs in SQL merely to avoid an FGA check.

Start with fixed versioned role templates over owner-defined actions. A role
assignment is a scoped, revocable record, not a mutable global permission
label. Evaluate explicitly allowed inheritance only where the relevant
product semantics require it. A semantic department, Team membership or
subscription never creates grants implicitly. Add customer-customizable
roles only after defining grantable capabilities and migration/revocation
behavior. Keep runtime safety, current resource status, approvals and
consumption reservations at their owners. Authorization is a necessary
input, not sufficient proof that an operation is admissible.

Model contributions from installed extensions are not authority to edit a live
graph or activate a new model. Start with statically composed first-party
reviewed contributors; a later third-party contribution requires separate
admission, scope restrictions, explicit operator authorization, qualified
model migration and independent negative tests. Host UI/manifest permissions
must be checked again by the receiving feature. Avoid automatic permission
expansion after installing, updating or replacing a module.

Prefer pinning the immutable OpenFGA authorization model ID and store in each
qualified composition. An upgrade proposes and validates a successor model,
checks relevant fact/tuple compatibility and migration, and activates it only
under the current authority owner's reviewed contract. Where applicable,
compare old/new decisions in shadow mode without granting from the shadow
result. Preserve intended denial and revocation under model evolution and
restore; do not roll back to an old model if that reintroduces revoked
authority. No use of implicit latest, no automatic activation from a plugin
manifest, and no unqualified live model replacement.

Compare three bounded first-slice alternatives; complexity 10 = hardest,
reliability/confidence 10 = strongest. Handwritten production TS estimates
cover model/adapter composition and versioned role mapping only, assuming the
common grant ledger and owner SDKs exist; exclude FGA binaries, UI, generated
code, infrastructure, full migrations and tests. Confidence in LOC is low.

| Alternative | Complexity | Expected reliability | Confidence | Incremental production LOC |
| --- | ---: | ---: | ---: | ---: |
| Single Agent Teams-specific model baked into neutral Management | 4 | 5 | 8 | 700–1,500 |
| Explicit product-owned fragments, native FGA modular model and reviewed composition (preferred research candidate) | 6 | 9 | 8 | 1,200–3,000 |
| Dynamic generic policy/compiler/plugin platform before actual product needs | 9 | 5 | 4 | 5,000–12,000+ |

Critique: native modular models solve source ownership, not independent
runtime authorization or rollout consistency; the final activated model still
needs exact compatibility and qualified source freshness. A neutral contract
cannot erase different business resource semantics. Restrict the first slice
to two independently wired consumers with differing resource types and one
real protected operation each. Prove the same common artifact; verify model
version changes, deliberate missing/unknown capabilities, grant/revoke races,
cross-tenant and cross-consumer isolation, scoped list disclosure, no stale
allow after a required recheck, and no extra grant from a role/extension
upgrade. No new policy engine or all-product adoption prerequisite.

External references, rechecked 2026-12-02:
[OpenFGA modular models](https://openfga.dev/docs/modeling/modular-models),
[immutable model IDs](https://openfga.dev/docs/getting-started/immutable-models),
[source-of-truth tradeoffs](https://openfga.dev/docs/best-practices/source-of-truth),
[query consistency](https://openfga.dev/docs/interacting/consistency),
[Keycloak organization membership](https://www.keycloak.org/docs/26.8.1/server_admin/).
These are source-backed research inputs, not qualification evidence.

## 4. Commands, events, failure and revocation

The receiving feature authorizes its own operation using consumer-owned
ports. Management's authority contract should expose purpose-bound typed
outcomes and scope/revision/validity/evidence, plus a revisioned change feed
for reconciliation. Exact DTO, transport, signature and consistency protocol
remain OD-012 follow-up. Cross-product integration uses public SDK/API or
published language and ACL, not private domain imports. Ordinary local
composition need not introduce network calls; service placement follows
existing qualified role requirements. No mandatory request router.

Illustrative journey, not an accepted wire protocol:

1. Authenticate a user and establish product principal in the chosen target.
2. Management creates the administrative owner/tenant and accepts invitation
   or scoped grant under its own transaction and authority. A new membership
   is not an automatic tenant grant.
3. For a SaaS Project, Platform provides applicable commercial restrictions
   and managed placement intent. The product lifecycle owner commits the
   denied initial project and durable preparation intent. Standalone uses the
   same applicable lifecycle without commercial access dependency.
4. The lifecycle owner requests the Orchestrator-owned composite scope
   admission operation and reconciles its terminal receipt by the original
   command identity. Orchestrator retains realized scope and local admission;
   no ID/binding or process-liveness shortcut establishes readiness.
5. A Run checks current product authority, local admission and operational
   policy/budget; Orchestrator selects and coordinates execution; AR applies
   its own technical permission and custody. Only call owners that are
   relevant to that operation.
6. Revoking a subject's grant changes Management's durable facts. Orchestrator
   applies the existing subject-bound Run suspension/cutoff semantics;
   AR supplies actual target-specific containment evidence. Organization-
   autonomous work has a distinct administrator-issued authority basis and
   does not stop just because one human logs out or leaves. No claim that
   a revoked grant instantly stopped an already accepted external effect.

Keep commercial subscription restrictions separate from identity/grant
revocation; affected new operations close as applicable, while read/export,
cancel and retirement remain under existing ADR-0007 rules. Do not delete
data, retire a project or claim technical stop because a payment failed.
Quota reservations/consumption and dangerous-action approval are atomic
at the owning operation, not inferred from a positive FGA check.

Audit is a presentation over owner-local evidence and scoped authorized
queries, not a universal writable audit aggregate. Record decision reason,
scope, actor/subject and relevant revision/reference without logging raw
secrets or private content. The authorization of counts, search, export,
pagination and realtime must be enforced before disclosure. Tenant isolation
remains application-enforced and hosted RLS defense in depth as already
selected. Restore closes admission until current authority, projection and
monotonic lifecycle/cutoff evidence are reconciled; no silent rollback
fallback. Retention, legal hold and last-mile erase authorization retain
their owner decisions.

## 5. Frontend and extensibility boundary

Management owns reusable admin features for its authority operations (SDK,
headless behavior and compatible presentation); Identity and Orchestrator
provide their own public surfaces. A standalone template composes these
features with sensible layout, navigation, branding and explicit extension
points. The SaaS shell reuses the same artifacts, adds subscriptions/payments
and managed-service pages, and does not recreate admin screens or logic.
A BFF is an optional transport/session seam, not another business authority.
Shared modules must not depend on private Platform source or hosted endpoints.
No universal renderer, plugin framework, runtime registry, or custom IAM
language. Evaluate Web/Desktop presentation compatibility, mobile headless
reuse, accessible existing component libraries and independently versioned
SDK/contract packages under the existing frontend research M3–M5.
UI visibility does not grant permission; server-side enforcement remains
mandatory for all API and extension contributions.

## 6. Alternatives and critique

Planning scores /10 are comparative judgments, not measured reliability.
Complexity 10 = hardest; confidence reflects current evidence. Illustrative
handwritten production TS LOC cover only a first administration vertical
slice (organization/tenant, invite, role grant/revoke, basic owner API and
one adapter), assuming existing qualified infra, not complete enterprise
IAM or all UI. Exclude generated code, tests, research, platform bootstrap,
migration/recovery expansion and provider binaries. Ranges overlap and have
low confidence; refine after the inventory and disposable spikes.

| Alternative | Complexity | Expected reliability | Confidence | Scoped TS LOC |
| --- | ---: | ---: | ---: | ---: |
| Separate managed/standalone product authority implementations with only shared helper libraries | 7 | 6 | 5 | 5,000–10,000 combined |
| Common open Management owner and implementation, separate profile composition; selected candidate | 6 | 9 | 8 | 3,000–6,500 plus profile integrations |
| Move all authority into Orchestrator core | 6 | 7 | 5 | 3,000–7,000 |
| Mandatory independent generic IAM/Governance service for every deployment | 9 | 6 | 4 | 6,000–13,000 |

Critique 1 — architecture and ownership: shared utilities alone do not remove
duplicate lifecycle semantics; a full common owner is better for matching
semantics. But it must not absorb commercial relationship, semantic team or
runtime state. ProductProject extraction can violate its existing atomic
commit; preserve that boundary and prove migration rather than splitting it.
Separate service count from semantic ownership; do not impose network hops
or cloud dependency on local/standalone profiles.

Critique 2 — security, UX, scalability and evolution: an external graph
can be stale even with cache bypass, and corporate identity custody can
affect other memberships. Keep durable canonical facts, explicit scope,
independent recovery, fresh checks and conformance. Shared UI must not be
an authorization source. A global policy engine or store per tenant is
premature; measure actual concentrated tenant, query, revoke and recovery
behavior under the existing execution-scale target. Keep independent release
and profile adoption; no new global rollout lock.

## 7. Decisions to resolve next

| Priority | Decision / evidence | Owning route |
| --- | --- | --- |
| P0 | Confirm admin ownership vs commercial customer, tenant and project mapping; choose explicit ProjectManagement handoff preserving existing state/invariants | Management + Platform ADR-0007/0008 + Orchestrator ADR-0080/OD-019 |
| P0 | Define authority scope/realm, principal binding and independent identity/recovery across A/B; first-owner and invitation lifecycle, role catalog and delegation | OD-012 + Identity D3/D8 + Management |
| P0 | Qualify source/projection consistency and fail-closed rechecks, model pin/migration, revocation with in-flight work and restore | Management + OD-012 + ADR-0079 + AR owner |
| P0 | Prove same packed common implementation in managed and standalone, with standalone independent of hosted services; Fully Local minimal owner | Existing deployment profiles, M6 |
| P1 | Define product-admin API/SDK, UI shell composition and public contribution boundaries, first shared screen | M3–M5; relevant UI/SDK owners |
| P1 | Clarify audit/retention, safe offboarding, commercial restriction and operational budget contracts without adding a universal service | Existing owner decisions OD-024/029/032 and Platform Commercial Access |
| Later | Custom roles, enterprise SSO/SCIM, BYOC, cross-installation federation and cells | Separate measured/qualified growth decisions; no V1 inflation |

First qualification candidate: create administrative organization/tenant,
invite and accept a user, grant a bounded project role, authorize an actual
protected read/mutation, revoke and prove denied new access while preserving
an independent B membership; restart and reconcile pending projection,
exercise both server compositions with the same artifact. Add an admitted
subject-bound Run cutoff fixture and a separate autonomous Run fixture
when Orchestrator/AR contracts qualify. Test cloud unavailable in standalone
and personal-local startup without enterprise components. No result is
claimed before execution. Route exact successor decisions to their owners
and retain external source-backed research in Engineering Research.

## Sources and traceability

Existing product authority:
- [Platform ADR-0007](https://github.com/agent-teams-ai/agent-teams-platform/blob/main/docs/decisions/0007-platform-strategic-context-map-and-first-project-management-slice.md) and [ADR-0008](https://github.com/agent-teams-ai/agent-teams-platform/blob/main/docs/decisions/0008-composite-managed-project-scope-readiness.md)
- [Platform ADR-0003](https://github.com/agent-teams-ai/agent-teams-platform/blob/main/docs/decisions/0003-subject-bound-run-revocation-policy.md)
- [Orchestrator OD-012](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/open-decisions/OD-012-identity-authorization-tenant-isolation.md), [OD-023](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/open-decisions/OD-023-agent-organization-model.md), [OD-048](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/open-decisions/OD-048-mixed-human-and-ai-team-participation.md)
- [Orchestrator ADR-0079](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/decisions/0079-runtime-authority-binding-cutoff-and-disposition.md) and [ADR-0080](https://github.com/agent-teams-ai/agent-teams-orchestrator/blob/main/docs/decisions/0080-orchestration-scope-project-authority-and-disposition.md)
- [Identity plan](https://github.com/agent-teams-ai/identity/blob/main/docs/plans/identity-service-implementation-plan.md)
- [Organization Management direction](https://github.com/agent-teams-ai/.github/blob/main/docs/architecture/ecosystem-vision.md#management-and-shared-administration)

Primary external references checked 2026-12-02, not runtime qualification:
- [Keycloak Server Administration Guide — organizations and membership](https://www.keycloak.org/docs/26.8.1/server_admin/)
- [OpenFGA query consistency](https://openfga.dev/docs/interacting/consistency)
- [OpenFGA roles and permissions](https://openfga.dev/docs/modeling/roles-and-permissions)
- [OpenFGA immutable models](https://openfga.dev/docs/getting-started/immutable-models)
- [OpenFGA source of truth](https://openfga.dev/docs/best-practices/source-of-truth)
- [IETF RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700/)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)
