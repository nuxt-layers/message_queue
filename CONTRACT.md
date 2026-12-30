# Message Queue public contract

**Summary:** Message Queue takes durable custody of committed producer outbox events, routes them to authorised subscriptions, records independent consumer intake and provides bounded recovery and transport administration. Producers retain event ownership; consumers retain business effects.

| Item | State |
|---|---|
| Artefact / contract ID | `message-queue` / `MessageQueue`, platform technical service |
| Contract version | `1.0.0-target`, compatibility identifier `1`; intended surface below is the target unless labelled development |
| Package | `@nuxt-layers/message-queue`, private development version `0.0.0` |
| Implementation | Target source implementation, provider migration, public library bindings, operator binding, operator workspace, test fixtures and verification specifications are present in this repository. Independent provider, browser, performance and operational acceptance remain external evidence gates. |
| Release | No target distribution or operational release established |
| Verification / acceptance | Source-level implementation, fixtures and verification specifications are complete. Independent provider, browser, performance and operational evidence are required from the owning deployment before release. |

Target declarations define the complete intended integration boundary. Sections labelled current source API describe callable source interfaces; they are not target overloads. Never cast one surface’s inputs or results to the other.

## 1. Install

### Distribution and entry points

Declare the package dependency and retain the exact resolved revision in the host lockfile:

```sh
pnpm add @nuxt-layers/message-queue@github:nuxt-layers/message-queue#master
```

Operational adoption requires an independently accepted compatible package. Development exports are TypeScript/Vue source; use a TypeScript-aware server runtime or build pipeline. The target distribution provides compiled ESM and declarations for headless entries. No install command provisions infrastructure, starts workers, creates subscriptions or grants access.

| Import | Runtime | Public surface |
|---|---|---|
| `@nuxt-layers/message-queue` | Nuxt configuration | Optional layer registration; no service composition or automatic page/API route |
| `@nuxt-layers/message-queue/core` | Server for privileged calls | Development `handoff` and its envelope, claim, custody, source, authority and Clock types |
| `@nuxt-layers/message-queue/server` | Server | `composeMessageQueue`; target `Mq*` declarations; development service, policy exports, `sourceOutbox`, `relayControlEvidence` and re-exported types in §§4–5 |
| `@nuxt-layers/message-queue/outbox` | Server | Development `sourceOutbox`, `ProducerOutboxStore`, `ConsumerIntakeStore` |
| `@nuxt-layers/message-queue/audit` | Server/workload | Development `relayControlEvidence`, `postgresAuditOutbox` and Audit port/evidence types |
| `@nuxt-layers/message-queue/operator` | Vue/Nuxt | Default operator component; props in §9 |
| `@nuxt-layers/message-queue/dependencies` | Server | `createMessageQueueLibraryBindings`, `messageQueueErrorCatalogue`; public-library bindings for UUID allocation and Error Normalisation projection/formatting |

Headless mode has no Nuxt, Vue, UI or Theme Manager requirement. Operator mode adds these peers and the same protected server service. Synthetic mode uses the same target boundary with explicitly isolated substitutes (§15). There is no general publish, browser worker, broker SDK, private-store access or Temporal dependency. Event schemas and committed outboxes belong to producers; independent durable intake, deduplication and business permission belong to consumers. Infrastructure, credentials and allocation belong to the host/operator. MQ supplies routing, retry, recovery, stores and adapters.

### Target headless composition and use

All arguments below are declared in §§4–5. `options` is the host's trusted, fully bound resource object, not browser JSON; it contains every required port. `source` is independently owned by the producer.

```ts
import { composeMessageQueue, type MqOptions, type MqClaim,
  type MqSourceClaimPort } from '@nuxt-layers/message-queue/server'
export async function submit<C>(options: MqOptions<C>, context: C,
  claim: MqClaim, source: MqSourceClaimPort) {
  const queue = composeMessageQueue(options)
  return queue.handoff(context, claim, source)
}
```

Compose once per installation and retain the returned service for later calls. Exact consumer wiring, provider bindings and presentation configuration together must meet the one-call/50-line composition ceiling; these examples do not establish measured complete composition.

### Current source composition and use

```ts
import { composeMessageQueue, type RuntimeSql, type ClockPort,
  type Authority, type ConsumerResolver, type IntakeAuthority,
  type SourceOutbox } from '@nuxt-layers/message-queue/server'
export function bind<C>(options: { sql: RuntimeSql; clock: ClockPort;
  intake: (context: C) => IntakeAuthority; authority: Authority<C>;
  consumers: ConsumerResolver }) {
  const queue = composeMessageQueue(options)
  return (context: C, source: SourceOutbox) => queue.handoff(context, source)
}
```

### Direct core and synthetic use

The low-level `/core` function uses the same development types but does not compose a provider adapter. Use it only with an MQ-owned conforming custody implementation, not a host-written transport store:

```ts
import { handoff, type SourceOutbox, type CustodyPort,
  type IntakeAuthority, type ClockPort } from '@nuxt-layers/message-queue/core'
export const submitCommitted = (source: SourceOutbox, custody: CustodyPort,
  authority: IntakeAuthority, clock: ClockPort) =>
  handoff(source, custody, authority, clock)
```

For a target synthetic consumer, use the same target example with `environment: 'synthetic'` and independently isolated conforming ports (§15). No built-in fake/export is selected implicitly, and synthetic mode is never an operational fallback.

### Optional operator composition

Install the host's compatible optional peers, extend UI once and include its stylesheet through the Theme Manager utility pipeline. The root layer has no automatic pages or API routes. Conventional host placement is `/message-queue`; embedding requires no new route. Target `binding` and current source callbacks are defined in §9.

```ts
// nuxt.config.ts (operator mode only)
export default defineNuxtConfig({
  extends: ['@nuxt-layers/ui', '@nuxt-layers/message-queue']
})
```

```vue
<script setup lang="ts">
import MessageQueueOperator from '@nuxt-layers/message-queue/operator'
import type { MqOperatorProps } from '@nuxt-layers/message-queue/server'
defineProps<{ binding: MqOperatorProps['binding'] }>()
</script>
<template><MessageQueueOperator :binding="binding" /></template>
```

For development use the same import with `load`, optional `query`, `exportData`, `control` and `replay` props instead of `binding`. Mount only with server-backed, authorised callbacks; §9 gives their complete signatures. Disable presentation by omitting the layer/component and UI peers; no undocumented `presentation` configuration is required. Headless functionality and developer/error resources remain independent.

## 2. Operational requirements

### Resources and admission

Require a separately provisioned installation-local PostgreSQL 18 application database with PGMQ and MQ-owned `message_queue` schema, scoped runtime credentials, independent migration credentials, qualified UTC assurance, bounded workers and the mandatory authority/policy ports in §4. The host applies the package’s complete MQ-owned schema migrations in order, using its separate migration role, then supplies only the scoped runtime connection. Queue provisioning is a Domain 1 task. Never use another owner's database, Temporal persistence, bootstrap identity or a caller-owned transaction.

The Desktop reference requires Infrastructure `application-postgresql` and `utc-assurance`, gates DB-01, UTC-01 and applicable APP-01–04. Resolve connections from that environment's accepted catalogue; do not copy Desktop addresses to production. A production selection needs its own compatible catalogue, approved backup/restore profile and readiness evidence. No broker alternative is selected by this contract.

### Start, drain and recover

Initialise only after migrations, scoped role, current time, provider compatibility, policy, source/consumer registry and authority readiness validated. Respect host-owned installation lifecycle: uninitialised/initialising refuses ordinary intake and dispatch; maintenance/recovery permits only explicitly authorised bounded work; decommissioned refuses new work. Domain 1 isolated technical recovery remains possible when application IAM is unavailable, but cannot disclose application data or resume transport until current application authority is restored. MQ does not initialise IAM or create bootstrap administrators. Readiness reports separate store reachability, pointer consistency, qualified time, policy, authority, worker heartbeat and evidence backlog, with observation and unknown states. A pointer check is not an active send/receive probe or backup proof. On shutdown stop new claims/leases, finish bounded in-flight calls within lease or mark uncertainty, release resources; recovery reconciles pointers, leases and source checkpoints on restart. Maintenance pauses affected scopes without losing custody; upgrades are forward-compatible where supported, schema/version changes preserve identity and retained-record interpretation, incompatible versions refuse before effects. Publish version compatibility, deprecation and migration procedure; retained deliveries require compatible consumer versions or quarantine and authorised resolution. No forced provider switching. Backup and restore follow Infrastructure's independent custody and isolated restore procedures; live activation requires coordinated recovery evidence.

### Capacity, deadlines and recovery objectives

| Operational concern | Requirement / limit | Failure and recovery behaviour |
|---|---|---|
| Intake and fan-out | Maximum 256 KiB canonical encoded claim, 100 matching subscriptions, 10,000 nonterminal deliveries and 100,000 retained custody records per tenant or separate installation-owned partition; apply lower effective limits | Refuse entire custody atomically; source remains pending; no partial fan-out |
| Dispatch | One lease per delivery; bounded configurable worker pool, default 4, maximum 32 per installation; eligible partitions served round-robin, then eligible owning-group/consumer lanes served round-robin within each tenant, oldest due first within a lane with stable ID tie-break | No tenant starvation; unavailable consumer isolated; reduce concurrency under provider pressure |
| Queries and export | 100 rows/page; literal search ≤128 characters; export ≤1,000 rows and 2 MiB; 5 concurrent queries and 1 export per tenant or installation-owned partition; at most 2 simultaneous queries per actor in that partition | Throttle, refuse oversized results, never silently truncate |
| Time and latency | 30 s lease, consumer deadline ≤25 s; intake/query/control deadline 5 s; export deadline 15 s; qualified timestamps in UTC to milliseconds | Unknown if commitment uncertain; do not checkpoint or claim failure prematurely |
| Health | Worker heartbeat every 10 s; stale after 30 s; scoped queue/pointer checks and timestamps; lag and depth measured from durable state | Missing worker or stale evidence is unknown/degraded; no live readiness from configuration alone |
| Reference workload | At least 20 accepted claims/s with two subscribers each, 4 KiB payload, four tenants, 4 workers, healthy real provider and durable consumer intake; sustain 15 minutes; p95 custody ≤500 ms, query ≤1 s, eligible delivery start ≤5 s; backlog drains within 5 min after input stops | Targets are acceptance conditions, not current SLO; preserve fairness and correctness under overload |
| Recovery | No loss of acknowledged custody in worker/process restart with intact durable store; provider disaster RPO ≤15 min, RTO ≤4 h under approved backup/restore profile, source/consumer reconciliation mandatory | Recovery target requires independent evidence; do not enable live workload if provider/host cannot meet agreed objectives |

Intake and dispatch capacity are distinct; existing work remains recoverable when lowered limits prohibit new custody. A tenant with sustained pressure cannot consume another tenant's allocation. Within a tenant, apply fair worker and read admission to independent groups and accounts; one actor cannot monopolise the tenant's query slots. Installation technical workloads have a separately budgeted share, never unbounded priority. Scope-local concurrency counters and reservations are atomic across workers; they do not store memberships or roles. Apply global provider resource limits as well as per-tenant quotas; expose safe pressure signals before refusing. Scale horizontally through fenced leases and shared durable state, never competing uncoordinated relays. Provider migration requires compatible target, source intake pause, drain or reconcile, durable checkpoint of identities/revisions/attempts, verified target copy, pointer reconstruction, authority recheck, explicit cutover and rollback checkpoint; one active dispatch provider per scope. If any verification fails remain paused, preserve original custody and report uncertainty; never use temporary storage as fallback. Mixed versions must agree on envelope, policy, fencing and migration protocol before work starts.

## 3. Settings

All settings below are required integer values in a live effective snapshot, prefix message-queue.; server visibility. Configuration resolves installation/platform defaults then explicitly authorised tenant overrides for tenant-scoped settings. The installation-owned technical partition uses installation settings only; worker concurrency and backup retention are installation-scoped and cannot be overridden by tenant or group. No account, personal-group, organisation, ancestor-group or parent-tenant inheritance of MQ policy. Tenant administrators may change permitted tenant settings only; security floors, installation resource ceilings and applicable legal holds cannot be weakened. Apply changes only to the identified scope and revision; reject a cross-scope snapshot or actor. A more restrictive applicable current disclosure or lifecycle decision takes precedence over transport configuration. MQ declares type, owner and bounds through Configuration; apply full snapshot atomically using expected applied revision and verified source revision. Configuration retains setting authority; MQ owns validation and applied state. Revision 0 defaults are development-only; no live dispatch/intake until valid policy applied. Missing/invalid/unavailable snapshot refuses activation; existing verified policy may support safe continuation only while current authority confirms its validity. New custody and attempts capture applicable revisions; lowered limits do not delete work. Revalidate policy and current permissions on replay.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| max-claim-bytes | integer / 262144 | 1024–262144 | protected apply |
| max-fanout | integer / 100 | 1–100 | protected apply |
| max-active-deliveries | integer / 10000 | 1–10000 | protected apply |
| max-custody | integer / 100000 | 1–100000 | protected apply |
| max-attempts | integer / 5 | 1–5 | protected apply; per cycle |
| max-replays | integer / 3 | 0–3 | protected apply |
| retry-base-seconds | integer / 5 | 1–60, ≤ retry-max | protected apply |
| retry-max-seconds | integer / 300 | 1–300 | protected apply |
| retention-days | integer / 0 | 0–36500; 0 disables automatic payload retirement | protected apply plus lawful lifecycle policy |
| worker-concurrency | integer / 4 | installation 1–32 | infrastructure-authorised apply |
| metadata-retention-days | integer / 90 (development) | 1–36500, live value expressly approved | protected apply plus source closure proof |
| backup-retention-days | integer / 14 (development) | 1–36500, live value matches accepted provider policy | infrastructure and legal authority |

Lifecycle constraints are current purpose-specific authority, not numeric setting overrides. Policy cannot silently discard active or held work. No secrets in settings; host supplies scoped secret handles to provider. Settings administration uses Configuration's authorised interface for editing; MQ exposes effective values and protected application, not duplicate configuration editing. Deployment changes are validated before activation; incompatible revisions remain paused.

### Setting names, effects and validation

The twelve table keys have prefix `message-queue.`; their `MqSettings` properties are the corresponding camelCase names. The first four bound canonical claim bytes, matching subscriptions, nonterminal deliveries and retained custody. The next four bound attempts per cycle, controlled replays and retry delay. The final four control payload retirement eligibility, worker slots, terminal metadata retention and backup expiry respectively. Numeric age alone never authorises disposal. No implicit live defaults or partial refresh: reject extra/missing keys, non-safe-integers, out-of-range values and retry base above retry maximum. `messageQueuePolicyFromConfigurationTarget` returns `null` on invalid input; protected apply returns `message-queue.invalid-policy` without replacing the applied policy.

Target configuration keys are the twelve entries in §3 in table order, prefixed message-queue.; target public server exports `messageQueueConfigurationKeysTarget` (readonly string array), `messageQueueSettingBoundsTarget` (readonly map of min/max/default), and `messageQueuePolicyFromConfigurationTarget(values)` returning MqSettings or null after exact keys, integer bounds and cross-value validation. They are additive, not changes to development exports.

```ts
declare const messageQueueConfigurationKeysTarget: readonly string[]
declare const messageQueueSettingBoundsTarget:
  Readonly<Record<keyof MqSettings, { min: number; max: number; default: number }>>
declare function messageQueuePolicyFromConfigurationTarget(
  values: Readonly<Record<string, unknown>>): MqSettings | null
```

`MqOptions.contract`, `mode`, `environment`, installation/provider selectors, cancellation and lifecycle are composition inputs (§4), not Configuration policy. `mode` is `headless` or `operator`; `environment` is `live` or `synthetic`; no implicit value. `providerResources`, `diagnostics` and `signal` may be absent with the effects stated in §4. GUI locale/time-zone and context selectors are in §9. There are no artefact runtime environment variables; Infrastructure supplies server-side connections and credentials.

### Current source policy helpers

The development policy has only the first nine keys through `retention-days`, with exactly the bounds/defaults above; it has no worker, metadata or backup policy fields. All numeric values are required. The public server helpers are:

```ts
type PolicyKey = 'maxClaimBytes' | 'maxFanout' | 'maxActiveDeliveries' | 'maxCustody'
  | 'maxAttempts' | 'maxReplays' | 'retryBaseSeconds' | 'retryMaxSeconds' | 'retentionDays'
type MessageQueuePolicy = Readonly<Record<PolicyKey, number>>
declare const messageQueueSettingBounds:
  Readonly<Record<PolicyKey, { readonly min: number; readonly max: number; readonly default: number }>>
declare const messageQueuePolicyKeys: PolicyKey[]
declare const messageQueueConfigurationKeys: string[]
declare function messageQueueConfigurationKey(key: PolicyKey): string
declare function validMessageQueuePolicy(value: unknown): value is MessageQueuePolicy
declare function messageQueuePolicyFromConfiguration(
  values: Readonly<Record<string, unknown>>): MessageQueuePolicy | null
```

