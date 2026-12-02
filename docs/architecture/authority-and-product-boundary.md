---
id: architecture.authority-and-product-boundary
type: architecture
status: proposed
owner: "management/maintainers"
summary: Proposed authority, IAM adapter, and product ownership boundaries.
---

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

### IAM implementation decision packet — 2026-12-02

Status: recommended direction after the owner's delegated architecture
review; not an accepted tactical ADR, wire contract, dependency pin or
production admission. This refines M1/M2 and the existing OD-012 choices;
the exact existing Platform owner remains authoritative until its reviewed
successor. Preserve Identity D3-A and unresolved D8; do not reopen the
18 selected IAM directions or assume their qualification.

#### Keep two orthogonal products, not a new IAM super-service

1. Identity owns reusable provider-neutral authentication integration and,
   only where used, the independently deployable global-account service.
   Keycloak owns passwords/passkeys/MFA, credential/session lifecycle and
   supported OIDC broker/issuer behavior. Identity owns a stable AccountId,
   explicit binding/eligibility history and independent recovery facts. A
   third-party/self-hosted consumer may use admitted OIDC mechanisms against
   its own issuer, without a global Agent Teams account service. Reuse
   published Identity mechanisms; do not create a second user/password
   platform in Management or a compulsory cloud dependency.
2. Management owns common administrative organizations/tenants, product
   principal mapping, membership/invitations and scoped grant/role/delegation
   lifecycle. These are real shared domain capabilities, not just JWT helpers.
   Common contracts are provider-neutral and usable by unrelated applications.
   Optional OpenFGA adapter owns relationship evaluation/projection. Do not
   require an Identity service or FGA process for every consumer: an admitted
   single-owner local authority is enough for the selected local profile.
3. Consumers retain resource/action ownership and receiving-side enforcement
   (PEP). Management provides scoped decisions (PDP) and grant administration
   (PAP); resource owners supply applicable lifecycle facts. These labels
   explain boundaries, not mandatory process/package names. A relationship
   check does not satisfy domain invariants, commercial eligibility, approval,
   quota reservation or technical runtime permission. No universal gateway.
4. Platform owns SaaS commercial/placement policy and uses the open shared
   capabilities. Orchestrator owns Teams, Work, Runs, operational policies
   and consumption; Runtime owns technical execution and containment.
   Frontend owns target/session/presentation adapters; UI Foundation is
   entirely identity- and backend-neutral. Product composition selects
   compatible features via Get Modular; composition does not confer grants.

Keep the actor categories orthogonal: authenticated account, product
principal, workload/client identity, AgentProfile, effective subject and
authority sponsor. A human session is not an agent credential, and a machine
credential is not permission to impersonate a human. The product authority
binds a delegated action to its exact subject, actor, intended scope, purpose,
validity and revocation basis. Organization-autonomous work has a distinct
administrator-issued basis; logout/revocation of one human must not
indiscriminately terminate it. Existing Orchestrator Run/Runtime cutoff
contracts own actual containment. Do not issue an IdP user or token per
model token or per AgentProfile; reuse qualified workload identity and
bounded run/action authority where applicable.

#### Profiles and practical login path

| Concern | Managed SaaS | Standalone / customer-owned server | Fully Local |
| --- | --- | --- | --- |
| Authentication | Managed Keycloak broker/issuer, optional qualified enterprise upstream; shared Identity account boundary | Customer-controlled trust and supported Keycloak or qualified OIDC integration; no hosted account prerequisite | Protected local single-owner enrollment, credential custody and recovery |
| Product principal | Management binding under selected authority realm | Same applicable Management contracts/artifact with independent store and issuer | Stable local owner identity, not allow-all |
| Authorization | PostgreSQL canonical grant facts + optional OpenFGA relationship evaluation; product PEP | Same qualified common modules with independent data/model/store | Minimal qualified local authority; no mandatory FGA |
| Browser | Product-owned BFF and protected cookie/session boundary | Same applicable client/session mechanisms, customer target | Only explicitly qualified local Web profile |
| Desktop/Mobile | External-browser OAuth authorization code + PKCE, qualified native custody and refresh handling | Same flow against explicit reachable customer target | Native local session/enrollment as qualified; no implicit fallback |
| Operator / support | Scoped administrative access, audit and authority-reducing emergency path | Customer operator; no standing SaaS admin access | Local operator/owner |