The validator rejects unknown/missing policy fields and invalid values; the Configuration mapper selects the nine declared prefixed keys from a larger values record and validates that selection. Unrelated Configuration values are ignored. `configuration-apply` still requires independently verified complete provenance and both `Authority.control` and `Authority.configure`; verify snapshot compatibility and provenance independently of parsing its values. Built-in revision 0 values are development defaults, not live policy. The two policy helper families accept different complete key sets; neither substitutes for the other.

## 4. Host passes

These are MQ-owned input boundaries, not declarations of provider exports. The selected provider must satisfy them by its actual public contract, or activation refuses. Source verification includes trustworthy commitment evidence and authorised schema; the host must not write routing, retry, relay, filtering or recovery algorithms.

```ts
type MqDecisionRequest = { permission: string; scope: MqScope; purpose: string;
  operationId: MqId; resource: MqResource; recipient?: MqScope; producer?: MqToken;
  consumer?: MqToken; expectedRevision?: MqRevision; requestId?: MqId; claim?: MqClaim;
  control?: MqControlBase; exportRequest?: MqExportRequest;
  action?:string; intentDigest?:string; targetRevision?:string; policyRevision?:string }
type MqDecision = { outcome: 'permit'|'deny'|'hold'|'unavailable'; decisionRef: string;
  actor: MqActor; sessionRef: string; scope: MqScope; purpose: string; revision: string; validUntil: MqInstant;
  evidencePolicy: 'prior-acceptance'|'recoverable'; approvalRef?: string;
  assuranceRef?: string; permittedFields?: readonly string[] }
type MqQualification = { disposition:'permitted'|'restricted'|'not-applicable'|'unknown';
  scope:MqScope; action:string; purpose:string; revision:string; evidenceRef:string;
  observedAt:MqInstant; validUntil:MqInstant; holdActive:boolean;
  operationId:MqId; target:MqResource; targetRevision?:string; policyRevision?:string; intentDigest?:string; recipient?:MqScope }
type MqDispositionBinding = { scope:MqScope; target:MqResource; targetRevision:string;
  constraintRevision:string; dispositionAuthorityRef:string; fenceId:string;
  action:'retire-payload'|'dispose-metadata'; requestId:MqId }
type MqDispositionReservation = {id:string; revision:string; binding:MqDispositionBinding;
  state:'prepared'|'admitted'|'completed'|'cancelled'|'expired'|'uncertain'; expiresAt:MqInstant}
type MqReservationResult = {status:'verified'; reservation:MqDispositionReservation} |
  {status:'restricted'|'unknown'|'unavailable';code:string}
interface MqLegalDisposition<C> {
  reserve(context:C,binding:MqDispositionBinding):Promise<MqReservationResult>
  admit(context:C,input:{id:string;revision:string;binding:MqDispositionBinding}):Promise<MqReservationResult>
  cancel(context:C,input:{id:string;revision:string;binding:MqDispositionBinding}):Promise<MqReservationResult>
  record(context:C,input:{id:string;revision:string;binding:MqDispositionBinding;
    outcome:'committed'|'refused'|'unknown';evidenceRef?:string}):Promise<{state:'recorded'|'duplicate'|'gap'|'unknown'}>
}
interface MqAuthority<C> {
  decide(context:C, request:MqDecisionRequest): Promise<MqDecision>
  qualifyPrivacy(context:C, request:MqDecisionRequest): Promise<MqQualification>
  qualifyLegal?(context:C, request:MqDecisionRequest): Promise<MqQualification>
  legalDisposition?:MqLegalDisposition<C>
  qualifyApproval?(context:C, request:MqDecisionRequest): Promise<MqQualification>
  verifySourceClosure(context:C, claimIdentity:{scope:MqScope;producer:MqToken;eventId:MqId}, proofRef:string): Promise<MqQualification>
}
interface MqClock {
  now(): Promise<MqTime|null>
  add(instant:MqInstant, elapsedMilliseconds:number): MqInstant
  validate(instant:unknown): instant is MqInstant
}
type MqSql = { query(sql:string, values:readonly unknown[]):Promise<{rows:readonly {receipt:unknown}[]}> }
type MqCryptography = {
  digest(bytes:Uint8Array):Promise<{profile:'sha256-v1';value:string}|null>
  sealCursor(bytes:Uint8Array, associatedData:Uint8Array):Promise<string|null>
  openCursor(token:string, associatedData:Uint8Array):Promise<Uint8Array|null>
}
interface MqOptions<C> {
  contract:'1.0.0-target'; mode:'headless'|'operator'; environment:'live'|'synthetic';
  installationId:MqId; sql:MqSql; providerRef:MqToken;
  providerResources?:{ resolve(providerRef:MqToken):Promise<MqSql|null> };
  clock:MqClock; authority:MqAuthority<C>;
  configuration:{ read(context:C, scope:MqPartition):Promise<MqPolicyProof|null> };
  cryptography:MqCryptography; uuid:()=>string|null;
  normaliseError:(code:MqErrorSuffix, operationId:MqId|null, outcome:MqError['outcome'])=>MqError;
  formatError:(error:MqError,status:number,title:string)=>{body:Record<string,unknown>;status:number};
  consumers:{ resolve(scope:MqScope, consumer:MqToken):Promise<MqConsumerIntake|null> };
  audit:{ accept(evidence:MqEvidence):Promise<MqEvidenceReceipt> };
  diagnostics?:{ log(record:{code:string;scope:MqScope;observedAt:MqInstant;correlationId?:string}):void;
    measure(record:{name:string;value:number;observedAt:MqInstant;partition:MqPartition}):void };
  lifecycle:{ state():Promise<'initialising'|'ready'|'maintenance'|'recovery'|'decommissioned'> };
  signal?:AbortSignal
}
declare function composeMessageQueue<C>(options:MqOptions<C>):MqService<C>
```

SQL uses scoped committed statements at an isolated runtime pool; it never exposes SQL to consumers. MQ supplies the provider adapter, transaction and PGMQ implementation, not the application. The scoped SQL binding exposes no PGMQ SDK in the public API. The optional providerResources resolver supplies independently scoped reference-provider connections by approved opaque reference for planned cutover only; absence refuses cutover, without disabling transport. MQ owns verification, copying and fencing; the host supplies resources and approved plan, never migration logic. Other provider adapters must meet all §11 guarantees and be approved before selection; no alternate provider is claimed here. Readiness checks precede live admission. Missing, thrown, malformed, expired, wrong-scope, wrong-action or mismatched provider output is unqualified; a decision requiring prior Audit evidence or applicable approval is not a permit until verified. Audit independently accepts exact committed evidence or explicitly required prior intent; only positive matching receipt is checkpointed. A full scoped Audit assertion is required for installation-owned evidence (no invented tenant); the tenant-only control relay cannot represent that scope. Cryptography binds associated data to the exact cursor principal, session, scope, filters and sort; it delegates approved profiles, key selection and validation to Cryptographic. UUID failure refuses creation and reports `message-queue.provider-unavailable`; it never triggers substitute generation. A failure retains an already valid operation/request ID. If initial allocation fails before any valid operation ID exists, `MqError.operationId` is `null`; this is the only nullable case. Error reporting requires no UUID allocation and exposes no dependency exception or raw failure. A failed later allocation retains the existing operation ID and the known effect outcome. Clock arithmetic and validation use its public core. Configuration's full snapshot is resolved by the bound port, not supplied by browser; source revision must match. Options are resolved server-side, once per installation; an aborted signal stops new admission and recovery items, honours committed outcomes. Separate trusted workload contexts are required for source intake, consumer, dispatch and evidence relay.

Producer `MqSourceClaimPort` and consumer `MqConsumerIntake` each use their own independently committed public boundary. Consumer deduplication compares immutable content and commits before accepted receipt. Neither boundary uses another owner’s private tables or a shared transaction. Current source adapters are defined in §5.

### Public library bindings

`@nuxt-layers/message-queue/dependencies` exports `createMessageQueueLibraryBindings()` and the immutable `messageQueueErrorCatalogue`. The factory takes no arguments and returns the required `uuid`, `normaliseError` and `formatError` ports. Spread its return value into the trusted `MqOptions` object. It consumes `generateUuid(4)` and `parseUuid` from Random Signature’s public `./uuid` entry and `normaliseError` plus `formatStandardError` from Error Normalisation; it supplies no replacement algorithm, randomness, clock, digest, cursor protection or error formatting. MQ owns its error catalogue, dependency-to-MQ failure selection and transport outcome. Error Normalisation owns the public error projection and RFC 9457 body shape. Dependency failure never becomes transport success. Explicit synthetic bindings remain isolated test fixtures.

### Target option requirements

| Input | Required / default | Binding and absence/failure behaviour |
|---|---|---|
| `contract`, `mode`, `environment`, `installationId`, `providerRef` | Required; no defaults | Exact target version, supported mode and actual local installation/provider; mismatch refuses admission |
| `sql` | Required | Independently committed scoped SQL results; MQ supplies stores and transactions; loss refuses or preserves unknown commitment |
| `clock` | Required | Current qualified UTC plus arithmetic/validation; no fabricated assurance; unqualified time blocks time-dependent work |
| `authority` | Required | Current independent standing, assertion, access and Privacy qualification; Legal/Workflow and legal reservations required when applicable; absent/unknown denies affected work |
| `configuration` | Required | Current complete twelve-setting scope snapshot; stale/partial/mismatched snapshot refuses apply/admission |
| `cryptography` | Required | Approved content digest and protected cursor profiles; failure refuses dependent operation |
| `uuid` | Required | Public Random Signature `UUIDGenerator` compatibility-1 binding; failure or malformed output refuses new allocation with an MQ-owned error |
| `normaliseError` | Required | Safe MQ-owned error projection; provider failure gives generic internal/unknown, never success |
| `formatError` | Required | Error Normalisation public formatter; MQ selects status and safe title, the shared formatter owns Problem Details projection and fallback |
| `consumers` | Required | Scoped resolver; no selected consumer means no disclosure and bounded retry/recovery |
| `audit` | Required | Independent direct durable evidence intake; pending stays recoverable; required prior acceptance gates the effect |
| `lifecycle` | Required | Host-owned installation state; absence/unknown refuses ordinary admission |
| `providerResources` | Optional; absent | No provider cutover; ordinary transport retains selected provider |
| `diagnostics` | Optional; absent | Local health/loss reporting only; no remote diagnostic dependency or reversal of committed work |
| `signal` | Optional; absent | No caller cancellation signal; when aborted stop new work, retain known or uncertain committed outcomes |

The factory returns only `MqService<C>`. It does not return provider SQL or credentials. `MqOperatorProps` and all `Mq*` constituent types are target exports from `/server`; common claim/result types may also be consumed through `/core`. Separate the trusted invocation context `C` from all browser request fields. No default context, identity, permission or legal applicability is inferred.

### Current source host boundary

The development factory signature and exact `Authority<C>`, `ClockPort`, `RuntimeSql`, consumer and source types are in §5. Its five required options are `sql`, `clock`, `intake(context)`, `authority` and `consumers`; none has a default. It returns `DevelopmentService<C>` including a server-only `auditOutbox`. There is no target `MqOptions` overload in the development API. Host authority must independently establish actor, tenant, workload, current disclosure, assurance, procedure and Audit eligibility; a boolean port does not establish those facts by itself.

## 5. Client and server functions

### Calling convention and target catalogue

The following information model and operation semantics are normative for the target signatures in §§4–5. Apply canonical information definitions for identity, ownership, identifiers, time, errors and source events. All remote/store operations are asynchronous, bounded, and return explicit outcomes. Pure validation and mapping are synchronous. Inputs are structured, bounded, schema-validated objects; reject unknown versions, invalid fields, malformed identifiers, cyclic or non-JSON data and unauthorised references before effects. Stable identifiers are opaque UUIDs generated through the governing identifier contract; source event IDs remain source-owned, stable and bounded. All required values are non-null unless explicitly optional.

Trusted workload calls and operator calls use separate scoped authority. A command result is committed, refused or unknown, with safe code, operation/correlation ID and known revision when available; pending independent work is separately identified. Read result is available, denied, unavailable or partial with observation instant, coverage, completeness and bounded continuation. An unknown commit is reconciled by identical request identity before new work. An explicitly refused request has no owned mutation except necessary refusal evidence.

| Typed operation | Permission | Input → Output |
|---|---|---|
| handoff | message-queue.handoff | trusted source claim/checkpoint port → accepted/duplicate/refused/unknown custody ID and independent checkpoint disposition |
| reconcileCustody | message-queue.handoff | source identity + immutable claim → original custody or not-found/unknown; no payload disclosure |
| registerSubscription | message-queue.subscription.manage | scope, consumer/producer, versions, resource, request ID, reason → revision and evidence |
| changeSubscription / revokeSubscription | message-queue.subscription.manage | ID, expected revision, validated change or revocation, request ID, reason → new revision and affected delivery disposition |
| dispatchOne | message-queue.dispatch | trusted worker and scope → no-work/leased/acknowledged/retry/quarantined/revoked/unknown, bounded delivery reference |
| acceptDelivery (consumer port) | message-queue.consume | authorised envelope, attempt and lease → independent durable accepted/duplicate receipt, retry/permanent/unknown; consumer owns intake |
| acknowledge / negativeAcknowledge | message-queue.dispatch | delivery/attempt/token, receipt or safe reason → fenced completion or refusal/unknown |
| recoverDue | message-queue.dispatch | scope, bounded batch ≤100 → expired leases recovered, due retry pointers reconciled, continuation and uncertain count |
| pause / resume | message-queue.dispatch.manage | partition, expected policy revision, reason, request ID → applied dispatch state |
| quarantine / replay / abandon | message-queue.recovery.manage | single delivery, expected revision, reason, confirmation, request ID → terminal or retry intent, independent evidence |
| applyConfiguration | message-queue.configuration.manage | complete verified settings, source revision, expected applied revision, request ID → applied policy |
| preserve / releasePreservation / retirePayload / disposeMetadata | message-queue.lifecycle.manage | custody ID, expected lifecycle revision, qualified legal/purpose/hold/disposition proof, request ID, reason → applied lifecycle state and remaining obligations |
| maintainLifecycle | message-queue.lifecycle.maintain | scoped workload, current policy, limit ≤100 → eligible dispositions, refused/held/unknown counts, continuation |
| prepareCutover / applyCutover / rollbackCutover | message-queue.provider.manage | scoped provider references, revision, approved plan/checkpoints, confirmation → paused/prepared/applied/rolled-back/unknown; no secret values |
| queryHistory | matching read permission | scope, kind, filter, cursor, limit → redacted typed page, qualified observation and continuation |
| exportHistory | matching read + message-queue.history.export | scope, kind, format, selection, filter, cursor → bounded CSV/JSON bytes and metadata, independently accountable release intent |
| health / workerHeartbeat | message-queue.status.read / message-queue.dispatch | scope or trusted workload observation → qualified readiness/heartbeat receipt |
| relayEvidence | message-queue.evidence.relay | authorised bounded outbox claim → independent Audit receipt/checkpoint or pending/unknown |
| previewControl | target-kind read and corresponding management eligibility | exact typed control selection → read-only qualified scope, impact, revision and procedure requirement |
| handleHttp | permission of mapped operation | trusted context plus standard Request → §6 Response; no independent grant |

Target methods below are members of the service returned by `composeMessageQueue` from `/server`; `acceptDelivery` belongs to the independently bound consumer port. Each catalogue permission is defined in §8, each failure code and retry rule in §7. Every service method uses the common scope/input/authority/Clock/provider failure rules; custody/checkpoint, lease/receipt, control/revision, read/cursor and export/capacity failures apply to their corresponding rows. No method grants access by virtue of being callable.

### Target public types and signatures

```ts
type MqId = string
type MqInstant = string // RFC 3339 UTC, exactly milliseconds
type MqToken = string
type MqRevision = number // safe integer, normally >=1
type MqJson = null | boolean | number | string | readonly MqJson[] |
  { readonly [key: string]: MqJson }
type MqResource = { owner: string; type: string; id: string; revision?: string }
type MqPartition = { kind: 'tenant'; tenantId: string } |
  { kind: 'installation'; installationId: string }
type MqScope = { kind: 'tenant'; tenantId: string; owningGroupId: string; resource: MqResource } |
  { kind: 'installation'; installationId: string; resource: MqResource }
type MqTime = { instant: MqInstant; evidenceId: string; quality: 'qualified';
  installationId: MqId; validUntil: MqInstant }
type MqActor = { id: MqId; kind: 'person'|'workload'; securityDomain: 2|3 }
type MqClaim = { scope: MqScope; producer: string; eventId: string; checkpoint: string;
  commitmentEvidence: string; eventType: string; schemaVersion: number;
  occurredAt: MqInstant; committedAt: MqInstant; classification: string; purpose: string;
  correlationId?: string; causationId?: string } &
  ({ payload: MqJson; reference?: never } | { reference: MqResource; payload?: never })
type MqErrorSuffix = 'invalid-input'|'invalid-schema'|'invalid-cursor'|'invalid-policy'|
  'unauthenticated'|'forbidden'|'scope-denied'|'assurance-required'|'approval-required'|
  'hold-active'|'not-found'|'identity-conflict'|'revision-conflict'|'stale-lease'|
  'incompatible-version'|'invalid-state'|'retention-not-due'|'capacity'|'rate-limit'|
  'circuit-open'|'too-large'|'provider-unavailable'|'clock-unavailable'|
  'authority-unavailable'|'configuration-unavailable'|'audit-unavailable'|
  'consumer-unavailable'|'custody-unknown'|'receipt-unknown'|'checkpoint-unknown'|
  'control-unknown'|'permanent-rejection'|'attempts-exhausted'|'replay-exhausted'|'unsupported'|'internal'
type MqError = { code: `message-queue.${MqErrorSuffix}`; operationId: MqId|null;
  outcome: 'rejected'|'committed'|'uncertain'|'unknown'; retry: 'none'|'conditional';
  parameters?: Readonly<Record<string,string|number>> }
type MqFailure = { outcome: 'refused'|'unknown'; error: MqError }
type MqCustodyReceipt = { outcome: 'accepted'|'duplicate'; custodyId: string; eventId: string;
  checkpoint: 'pending'|'confirmed'|'unknown' } |
  { outcome: 'refused'|'unknown'; eventId: string; code: string }
interface MqSourceClaimPort {
  verifyCommitted(claim: MqClaim): Promise<boolean>
  checkpoint(claim: MqClaim, receipt: Extract<MqCustodyReceipt,
    {outcome:'accepted'|'duplicate'}>): Promise<'confirmed'|'unknown'>
}
type MqDeliveryState = 'pending'|'leased'|'retry-wait'|'acknowledged'|'quarantined'|'revoked'|'abandoned'
type MqLease = { token: string; attemptId: MqId; expiresAt: MqInstant }
type MqDelivery = { id: MqId; custodyId: MqId; subscriptionId: MqId;
  subscriptionRevision: MqRevision; scope: MqScope; sourceScope: MqScope;
  consumer: MqToken; state: MqDeliveryState; revision: MqRevision;
  replayCycle: number; dueAt?: MqInstant; lease?: MqLease; receipt?: string }
type MqIntakeRequest = { claim: MqClaim; deliveryId: MqId; subscriptionId: MqId;
  subscriptionRevision: MqRevision; attemptId: MqId; consumer: MqToken;
  recipientScope: MqScope; lease: MqLease }
type MqIntakeReceipt = { outcome: 'accepted'|'duplicate'; deliveryId: MqId; attemptId: MqId;
  eventId: MqId; receiptRef: string } |
  { outcome: 'retry'|'permanent'|'unknown'; deliveryId: MqId; attemptId: MqId; code: MqToken }
interface MqConsumerIntake {
  acceptDelivery(request: MqIntakeRequest): Promise<MqIntakeReceipt>
}
type MqSubscriptionSelection = { consumer: MqToken; producer: MqToken;
  eventTypes: readonly MqToken[]; versions: readonly number[]; sourceScope: MqScope }
type MqSubscription = MqSubscriptionSelection & { id: MqId; scope: MqScope;
  revision: MqRevision; status: 'active'|'revoked' }
type MqSettings = Readonly<{
  maxClaimBytes: number; maxFanout: number; maxActiveDeliveries: number; maxCustody: number;
  maxAttempts: number; maxReplays: number; retryBaseSeconds: number; retryMaxSeconds: number;
  retentionDays: number; workerConcurrency: number; metadataRetentionDays: number; backupRetentionDays: number
}>
type MqPolicy = { partition: MqPartition; revision: MqRevision; sourceRevision: string;
  settings: MqSettings; appliedAt: MqInstant; dispatchPaused: boolean }
type MqPolicyProof = { partition: MqPartition; revision: string; observedAt: MqInstant;
  validUntil: MqInstant; settings: MqSettings; provenanceRef: string }
type MqControlBase = { scope: MqScope; requestId: MqId; expectedRevision: MqRevision;
  reason: string; confirmation: boolean; policyRef: string; approvalRef?: string; assuranceRef: string }
type MqTargetControl = MqControlBase & { targetId: MqId }
type MqLifecycleControl = MqTargetControl & { lifecycleProofRef: string }
type MqCutover = MqControlBase & { sourceProvider: MqToken; targetProvider: MqToken;
  planRef: string; checkpointRef: string }
type MqControlResult<T> = { outcome: 'committed'; operationId: MqId; revision: MqRevision;
  controlId: MqId; value: T; auditState: 'pending'|'accepted'|'rejected'|'unknown' } | MqFailure
type MqBatch = { limit?: number; continuation?: string }
type MqBatchResult = { processed: number; refused: number; held: number; unknown: number; continuation?: string }
type MqLifecycle = { custodyId: MqId; lifecycleRevision: MqRevision;
  preserved: boolean; retiredAt?: MqInstant; disposed: boolean; remainingObligations: readonly string[] }
type MqProviderState = 'paused'|'prepared'|'applied'|'rolled-back'
type MqHistoryKind = 'overview'|'custody'|'subscriptions'|'deliveries'|'attempts'|'controls'|'administration'
type MqHistoryFilter = { q?: string; state?: MqDeliveryState; producer?: MqToken;
  consumer?: MqToken; from?: MqInstant; to?: MqInstant }
type MqQuery<K extends MqHistoryKind = MqHistoryKind> = { scope: MqScope; kind: K;
  filter?: MqHistoryFilter; cursor?: string; limit?: number }
type MqCustodyRow = { id: MqId; scope?: MqScope; producer?: MqToken; eventId?: MqId; eventType?: MqToken;
  schemaVersion?: number; acceptedAt: MqInstant; checkpoint: 'pending'|'confirmed'|'unknown';
  policyRevision: MqRevision; lifecycleRevision: MqRevision; preserved: boolean; retiredAt?: MqInstant }
type MqDeliveryRow = Omit<MqDelivery,'lease'|'receipt'|'sourceScope'|'scope'> & {
  scope?: MqScope; sourceScope?: MqScope; producer?: MqToken; eventId?: string; eventType?: MqToken; receiptState?: 'accepted'|'duplicate'|'unknown'; occurredAt: MqInstant }
type MqSubscriptionRow = Omit<MqSubscription,'sourceScope'|'scope'> & {
  scope?: MqScope; sourceScope?: MqScope; occurredAt: MqInstant }
type MqAttemptRow = { id: MqId; deliveryId: MqId; number: number; cycle: number;
  policyRevision: MqRevision; startedAt: MqInstant; expiresAt: MqInstant; finishedAt?: MqInstant;
  outcome: 'leased'|'accepted'|'duplicate'|'retry'|'permanent'|'unknown'|'revoked'; errorCode?: MqToken }
type MqControlRow = { id: MqId; targetId?: MqId; actorRef?: MqId; action: MqToken;
  revision: MqRevision; appliedAt?: MqInstant; occurredAt: MqInstant;
  result: 'committed'|'refused'|'unknown'; auditState: 'pending'|'accepted'|'rejected'|'unknown' }
type MqReadiness = { observedAt: MqInstant; store: 'ready'|'degraded'|'unknown';
  pointers: 'pointer-check-passed'|'degraded'|'unavailable';
  clock: 'ready'|'degraded'|'unknown'; policy: 'ready'|'degraded'|'unknown';
  authority: 'ready'|'degraded'|'unknown'; workers: 'ready'|'degraded'|'unknown';
  evidence: 'ready'|'degraded'|'unknown' }
type MqOverview = { custodyCount: number; activeSubscriptions: number;
  deliveryCounts: Readonly<Record<MqDeliveryState,number>>; pendingAudit: number;
  oldestEligibleAgeSeconds?: number; policy: MqPolicy; readiness: MqReadiness }
type MqAdministration = { policy: MqPolicy; readiness: MqReadiness;
  providerState: MqProviderState; preservedCount: number; retiredCount: number }
type MqRows = { overview: Partial<MqOverview>; custody: Pick<MqCustodyRow,'id'> & Partial<MqCustodyRow>;
  subscriptions: Pick<MqSubscriptionRow,'id'> & Partial<MqSubscriptionRow>;
  deliveries: Pick<MqDeliveryRow,'id'> & Partial<MqDeliveryRow>;
  attempts: Pick<MqAttemptRow,'id'> & Partial<MqAttemptRow>;
  controls: Pick<MqControlRow,'id'> & Partial<MqControlRow>; administration: Partial<MqAdministration> }
type MqObservation = { observedAt: MqInstant; coverage: MqScope; completeness: 'page'|'complete'|'aggregate'|'partial';
  continuation?: string }
type MqRead<T> = ({ outcome: 'available'|'partial'; value: T } & MqObservation) |
  { outcome: 'denied'|'unavailable'; error: MqError }
type MqExportRequest = Omit<MqQuery,'limit'> & { format: 'csv'|'json'; selection: 'page'|'matching'|'all' }
type MqExport = { bytes: Uint8Array; mediaType: 'text/csv'|'application/json'; filename: string;
  count: number; controlId: MqId; auditState: 'pending'|'accepted';
  kind: MqHistoryKind; scope: MqScope; filter?: MqHistoryFilter; selection: MqExportRequest['selection']; format: MqExportRequest['format'] } & MqObservation
type MqControlPreview = { scope:MqScope; targetId?:MqId; impact:string;
  revision:MqRevision; requiresApproval:boolean }
type MqDispatchResult = { outcome: 'no-work'|'leased'|'acknowledged'|'retry'|'quarantined'|'revoked';
  deliveryId?: MqId; attemptId?: MqId } | MqFailure
type MqEvidence = { id: MqId; controlId: MqId; scope: MqScope; actor: MqActor;
  action: MqToken; targetId: MqId; reasonCode: MqToken; priorRevision: MqRevision;
  revision: MqRevision; policyRef: string; approvalRef?: string; assuranceRef: string;
  occurredAt: MqInstant; clockEvidence: string; outcome: 'committed'|'refused'|'unknown'|'attempted';
  intent?: {requestId:MqId;intentDigest:string}; // required if outcome attempted
  correlationId?: string; release?: { count: number; digest: string; filterDigest: string; format: 'csv'|'json' } }
type MqEvidenceReceipt = { state: 'accepted'; receiptId: string; sourceEventId:MqId } |
  { state: 'pending'|'unknown'|'refused' }
interface MqService<C> {
  handleHttp(context:C, request:Request): Promise<Response>
  previewControl(context:C, operation:MqOperatorCommand): Promise<MqRead<MqControlPreview>>
  handoff(context:C, claim:MqClaim, source:MqSourceClaimPort): Promise<MqCustodyReceipt>
  reconcileCustody(context:C, claim:MqClaim): Promise<MqCustodyReceipt|{outcome:'not-found';eventId:string}>
  registerSubscription(context:C, request:MqControlBase & MqSubscriptionSelection): Promise<MqControlResult<MqSubscription>>
  changeSubscription(context:C, request:MqTargetControl & {selection:MqSubscriptionSelection}): Promise<MqControlResult<MqSubscription>>
  revokeSubscription(context:C, request:MqTargetControl): Promise<MqControlResult<MqSubscription>>
  dispatchOne(context:C, scope:MqPartition): Promise<MqDispatchResult>
  acknowledge(context:C, scope:MqPartition, deliveryId:MqId, lease:MqLease, receipt:Extract<MqIntakeReceipt,{outcome:'accepted'|'duplicate'}>): Promise<MqDispatchResult>
  negativeAcknowledge(context:C, scope:MqPartition, deliveryId:MqId, lease:MqLease, receipt:Extract<MqIntakeReceipt,{outcome:'retry'|'permanent'|'unknown'}>): Promise<MqDispatchResult>
  recoverDue(context:C, scope:MqPartition, batch?:MqBatch): Promise<MqBatchResult|MqFailure>
  pause(context:C, request:MqControlBase): Promise<MqControlResult<MqPolicy>>
  resume(context:C, request:MqControlBase): Promise<MqControlResult<MqPolicy>>
  quarantine(context:C, request:MqTargetControl): Promise<MqControlResult<MqDeliveryRow>>
  replay(context:C, request:MqTargetControl): Promise<MqControlResult<MqDeliveryRow>>
  abandon(context:C, request:MqTargetControl): Promise<MqControlResult<MqDeliveryRow>>
  applyConfiguration(context:C, request:MqControlBase & {sourceRevision:string}): Promise<MqControlResult<MqPolicy>>
  preserve(context:C, request:MqLifecycleControl): Promise<MqControlResult<MqLifecycle>>
  releasePreservation(context:C, request:MqLifecycleControl): Promise<MqControlResult<MqLifecycle>>
  retirePayload(context:C, request:MqLifecycleControl): Promise<MqControlResult<MqLifecycle>>
  disposeMetadata(context:C, request:MqLifecycleControl & {sourceClosureRef:string}): Promise<MqControlResult<MqLifecycle>>
  maintainLifecycle(context:C, scope:MqPartition, batch?:MqBatch): Promise<MqBatchResult|MqFailure>
  prepareCutover(context:C, request:MqCutover): Promise<MqControlResult<MqProviderState>>
  applyCutover(context:C, request:MqCutover): Promise<MqControlResult<MqProviderState>>
  rollbackCutover(context:C, request:MqCutover): Promise<MqControlResult<MqProviderState>>
  queryHistory<K extends MqHistoryKind>(context:C, request:MqQuery<K>): Promise<MqRead<readonly MqRows[K][]>>
  exportHistory(context:C, request:MqExportRequest): Promise<MqRead<MqExport>>
  health(context:C, scope:MqScope): Promise<MqRead<MqOverview>>
  workerHeartbeat(context:C, scope:MqPartition, worker:{id:MqId;providerRef:MqToken;state:'ready'|'draining'|'degraded'|'stopped'}): Promise<{outcome:'committed';observedAt:MqInstant}|MqFailure>
  relayEvidence(context:C, scope:MqPartition, batch?:MqBatch): Promise<MqBatchResult|MqFailure>
  relayEvents(context:C, scope:MqPartition, batch?:MqBatch): Promise<MqBatchResult|MqFailure>
}
```

All constituent `Mq*` types are target named exports of `/server`. IDs generated by MQ are canonical lower-case UUIDv4; external opaque IDs, references and checkpoint evidence are nonempty, bounded to 512 characters, tokens 1–96 ASCII characters, reason ≤500 characters; no whitespace-only value, non-finite number, unknown object property or invalid timestamp. Control expected revision 0 only for registration or initial applied policy. References to resources are selectors, never grants; target scope must match authoritative data; command actor, policy and assurance come from trusted context rather than the request. The `code` in Booking-compatible MqCustodyReceipt is a prefixed MqErrorSuffix code; never include confidential detail. Reconcile returns not-found only after authorised, definitive read; no source checkpoint on not-found. For source checkpointing, accepted/duplicate are positive custody even if checkpoint pending/unknown. Retry the identical claim; do not modify commitment reference or payload.

History redactions omit fields not permitted, never mask them by fabricated values. Stable row ID is mandatory only where the record's existence is authorised; otherwise the entire row is absent. Rows that cannot be safely disclosed are absent from the authorised projection. Aggregate queries return a single projected row; missing aggregate authority is denied. Filter q is literal search; state only deliveries; producer/consumer apply only where projected; from/to only time-bearing record kinds; reject unsupported filter combinations and all filter/cursor use on aggregates. Query page continuation is a protected token. Export selection all rejects filters/cursor, matching rejects cursor, page permits cursor and filters; page size is 50. MqRead.value for export is a file and associated metadata, not a claim of download. All typed mutations return explicit outcomes even on timeout; cancellation before commitment refuses (safe code), after ambiguous commitment returns unknown, and after proven commitment returns committed with separately pending work. Do not expose secret lease tokens beyond the trusted worker/consumer port.

### Control preview and HTTP dispatch

`previewControl` returns only current authorised target scope, safe impact text, observed target revision and whether procedure completion is required. It requires the corresponding target-kind read permission and current management eligibility. It does not allocate a request, reserve a revision, start an approval, write a control or authorise a subsequent effect. Changes after the observation require a new preview; the command independently rechecks current authority, revision and every procedure. A denied target is never represented as empty impact. The operator’s `preview` callback calls this method; the host supplies no impact algorithm.

`handleHttp` dispatches only the §6 operator routes to the same typed methods. A trusted context authenticates the request, while each method establishes its own current resource/action permission. Route installation grants nothing. Current source interfaces have no `handleHttp` or `previewControl` overload.

### Public field constraints

| Value | Public constraint |
|---|---|
| MQ-owned ID | Canonical lowercase UUIDv4; allocated once and preserved on retry/replay |
| Source event ID / opaque external reference | Source-owned nonempty value, at most 512 characters; no whitespace-only strings |
| Token | Printable ASCII identifier, 1–96 characters |
| Instant | Valid canonical RFC 3339 UTC milliseconds; source occurredAt ≤ committedAt; trusted qualification is independent of timestamp syntax |
| Revision | Positive safe integer; expected revision 0 only for registration or initial applied policy |
| Reason | Sanitised text, at most 500 characters; no raw exception or personal detail |
| Claim content | Exactly one JSON payload or resource reference, no cycles/non-finite numbers/unknown fields, at most the applied canonical UTF-8 claim limit |
| Subscription selection | 1–100 distinct event types and schema versions; positive safe integer versions, exact matching |
| Query | Literal `q` at most 128 characters; page default 50, maximum 100; kind-specific filter rules below |
| Batch | Default/maximum 100 items, positive integer; protected continuation within the same authorised scope |