Start with one managed trust environment/realm and one measured authorization
store per compatible product/authority environment, not one Keycloak realm,
store, service or DB pool per customer, agent or plugin. Scope every object,
query and session explicitly. Support independent customer-owned installs
and later isolated enterprise deployments through composition. Dedicated
realms/stores/cells are an operational isolation option after measured or
contractual need; a realm, tenant, commercial customer and semantic
organization are not the same resource. Never infer cross-realm identity from
email, organization domain or display name.

Keycloak organizations and broker groups can help login routing/provisioning,
not replace canonical product membership. The documented MANAGED membership
can delete a realm account on organization/member removal; prefer the
already selected independently recoverable account direction and explicit
product memberships. A corporate IdP login proving A does not automatically
prove B's protected access; follow D3-A and qualify organization-bound
recovery, SSO/SCIM and rehire. Ending A preserves B and historical authorship;
rehire starts a new membership period. Do not promote simple domain-match
authentication into product authorization.

For Web, keep session custody with the actual product BFF, with qualified
CSRF/refresh/concurrent-session behavior. Native clients use the system
browser and PKCE, not a password-collecting embedded webview; preserve
audience/issuer/client/target checks, secure platform storage and supported
rotation or sender constraint. External standards provide mechanisms, not
product decisions. A token, IdP role claim or successful token exchange is
not proof of current Management grants. RFC 8693 / Keycloak standard token
exchange may support a later qualified audience-bound service adapter;
do not invent a custom STS or depend on broad impersonation. Preserve
Dapr/workload identity and receiver checks at actual existing role boundaries.

#### Decision and revocation contract, without a distributed mega-lock

Prefer PostgreSQL as one canonical writer for the rich grant lifecycle and
OpenFGA as a replaceable relationship decision adapter. OpenFGA itself can
be a reasonable source for simple sharing tuples; that does not make it the
right sole source for our invitations, validity, role versions, delegation,
audit, regrant and lifecycle invariants. Do not recreate the FGA graph
in a second SQL authorization engine. Product resource owners keep their
own canonical lifecycle and publish scoped relationship facts; no second
grant ledger, cross-context SQL or dual writer.

Start with narrow consumer-owned ports and three semantic surfaces:
administration (durable commands), decisions (purpose-bound typed allow,
deny, unavailable/stale/indeterminate evidence as applicable), observations
(scoped changes and reconciliation). Product-level resource and action
vocabularies remain owner-defined, not arbitrary generic strings granting
new capabilities. AuthZEN Authorization API 1.0 is worth retaining as an
optional interoperable transport adapter; its basic boolean successful
decision and optional context do not by themselves express all internal
freshness, revision, admission or error semantics. Do not force it into
internal domain types or build a second PDP/registry.

For the first server slice, compare synchronous authoritative revision
evidence plus FGA evaluation/recheck to local qualified revision-aware
decision evidence for higher-throughput cases. Scope source revisions and
projection progress to affected authority dependencies; a single global
monotonic write bottleneck is not required. On grant or revoke, the owner
commits its authoritative facts and durable publication intent atomically.
Track relevant source/model/scope continuity before an allow may be used;
FGA HIGHER_CONSISTENCY avoids its cache but does not prove external
publication caught up. Provider outages, projection gaps or unresolved
identity binding fail closed for operations that require current proof.