`MqScope` is bound to the actual local installation and independently verified owner. Tenant scope requires tenant and owning group; installation scope has no invented tenant/group. A reference selects a resource and never grants access. `MqActor` identifies the current person/workload and security domain without mirroring IAM membership. `MqPolicy.partition` is the tenant or installation partition, distinct from an individual resource scope. Immutable duplicate comparison uses a private versioned `sha256-v1` digest of the complete RFC 8785 canonical claim, including scope and all source fields; it excludes mutable delivery state. The digest is not public or anonymous.

### Queries and exports

Kinds: overview (custody, active subscriptions, delivery state counts, policy, Audit backlog, provider/worker evidence), custody, subscriptions, deliveries, attempts, controls, administration (applied configuration, preservation and provider state). The current source `health` kind reports scoped counts only. Rows expose stable IDs, safe source/type/version, state, revision, qualified times, safe error codes and receipt classifications appropriate to kind; no raw payload, private digest, sensitive reference, actor details beyond authorised opaque reference or secrets. Search literal case-insensitive over permitted projected IDs/type/state/code before pagination; filter by state, source/consumer where relevant, and inclusive start/exclusive end UTC period; deterministic descending relevant time then ID. Keyset cursor is opaque, protected using an approved Cryptographic authenticated-encryption profile with an installation-scoped key and a maximum five-minute validity, integrity-protected and bound to the requesting principal, security domain, installation, partition, authorised group/resource projection, kind, filters and ordering; reject reuse in a different session context, after scope/permission changes or under a different account. No cursor or shared cache confers access. Page max 100, default 50. Aggregate overview and administration are single snapshots, no cursor or arbitrary filters. Separate pages not a stable snapshot. Recheck authority before disclosure; never return denied as empty. Apply authorisation before matching, counts, search, sort and pagination; return indistinguishable safe absence/denial where existence itself is protected. No shared count, timing-sensitive lookup, global search, aggregate or export may expose another scope's existence or activity. Installation technical health contains only installation-owned measurements and approved non-identifying capacity status; tenant-specific data requires separate authority.

Export native CSV (UTF-8, quoted and formula-safe) and JSON (typed projection): page 50 at cursor, all matching or all unfiltered, one fresh statement snapshot, max 1,000 rows and 2 MiB; exceed either bound refuse, not truncate. Include kind, scope, filters, observation, row count, coverage, completeness and continuation; export is independent of the displayed page observation. Independent export permission, current source/recipient field-level authority and release-intent evidence with count, digest, filter digest and format committed before return, not proof of download. Deny if required prior Audit receipt absent. No arbitrary import: provider migration uses private versioned transport snapshot with integrity verification and scope, not user-controlled import or fabricated source events.

Reporting consumes authorised native aggregates/read projections with distinct custody count, delivery count, attempts, acknowledgements, unknown attempts, retries, quarantine, replay, revoked/abandoned, backlog/oldest eligible age, custody and dispatch latency, throughput per period, provider/worker state and Audit pending count. Dimensions tenant, authorised group, producer/type/version, consumer, state, policy revision and time bucket; counts identify denominator and observation/coverage. Derived reports belong to Reporting, not MQ. No shared Search indexing of payload or protected history; native bounded search meets operational discovery. No authoritative custody/authority cache; any in-memory non-sensitive metrics are labelled sampled, expire after 30 s, invalidated on policy/scope change and dispensable. Cross-domain Reporting/Observability outage does not prevent safe transport.

### Events and contributions

Owned committed events use source message-queue, version 1, stable event ID, actual tenant/group or explicit installation scope, resource ID/revision, qualified time, actor/workload, correlation, action, outcome and applicable policy revision. Types: subscription.registered/changed/revoked; custody.accepted/checkpointed; delivery.quarantined/replayed/revoked/abandoned; dispatch.paused/resumed; configuration.applied; lifecycle.preserved/released/payload-retired/metadata-disposed; provider.cutover-prepared/cutover-applied/cutover-rolled-back; export.release-intended. Publish only to explicitly authorised interested consumers via MQ's own committed outbox, with same transport rules; do not automatically subscribe MQ to its own changes. Attempt telemetry is not a business event; no recursive publication for relay/diagnostic failures. Audit evidence is independently delivered via an authorised direct durable intake port; no dependency on MQ delivering its own evidence before progress. Portable envelope mapping follows CloudEvents 1.0.2 where applicable, document versioned schemas/operations using AsyncAPI; no mandatory AMQP or external broker protocol.

### Diagnostics and health

Audit vocabulary: message-queue.subscription.register/change/revoke, dispatch.pause/resume, delivery.quarantine/replay/abandon, configuration.apply, lifecycle.preserve/release/retire/dispose, provider.prepare/apply/rollback, history.export, authority.denied, privacy.restrict, recovery.reconcile. Record actor/workload and security domain, action, actual installation and tenant/group or installation scope, source/recipient scope when relevant, scoped resource, request identity, policy/approval/assurance references, prior and resulting revision, qualified instant, outcome and certainty, reason code and correlation; export adds count/digest and selection, never bytes. Capture sensitive read/release and failed privileged/security decisions as required by policy. Independent Audit acceptance is separately checkpointed; no raw payload. If mandatory evidence cannot persist, deny affected command/disclosure; ordinary safe transport is not undone by optional diagnostic loss.

Logging codes (prefix message-queue.): intake.refused, custody.unknown, checkpoint.failed, dispatch.lease-expired, consumer.unavailable, receipt.unknown, retry.scheduled, delivery.quarantined, authority.denied, policy.invalid, clock.unavailable, capacity.reached, provider.degraded, pointer.inconsistent, worker.stale, evidence.pending, evidence.failed, lifecycle.blocked, cutover.failed, recovery.inconsistent, service.started/stopped. Info for lifecycle and scheduled retry; warning for bounded pressure/refusal/expiry; error for unavailable dependency, unknown receipt, quarantine and failed evidence; critical for invariant violation, cross-scope disclosure risk or unrecoverable custody. Include safe scope/ID, attempt, revision, code, qualified time, duration and correlation where permitted. Redact payload, credential, digest, raw exceptions and personal attributes. Logging outage is signalled through bounded local counters/health, not recursive logs or unbounded buffer. Observability receives scoped counters, latency histograms, backlog/age, saturation, worker freshness, pointer check and evidence lag; cardinality bounded by approved dimensions, never per-event metric labels. Sampling/loss explicit; trace correlation safe and independently authorised. Read diagnostics through respective owner contracts.

### Current source API signatures

```ts
export type QualifiedTime = Readonly<{instant:string; evidenceId:string; quality:'qualified'}>;
export type Envelope = Readonly<{tenantId:string; producerId:string; eventId:string; eventType:string; schemaVersion:number; resourceId:string; resourceRevision:string; correlationId:string; causationId?:string; occurredAt:QualifiedTime; classification:string; payload:unknown}>;
export type Claim = Readonly<{checkpoint:string; commitmentEvidence:string; event:Envelope}>;
export type Accepted = Readonly<{state:'accepted'; eventId:string; transportId:string; checkpoint:string}>;
export type Custody = Accepted | Readonly<{state:'unknown'|'refused'; code:string}>;
export interface SourceOutbox { claim():Promise<Claim|null>; acknowledge(claim:Claim, receipt:Accepted):Promise<void> }
export interface CustodyPort { /** Return accepted only after durable commit or exact duplicate reconciliation. */ accept(claim:Claim, time:QualifiedTime):Promise<Custody> }
export interface IntakeAuthority { /** Verify trusted origin, commitment, schema and disclosure. */ permits(claim:Claim):Promise<boolean> }
export interface ClockPort { now():Promise<QualifiedTime|null> }
export type Result = Custody | {state:'empty'} | {state:'source-checkpoint-pending';receipt:Accepted};
export function handoff(source:SourceOutbox,store:CustodyPort,authority:IntakeAuthority,clock:ClockPort):Promise<Result>
interface RuntimeSql { query(sql:string, values:readonly unknown[]):Promise<{rows:readonly {receipt:unknown}[]}> }
export type Lease = Readonly<{deliveryId:string;attemptId:string;tenantId:string;consumerId:string;subscriptionId:string;subscriptionRevision:number;transportId:string;leaseUntil:string}>;
export type Outcome = 'acknowledged'|'retry'|'unknown'|'quarantined';
export type Disposition = {state:'committed';outcome:Outcome}|{state:'refused'|'unknown'};
export type HistoryKind = 'deliveries'|'subscriptions'|'attempts'|'health'|'custody'|'controls'|'administration'|'overview';
export type Control = Readonly<{tenantId:string;actorId:string;requestId:string;targetId:string;reason:string;policyRevision:string} & (
 {action:'subscription-put';expectedRevision:number;consumerId:string;producerId:string;eventType:string;schemaVersion:number;classification:string} |
 {action:'subscription-revoke';expectedRevision:number} | {action:'dispatch-pause'|'dispatch-resume';expectedRevision:number} | {action:'replay'} |
 {action:'configuration-apply';expectedRevision:number;configurationRevision:string;settings:MessageQueuePolicy} |
 {action:'preservation-hold'|'preservation-release'|'payload-retire';expectedRevision:number})>;
export type ControlResult = {state:'committed';controlId:string;auditState:string}|{state:'refused'|'unknown';code?:string};
export type HistoryResult = {state:'available';items:readonly Record<string,unknown>[];observedAt:QualifiedTime;nextCursor:string|null;completeness:'page'|'aggregate'}|{state:'refused'|'unavailable'};

export interface DeliveryPort {
 lease(time:QualifiedTime):Promise<Lease|null>;
 disclose(lease:Lease,time:QualifiedTime):Promise<Envelope|null>;
 finish(lease:Lease,outcome:Outcome,time:QualifiedTime):Promise<Disposition>;
 control(request:Control,time:QualifiedTime):Promise<ControlResult>;
 history(tenantId:string,kind:HistoryKind,cursor:string|null,limit:number):Promise<readonly Record<string,unknown>[]|null>;
}
export interface InterrogationPort {
 query(tenantId:string,kind:QueryKind,cursor:string|null,limit:number,search:string,state:string):Promise<readonly Record<string,unknown>[]|null>;
 recordExport(record:Record<string,unknown>,time:QualifiedTime):Promise<{controlId:string;auditState:'pending'}|null>;
}

export interface Authority<Context> {
 dispatch(context:Context,lease:Lease):Promise<boolean>;
 history(context:Context,tenantId:string,kind:HistoryKind):Promise<boolean>;
 /** Independent export policy, including actor, classification, purpose and durable Audit eligibility. Missing permit denies export. */
 exportHistory?(context:Context,tenantId:string,request:NativeExportRequest):Promise<ExportPermit|null>;
 /** Must verify actor, tenant, recent assurance, target, policy, approval and durable Audit recovery eligibility. */
 control(context:Context,request:Control):Promise<boolean>;
 /** Separate host-only permission and verified effective Configuration provenance. */
 configure?(context:Context,request:Extract<Control,{action:'configuration-apply'}>):Promise<boolean>;
 /** Separate, current Privacy/Legal authority; verify hold identity, legal constraints, disposal and Audit policy. */
 lifecycle?(context:Context,request:Extract<Control,{action:'preservation-hold'|'preservation-release'|'payload-retire'}>):Promise<boolean>;
}
export interface Consumer {
 /** Acknowledge only after independent durable intake; use producerId+tenantId+eventId as deduplication key. */
 receive(lease:Lease,envelope:Envelope):Promise<Outcome>;
}
export interface ConsumerResolver { resolve(lease:Lease):Promise<Consumer|null> }
export type WorkerResult = {state:'idle'|'held'|'unavailable'}|Disposition;

export type QueryKind=Exclude<HistoryKind,'health'>
export type QueryFilter={search?:string;state?:string}
export type NativeExportRequest={kind:QueryKind;format:'csv'|'json';scope:'page'|'matching'|'all';cursor?:string|null;filter?:QueryFilter}
export type ExportPermit={actorId:string;policyRevision:string}

export type ExportResult = {state:'available';content:string;mediaType:string;filename:string;rowCount:number;controlId:string;auditState:'pending'}|{state:'refused'|'unavailable'|'too-large'}
interface DevelopmentService<C> {
 handoff(context:C,source:SourceOutbox):Promise<Result>
 dispatchOne(context:C):Promise<WorkerResult>
 history(context:C,tenantId:string,kind:HistoryKind,cursor?:string|null,limit?:number):Promise<HistoryResult>
 queryHistory(context:C,tenantId:string,kind:QueryKind,cursor?:string|null,filter?:QueryFilter,limit?:number):Promise<HistoryResult>
 exportHistory(context:C,tenantId:string,request:NativeExportRequest):Promise<ExportResult>
 control(context:C,request:Control):Promise<ControlResult>
 auditOutbox:AuditOutbox
}
export function composeMessageQueue<C>(options:{sql:RuntimeSql;clock:ClockPort;intake:(context:C)=>IntakeAuthority;authority:Authority<C>;consumers:ConsumerResolver}):DevelopmentService<C>
```

<a id="control-evidence-relay"></a>

### Current source adapters and evidence relay

`sourceOutbox` is a named export from `/outbox` and `/server`. Types below belong to `/outbox`; audit declarations belong to `/audit`, with `relayControlEvidence` also re-exported by `/server`. The host binds only the producer's own committed outbox. The consumer commits its own deduplication and intake before reporting acknowledgement.

```ts
interface ProducerOutboxStore {
  claimCommitted(): Promise<Claim | null>
  checkpoint(claim: Claim, receipt: Accepted): Promise<void>
}
declare function sourceOutbox(store: ProducerOutboxStore): SourceOutbox
interface ConsumerIntakeStore<T> {
  commitOnce(identity: { tenantId: string; producerId: string; eventId: string },
    event: T): Promise<'committed' | 'duplicate' | 'conflict'>
}
type ControlEvidence = Readonly<{ controlId: string; tenantId: string; actorId: string;
  action: string; targetId: string; reason: string; policyRevision: string;
  occurredAt: string; clockEvidence: string }>
type AuditReceipt = { state: 'accepted'; receiptId: string }
  | { state: 'pending' | 'unknown' | 'refused' }
interface AuditIntake { accept(evidence: ControlEvidence): Promise<AuditReceipt> }
interface AuditOutbox {
  pending(tenantId: string, limit: number): Promise<readonly ControlEvidence[]>
  checkpoint(tenantId: string, controlId: string, receipt: AuditReceipt,
    time: QualifiedTime): Promise<boolean>
}
declare function postgresAuditOutbox(sql: RuntimeSql): AuditOutbox
declare function relayControlEvidence<C>(context: C, tenantId: string,
  authority: (context: C, tenantId: string) => Promise<boolean>,
  outbox: AuditOutbox, audit: AuditIntake, clock: ClockPort, limit?: number):
  Promise<{ state: 'refused' | 'unavailable' }
    | { state: 'held' | 'observed'; accepted: number; pending: number }>
```

Relay limit defaults to 20, range 1–100. Recheck authority per item. Only a matching explicit accepted receipt checkpoints; outage, pending/refused/unknown and invalid receipt retain recoverable evidence. `controlId` remains stable on retry. This tenant-only schema-1 shape does not represent installation-owned evidence. Use the full target `MqEvidence` for installation scope. Direct outbox access and the PostgreSQL adapter are privileged server bindings, never browser or generic SQL interfaces.


### Source cooperation facets

Booking and other registered producers use `MqService<C>.handoff` and `reconcileCustody` with the exact `MqClaim`, `MqSourceClaimPort` and `MqCustodyReceipt` shapes. A source transaction sequence does not establish delivery order. The current source factory has its own separately specified signature.

#### Scheduler lifecycle source binding

Use `MqService<C>.handoff` and `reconcileCustody` with the following source binding. Scheduler claimOutbox supplies original committed event ID, source sequence, source ref, type/version, recorded UTC and correlation; independently bound Scheduler adapter supplies verified commitment evidence, stable checkpoint token (opaque source receipt reference), exact scope, approved purpose/classification and the minimum safe event payload. Destination selection is a verified subscription, not authority from an event field. `MqSourceClaimPort.verifyCommitted` independently verifies exact event and claim, not another owner's private store; checkpoint maps accepted/duplicate matching custodyId/eventId to Scheduler recordHandoff accepted with a source-owned receipt reference. Unknown checkpoint retains the same identity for retry; refused/unknown custody never acknowledges source and stays pending or quarantined under original policy. Positively not-found after reconciliation allows retry of the same event only. Transport acceptance is not Scheduler execution, Audit custody or recipient processing. MQ never starts a schedule; Scheduler never waits for MQ in its domain transaction. There is no reverse runtime dependency. Source claim acquisition fences remain producer-owned; a new acquisition fence must not change an already accepted immutable MQ claim.

#### Process source cooperation facet

These are additive, server-only compatibility-1 projections of the target service. They create no runtime dependency on Process, new route or permission. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export type ProcessCommittedEvent = { schemaVersion: 1; eventId: string; source: 'process'; type: string; resource: ProcessSourceRef; revision: string; effectiveAt: string; recordedAt: string; correlationId: string; causationId?: string; state?: string }
export interface ProcessMessageQueueFacet<E> {
  handoffProcessEvent(c: ProcessBindingCall<E>, event: ProcessCommittedEvent): Promise<ProcessBindingReceipt<{ eventId: string }>>
  reconcileProcessEvent(c: ProcessBindingCall<E>, i: { eventId: string; source: ProcessSourceRef }): Promise<ProcessBindingReceipt<{ eventId: string }>>
}
```

Map to MqService.handoff/reconcileCustody using the registered Process source-owned immutable outbox claim MqSourceClaimPort, validated event catalogue and exact source sequence/identity. Scope mapping only when independently qualified, no widening into unrelated group/installation. No private table access, facts/evidence/reason/personal details. Provider custody accepted only after durable exact handoff; duplicates same event, out-of-order reconciled, retry same identity, unavailable/unknown retained in Process outbox; no business effect from transport.

## 6. API endpoints and typed operations

The table defines the optional target operator HTTP adapter, enabled only through explicit authorised API/operator composition. HTTP is a target service operation. It exposes no worker, source, evidence or SQL endpoint. The typed `MqService` methods remain the canonical calls. No remote provider, intake, worker, lease, receipt or evidence route is supplied; the server-only protocol table below exhaustively identifies those operations.

| Method and path / protocol operation | Public operation | Transport input / response | Security and failure mapping |
|---|---|---|---|
| GET /api/message-queue/history/:kind | queryHistory | requested authorised scope, cursor, limit, q, state, producer, consumer, from, to → page | Kind-specific read; no-store |
| POST /api/message-queue/controls/preview | previewControl | `MqOperatorCommand` → `MqRead<MqControlPreview>` | Target-kind read + management eligibility; no mutation |
| POST /api/message-queue/exports | exportHistory | typed export request → file with metadata | Read + independent export permit; durable release evidence; no-store |
| POST /api/message-queue/subscriptions | registerSubscription | command → receipt | Protected command |
| PATCH /api/message-queue/subscriptions/:id | changeSubscription | revision and patch → receipt | Protected command |
| POST /api/message-queue/subscriptions/:id/revoke | revokeSubscription | revision and reason → receipt | Protected command |
| POST /api/message-queue/dispatch/:action | pause / resume | action allowlist and revision → receipt | Protected command |
| POST /api/message-queue/deliveries/:id/:action | quarantine / replay / abandon | action allowlist, revision, confirmation → receipt | Protected command |
| POST /api/message-queue/configuration/apply | applyConfiguration | source revision and expected revision; server resolves full settings → receipt | Protected command; never trust client settings |
| POST /api/message-queue/custody/:id/:action | preserve / releasePreservation / retirePayload / disposeMetadata | action allowlist, revision, reason → receipt | Protected command and independent lifecycle permit |
| POST /api/message-queue/providers/:action | prepareCutover / applyCutover / rollbackCutover | approved plan reference, revision → receipt | Protected command and infrastructure authority |

All HTTP commands use server-resolved context, bounded body ≤16 KiB, CSRF protection for cookie sessions, request identity and explicit result body. Known committed returns 200 (201 for new registration), accepted asynchronous intent 202 with status reference, invalid 400, unauthenticated 401, denied 403, safely disclosable absent 404, conflict 409, oversized 413, throttled 429, unavailable 503. Unknown returns a qualified uncertain result with reconciliation instruction (503 if unable to establish commitment); no HTTP status alone proves outcome. Error representation uses safe RFC 9457 mapping; provider internals never exposed. Worker, source and evidence ports are server-only; no arbitrary browser dispatch.

| Protocol | Typed operations | Inputs, results and authority |
|---|---|---|
| Server-only direct call | `handoff`, `reconcileCustody` | `MqClaim`, committed source port → custody/reconciliation; `message-queue.handoff` |
| Server-only worker/consumer call | `dispatchOne`, `acknowledge`, `negativeAcknowledge`, `recoverDue`, `workerHeartbeat` | Exact §5 method inputs/results; scoped `message-queue.dispatch` |
| Consumer-owned server port | `acceptDelivery` | `MqIntakeRequest` → `MqIntakeReceipt`; current `message-queue.consume` plus independent source disclosure |
| Server-only maintenance/evidence call | `maintainLifecycle`, `relayEvidence` | Scoped bounded batches → qualified counts/failures; `message-queue.lifecycle.maintain` / `message-queue.evidence.relay` |
| Server-only status call | `health` | Scope → overview observation; `message-queue.status.read`; remote equivalent is history kind `overview` |
| Server-only source facet | Process `handoffProcessEvent`, `reconcileProcessEvent` | Exact §5 facet inputs/receipts; handoff authority, no new routes or permissions |
| Server-only development calls | `handoff`, `dispatchOne`, `history`, `queryHistory`, `exportHistory`, `control`, evidence relay and source adapter | Development §5 signatures and §8 authority callbacks; host callbacks do not create a package HTTP API |

### HTTP wire types and route rules

`handleHttp(context:C, request:Request):Promise<Response>` is a method of the target composed service, exported through `/server` as part of `MqService<C>`. It uses the fixed `/api/message-queue` namespace; the host may reverse-proxy that namespace without changing its relative paths. The host resolves `C` from its protected server session/workload boundary before invocation. MQ validates request shape, scope, resource, permission, assurance, procedure and all state transitions.

```ts
type MqHttpCommand = {
  [A in MqOperatorAction]: { action:A; request:Omit<
    Parameters<MqService<unknown>[A]>[1],
    'policyRef'|'approvalRef'|'assuranceRef'|'lifecycleProofRef'> }
}[MqOperatorAction]
```

Preview receives `MqHttpCommand`. Each mutation route receives the corresponding `MqHttpCommand['request']` selected by that route’s action. The handler resolves the omitted authority/procedure references independently; clients never submit a permission assertion. `scope`, resource and source-closure references remain requested selectors subject to independent verification. Exports receive `MqExportRequest`. Read/preview responses use the exact §5 read envelope; command responses use the exact corresponding `MqControlResult<T>`. No route returns a raw provider object.

| Route segment | Allowed value → typed method |
|---|---|
| `dispatch/:action` | `pause` → pause; `resume` → resume |
| `deliveries/:id/:action` | `quarantine` → quarantine; `replay` → replay; `abandon` → abandon |
| `custody/:id/:action` | `preserve` → preserve; `release-preservation` → releasePreservation; `retire-payload` → retirePayload; `dispose-metadata` → disposeMetadata |
| `providers/:action` | `prepare` → prepareCutover; `apply` → applyCutover; `rollback` → rollbackCutover |

GET `scope` is one percent-encoded UTF-8 JSON `MqScope` value; other filters/cursor are single UTF-8 query values and `limit` is a base-10 integer. Repeated parameters, unknown fields, invalid JSON, noncanonical integer forms, unsupported action/filter combinations and body/path selector conflicts return 400. JSON bodies require `application/json`, are bounded to 16 KiB and reject unknown fields. Unsupported media type returns 415, unsupported method 405 with Allow, and an unmatched route 404; none establishes protected resource absence. Successful read/preview returns 200, not a command receipt. All responses are no-store. The handler uses the §7 code/outcome vocabulary; cancellation and an uncertain mutation preserve the request identity for reconciliation. Native JSON export encodes `{ metadata, items }`; native CSV has a metadata row followed by record rows. Metadata contains kind, scope, selection, format, filter, observation/coverage/completeness, count and continuation where applicable. Response headers identify safe filename, content type, control ID and Audit disposition; they never contain payload, lease or authority proof. File bytes and response metadata describe the same fresh statement snapshot.

**CLI: Not applicable —** the artefact is consumed through typed services and optional operator HTTP/UI; repository provisioning/acceptance scripts are not consumer command interfaces.

HTTP scope/IDs are requested selectors. Resolve actor, actual scope, policy, assurance and procedure independently on the server. Apply the §5 request/result type for the mapped action; path and body selectors must agree. GET selectors encode scope/kind/filter/cursor/limit as URL parameters; commands use UTF-8 JSON. Exports return bounded UTF-8 CSV/JSON bytes, safe `Content-Disposition` and `Cache-Control: no-store`, with the `MqExport` observation, selection and evidence metadata. No automatic privileged route generation or external broker protocol.

Invoke `MqService.handleHttp(context, request)` on the composed target service for this HTTP surface. The host performs mechanical framework Request/Response adaptation and resolves trusted context; MQ owns routing, validation and guards. Direct typed use requires no HTTP adapter.

## 7. Error codes

MQ owns a versioned catalogue under Error Normalisation schema 1, source message-queue. All suffixes below are prefixed message-queue. for both code and message key; categories and retry qualifiers use the shared vocabulary. Safe message contains only approved bounded field/revision/limit parameters. All errors preserve the known owned outcome independently of code. Default unknown exceptions map to internal/unknown, generic disclosure; never traverse hostile causes or reveal provider text. Use stateless Error Normalisation; source decides retry and outcome. Local generic fallback if normalisation fails.

| Code suffix | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| invalid-input, invalid-schema, invalid-cursor, invalid-policy | invalid | rejected; no until corrected | safe field only |
| unauthenticated | unauthenticated | rejected; conditional after authentication | generic |
| forbidden, scope-denied, assurance-required, approval-required, hold-active | forbidden | rejected; conditional on independent authority | generic; no hidden resource |
| not-found | not_found | rejected; no | authorised absence only |
| identity-conflict, revision-conflict, stale-lease, incompatible-version, invalid-state, retention-not-due | conflict | rejected; conditional reconciliation/correction | safe state/revision if authorised |
| capacity, rate-limit, circuit-open | throttled | rejected; conditional backoff | safe limit/retry time |
| too-large | invalid | rejected; no until narrowed | safe limit |
| provider-unavailable, clock-unavailable, authority-unavailable, configuration-unavailable, audit-unavailable, consumer-unavailable | unavailable | rejected if before commitment; otherwise uncertain; conditional | generic dependency classification |
| custody-unknown, receipt-unknown, checkpoint-unknown, control-unknown | unavailable | uncertain; conditional identical identity reconciliation | safe correlation only |
| permanent-rejection, attempts-exhausted, replay-exhausted | conflict | committed quarantine or refused replay; no automatic retry | safe transport state |
| unsupported | invalid | rejected; no | safe operation type |
| internal | internal | unknown unless source proves otherwise; conditional | generic |


### Current source error results

Development result discriminants are `state`, not target `outcome`; optional string codes are not prefixed. An absent code does not imply success. Preserve the result body rather than casting it to `MqError`.

| Code or result | Condition / certainty | Consumer recovery |
|---|---|---|
| `source-unavailable` | Source claim call failed; `unknown`, no confirmed custody | Recover source, reconcile same committed identity |
| `invalid-envelope`, `intake-denied`, `authority-unavailable`, `clock-unavailable` | Confirmed admission refusal; control can also return `clock-unavailable` | Correct input or restore current authority/time before identical retry |
| `identity-conflict` | Claim identity already exists with different immutable content; refused | Investigate source identity; never overwrite or change identity to mask conflict |
| `backpressure` | Development custody/dispatch capacity refused | Back off; leave source pending |
| `custody-unconfirmed`, `invalid-provider-receipt`, `receipt-mismatch` | Custody may have committed; `unknown` | No producer checkpoint; reconcile by identical claim |
| `source-checkpoint-pending` | Positive accepted custody retained; source checkpoint failed | Retry checkpoint with same claim/receipt; no new business event |
| `invalid-configuration`, `revision-conflict`, `request-conflict`, `already-preserved`, `not-preserved`, `retirement-ineligible`, `subscription-changed` | Development control refusal from invalid settings, revision/request conflict, hold state, retirement eligibility or changed subscription; no successful control receipt | Correct exact request/policy/revision; disclose absence only under current authority |
| `too-large` | Export exceeds row/byte ceiling | Narrow request; no truncation |
| `refused`, `held`, `unavailable`, `unknown` without a code | Validation/authority hold, dependency loss or ambiguous transition, as stated in §11 | No success inference or blind reissue after uncertain commitment |

Raw adapter methods may throw on malformed provider output; composed service methods return bounded development outcomes. `sourceOutbox.acknowledge` rejects a mismatching receipt, leaving the source uncheckpointed. A dependency exception never supplies a public provider exception message.

## 8. Permissions

IAM resolves current service or person, installation/security domain, effective tenant/group or installation scope, resource, account standing, session and assurance. Authorisation supplies explicit actor/action/resource/context decision; MQ enforces its own scope, revision and workflow invariants on every typed/HTTP operation and before each disclosure. No role name grants implicit access. Grants are assignable by authoritative IAM; operator, producer and consumer identities are distinct least-privilege workloads. No parent tenant inheritance or unrestricted platform administrator access; separately granted cross-tenant work enumerates each authorised scope and never merges payload or evidence. Installation controls require installation-scoped authority, not invented tenant ownership. Request, route, dispatch, receipt, history, export and command gates obtain a fresh authoritative decision for the actual resource and recipient immediately before commitment or disclosure; no cached positive decision, standing token or previously accepted event grants future access. If revocation occurs after a disclosure already began, fence the outstanding lease on detection, prevent further disclosure or acknowledgement and retain uncertainty; already received data cannot be recalled. Reconcile current authority before retry or replay. MQ owns no IAM event mirror; optional committed authority-change signals accelerate reconciliation but never replace the current check. If the current decision cannot be established, hold or deny affected work without changing unrelated scope.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| message-queue.handoff | submit and reconcile | registered producer and owned claim scope | trusted committed-source port |
| message-queue.consume | receive | registered consumer, current subscription and resource | fresh disclosure authority; business access separate |
| message-queue.dispatch | lease, finish, recover, heartbeat | scoped worker | workload-only, lease fencing |
| message-queue.status.read | overview, health | authorised tenant or installation | scoped counts; no payload |
| message-queue.custody.read | custody history | tenant/group/resource | explicit field disclosure |
| message-queue.subscription.read | subscriptions | same | explicit scope |
| message-queue.delivery.read | deliveries and attempts | same | explicit scope |
| message-queue.control.read | controls | same | evidence projection only |
| message-queue.administration.read | administration | same or installation | redacted policy and provider state |
| message-queue.history.export | export | independently permitted selection | matching read + export purpose |
| message-queue.subscription.manage | create/change/revoke | subscription scope | protected control |
| message-queue.dispatch.manage | pause/resume | tenant or installation-owned partition | protected control |
| message-queue.recovery.manage | quarantine/replay/abandon | delivery scope | protected control, impact preview |
| message-queue.configuration.manage | apply policy | tenant or installation scope | verified Configuration snapshot |
| message-queue.lifecycle.manage | hold/release/retire/dispose | custody scope | separate Privacy/Legal permit |
| message-queue.lifecycle.maintain | routine disposition already due | scoped maintenance workload | approved lifecycle policy, holds and Privacy/Legal authority; no preserve or release |
| message-queue.provider.manage | cutover/rollback | explicit provider scope | Infrastructure authority |
| message-queue.evidence.relay | relay independent evidence | scoped workload | no operator/public HTTP |

Only service identities hold `message-queue.handoff`, `message-queue.consume`, `message-queue.dispatch`, `message-queue.evidence.relay` and `message-queue.lifecycle.maintain`. They are declared medium risk, because Authorisation permits no high or critical permission to a service caller. They are never human grants. `message-queue.lifecycle.maintain` covers only routine retirement and disposal already due under the approved lifecycle policy, with every Privacy, Legal Compliance, hold, fence and evidence condition unchanged; preservation, release and any operator-requested retirement or disposal remain `message-queue.lifecycle.manage`, which only people hold.

Protected controls require fresh current authority, explicit reason, target and expected revision, confirmation, phishing-resistant assurance and authentication recency no more than five minutes for human high-risk actions, conditional independent approval under applicable policy, and recoverable durable accountable evidence. Approval is supplied by Workflow/authoritative procedure, not inferred from a request or transport event. Required procedures cannot be bypassed by direct invocation; validate policy/approval bound to actor, target, action and revision at commit. Automated lifecycle work uses explicit scoped workload authorisation and approved policy, never fabricated human assurance. Mandatory prior independent Audit acceptance of the exact attempted intent is a precondition where policy requires it, using the separate stable evidence UUID and bound receipt in §11; otherwise commit recoverable source evidence atomically and disclose Audit pending. Record actual outcome separately from intent. Failure before required evidence commits refuses; later relay failure never rewrites completed transport.

### Authorisation catalogue mapping

| MQ public permission | Registered permission |
|---|---|
| message-queue.administration.read | message-queue.administration:read |
| message-queue.configuration.manage | message-queue.configuration:manage |
| message-queue.consume | message-queue:consume |
| message-queue.control.read | message-queue.control:read |
| message-queue.custody.read | message-queue.custody:read |
| message-queue.delivery.read | message-queue.delivery:read |
| message-queue.dispatch | message-queue:dispatch |
| message-queue.dispatch.manage | message-queue.dispatch:manage |
| message-queue.evidence.relay | message-queue.evidence:relay |
| message-queue.handoff | message-queue:handoff |
| message-queue.history.export | message-queue.history:export |
| message-queue.lifecycle.maintain | message-queue.lifecycle:maintain |
| message-queue.lifecycle.manage | message-queue.lifecycle:manage |
| message-queue.provider.manage | message-queue.provider:manage |
| message-queue.recovery.manage | message-queue.recovery:manage |
| message-queue.status.read | message-queue.status:read |
| message-queue.subscription.manage | message-queue.subscription:manage |
| message-queue.subscription.read | message-queue.subscription:read |

Resource descriptor type is the prefix before colon, bound to exact actual resource, source owner and revision. Definition owner message-queue, scope kind tenant/installation only as applicable, publicEligible/guestEligible/delegable/ownerDelegable false; read effect view, all other effects change. Read risk low except evidence/custody-sensitive read as policy raises; export high, lifecycle control and provider destructive/control critical, other management high. `message-queue.handoff`, `message-queue.consume`, `message-queue.dispatch`, `message-queue.evidence.relay` and `message-queue.lifecycle.maintain` are service-only, medium risk and never human grants, because Authorisation permits no high or critical permission to a service caller. Management/export requires independent policy, high-risk human step-up ≤5 minutes and applicable procedure; no broadened wildcard or alias. Register canonical definitions once; MQ exposes dotted names unchanged. A provider mismatch or invalid catalogue denies activation.

## 9. Screens

The operator is embeddable at the host-selected route; `/message-queue` is the conventional placement, never an automatically installed page or grant. The target component accepts the following binding:
```ts
type MqOperatorProps = {
  binding: {
    contextKey:string; scope:MqScope; locale?:string; timeZone?:string;
    query<K extends MqHistoryKind>(request:MqQuery<K>):Promise<MqRead<readonly MqRows[K][]>>
    exportData(request:MqExportRequest):Promise<MqRead<MqExport>>
    command(operation: MqHttpCommand):Promise<MqControlResult<unknown>>
    preview(operation:MqHttpCommand):Promise<MqRead<MqControlPreview>>
  }
}
type MqOperatorAction = 'registerSubscription'|'changeSubscription'|'revokeSubscription'|
  'pause'|'resume'|'quarantine'|'replay'|'abandon'|'applyConfiguration'|'preserve'|
  'releasePreservation'|'retirePayload'|'disposeMetadata'|'prepareCutover'|'applyCutover'|'rollbackCutover'