Define the receiving operation's acceptance point, evidence validity and
cutoff separately. A current decision is not a distributed transaction:
revocation can race admission or an already accepted external effect.
Require the owning command's scoped revision/authority checks and current
last-mile authorization where its risk requires them; don't claim
instantaneous cancellation or absolute cross-service atomicity. Retain
existing subject-bound Run suspension, target-specific Runtime containment
receipts and explicit unknown-effect reconciliation. A new grant is a new
generation, not resurrection of an invalidated proof. Do not queue a stale
allow during outage or roll back to resurrect revoked grants. Restore
requires closed admission and reconciliation against the qualified current
authority/model and anti-resurrection evidence.

Scale through appropriate per-operation checks, scoped reads/batch queries,
event-driven invalidation and bounded evidence only when qualified. Do not
authorize each generated token/widget, maintain a global authorization lock,
or cache broad rights indefinitely. Protect lists, search, counts, pagination,
subscriptions, exports, agent context/RAG retrieval and tool results before
disclosure; filtering after data reaches a client or model is too late.
Keep product resource filtering in its owner and use qualified FGA check/list
capabilities without copying the graph. Distinguish the normal UI disabled
state from actual server enforcement. For dangerous effects/approvals and
budget consumption, use the accepted owner-local atomic reservation/one-use
approval and last-mile checks rather than a generic IAM decision.

#### Role and extension design

Versioned fixed role templates and explicit scoped action grants are the
first slice. The product owns action meaning, grantable subsets and resource
lifecycle; Management owns assigning/revoking these grants. An administrative
organization role is not a Team lead role; a paid entitlement is not a role;
a runtime technical permission is not an application resource grant.
Custom roles, groups, explicit inheritance and enterprise federation require
a proven use case, qualified model evolution and negative tests. Model
changes are controlled installation composition, not permission to mutate
a live model from an extension. Native OpenFGA modular files and immutable
model IDs are the preferred first research route. An unknown action,
resource, model revision or unadmitted contributor cannot widen access.

#### Two critique passes and comparative choices

Scores are design judgments (complexity 10 hardest, reliability/confidence
10 strongest). LOC and engineer-days are scoped planning ranges, not measured
effort or wall-clock promises. Estimates assume qualified shared persistence,
OIDC, typed contracts and composition foundations; exclude generated code,
provider binaries, migrations across already implemented products, full UI,
full E2E and production operations. Tests are estimated separately. Do not
sum alternative ranges or count the same slice twice.

| Decision | Candidate | Reliability | Confidence | Complexity | Handwritten production TS | Focused tests TS | Engineer-days |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A: authentication | Identity integration + qualified OIDC/Keycloak, optional account service (preferred) | 9 | 9 | 5 | 800–1,800 | 500–1,200 | 3–6 |
| A alternative | mandatory centralized account/session service for every install | 6 | 8 | 7 | 1,800–4,000 | 900–2,000 | 6–12 |
| B: grant authority | PostgreSQL lifecycle + FGA relationship adapter, scoped revision checks (preferred) | 9 | 8 | 7 | 2,500–5,500 | 1,800–4,000 | 8–15 |
| B alternative | FGA as sole rich-grant source; additional metadata/lifecycle coordination still needed | 6 | 7 | 6 | 1,800–4,500 | 1,500–3,000 | 6–13 |
| B alternative | SQL-only custom ReBAC evaluation | 5 | 8 | 8 | 4,000–9,000 | 3,000–6,000 | 15–30 |
| C: composition | optional in-process or qualified remote authority via same contract (preferred) | 9 | 8 | 6 | 900–2,000 | 600–1,500 | 4–8 |
| C alternative | mandatory network IAM service, even local | 7 | 8 | 7 | 1,500–3,500 | 1,000–2,000 | 6–12 |
| D: model | static reviewed product contributions + native FGA model composition (preferred) | 9 | 8 | 6 | 1,200–3,000 | 800–1,800 | 4–8 |
| D alternative | general dynamic policy/plugin language from day one | 5 | 7 | 9 | 5,000–12,000+ | 3,000–6,000 | 20–40+ |