type MqOperatorCommand = {
  [A in MqOperatorAction]: { action:A; request:Parameters<MqService<unknown>[A]>[1] }
}[MqOperatorAction]

```
The action determines the exact service method input; reject mismatched request fields before effects. Preview is a read-only authorised projection of current target state, scope, revision, effect and procedure requirements, never an approval or control receipt. No public emits or slots; operator interaction is via callbacks returning the same trusted typed result; contextKey is a stable session/scope selection identifier and grants nothing. Host routes use server-resolved context; protected HTTP mappings above accept only request fields for their action, path ID/action authoritative selectors with matching body if repeated. GET scope and filter selectors are parsed to MqQuery; POST body is the corresponding control without trusted actor/approval/assurance supplied by the browser; configure resolves full authorised snapshot server-side. Response is the corresponding typed envelope or bounded file with metadata (Content-Type, safe Content-Disposition, no-store); error response carries RFC 9457 problem details with safe MQ code, outcome and operation ID. No auto-generated privileged worker routes. Optional UI extends accepted UI once and includes its stylesheet in Theme Manager utility pipeline. Target resource contributions: root help/ (en-GB topics in §9) and i18n/ (en-GB messages including the complete error key catalogue), distributed as versioned source-owned resources through the Composition Standard resource contribution envelope; the target public resource declarations below define their distribution locations. Host discovers and activates them once, never copies messages. Developer help is independent of operator mode. Resource selection grants no permission and never copies resources into another owner’s namespace.

Optional operator workspace at the selected embedding surface; host navigation Capabilities → Message Queue, no authority from navigation. Use shared UI and Theme Manager semantic tokens, accepted operational workspace visual language and WCAG 2.2 AA. No browser access to queue/database, raw payload, digest or lease token. All views distinguish loading, confirmed empty, denied, unavailable, stale/partial, successful and uncertain results; accessible status announcements, focus after errors, keyboard and touch operation, responsive tables/details, light/dark contrast, reduced motion. Account, session, security-domain, tenant, group or resource-scope change cancels pending reads/exports, clears old data, filters, cursors, selected records and pending confirmation; discard late responses from the old context. Revocation clears protected content; different tabs/accounts do not reuse scoped results or confirmation state. Present the active authorised context and require explicit scope selection for separately granted support operations. Installation health and tenant workspaces are distinct, with no implicit cross-scope navigation. Each command previews scope, revision, reason, effect and uncertainty, requires applicable confirmation/approval, and shows committed result separately from pending Audit. Disable unavailable actions without implying permission. No new routes required for embedded sections; host may compose protected HTTP mappings in §6.

| Aspect | Requirement |
|---|---|
| Overview | Backlog, age, state counts, policy revision, worker and provider evidence, Audit pending, observation/coverage; refresh and navigate scoped details; status.read; queryHistory overview; help overview; message family overview |
| Subscriptions | Search/filter/page, producer, consumer, type/version, scope, revision, state; authorised register/change/revoke forms with validation and impact; subscription.read/manage; queryHistory and commands; help subscriptions; message family subscriptions |
| Custody and deliveries | Search/filter/page by safe IDs, time, source and status; expanded attempt timeline, retry due, receipt certainty and policy revision; custody.read/delivery.read; queryHistory; help deliveries; message family deliveries |
| Recovery | Quarantine selection, safe error and history, single quarantine/replay/abandon preview and confirmation, no replay-all; delivery.read/recovery.manage; queryHistory and recovery commands; help recovery; message family recovery |
| Administration | Applied settings/source revision, pause/resume, provider and worker observations, controlled cutover and rollback, preservation/retirement/disposal under separate permits; administration.read and applicable manage permission; queryHistory and protected controls; help administration/lifecycle; message families administration/lifecycle |
| History/export | Scoped selection, format, filters, bounds and observation; distinguish release intent from download; controls/custody/subscription/delivery read plus history.export; queryHistory/exportHistory; help export; message family history |

Each screen uses the operation and permission mapping in §§5–8. Optional Reporting-owned trends may embed authorised public reports; no duplicated report builder. Native help remains source-owned in root help/ with en-GB initial content, stable context message-queue.overview, subscriptions, deliveries, recovery, administration, lifecycle, export, integration and errors. Audience: authorised operator for respective screen; developer integration covers composition, claim/checkpoint, consumer deduplication, receipts, policy, provider recovery and safe failure; no credentials or unauthorised payload in help. Contextual help explains every destructive action, permission, uncertainty and recovery step. Publish versioned resource contributions per ADR-0011/0022, host selects and merges; no manual registration per topic. Headless mode retains developer docs and error resources.

Root i18n/ owns complete en-GB message catalogue: message-queue.{overview,subscriptions,deliveries,recovery,administration,lifecycle,history}.{title,field.*,action.*,state.*,validation.*,confirmation.*,feedback.*} for each named field/action/state/validation in screen definitions; error keys exactly §7 codes; shared state labels cover every delivery, custody, receipt, evidence, provider and worker state. Parameters limited to safe field label, count, revision, duration, limit, observation and authorised opaque ID; pluralisation and accessible labels required. Use BCP 47 host locale selection, approved fallback to en-GB, locale-aware numbers/dates and explicit zone for displayed instants; no hard-coded user-facing strings. Raw event type/ID and producer content are not translated by MQ; no content translation, currency or jurisdiction-specific UI rules beyond policy. No Help runtime dependency; missing optional resource service does not affect core.

### Public resource contributions

The target package distributes the following source-owned contributions. Public package metadata declares `resources` with `type`, namespace `message-queue`, schemaVersion `1`, the selected package’s release label, `location`, `locales: ['en-GB']` and access `public`. Resource discovery is declarative and deduplicated by selected package; it grants no runtime access and contains no installation data.

| Type | Public package location | Consumer responsibility |
|---|---|---|
| `native-help` | `help/` | Resolve the stable context identifiers listed above; `help/user-guide.md` is the operator entry point |
| `interface-messages` | `i18n/` | Resolve the complete en-GB namespace and safe error keys; retain approved locale fallback |
| Developer documentation | `docs/developer-guide.md` | Static package documentation; not a runtime Help or permission dependency |

Current source operator callbacks remain separately specified below. Missing required presentation contributions prevents operator activation; missing an optional resource viewer does not prevent headless transport. No consumer copies owner messages, writes per-topic registrations or invents a public resource export.

### Current source operator props

```ts
type DevelopmentOperatorKind = QueryKind
type DevelopmentPage = { state: string; items?: readonly Record<string, unknown>[];
  observedAt?: { instant: string; evidenceId?: string }; nextCursor?: string | null }
type DevelopmentOperatorProps = {
  load: (kind: DevelopmentOperatorKind, cursor: string | null) => Promise<DevelopmentPage>
  query?: (kind: DevelopmentOperatorKind, cursor: string | null,
    filter: QueryFilter) => Promise<DevelopmentPage>
  exportData?: (request: NativeExportRequest) => Promise<ExportResult>
  replay?: (deliveryId: string, reason: string, requestId: string) =>
    Promise<{ state: string; auditState?: string }>
  control?: (request: Record<string, unknown>) =>
    Promise<{ state: string; auditState?: string }>
  locale?: string
  timeZone?: string
  formatInstant?: (instant: string) => string
}
```

`load` is mandatory; missing `query` disables server search/filter, missing `exportData` disables export, and missing control callbacks disables the respective command. These callbacks must resolve server-authorised context and exact operation input; no browser-supplied actor/tenant is trusted. Omitted locale/time-zone use the platform formatter defaults; `formatInstant` overrides display only. There are no public emits or slots. Record details are internal to the operator, not a separate public import. The host must remount the development workspace with a new Vue `key` on session/account/scope change to discard old state and late requests; never reuse it across security contexts. Target mode owns the context-clearing behaviour described above. Development strings/resources do not establish target localisation support.

## 10. Headless surface

All `MqService` operations in §5, including policy application, preservation/disposal, provider cutover, evidence relay, query/export and readiness, remain available without the operator workspace. Source and consumer boundaries remain server-only. An alternative presentation calls those same operations and preserves:

| Duty | Required behaviour |
|---|---|
| Context and disclosure | Resolve current trusted context; clear old results on change; never expose payload, digest, lease token or protected existence |
| Commands | Validate exact target/revision, explicit reason, confirmation, assurance and applicable procedure; retain request identity through uncertainty |
| Results | Distinguish denied/unavailable/partial/empty, transport commitment, independent receipt and Audit pending |
| Export | Independent read and release permit, bounds, no-store response and durable release-intent evidence |
| Recovery | Single-delivery authorised replay, lease fencing, source closure and current hold/disposition checks |
| Operations | Mandatory persistence/time/authority readiness, bounded work, safe drain and reconciliation |

Disabling presentation removes UI/Theme Manager requirements only. It does not waive IAM, qualified time, policy, Privacy/Legal, evidence, storage or consumer durable intake.

## 11. Behaviour

### Routing and revisions

Only a trusted registered producer may submit its committed outbox claim. Its authority establishes the producer, supported event type and schema version, current ownership and disclosure scope. A tenant subscription belongs to one tenant and subscribing owning group; an installation subscription belongs to the explicit installation scope. Each names one registered consumer and a permitted producer/type/version set and source resource scope. Source and subscription group may differ only within the same tenant and with explicit current authority on both sides. The producer's immutable source ownership remains distinct from the subscription's recipient ownership. Matching is exact on partition, producer/type/version and authorised source/recipient scope; no arbitrary expressions, wildcard cross-tenant subscriptions or payload-based routing. A duplicate effective subscription for the same consumer and matching scope is refused to avoid unintended repeated delivery. Distinct explicitly registered subscriptions may receive independent deliveries. Register, change and revoke are revision-checked commands; historical revisions remain immutable. New custody snapshots the matching revisions atomically; registration is prospective, not automatic historical replay. Revocation or revision replacement prevents subsequent disclosure and acknowledgement under the obsolete revision; already disclosed data cannot be recalled. Undelivered obsolete deliveries become revoked, with attempts and evidence preserved; no silent migration to another recipient.

### Custody, leases and receipts

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Source pending → accepted custody | Committed immutable claim, authorised origin, valid schema and policy, capacity available | In one durable transaction record custody, selected subscription revisions, delivery rows and provider dispatch intent; zero matches is valid custody with zero deliveries; same installation-local partition/producer/event ID plus identical canonical claim reconciles to original ID | Accepted only after commit; refusal leaves source pending; ambiguous commit is unknown |
| Source checkpoint | Verified custody receipt for same immutable claim | Producer records its checkpoint independently; lost response or checkpoint is reconciled by retrying identical claim, not a new event ID | Checkpoint accepted, pending or unknown independently of custody |
| Pending/retry-wait → leased | Due delivery, current permission and revision, dispatch not paused | Atomic exclusive lease, stable delivery ID, new attempt ID, opaque single-use fencing token, 30-second expiry; recheck authority immediately before disclosure | Lease committed; no delivery if stale, revoked or unsafe |
| Leased → acknowledged | Independent durable consumer intake receipt with matching identity and unexpired lease | Consumer atomically deduplicates installation-local partition/producer/event ID in its own store and returns evidence only after commit; MQ records receipt and removes dispatch intent atomically | Acknowledged transport boundary only |
| Leased → retry-wait / quarantine | Explicit negative receipt, timeout, crash or unknown outcome | Preserve attempt outcome; exponential backoff with bounded jitter; expired lease fenced, unknown attempt recorded once; retry with same event and delivery IDs; quarantine when attempt limit or permanent failure reached | Retry due or quarantined; uncertain consumer effect remains unknown |
| Quarantine → retry-wait | Authorised single-delivery replay, compatible current subscription, retained payload, current policy, no conflicting lease | Preserve event and delivery IDs; increment replay cycle, create new attempt on next dispatch; no replay of acknowledged, revoked or retired deliveries | Committed replay intent, not receipt |
| Pending/retry/leased → revoked | Subscription revocation, scope withdrawn or policy permanently prohibits delivery | Fence new disclosures and acknowledgements, remove obsolete dispatch intent; record prior uncertainty separately | Revoked; not proof of non-receipt |
| Pause/resume | Authorised revision-checked partition control | Stop new disclosures while paused; custody remains possible subject to capacity; valid in-flight acknowledgement may finish unless permission revoked | Applied revision; no implied worker shutdown |

At-least-once-compatible delivery, no ordering or exactly-once guarantee. Consumer must tolerate duplicate and out-of-order delivery, recheck current business permission and reconcile its own business state. Never hold a database transaction or lock while calling a consumer. Acknowledgements after lease expiry, duplicate conflicting receipts and stale tokens cannot complete a later attempt. Use qualified Clock time for due/expiry and monotonic elapsed time for local timeouts. If time or current authority is unavailable, refuse new leases and time-sensitive controls; preserve accepted work. An ambiguous provider result is not a permanent failure or a successful outcome.

Retry delay after failed attempt n is uniformly jittered between half and all of min(retryMaxSeconds, retryBaseSeconds × 2^(n−1)), rounded up to seconds. Count attempts at lease commitment, including crash/expiry. Maximum five attempts per cycle, maximum three controlled replay cycles, subject to lower policy limits. Permanent schema incompatibility, explicit non-retryable intake rejection or exhausted attempts quarantines; authority withdrawal revokes. An authority hold is a dispatch eligibility restriction, not a separate custody state; pending/retry-wait work remains durably queued but ineligible until current authority permits, and any already leased attempt is fenced and completed as unknown on expiry. No automatic quarantine replay or bulk redrive. Consumers must return a bounded accepted/duplicate/retry/permanent/unknown intake result before lease expiry; otherwise MQ treats receipt as unknown. Backpressure and circuit breaking prevent repeated unavailable-consumer calls: after five consecutive unavailable/unknown receipts for a consumer in an owning partition, suspend its new dispatch for 30 seconds, allow one probe, reopen on success or repeat bounded delay; revocation is never bypassed.

### Manual recovery and terminal outcomes

`quarantine` accepts a pending, retry-wait or leased delivery under current recovery authority. It fences any active lease, removes further dispatch eligibility and records outstanding receipt uncertainty. It cannot undo an acknowledged intake or reopen a revoked/abandoned delivery. `replay` accepts only quarantined work with retained payload, current compatible subscription/disclosure, no conflicting lease and available replay allowance; it preserves event/delivery identity and starts a new bounded cycle. Other states return `message-queue.invalid-state`.

`abandon` explicitly terminates unresolved work under recovery permission and current independent lifecycle authority, reason, confirmation and applicable procedure. It fences a lease and preserves unknown receipt history; it neither proves non-receipt nor disposes payload. Acknowledged/revoked/abandoned work cannot be reopened. Retirement/disposal still requires the separate lifecycle conditions and authority below. Identical already-committed command identities reconcile before state eligibility is evaluated for a new command.

### Idempotency and protected commands

Commands are idempotent by partition and request ID with immutable content and originating actor/context, revision-checked at commit. An independently authorised successor may reconcile a prior command through protected history, not impersonate its actor or reuse its request identity. Concurrent conflicting controls return a revision conflict; no last-writer-wins across accounts. Every protected command uses the common authority, procedural and evidence gate in §8; no direct endpoint bypass. No general public publish, lease token browser endpoint, SQL interface or payload export. Host supplies consumer resolver; MQ provides reusable invocation and receipt validation. Administrative HTTP is optional and enabled only with authorised operator presentation or explicit API composition; headless typed interfaces suffice otherwise. For an enabled HTTP surface MQ supplies mappings, request validation and guards; host binds namespace and credentials.

### Preservation, disposition and restoration

The private durable logical schema is message_queue. The owner manages migrations and data-access controls. Atomic custody and dispatch intent, atomic lease/attempt and acknowledgement transitions, and atomic protected commands plus source-owned accountable outbox are required. Provider pointers contain only opaque delivery IDs. A unique identity constraint and canonical immutable claim comparison prevent races and conflicting duplicates. No cross-owner foreign keys. All tenant-owned models carry the tenantId and authoritative owningGroupId; installation-owned models carry explicit installation ownership and no fictitious tenant or group. Each delivery and attempt retains its subscription owning group and a protected reference to the source custody and source group; those references do not confer permission to read the source record. Provider pointers resolve only within their partition. Identity, routing, lease and command uniqueness constraints include the partition; a source event ID can legitimately recur in a different partition without collision. Use non-bypass row security and scoped migration/runtime/diagnostic roles. Resource references are validated through authority, never direct private reads. A grant to a subscription, delivery or control record does not grant source custody or payload access. Apply row-level and field-level access to the requesting actor's current scope, including both ends of a shared delivery; join, aggregate, count and paginate only authorised projections.

Preserve payload only while justified for delivery/recovery. When Legal Compliance qualification is required and the independent legal owner and custodian cannot commit atomically, MQ serialises preservation and disposal locally with an exact target/revision fence. It obtains current Privacy disposition authority (or independently qualified lawful authority), reserves and admits disposition through Legal Compliance's existing scoped reservation operations, rechecks the admitted reservation, current scope/revision, hold and expiry before irreversible effect, and independently records the actual outcome using the matching reservation and fence. Reservation lifetime is at most 30 seconds; a conflicting hold invalidates unadmitted reservations. Missing, expired, uncertain or mismatched evidence prevents disposal; retain the fence and reconcile uncertain commitment rather than repeat a destructive effect. A separately qualified lawful non-applicability permits only the independently authorised local disposition; it does not bypass holds. No authority is inferred from retention age. Retire after all deliveries are acknowledged, revoked or explicitly abandoned with lifecycle authority, no provider pointer or lease remains, configured retention is due, and current disposal authority permits. Quarantined items require authorised resolution (replay or explicit abandonment with recorded reason and uncertain receipt preserved); abandonment is terminal, and permits retirement only when explicitly authorised by lifecycle authority. A preservation hold prevents all disposal, including automatic expiry; release requires confirmation from the authoritative owner that no applicable hold remains. Retirement removes payload and sensitive references not required for reconciliation, retains minimal metadata and a private canonical digest for duplicate comparison, and is irreversible through MQ. A digest is not anonymous. A separate disposition control removes remaining metadata only under approved policy after the producer has durably closed the corresponding retry/replay window and confirmed it will never reuse or resubmit the identity; a producer-level durable closed epoch or equivalent authoritative rejection mechanism must prevent reacceptance after deletion. If that evidence is missing, retain restricted reconciliation identity or refuse further intake when the capacity/retention conflict cannot be lawfully resolved. No indefinite default production retention. If lawful deletion is required sooner, pause affected scope and coordinate source closure and disposal; do not unlawfully retain or silently reopen deduplication. Retained Audit evidence follows Audit’s own policy.

Lifecycle policy establishes maximum payload age, terminal metadata/attempt/control retention, closed identity horizon, backup expiry and applicable jurisdiction/holds before live work. Routine due retirement/disposition is a bounded recovery workload under current authority; the host may invoke it periodically through Scheduler but MQ owns eligibility and state transitions. No business schedule. Default maintenance invocation every minute, max 100 eligible records per pass, one active pass per scope, missed passes catch up by due time, interruption resumes at durable state, cancellation stops new items. No automatic expiry of outstanding delivery without an explicit authorised abandonment decision. Privacy subject requests resolve through authoritative source resource references (no unrestricted payload search); provide authorised discovery of owned copies, restricted export, restriction, correction via source-owned new event or revocation, and governed disposal. Record scope, outcome, exceptions and pending backup expiry. Backup restore remains isolated until current authority, dispositions, holds, source checkpoints, consumer intake and delivery pointers reconcile; never resurrect a disclosed/erased payload or automatically redeliver uncertain work. Restoration replays identical identities only and fences old leases. No promise of recovery without verified provider evidence.

Group or account departure, suspension, role change, tenant reparenting and owner transfer do not transfer or delete MQ custody. Re-evaluate affected source disclosure, consumer workload standing, permissions and holds through IAM and the source authorities. A temporary restriction or unknown standing holds the affected work without new disclosure; a confirmed permanent revocation fences and revokes it. Existing evidence retains original ownership and actor provenance; authorised successor access follows current grants, not the originating creator’s cooperation. A changed source ownership scope is not a mutable routing field: restrict old deliveries and reconcile them under current authority; the source commits a new event in the new authorised scope if delivery is needed. Never relabel retained custody, move tenant records into a parent or clone them into another tenant. A tenant recovery/exception state permits only explicitly authorised continuity or recovery; ordinary work resumes after authoritative reinstatement. Tenant closure stops intake and new dispatch for that scope, resolves outstanding work and preserves holds/evidence until approved disposal; other tenants continue. Account closure does not delete organisational transport evidence or affect another account's permissions. Installation retirement fences all local work, closes ingress and worker credentials and coordinates independently authorised disposal and backup expiry with Infrastructure.

For applicable legal disposition, MQ establishes an owner-local revision fence, verifies current Privacy disposition or independently lawful authority, and obtains an independent legal reservation bound to exact immutable target, target and legal revision, action, approved authority and fence. Before irreversible removal admit, validate returned exact binding/revision, current authority, no conflicting hold and expiry (at most 30 seconds). Only confirmed admitted reservation authorises the exact effect, subject to MQ eligibility and hold checks; no domain data moves into the provider. A conflicting hold invalidates unadmitted reservation and blocks admission. Refuse/hold on unknown, stale, changed or expired receipt, cancel safely before effect, keep fence and reconcile uncertain commitment; record actual outcome with the same reservation and fence, never blind repeat. MQ retains its own source closure, terminal delivery and retention rules. Lawful non-applicability must be independently established. Legal Compliance owns reservation state; MQ owns physical mutation and fence.

### Prior intent and final evidence

For controls requiring prior Audit, MQ commits immutable attempted intent first under stable evidence UUID, binds canonical SHA-256 digest of exact scope, actor, operation, request ID, target/revision, policy and command content. Submit directly, verify accepted receipt for that UUID, recheck current exact revision, actor, purpose, policy, workflow and retention eligibility before effect. Emit a **distinct** immutable final evidence UUID with actual outcome. Unknown intent receipt refuses effect and reconciles same identity. Recoverable mode commits actual outcome evidence atomically and retains pending direct relay. No prior receipt can be reused for changed action, scope, actor or revision. Recovery never treats intent as completed. Use source-owned registered definitions and declared safe fact values (no secret or raw payload).

### Current source behaviour

| Boundary | Development behaviour |
|---|---|
| Source handoff | `SourceOutbox.claim()` returns one committed claim or null. Validate nonempty strings ≤512 characters, positive safe schema version and parseable qualified time. Resolve intake permission and current Clock before custody. `Accepted` must match event/checkpoint and contain a transport ID. Checkpoint only then; checkpoint failure returns `source-checkpoint-pending`. |
| Persistence | PostgreSQL autocommit atomically records custody, matching active subscriptions, deliveries and PGMQ pointers. Duplicate immutable claims return the same transport ID; conflict refuses. Caller-owned transactions are prohibited. Transition locks are serialised; none is held during a consumer call. |
| Dispatch | Exclusive 30-second attempt, repeated dispatch authority before disclosure/completion. Consumer returns `acknowledged`, `retry`, `unknown` or `quarantined`; thrown/invalid result is unknown. Qualified completion time and current authority are required. No independent receipt reference or target opaque lease token is present in the public `Lease`. |
| Retry/replay | Effective attempt/replay ceilings, maximum five attempts per cycle and three controlled replays, stable event/delivery IDs. Development delay is `min(retryMaxSeconds, retryBaseSeconds × 2^(cycleAttempts−1)) + random[0,3)` seconds, scheduled using provider time. This differs from target half-to-full capped jitter and qualified Clock scheduling; it can exceed the configured retry maximum by less than three seconds. Target fair dispatch is separate. Revocation or changed subscription fences further disclosure. |
| History | `history` and `queryHistory` require explicit tenant/kind authority, default 50/max 100 rows. `health`, `overview` and `administration` are aggregate observations. No raw payload. Target tenant/group/installation projections are not supplied by tenant-only IDs. |
| Query filter/cursor | `queryHistory` supports only literal case-insensitive `search` ≤256 characters and delivery `state`, before pagination. States: pending, leased, acknowledged, retry-wait, quarantined, unknown, revoked. Cursor is a row ID (UUID except bounded subscription ID), not the target protected session-bound cursor. Aggregates reject cursor/search/state. |
| Export | Fresh single-query projection, CSV/JSON, page=50 or matching/all ≤1,000 rows and 2 MiB. Formula-safe quoted CSV; metadata includes observation/count/filter/completeness. Independent export permit and current read authority, durable release intent and repeated disclosure checks; Audit remains pending. Exceeding bounds refuses. |
| Controls | `control` actions in §5 use trusted host authority, bounded reason ≤2,048 characters, request identity, tenant and actor/policy references. Most controls require expected revision ≥0; replay has no revision field. Same tenant/request plus identical content reconciles, changed content returns `request-conflict`. New subscription expected revision 0; dispatch target is `dispatch`. |
| Configuration | Nine-key `settings`, target ID `configuration`, source `configurationRevision`, expected applied revision; general control plus separate configure permit. SQL revalidates bounds and compare-and-swap, commits policy/evidence atomically. No automatic refresh or retirement worker. §3 defines the exact helpers. |
| Preservation/retirement | Custody UUID and expected `lifecycleRevision`; separate lifecycle permit. Hold/release are local safeguards qualified by the current authoritative host. Retirement requires enabled/due retention, no hold, only acknowledged/revoked deliveries and no pointer. Payload is removed; sensitive reconciliation metadata/digest remains and counts against custody capacity. No metadata disposal, backup erasure or legal reservation implementation is implied. |
| Evidence | Control and export evidence commit locally with Audit pending; tenant-only relay preserves control ID and checkpoints only explicit acceptance. Prior independent Audit requirements must be independently satisfied or the host denies the control. |
| Readiness/presentation | `providerEvidence` is pointer-check-passed/degraded/unavailable from scoped queue/pointer inspection. It proves neither active send/receive, worker freshness, global provider health nor backup recovery. Development callbacks do not expose target lifecycle/cutover commands. |

Current source use must satisfy the applicable authority, lifecycle and provider conditions; its simpler shapes do not waive target requirements. No ordered delivery, exactly-once business effect, full erasure or production SLO is established by these return types.

## 12. Security and privacy

Apply the Installation Architecture, Identity and Access Standard and ADR-0017. Each operational installation has an independently provisioned MQ service, database/queue resources, credentials, worker capacity, policies, recovery and lifecycle. No internal transport, storage, identities or privileges are shared between installations. Development and acceptance may use isolated resources under the governing exception. Federation and Integrations may exchange authorised facts through public interfaces; a receiving installation's local producer validates and commits its own outbox before local MQ custody. MQ never routes directly into another installation.

| Context | Ownership, access and operating rules |
|---|---|
| Public or anonymous application use | Public source resources retain their actual tenant and owning group; permitted public business activity can cause a source-owned outbox event, but visitors do not publish, subscribe to, inspect or administer MQ directly. Public source visibility does not make transport metadata, recipient lists or payload public. |
| Personal | Personal source resources retain their authoritative tenant and personal-group ownership. A person's memberships elsewhere confer no access; MQ does not maintain a personal queue, account inbox or profile. Account identity is creator/actor provenance, not a routing key or grant. |
| Organisational/group | Source resource and subscription ownership are distinct. An authorised group owns its subscription; a subscription may receive another group's source event only within the same tenant under explicit producer disclosure and consumer resource-access authority. Membership, delegated responsibility, organisation association or parent-group relationship alone grants neither route nor history access. |
| Tenant | Tenant is the mandatory isolation partition for tenant-owned custody, subscriptions, deliveries, state, quotas and query/export. Parent and child tenants are independent; explicit cross-tenant administration is a series of independently authorised operations, not a cross-tenant subscription, broadcast or unrestricted combined dataset. A cross-tenant business exchange uses the originating/receiving owners' authorised exchange and a new committed local source claim, not a copied MQ custody record. |
| Installation/platform | Genuine installation-owned technical events, such as provider cutover and installation lifecycle evidence, may use an explicitly approved installation scope with no tenant or group IDs; no tenant-owned payload, subscription or private tenant count enters this scope. The installation partition has separate subscriptions, quotas, authority and retention. Platform policy defaults are not grants to tenant records. |

No MQ account, membership, organisation, role, tenant hierarchy or ownership registry duplicates IAM or domain sources. Domain 1 infrastructure operators provision and recover technical resources using independent infrastructure credentials; they have no application history, replay or payload right by virtue of that role. Domain 2 installation operators use explicitly authorised application controls and separately scoped tenant support grants; Domain 3 tenant/group administrators manage only permitted transport resources. Service workloads have distinct non-human identities and narrow producer, consumer or worker authority. The same human may hold different roles or concurrent sessions in several contexts; each invocation resolves and enforces its own current context. Installation-wide technical health is not a cross-tenant data-access permission.

Apply governing Security and Privacy standards, including ASVS 5 L2 and L3 critical risks, least privilege, RLS, encrypted transport/storage/backups, scoped secrets and rotation, bounded parsing and resource limits, no raw provider credentials in diagnostics. Protect payload integrity, replay tokens and reference dereferencing; avoid untrusted URL fetches, schema code execution, path injection, CSV formula injection, log injection and hostile trace context. Use approved cryptographic contracts for cryptographic operations; no custom primitives. Trace context is correlation, not identity. UK GDPR/Data Protection Act 2018 and applicable jurisdictional obligations constrain purpose, disclosure, retention and rights; legal compliance is determined by the responsible authority, not transport. Follow §11 disposal and restoration safeguards; classify and document every store in the implementation storage register.

## 13. Contracts consumed and provided

### Required contracts and direction

The following are interface requirements, not release pins. Compatible provider readiness is independently required. Providers must expose the stated public boundary. MQ-owned ports in §4 describe inputs, not invented exports from those providers. Binding incompatibility refuses affected work. 

| Provided contract/contribution | Direction and selection |
|---|---|
| `MessageQueue` compatibility 1 | MQ → producers/consumers/operators: message-handoff, subscription-routing, consumer-acknowledgement, message-replay, transport-interrogation, transport-administration, transport-lifecycle and transport-evidence; exact §5 signatures |
| Operator workspace | MQ → selected host, optional; requires UI and Theme Manager public presentation |
| Help and localisation | MQ → host resource composition, namespace `message-queue`, en-GB; no mandatory runtime Help service; public `help/` and `i18n/` locations in §9 |
| Error definitions | MQ → Error Normalisation schema-1 catalogue, namespace/source `message-queue`; §7 codes; MQ owns safe outcome/retry and messages |
| Events | MQ → explicitly authorised subscribers, schema 1; §5 event catalogue, MQ-owned committed outbox; no implicit subscription or recursive evidence delivery |
| Diagnostic and read projections | MQ → optional Logging/Observability/Reporting; scoped bounded facts only; loss does not reverse committed transport |
| Scheduled maintenance | Optional Scheduler → MQ `recoverDue`/`maintainLifecycle`; current scoped workload authority and exact §5 batch types; native bounded invocation remains available without Scheduler |
| External routes | Optional Integrations/Federation → selected source/consumer public port; external trust/outcomes remain with that owner; no implicit remote transport |

### Mode dependencies and startup direction

The required ports are conceptual provider interfaces, not claims about available package exports. Headless operational mode uses the scoped database/queue, Clock current-time, temporal-arithmetic and temporal-validation, IAM standing-query, authentication-assertion and access-decision, Configuration effective-settings, Error Normalisation normalise-error, Random Signature UUIDGenerator generate-uuid, Cryptographic content-digests, authenticated-encryption and cryptographic-profiles, Audit evidence-intake, Privacy disclosure-constraint and retention-coordination, and the source/consumer contracts selected for the route. Legal Compliance qualified-constraint and Workflow approval-outcome are mandatory for operations to which their conditions apply. The operator presentation adds UI component-library and Theme Manager effective-theme. Optional observation, reporting, help and scheduled invocation do not determine custody. Synthetic development mode is restricted to non-operational isolated data and exercises the same semantics; it grants no authority for live intake, protected disclosures or disposal.

Before activation the host binds approved infrastructure, Clock and independent foundation services, then IAM, Configuration and applicable Privacy/Legal/Workflow and Audit authorities, then MQ, then selected source/consumer routes and optional operator presentation. Provision and initialise foundation services without invoking MQ. Select the minimal independent authority interfaces: Clock core time (not its IAM-dependent diagnostic presentation), Identity standing (not management flows that call Authentication or Authorisation), Authentication assertion (not authorisation-dependent management), and Audit direct evidence intake (not Audit distributed delivery through this MQ). Privacy, Legal Compliance and Workflow provide current decisions independently of MQ transport or MQ evidence; their committed outboxes may be relayed after their own transactions but the authority operation does not wait for MQ. Audit evidence is accepted directly by its own durable transaction, never via the MQ instance requiring that evidence. Do not select any provider feature whose completion requires the MQ operation waiting for it, including Audit distributed intake through the same MQ; independently committed source outbox relay is not a required synchronous provider call. A composition that cannot satisfy these directions is unsupported; refuse activation instead of weakening the evidence gate. This is a restriction on MQ-supported combinations, not a change to another artefact's approved design. Validate the actual selected feature dependency graph before activation.

Provider decisions and receipts bind the actual installation/tenant, subject, resource, action, revision, purpose and current policy as applicable. Treat absent, invalid, mismatched, stale and indeterminate responses as unavailable or refused, never as success. Scope-local source/consumer lookup is an injected owner contract, not a registry of other artefacts' business state. Require finite call deadlines and no cross-owner transaction/lock; each owner commits independently before returning evidence. Deduplicate source and receipt identities, do not resubmit on an unknown result with a new identity, and do not publish a transport diagnostic as a recursively routed business event. The design settles ownership and scope; required provider boundaries must be reconciled with the public contracts below before activation.

PGMQ is the approved initial evaluation direction; use scoped application database resource, never Temporal or management database. PostgreSQL queue pointer semantics must satisfy durable atomicity and backup/recovery. pg-boss may be compared if justified; NATS JetStream is an alternative dedicated broker subject to equivalent durability, provider compatibility and separately verified migration; Kafka/Pulsar only on justified scale. No provider-specific public types; AMQP 1.0 optional interoperable adapter only, not AMQP 0-9-1. Required runtime features must be fully open-source, commercially permissive and available without proprietary paid features; verify exact release, transitive licences, security and resource evidence at adoption. No provider substitution or production claim from evaluation. Desktop reference uses infrastructure application-postgresql and utc-assurance, scoped allocation and readiness gates DB-01, UTC-01 and applicable APP-01–04. Production environment requires its own accepted catalogue, recovery and security evidence; do not infer settings from Desktop.

### Exact provider binding requirements

| Owner / stable contract ID and compatible interface | MQ binding, qualification and failure behaviour |
|---|---|
| Clock, compatibility 1 | Core `createRequiredClock(provider, settings?)`, `now`, `add` and temporal validation; Infrastructure independently supplies UTC qualification. Do not select IAM-dependent diagnostic presentation; qualify actual UTC resource observation, expiry, installation and evidence, use elapsed arithmetic, convert to canonical milliseconds without fabricating precision. Invalid/stale/unavailable refuses time-dependent effect; preserve work. |
| `Identity` 2 standing-query | getIdentityStandingQuery(context).standing(principalId, scope, {consistency:'strong'}); exact active authenticated person or service principal, complete strong revision, effective restrictions, current workload validity. Map tenant/group to Identity group scope, installation only to actual installation scope. Directory facts qualify active group/tenant where applicable. No group inheritance or role grant. A null, partial, inactive, expired or changed fact denies; renew immediately before consequence. |
| `Authentication` 2 authentication-assertion | Independently verified assertion resolved for current session or workload scope, security domain, actual principal, assurance, revocation and recency; never infer from a claimed body ID. Invalid, stale or unknown refuses; v1 development compatibility remains separate. |
| `Authorisation` 5 access-decision | Register the exact §8 mapping through the source-owner catalogue. Use decide(caller, canonical action, descriptor) with current assertion, actual resource ID and correct declared resource type, scope, revision, purpose and correlation. Unwrap explicit permit only; deny, step-up, unavailable or unregistered mapping refuse. MQ rechecks own containment, source/recipient and lifecycle. |
| `Configuration` 2 effective-settings | resolveQualifiedScopeSnapshot(caller,{context:{kind:'platform'} or {kind:'tenant',tenantId},keys:messageQueueConfigurationKeysTarget,atomicRequired:true}); source definition owner message-queue, version 1, 12 server-only keys. All entries effective, exact scope, source revision, definition version, bounded evidence validity and complete snapshot revision; installation-only worker/backup inherited from platform; no tenant override. Translate keys to target MqSettings, retain evidenceRef/revision/observation/validUntil. Re-read matching full revision immediately before apply; invalid/missing/unknown/partial denies. The current source mapper accepts the nine-key policy only. |
| Error Normalisation `ErrorNormalisation` 1.0.0, catalogue schema 1, normalise-error | Source-owned catalogue with approved input code and safe context; raw opaque error is not inspected, use normaliseError(raw,inputCode,catalogue,context?,disclosure?). MQ owns known outcome/retry, never leaks provider detail. Safe generic normalised fallback if normalisation fails. |
| Random Signature / `UUIDGenerator` 1, generate-uuid | Bind `generateUuid(4)` from `@nuxt-layers/random-signature/uuid`; validate canonical text, version 4, variant 2 and matching 16-byte value before projecting to the existing ID-only port. Null/failure refuses new allocation. Facet identity is `UUIDGenerator`; no weak or fabricated identifier fallback is permitted. |
| `Cryptographic` 1 content-digests, authenticated-encryption, cryptographic-profiles | generateDigest({profile:'sha256-v1',content:{kind:'bytes',bytes},...qualifiedRequest}), encodeValue({value:digest,format:'sha256-hex',version:1}); verifyDigest over exact RFC 8785 bytes. Cursor: cose-a256gcm-direct-v1 with actual eligible durable data key, encrypt/decrypt direct mode, encode/decodeValue cose-encrypt0 v1. Context.additionalContext binds exact canonical associated bytes (installation, principal, session, scope, filters, ordering); actual resource and purpose transport-cursor. Canonical base64url token; current profile/key/policy eligibility and nonce controls via owner, no custom algorithm, temporary key or insecure fallback. Complete successful bytes only; invalid/expired/mismatched token denies. |
| `Audit` 1 evidence-intake | Direct submit or createAuditIntake({ audit, resolveClaim }) with registered MQ definition and independent trusted claim resolution; tenant group actual ownership, installation-system installation-authority scope with no tenant/group, verified actual granted installation producer and preserved actor provenance. Map evidence id (not controlId) to sourceEventId, source/action/version, actual target/revision, qualified time, safe defined facts and exact outcome; prior intent attempted, committed/refused/unknown → committed/denied/unconfirmed. Receipt accepted only when exact sourceEventId and nonempty evidenceId match; pending/unavailable → pending; rejected → refused; uncertain/mismatch → unknown. Preserve tenant-only control relay. |
| `Privacy` 1 disclosure-constraint/retention-coordination | resolveTransportDisclosure and resolveTransportRetention using verified TransportContext and exact TransportBinding, authoritative activity/category/subject/recipient facts and purpose. Verified allowed disclosure covers entire requested categories/action/conditions; verified disposition is due, lawful and hold-free for exact operation. Keep scope, evidence, revision and validity; deny unknown/restricted/partial. Never infer permission from classification, missing data or age. |
| `LegalCompliance` 1 qualified-constraint | qualifyTransportConstraint, complete current qualification, exact owner/scope/purpose/action/resource and obligations/holds. Not-applicable requires positive qualification, not absence. For applicable destructive operations use reserveDisposition, admitDisposition, cancelDisposition and recordDispositionReceipt under the §11 local fence. No separate legal call only where an independently qualified applicable policy establishes non-applicability. |
| `Workflow` 1 approval-outcome | getTransportOutcome with exact case and expected binding (request, action, actor/subject, target revision, canonical intent digest, profile sha256-v1, policy/required route revisions and participants). Positive only if verified current approved across every required route with all stage/Audit proofs, current validity and actual subject. Never derive approval from an event or infer non-applicability from missing case. |
| `UI` 1 and `ThemeManager` 1, effective-theme | Optional presentation, public semantic components/CSS, compose UI once and Theme Manager presentation.css with owner-maintained bundled default/effective semantic vocabulary. No private managed-theme providers or test routes; stored-theme management separately gated. Headless unaffected. |
| Producer/consumer route including Booking | Preserve exact Booking claim/receipt/checkpoint and reconciliation shape. Each selected source and consumer owns independently committed proof, identity, revision and schema. Duplicate compares immutable claim and actual receipt; no domain state owned by MQ. Unknown never checkpoints. |

The required `MqDecision.sessionRef` is an opaque, independently verified IAM authentication-context reference. IAM owns the person session or workload credential context, its validity and revocation. MQ never creates session identifiers, derives them from actor identity or maintains an IAM session registry. Missing, changed or unverified context prevents protected cursor use.

### Qualified provider projections

For the Privacy, Legal Compliance and Workflow projections, convert MqScope to owner TransportScope: verified bound installation ID plus actual tenant/owningGroupId, or explicit installation only. Build target and recipient scoped references, never raw payload or a body-supplied actor assertion. Action, operation/request ID, purpose, policy revision, target revision and immutable intentDigest must match; authoritative facts and cases are resolved from current independently trusted owner evidence references. All binding projections carry observation, validity and provenance; incomplete, revoked or stale proof holds/refuses. Privacy and Legal supply qualified constraints, Workflow supplies only procedure completion, IAM supplies only standing/permission; none grants another owner's authority.

Optional cooperation: Scheduler invokes MQ's bounded recoverDue and maintainLifecycle handlers using scoped workload authority and independent schedules; no MQ scheduling or Temporal dependency. Logging receives registered bounded diagnostic facts; Observability and Reporting receive independently authorised scoped measurement/read projections only (no dependency on a remote service, no inferred result; optional missing consumer leaves MQ unaffected). Integrations/Federation may supply independently verified selected source/consumer routes, not remote transport. Help/localisation consume native resources. Notifications/Process/Publisher choose source/consumer routes without ownership transfer. These are optional public source contributions or route contracts, not additional mandatory provider interfaces; bind chosen consumers only at their compatible accepted contracts. No reverse package edge or waiting on MQ for the authority needed to complete MQ.

Independent Audit intake is a required functional dependency for accountable controls and disclosures. The host binds it through the direct public intake port; MQ does not import another owner’s private store or rely on routing its own evidence through itself. A missing prior receipt prevents an effect where policy requires it; recoverable evidence is committed atomically and relayed independently otherwise.

### Provider binding conditions

| Boundary | Required behaviour |
|---|---|
| UUID generation | Random Signature supplies the `UUIDGenerator` compatibility-1 facet. Bind `generateUuid(4)` through its public UUID entry; reject failed, malformed or non-v4 output before new allocation. |
| Time qualification | Infrastructure supplies independent UTC evidence and Clock supplies temporal operations. Never fabricate quality, evidence identity, installation or expiry. Missing current qualification refuses time-dependent admission. |
| Authority and policy | Use independently compatible, current and complete owner decisions. A target contract, a boolean cast or package installation does not prove readiness or authority. |
| Audit | Independent direct durable intake is mandatory for accountable operations. Tenant-only evidence cannot represent installation scope. No accepted matching receipt means no effect where prior acceptance is required. |
| Operator theme | Bind public UI and Theme Manager contributions without private providers. Missing compatible presentation binding refuses operator activation; headless is unaffected. |
| HTTP | `MqService.handleHttp` owns the routes, parsing, guards and result mapping in §6. The host supplies trusted request context and standard Request/Response adaptation only. |
| Composition | Complete provider, resource and presentation bindings count towards the 50-line budget. Reusable routing, filtering, relay and recovery algorithms remain MQ-owned. |

Missing mandatory configuration or a provider refuses the affected operation. No binding condition permits ephemeral operational storage, assumed authority or a host-owned transport workaround.

## 14. Compatibility and versioning

`MessageQueue` compatibility `1`, contract version `1.0.0-target`, package version and event/schema version are separate identifiers. Public contract versions identify interface and behaviour compatibility; package versions identify distributions. Each installation binds one compatible service/provider set.

| Surface | Compatibility requirement |
|---|---|
| Server | ESM, Node `>=26`, pnpm `>=12.25.1`. Source consumption needs a TypeScript-aware runtime/build pipeline; the target distribution contains compiled ESM and declarations. |
| Optional presentation | Nuxt `^4.6.0`, Vue `^3.5.0` and compatible `UI`/`ThemeManager` compatibility-1 contributions. Headless mode requires none of these peers. |
| Current source API | The source factory accepts its five declared options; its `handoff(context, source)` and `state` results remain distinct from the target factory, `handoff(context, claim, sourcePort)` and `outcome` results. No cast or undocumented overload establishes compatibility. |
| Policy | Current source helpers require nine keys. Target helpers require twelve. Neither silently fills absent values or fabricates Configuration provenance. |
| Scope | Current tenant-only data does not acquire group or installation scope without authoritative ownership evidence. |
| Persisted records | Preserve source, event, custody, delivery and attempt identities, canonical content interpretation, policy provenance, source checkpoints and lease fences across upgrades. Quarantine incompatible retained deliveries for authorised resolution. |
| Provider replacement | Pause, drain/reconcile, verify copying and pointer reconstruction, recheck authority and retain rollback checkpoints. One dispatch provider per partition; any uncertainty leaves it paused. |
| Version rejection | Unknown contract, event/schema, cursor or provider protocol refuses before effects. Never reinterpret retained data silently. |

A compatible upgrade preserves accepted consumer source and retained-state interpretation. Removal, renaming or changed semantics of public fields, operations or control evidence requires an explicit compatible migration or a new interface version. Operational evidence follows its own governed retention.

## 15. Test doubles

No owner-supplied public test-double or fixture entry point is exported by the development package. Repository-local fixtures are not a consumer import. Do not invent an `@nuxt-layers/message-queue/testing` entry. Independent consumers may implement the exact public input/output boundary below in explicitly isolated test configuration; this is not permission to write an operational host relay.

Target selection requires `environment: 'synthetic'`; synthetic resources may never bind a live installation. The development factory has no environment discriminator or synthetic guard: the host must isolate its test bindings and cannot claim target DEP-05 enforcement from that factory.

A substitute implements the exact target typed surface and current scope/permission decisions, deterministic qualified time and controllable failures. It stores durable-equivalent state within isolated test ownership, models atomic custody and fan-out, immutable duplicate matching, checkpoint uncertainty, lease fencing and independent consumer commit. Simulate zero/many matches, unavailable authority, invalid input, quota pressure, unknown before/after commit, revoked/stale leases, retry jitter bounds, quarantine/replay, preservation and closure, provider readiness, read redaction and context changes, export intent and bounds, approval and Audit pending. No production bypass, assumed permit, shared cross-tenant store or synthetic production credential. No test double proves actual PostgreSQL/PGMQ atomicity, timing, fairness, provider recovery, real IAM/Audit or operational readiness. Contract substitutes must additionally exercise the prior intent/final evidence separation, legal reservation admission/expiry/hold race and uncertain disposition receipt, provider-qualified configuration snapshot and exact permission registration.

## 16. Important considerations

| Situation | Required consumer action |
|---|---|
| Unknown custody or lost response | Keep the source pending and retry/reconcile the same immutable claim and event ID; never fabricate a successful checkpoint. |
| Custody accepted but source checkpoint pending | Retry the independent checkpoint; custody is already accepted. Do not repeat the business mutation. |
| Consumer acknowledged | Treat it as independent durable intake only; reconcile business effects with the consumer owner. Expect duplicates and out-of-order events. |
| Revocation, expiry or stale lease | Stop new disclosure; an old receipt cannot complete a newer attempt. Preserve prior uncertainty. |
| Quota lowered or provider unavailable | Retain committed backlog; back off new intake. Never replace required persistence with in-memory state. |
| Quarantine or replay | Use one authorised delivery and current compatible subscription; replay intent is not receipt. No bulk automatic redrive. |
| Export prepared | Release intent and Audit pending are separate from download and independent evidence acceptance. Honour no-store and current permission. |
| Hold, disposal or restore | Numeric retention alone is insufficient; preserve legal reservation, local fence, source closure, hold and backup obligations. Restore in isolation and reconcile before resuming. |
| Development integration | Use only the development signatures/limits. Its simpler authority, cursor and tenant model does not establish target scope, privacy or operational assurance. |
| Dependency or optional mode unresolved | Refuse the affected operation/mode and resolve the owner boundary in §13; do not add reusable transport behaviour to the host. |

Producer and consumer operations commit independently of MQ; do not make a producer's domain transaction wait for transport or a foundation authority wait for the MQ operation it authorises. Installations remain independently provisioned and scoped.