A/C are incremental integration estimates, B is the first common
membership/grant slice with scoped freshness, D overlaps the existing model
composition estimate above. No exact tactical contract is accepted by this
table. Do not spend the larger ranges before the first falsifying fixture.

Critique 1 (maintenance/portability): putting identity, application grants,
resource policy and commercial state in one service is initially convenient
but couples all deployments and independent release owners. Separating
mechanisms from product policy and keeping a single shared grant lifecycle
avoids duplicated semantics. Direct OIDC mode and optional account service
need explicit capability/identity mapping; they cannot claim identical
account continuity. First prove equivalent applicable permission outcomes,
not identical physical topology.

Critique 2 (failure/security/scale): two stores require a real projection
contract; cached FGA positives, delayed revoke, partial restore, cross-realm
account linking and model rollback cannot be dismissed as infrastructure
details. Keep current source evidence and receiving-side acceptance; choose
a measured freshness bound only after tests. Treat high-volume authorization
and high-risk effects as different scoped requirements, not justification
for one universal engine or global serialization. A simple direct-grant
use case should remain simple; add only proven role/relationship semantics.

#### Decision-ready qualification order

- S0: inventory actual current Platform slices and exact ownership, decide
  whether product project lifecycle semantics are common or product-specific;
  no duplicate materialization before explicit owner successor.
- S1: two independent neutral consumers (document/resource app and
  project-like fixture) install the same packed Management contract and
  implementation. Independent OIDC trust, stable principal mapping,
  organization/tenant, invitation, fixed role grant, protected read/mutation
  and revoke/regrant. Prove no A/B disclosure, no implicit account deletion,
  no user- or plugin-supplied resource identity substitution and no
  dependency on Agent Teams product code.
- S2: real PostgreSQL/FGA projection tests: delay publication, duplicate and
  reorder events, provider outage, concurrent revoke/admission, model
  activation, restore and rehire. Record which checks are authoritative,
  bounded or unavailable; verify list/count/cursor and context disclosure
  before data leaves the owner. No false success after a timeout.
- S3: real Agent Teams integration with owner-specific SDKs and receiving
  ports, same common server artifact in SaaS/self-hosted; no hosted
  dependency in standalone. Native Fully Local protected one-owner path
  with no enterprise infrastructure. Separate subject-bound and autonomous
  Run scenarios and actual containment evidence, not simulated stop.
- S4: only after first scope, measure workload isolation, batch/read
  throughput, concentrated tenant and revocation convergence. Use measured
  requirements to choose replica/store/realm placement and bounded freshness;
  then consider custom roles, enterprise SSO/SCIM, external AuthZEN adapter
  and stronger delegation profiles. Do not claim numerical SLO or 100k-agent
  support from architecture alone.

No owner escalation is necessary merely to select these conservative
first-slice candidates; the remaining real design fork is the shared
ProductProject lifecycle versus an Agent Teams-specific integration. Resolve
it from the inventory and independent consumer semantics, and present
bounded alternatives if equivalent semantics are not demonstrated. Exact
grant topology, consistency/latency SLO, public transport, profile/package
admission and production migration still require their owning decisions and
executed evidence. No new production code or accepted ADR changes here.

Primary-source review (2026-12-02): [RFC 9700 OAuth security BCP](https://datatracker.ietf.org/doc/html/rfc9700),
[RFC 8252 native apps](https://datatracker.ietf.org/doc/html/rfc8252),
[RFC 8693 token exchange](https://datatracker.ietf.org/doc/html/rfc8693),
[Keycloak organization membership](https://www.keycloak.org/docs/latest/server_admin/),
[Keycloak standard token exchange](https://www.keycloak.org/securing-apps/token-exchange),
[OpenFGA source of truth](https://openfga.dev/docs/best-practices/source-of-truth),
[query consistency](https://openfga.dev/docs/interacting/consistency),
[modular models](https://openfga.dev/docs/modeling/modular-models),
[immutable models](https://openfga.dev/docs/getting-started/immutable-models),
[OpenID AuthZEN 1.0](https://openid.net/specs/authorization-api-1_0-final.html).
Source inspection is not runtime qualification.

#### OpenFGA placement — adapter, external engine, and model ownership (2026-12-02)

The selected boundary is Management-owned **optional server-side OpenFGA
integration**, not OpenFGA embedded into the Management domain or a
mandatory service for every consumer. Confirm this architecture through
the existing M2 qualification. Exact package names are illustrative;
do not scaffold empty packages, introduce a second authorization engine
or create a new repository now.

| Logical boundary | Responsibility |
| --- | --- |
| Management domain/application | Administrative organizations, membership, invitations, role assignment, scoped grants, delegation, revocation and canonical lifecycle facts; neutral contracts and consumer-owned ports |
| Optional relationship authorization adapter (working package name `management-openfga`) | Map admitted neutral/resource-owner facts to relationships, use official `@openfga/sdk`, evaluate checks, handle model/store binding and reconcile projection progress; no grant lifecycle or product policy |
| Owner-local persistence | Durable canonical facts and publication intent, revision and recovery evidence; the OpenFGA datastore is distinct authority-derived state, not an independent grant writer |
| OpenFGA server | Unmodified upstream external authorization engine; SaaS or self-hosted installation owner runs/configures it (or admits compatible service); no mandatory OpenFGA deployment in local/simpler profiles |
| Consuming resource owners | Define business action/resource semantics, contribute typed model fragments and resource lifecycle facts through qualified interfaces, enforce decisions/invariants at the receiving operation |
| Identity | Verified issuer/session/principal binding, optional global account lifecycle, Keycloak integration; no FGA policy, grant ledger or role-derived authentication |
| Composition owner | Select qualified adapter and approved model contributors, bind exact compatible model/store/environment, arrange infrastructure, validate before activation |

Dependency direction: the adapter imports the neutral authority contract
and official SDK. The Management core and public client SDK do not import
OpenFGA, its tuple types, model DSL, client, or runtime configuration.
Products consume applicable owner SDKs/ports; only the explicitly selected
server composition needs the adapter. The browser, desktop renderer,
mobile and UI Foundation cannot directly administer FGA or acquire its
credentials. A product can integrate another qualified authority provider
without forking the grant lifecycle or adopting a compulsory Management
network service. The minimal local implementation must match its stated
scope, not claim full ReBAC parity without proof.

Keep product-owned model fragments with their semantic owners; Management
can own neutral membership/grant fragments and model adapter mechanics.
The deployment's reviewed composition builds an explicit compatible
model, records its immutable model ID and store binding, and activates
it under the relevant authority lifecycle. Native OpenFGA modular models
help source ownership and assembly; they are not independent runtime
policy authorities or permission for unreviewed plugin activation.
Product-owned current resource facts and Management grants each retain
one canonical writer; projecting both into FGA does not transfer ownership.

Avoid creating a generic SDK wrapper solely to wrap the official SDK.
If a later independent consumer needs the very same provider-specific
technical mechanisms without Management, extract that proven narrow
mechanism into an appropriate neutral owner; no new abstraction/repository
until actual reuse evidence justifies it. Preserve the replaceable
authority ports and optional in-process versus remote composition.
The upstream Go embedding option is not a reason to add Go/FFI or bundle
a server into TypeScript core.

Comparison: placing the optional adapter beside its owning domain in
Management (complexity 4/10, expected reliability 9/10, confidence 9/10)
is preferred to importing OpenFGA from every product (6/6/9), hardwiring it
into Management core (4/6/9), or preemptively extracting another generic
authorization repository (7/8/7). Order is complexity/reliability/
confidence; these are architecture judgments, not test evidence. Adapter
incremental scope overlaps M2: approximately 700–1,500 handwritten TS
lines and 500–1,200 focused test lines for the initial official-SDK
integration and model/store/projection-bound checks, assuming existing
qualified canonical facts and authority contract; no new graph engine,
provider service, full grant lifecycle, migration or load qualification.

First discriminator: same neutral capability and domain tests run without
any FGA package or endpoint; separately install the optional adapter and
run the common applicable contract tests against an actual OpenFGA server.
Use two independent consumers with different resource models. Prove
separate storage ownership, absence of transitive FGA dependency in neutral
exports, exact model/store binding, safe failure/indeterminate evidence,
projection lag/revocation and independent restore. Add no speculative
provider plugin system. Sources: [upstream server and supported SDKs](https://github.com/openfga/openfga),
[official JS SDK](https://github.com/openfga/js-sdk),
[native modular models](https://openfga.dev/blog/modular-models-announcement).
No artifact or deployment qualification is claimed by this document.

#### ProductProject: concrete boundary review of the existing first slice

Source inspection at [Platform main 3fcfb91](https://github.com/agent-teams-ai/agent-teams-platform/tree/3fcfb91afdf6a66967f1130887fe2279af601576/packages/contexts/project-management/src/features/managed-project-scope-admission)
confirms a real, already-admitted owner boundary, not an empty placeholder.
The 34-line `domain/product-project.ts` defines stable identity and terminal
retirement; the 134-line `application/create-product-project.ts` combines
that identity with a specific Orchestrator scope-preparation operation,
commercial authority port, idempotent receipt, initial denied admission and
outbox in one owner-local creation commit. Its separate ports already
distinguish tenant authority, product project creation, commercial authority
and orchestration scope admission. This is evidence for a portable integration
seam, not evidence that all project domains share the same lifecycle.

The preferred boundary is therefore **common neutral administration in
Management; Agent Teams-specific ProductProject lifecycle in an open,
product-owned administration/integration package if the managed/standalone
semantics are identical**. Do not force every independent Management
consumer to create ProductProject or depend on Orchestrator. Platform can
provide commercial/placement restrictions through the admitted port;
standalone supplies its applicable independent product authority, without
a commercial dependency or an allow-all substitute for required controls.
Keep the five-record atomic creation and existing recovery semantics in one
owner. Orchestrator retains its separate realized scope authority. A thin
distribution assembles the packages; do not hide a second domain ledger
inside its installer or UI. Prefer an independent package in a suitable
open product owner, with no reverse dependency into the headless
Orchestrator core, rather than create another repository merely for this
one feature. The exact source repository and migration require the existing
ADR-0007/0008/0080 owners to agree; do not move or copy the admitted slice
before that handoff.

| Candidate | Expected reliability /10 | Confidence /10 | Complexity /10 | Incremental handwritten production TS | Focused tests TS | Engineer-days |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A: move the entire ProjectManagement into neutral Management now | 6 | 6 | 7 | 2,500–6,000 | 1,500–3,500 | 8–15 |
| B: reuse one Agent Teams-specific open product-administration package, neutral authority underneath (preferred) | 9 | 8 | 6 | 1,200–3,000 | 1,000–2,500 | 5–10 |
| C: retain separate implementations for identical managed and standalone project semantics | 5 | 8 | 7 | 3,000–7,000 | 2,000–4,500 | 10–20 |
| D: collapse external ProductProject and realized Orchestrator scope immediately | 5 | 5 | 9 | 4,000–10,000 | 3,000–6,000 | 15–30 |

Ranges cover adaptation/reuse, owner contract and first integration fixture
over the existing source, not the already written package, generated code,
full product UI, production database migration or rollout. They are
low-to-medium-confidence planning estimates, not measured implementation
time. B is the current design recommendation, not a superseding ADR.
If an independent non-Agent Teams consumer demonstrates equivalent project
lifecycle later, reconsider a truly neutral optional project capability
with evidence, not a speculative abstraction. If managed and standalone
lifecycle invariants actually differ, document the distinction before
sharing semantics. Preserve independent implementation of unrelated
accepted work.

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
