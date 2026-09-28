# Repository Migration Plan — `backend/src/services` → `IRepositoryProvider`

## Overview

Migrate every service in `backend/src/services` off direct
`Database.getEm()`/`EntityManager` calls and onto the ORM-neutral repository
port (`IBaseRepository` + `CriteriaShape`), resolved through the provider
registry defined in `docs/mikro-orm-repo-pattern.md` §8.1:

```ts
const repo = getRepositoryProvider().repoFor(UserEntity);
const user = await repo.findOneWhere({ userId });
```

### Current State

- **42 of 67** service files call `Database.getEm()`/`getFork()` directly
  (177 call sites), touching **54 of 56** entities.
- The port layer already exists and is ORM-neutral:
  `IBaseRepository`, `CriteriaShape`/`Criteria` DSL (`Criteria.ts`),
  `MikroOrmBaseRepository`, `EmployeeRepository` precedent.
- No DI container, no test runner configured.
- `employeeService.ts` / `authorizationService.ts` already use
  `EmployeeRepository` via a lazy factory — they migrate to the provider too.

### Target State

- No file in `backend/src/services` imports `Database` or uses `em.` for
  entity persistence — all persistence goes through
  `getRepositoryProvider().repoFor(...)`.
- `REPOSITORY_DRIVER=mikro|drizzle|memory` selects the adapter;
  `setRepositoryProvider(fake)` swaps it in tests.
- Domain repositories (`EmployeeRepository`-style) register in the
  provider's entity→repo map; everything else gets a base repo.

---

## Key Findings

### EM API usage across services (drives port requirements)

| EM call | Count | Port equivalent | Gap? |
| --- | --- | --- | --- |
| `em.findOne` | 104 | `findOneWhere(criteria, options?)` | needs `fields` in `FindOneOptions` |
| `em.find` | 67 | `findWhere(criteria)` | **needs options**: `fields` (~30 uses), `populate` (~8), `orderBy`/`limit`/`offset` |
| `em.persist` + `flush` | 63/28 | `createNew` (insert); **`save(entity)` for mutate-then-flush** (see Q3) |
| `em.create` | 62 | `createNew` | — |
| `em.findAndCount` | 30 | `findWherePagedSorted` / `search` / `paginate` | complex `orderBy` on relations — verify per call site |
| `em.nativeUpdate` | 23 | `nativeUpdateWhere` | — |
| `em.transactional` | 15 | `transactional()` — inner code calls `repoFor` (RequestContext rebind makes them share the tx) | inner `tx.` params disappear |
| `em.nativeDelete` | 8 | `deleteWhere` | — |
| `em.count` | 6 | `countWhere` | — |
| `em.getReference` | ~6 (incl. `tx.getReference`) | — | **gap** — see Q2 |
| `em.refresh` | 1 | `findOneWhere(c, { refresh: true })` or port `refresh` | minor |
| `em.getConnection().execute` (raw SQL) | 1 file (`datasetService`) | — | **out of port scope** — see Q1 |

- Operators in use: `$ilike`, `$in`, `$gte`, `$lte`, `$lt`, `$or`, `$and` —
  all covered by `CriteriaShape`. No `$re`/`$exists`/`$nin` usage found.
- `populate`/`fields` appear in ~20 service files — the `findWhere` options
  extension (Task 1.1) is a **hard prerequisite** for ~half the fleet.
- `em.transactional` callbacks use the `tx` param for `getReference`/`create`;
  after migration, inner code uses `repoFor(...)` — the provider resolves the
  tx EM via the `RequestContext` rebind in `MikroOrmBaseRepository.transactional`.
- `jobs/scheduler.ts` runs **outside** `RequestContext` — `getEm()` returns a
  fresh fork per call, so consecutive `repoFor` calls get *different* EMs.
  Handle explicitly (Task 5.7).
- `reporting/datasetService.ts` uses raw `conn.execute(sql)` — no entity
  mapping; decide escape hatch (Q1).

### Per-service entity map (repositories each service will resolve)

| Service file | Entities (→ `repoFor` args) |
| --- | --- |
| `auth/apiKeyService` | ApiKey |
| `auth/authService` | AccessRequest, Customer, LeaseCustomer, Employee |
| `auth/inviteService` | Account, User, Verification, Customer, Employee |
| `billing/invoiceService` | Invoice, InvoiceItem, Lease, Facility, Space, InsurancePolicy, RatePeriod, RatePlan |
| `billing/paymentMethodService` | PaymentMethod, Customer |
| `billing/paymentProviderService` | PaymentProviderConfig, Facility |
| `billing/paymentService` | Invoice, Payment, PaymentInvoice, PaymentMethod, PaymentProviderConfig, Facility |
| `crm/customerService` | User, Verification, Customer, Lease |
| `crm/documentService` | Document |
| `crm/interactionService` | Interaction |
| `crm/opportunityService` | Customer, Opportunity |
| `crm/taskService` | Task, Lease |
| `crm/taskTemplateService` | Task, TaskTemplate, TaskTemplateItem |
| `delinquency/auctionService` | Invoice, Lease, Auction, AuctionBid, AuctionBidder, DelinquencyNotice, Space, GateCredential |
| `delinquency/delinquencyService` | Invoice, Task, Customer, Lease, DelinquencyNotice, EmployeeFacilityScope, Facility, GateCredential |
| `facility/facilityService` | Facility |
| `facility/spaceService` | Space, SpaceType |
| `facility/spaceTypeService` | Facility, SpaceType |
| `gate/gateControllerService` | GateController, GateZone |
| `gate/gateCredentialService` | Customer, GateController, GateCredential, GateCredentialZone, GateZone |
| `gate/gateEventService` | GateEvent |
| `insurance/insurancePolicyService` | Lease, InsurancePlan, InsurancePolicy |
| `insurance/insuranceProviderService` | Facility, InsurancePlan, InsuranceProviderConfig |
| `jobs/scheduler` | Facility, EcriBatch |
| `leasing/leaseService` | Invoice, InvoiceItem, Customer, Lease, LeaseCustomer, Opportunity, Reservation, Facility, Space, GateCredential, InsurancePlan, InsurancePolicy |
| `leasing/reservationService` | Opportunity, Reservation, Facility, Space |
| `organization/organizationService` | Role, User, Verification, Employee, EmployeeRole, Organization, SubscriptionPlan |
| `portal/portalService` | Customer, Lease, LeaseCustomer |
| `rates/ecriService` | Interaction, Lease, EcriBatch, EcriBatchLease |
| `rates/ratePlanService` | SpaceType, Promotion, RatePeriod, RatePlan |
| `rates/rateResolutionService` | Space, RatePeriod, RatePlan |
| `rbac/auditLogService` | AuditLogEntry |
| `rbac/authorizationService` | ApiKey, Role, RolePrivilege, User, Customer, Lease, LeaseCustomer, Employee, Organization |
| `rbac/employeeService` | Role, User, EmployeeFacilityScope, Employee, EmployeeRole |
| `rbac/privilegeService` | Privilege |
| `rbac/roleService` | Privilege, Role, RolePrivilege |
| `reporting/datasetService` | none — raw SQL |
| `reporting/reportService` | Facility, ReportDefinition |
| `reporting/reports/reportRunners` | Facility |
| `sessions/sessionsService` | Session, User |
| `users/UsersService` | Account, User, Verification |
| `webhook/webhookService` | WebhookDelivery, WebhookSubscription |

### Per-service verification recipe (repeat after every task)

```bash
cd backend
npx tsc --noEmit          # types
npm run build             # emit check
# smoke: hit one route served by the migrated service, or run
# REPOSITORY_DRIVER=memory + a script exercising the service function
```

---

## Phase 1: Foundation — port extensions + provider + registry

### Task 1.1: Extend `IBaseRepository` for real query shapes

**Status: DONE**

The port currently lacks `fields`/`populate`/`orderBy`/`limit` on `findWhere`
and a mutate-then-flush write path — both used pervasively.

**Implementation Details:**

- Add to `IBaseRepository`:
  ```ts
  export interface FindManyOptions<M> {
    fields?: (keyof M | string)[];
    populate?: (keyof M | string)[];
    orderBy?: keyof M | string;
    orderDesc?: boolean | string;
    limit?: number;
    offset?: number;
  }
  findWhere(criteria: CriteriaShape<M>, options?: FindManyOptions<M>): Promise<M[]>;
  ```
- Add `fields?: (keyof M|string)[]` to `FindOneOptions`.
- Add `save(entity: M): Promise<M>` — persists a managed/detached entity and
  flushes (Mikro: `em.persist(entity).flush()`), covering the
  mutate-loaded-entity-then-`em.flush()` pattern (~28 sites) without forcing
  every one through `updateWhere`. **(Q3 → Option A decided)**
- Add `reference(id: string): M` — a relation stub/proxy carrying only the
  PK, so services can assign FK relations without a `SELECT`
  (`em.getReference` semantics, ~6 sites). In-memory impl returns an object
  with just the `{entity}Id` PK populated. **(Q2 → Option A decided)**
- `MikroOrmBaseRepository`: map `fields`/`populate`/`orderBy`/`limit`/`offset`
  into `FindOptions`; implement `save` and `reference`.

**Files Affected:**

- `backend/src/db/mikro/repositories/IBaseRepository.ts`
- `backend/src/db/mikro/repositories/MikroOrmBaseRepository.ts`

---

### Task 1.2: `IRepositoryProvider` port + `EntityRef` + domain-repo registry

**Status: DONE**

**Implementation Details:**

- Create `backend/src/db/repositories/IRepositoryProvider.ts`:
  ```ts
  /** Neutral entity reference — the entity class itself. */
  export type EntityRef<T extends object> = new (...args: any[]) => T;

  export interface IRepositoryProvider {
    repoFor<T extends object>(entity: EntityRef<T>): IBaseRepository<T>;

    /**
     * Raw SQL escape hatch for report/dataset-style queries that have no
     * entity mapping (e.g. datasetService). Adapters return driver rows;
     * fakes return canned results. Prefer repoFor for entity work.
     * (Q1 → decided: provider-level queryRaw)
     */
    queryRaw<R = unknown>(sql: string, params?: unknown[]): Promise<R[]>;
  }
  ```
- Domain-repo registry: `Map<EntityRef<any>, (em) => IBaseRepository<any>>`
  so `repoFor(Employee)` returns `EmployeeRepository` (domain methods
  preserved) while unmapped entities get `MikroOrmBaseRepository`.

**Files Affected:**

- `backend/src/db/repositories/IRepositoryProvider.ts` (new)

---

### Task 1.3: `MikroOrmRepositoryProvider`

**Status: DONE**

**Implementation Details:**

- `backend/src/db/mikro/MikroOrmRepositoryProvider.ts`:
  ```ts
  export class MikroOrmRepositoryProvider implements IRepositoryProvider {
    constructor(private readonly domainRepos = DEFAULT_DOMAIN_REPOS) {}
    repoFor<T extends object>(entity: EntityRef<T>): IBaseRepository<T> {
      const factory = this.domainRepos.get(entity);
      const em = Database.getEm();          // lazy — current request/tx EM
      return factory ? factory(em) : new MikroOrmBaseRepository({ em }, entity);
    }
    queryRaw<R = unknown>(sql: string, params: unknown[] = []): Promise<R[]> {
      return Database.getEm().getConnection().execute(sql, params) as Promise<R[]>;
    }
  }
  ```
- `DEFAULT_DOMAIN_REPOS` maps `Employee → (em) => new EmployeeRepository({em}, Employee)`.
- Domain repos are permitted to use adapter internals (`this.em`) inside
  their own methods — **accepted trade-off, see Q7**.

**Files Affected:**

- `backend/src/db/mikro/MikroOrmRepositoryProvider.ts` (new)

---

### Task 1.4: Provider registry (`getRepositoryProvider` / `setRepositoryProvider`)

**Status: DONE**

Implement exactly the §8.1 module: lazy env-driven resolution
(`REPOSITORY_DRIVER`, default `mikro`, fail fast on unknown), override hook,
reset via `setRepositoryProvider(null)`.

**Files Affected:**

- `backend/src/db/repositories/provider.ts` (new)

---

### Task 1.5: `InMemoryRepositoryProvider` test fake

**Status: DONE**

**Implementation Details:**

- Generic map-backed `InMemoryRepository<T>` implementing `IBaseRepository`
  (interprets `CriteriaShape` per §5 mock sketch of the pattern doc).
- `InMemoryRepositoryProvider.repoFor` keys stores by `entity.name`.
- Home: `backend/src/db/repositories/InMemoryRepositoryProvider.ts` (it is
  the canonical fake, not per-test scaffolding).

**Files Affected:**

- `backend/src/db/repositories/InMemoryRepositoryProvider.ts` (new)

### Task 1.6: Adopt vitest (test runner) — **decided (Q8)**

**Status: DONE**

No test runner exists today; the in-memory provider makes service tests cheap.

**Implementation Details:**

- `npm i -D vitest` (pinned version ≥7 days old), add `"test": "vitest run"`.
- `backend/vitest.config.ts` — wire the `@/*` path alias
  (`resolve.alias` → `./src`) matching `tsconfig.json` paths.
- First specs: `InMemoryRepository` conformance (`CriteriaShape` matching,
  `nativeUpdateWhere`, `reference`, `save`) and a `UsersService` fake-backed
  test once Task 2.1 lands.
- Per-service rule (Q9 → decided): each migrated service gets at least one
  fake-backed spec asserting a happy path + a not-found/error path.

**Files Affected:**

- `backend/package.json` (devDep + script)
- `backend/vitest.config.ts` (new)
- `backend/src/db/repositories/__tests__/` (first specs)

**Phase 1 verify:** `npx tsc --noEmit` clean; `npx vitest run` green; no
service consumes the provider yet — zero runtime change.

---

## Phase 2: Pilot — `users/UsersService`

### Task 2.1: Migrate `UsersService` to the provider

**Status: DONE**

The pattern doc §5 sketch is the template. `repoFor(UserEntity)`,
`repoFor(Account)`, `repoFor(Verification)`; `verifyUserByToken`/`updateUser`
use `nativeUpdateWhere`; `createUser` wraps its three writes in
`repo.transactional(...)`; fix the §4.4 email-conflict query while in the file.

**Files Affected:**

- `backend/src/services/users/UsersService.ts`

**Verify:** build + exercise `/auth/signup/email`, `/auth/signin/email`,
`/auth/signup/email/verify` manually or via the in-memory provider script.

---

## Phase 3: Leaf services (single-domain, low risk)

Each task: replace `em` calls with `repoFor(...)`, keep `ApiResponse`
envelopes identical, run the verification recipe.

### Task 3.1: `sessions/sessionsService.ts`
**Status: DONE** — repos: Session, User. Note `fields:` projection use → needs Task 1.1.

### Task 3.2: `webhook/webhookService.ts`
**Status: DONE** — repos: WebhookDelivery, WebhookSubscription. `populate` use.

### Task 3.3: `facility/facilityService.ts`
**Status: DONE** — repo: Facility.

### Task 3.4: `facility/spaceTypeService.ts`
**Status: DONE** — repos: Facility, SpaceType. `fields` use.

### Task 3.5: `gate/gateEventService.ts`
**Status: DONE** — repo: GateEvent.

### Task 3.6: `auth/apiKeyService.ts`
**Status: DONE** — repo: ApiKey. `em.flush()` after mutation → `save()`.

### Task 3.7: `rbac/privilegeService.ts`
**Status: DONE** — repo: Privilege.

### Task 3.8: `rbac/auditLogService.ts`
**Status: DONE** — repo: AuditLogEntry.

### Task 3.9: `reporting/reports/reportRunners.ts`
**Status: DONE** — repo: Facility. `fields` projection.

### Task 3.10: `reporting/datasetService.ts`
**Status: DONE** — **raw SQL via `getRepositoryProvider().queryRaw(sql, params)`** (Q1 → decided). Replace `em.getConnection().execute(...)` calls; keep row-mapping code unchanged.

---

## Phase 4: Mid-complexity domains

### Task 4.1: `facility/spaceService.ts`
**Status: DONE** — repos: Space, SpaceType. QB join + `coalesce` fallbacks translated to flat criteria + a preloaded spaceType map with JS filtering (preserves `nullif(currentRate,0)`/`coalesce` semantics); bulk `onConflict().merge()` replaced by find-then-write inside `provider.transactional`.

### Task 4.2: `auth/authService.ts`
**Status: DONE** — repos: AccessRequest, Customer, Lease, LeaseCustomer, Employee. Portal facility-lease check resolves lease ids first, then `countWhere({customerId, leaseId:{$in}})` — no nested relation criteria.

### Task 4.3: `auth/inviteService.ts`
**Status: DONE** — repos: Account, User, Verification, Customer, Employee. `nativeUpdateWhere` patches + `createNew` for account creation.

### Task 4.4: `gate/gateControllerService.ts`
**Status: DONE** — repos: Facility, GateController, GateZone. Mutate+flush sites → `save()`.

### Task 4.5: `gate/gateCredentialService.ts`
**Status: DONE** — repos: Customer, Facility, Lease, GateController, GateCredential, GateCredentialZone, GateZone. `populate` uses replaced by flat-FK + explicit lookups (zoneLink → gateZone → controller; zoneNames loaded via findOneWhere loop).

### Task 4.6: `crm/documentService.ts`
**Status: DONE** — repo: Document.
### Task 4.7: `crm/interactionService.ts`
**Status: DONE** — repo: Interaction.
### Task 4.8: `crm/taskService.ts` — repos: Task, Lease.
### Task 4.9: `crm/taskTemplateService.ts` — repos: Task, TaskTemplate, TaskTemplateItem.
### Task 4.10: `crm/customerService.ts` — repos: User, Verification, Customer, Lease. `getReference` (Q2) + `fields` + flush.
### Task 4.11: `crm/opportunityService.ts` — repos: Customer, Opportunity. `getReference` + `em.refresh` + flush.
**Status: DONE** (4.8–4.11) — `reference()` for relation props with flat `{x}Id` fields kept for fake queryability; `transactional` covers `createTaskTemplate` + `spawnTasksFromTemplate`; `orderBy` extended to multi-field arrays for customer's `{lastName, firstName}` sort; fake `flattenRelations` now prefers `${prop}Id`/`id`/last `*Id` key. Specs in `crmServices.spec.ts` (13 tests).

### Task 4.12: `insurance/insurancePolicyService.ts`
**Status: DONE** — repos: Lease, InsurancePlan, InsurancePolicy, InsuranceProviderConfig. Nested `lease:{org,fac}` criteria → `$in` over scoped lease ids (via `$and` so `leaseId` filters coexist); `populate` → flat `insuranceProviderConfigId` + config lookup; `saveAll` for move-out cancellation.

### Task 4.13: `insurance/insuranceProviderService.ts`
**Status: DONE** — repos: Facility, Organization, InsurancePlan, InsuranceProviderConfig. Plan-catalog create/replace wrapped in `provider.transactional`.

### Task 4.14: `rates/ratePlanService.ts`
**Status: DONE** — repos: SpaceType, Promotion, RatePeriod, RatePlan. `spaceType:{facilityId}` nested criteria → `$in` over facility spaceTypeIds.

### Task 4.15: `rates/rateResolutionService.ts`
**Status: DONE** — repos: Space, SpaceType, RatePeriod, RatePlan. `populate:["spaceType"]` → `spaceTypeId` flat + lookup.

### Task 4.16: `rates/ecriService.ts`
**Status: DONE** — repos: Facility, Customer, Interaction, Lease, EcriBatch, EcriBatchLease. `createEcriBatch`/`applyEcriBatch` wrapped in `provider.transactional`.

### Task 4.17: `portal/portalService.ts`
**Status: DONE** — repos: Customer, Lease, LeaseCustomer. Relation-criteria count → flat `{leaseId, customerId}` `countWhere`.

### Task 4.18: `reporting/reportService.ts`
**Status: DONE** — repos: Facility, Organization, ReportDefinition. `em.count` → `countWhere`.

---

## Phase 5: Heavy / transactional services

These have `em.transactional` blocks, multi-entity writes, and/or
`getReference` — migrate last, one file per commit.

### Task 5.1: `rbac/employeeService.ts`
**Status: DONE** — repos: Role, User, EmployeeFacilityScope, EmployeeRole + existing `EmployeeRepository` (route it through the provider's domain-repo registry instead of the local factory). `nativeDelete` → `deleteWhere`; `inviteEmployee`/`assignEmployeeRoles` multi-write → `transactional()`.

### Task 5.2: `rbac/roleService.ts`
**Status: DONE** — repos: Privilege, Role, RolePrivilege. `fields`.

### Task 5.3: `rbac/authorizationService.ts`
**Status: DONE** — repos: ApiKey, Role, RolePrivilege, User, Customer, Lease, LeaseCustomer, Employee (domain repo), Organization. Replace local `employeeRepository()` factory with `repoFor(Employee)`. `fields` ×3.

### Task 5.4: `organization/organizationService.ts`
**Status: DONE** — repos: Role, User, Verification, Employee, EmployeeRole, Organization, SubscriptionPlan. `getReference`, `nativeUpdate`, two flush sites, transactional writes.

### Task 5.5: `billing/paymentMethodService.ts` / `paymentProviderService.ts`
**Status: DONE** — repos: PaymentMethod, Customer / PaymentProviderConfig, Facility. `fields` ×3, flush.

### Task 5.6: `billing/invoiceService.ts` / `paymentService.ts`
**Status: DONE** — repos: Invoice, InvoiceItem, Lease, Facility, Space, InsurancePolicy, RatePeriod, RatePlan / Invoice, Payment, PaymentInvoice, PaymentMethod, PaymentProviderConfig, Facility. `getReference`, `fields` ×8, multiple transactional writes — split into two commits if size warrants.

### Task 5.7: `jobs/scheduler.ts`
**Status: DONE** — repos: Facility, EcriBatch. **Non-request context — decided (Q4): explicit per-tick scoping.** Wrap each tick body:

```ts
await RequestContext.create(Database.getFork(), async () => {
  // ...repoFor(...) calls all share this tick's EM/identity map
});
```

Without this, every `repoFor` call inside a tick resolves a *different*
fresh fork — split identity maps, and entities loaded by one repo are
invisible to `save()` on another.

### Task 5.8: `leasing/leaseService.ts`
**Status: DONE** — 12 entities incl. `tx.getReference` inside `em.transactional`, `populate` ×3, `fields`. Largest file — expect `tx.` → `repoFor` conversion inside tx callbacks.

### Task 5.9: `leasing/reservationService.ts`
**Status: DONE** — repos: Opportunity, Reservation, Facility, Space. `fields` ×2, transactional.

### Task 5.10: `delinquency/delinquencyService.ts` / `auctionService.ts`
**Status: DONE** — 8 entities each incl. `populate` ×3, `fields` ×8, GateCredential joins.

---

## Phase 6: Cleanup

### Task 6.1: Remove residual `Database`/`em` imports from services
**Status: DONE** — residual grep over `services/` for `Database.getEm|getFork|em\.` is zero except the intentional per-tick `RequestContext.create(Database.getFork(), ...)` scope in `jobs/scheduler.ts` (Q4). `datasetService`/report runners use `provider.queryRaw` (Q1), not a bypass.

### Task 6.2: Update docs & AGENTS.md
**Status: DONE** — AGENTS.md rule 25 documents the provider pattern (repoFor/transactional/queryRaw/reference/save + the scheduler exception).

---

## Implementation Order

1. **Phase 1: Foundation**
   - [x] 1.1 Port extensions (`FindManyOptions`, `save`, `fields`, `reference`)
   - [x] 1.2 `IRepositoryProvider` (+ `queryRaw`) + domain-repo registry
   - [x] 1.3 `MikroOrmRepositoryProvider`
   - [x] 1.4 `provider.ts` registry
   - [x] 1.5 `InMemoryRepositoryProvider`
   - [x] 1.6 vitest setup + first fake-backed specs
2. **Phase 2: Pilot**
   - [x] 2.1 `UsersService`
3. **Phase 3: Leaf services**
   - [x] 3.1–3.9 single/two-entity services
   - [x] 3.10 `datasetService`
4. **Phase 4: Mid-complexity**
   - [x] 4.1 spaceService → 4.18 reportService
5. **Phase 5: Heavy/transactional**
   - [x] 5.1–5.10
6. **Phase 6: Cleanup**
   - [x] 6.1 residual imports, 6.2 docs

Rule: one task per commit; `npx tsc --noEmit && npm run build && npx vitest
run` + a smoke of one affected route before moving on.

---

## Questions — decided

1. **Raw SQL escape hatch** — **Decision: Option A.** `queryRaw(sql, params)`
   lives on `IRepositoryProvider` (not per-repo) since dataset queries map to
   no entity. Fakes return canned rows; the Mikro impl delegates to
   `em.getConnection().execute`. `datasetService` migrates to it (Task 3.10).
2. **`em.getReference(id)` equivalents** — **Decision: Option A, `reference(id)`
   on the port.** Needed because relation assignment on managed entities must
   not trigger a SELECT: today `oppEntity.convertedCustomer =
   em.getReference(CustomerEntity, customerId)` writes only the FK column on
   flush. Without it we'd need `findOneWhere` (extra query) or unsafe casts
   that smuggle ids into relation-typed props. Under the fake,
   `reference(id)` returns `{ customerId: id }` — code reading other props
   off a reference gets `undefined`, which mirrors Mikro proxies closely
   enough for tests.
3. **Mutate-then-`flush` pattern (~28 sites)** — **Decision: Option A,
   `save(entity)` on the port** (already in Task 1.1). Smallest diffs,
   preserves UoW semantics; `updateWhere` remains available for patch-style
   updates.
4. **Non-request EM (scheduler/seeders)** — **Decision: explicit per-tick
   `RequestContext.create(Database.getFork(), tick)`** (Task 5.7). A
   `provider.scope(work)` API is a possible follow-up if more non-request
   entry points appear.
5. **Domain repositories** — **Decision: keep optional.** Plain `repoFor` +
   `CriteriaShape` is the default; a domain repo is earned when a query is
   complex/reused (e.g. `EmployeeRepository.findPrivilegeGrants`).
   `authorizationService`, `delinquencyService`, `leaseService` are
   candidates — decide per task, don't pre-build.
6. **`fields` projections and the fake** — **Decision: fake returns full
   rows.** Document that `fields` is a DB-side projection hint; tests assert
   on whole objects. Revisit only if a projection-sensitive bug slips through.
7. **`MikroOrmBaseRepository extends EntityRepository` — bypass accepted.**
   Domain-repo internals may use `this.em`/`find` directly. **The cost is
   real:** e.g. `EmployeeRepository.findPrivilegeGrants` uses
   `this.em.find(RolePrivilege, { roleId: { $in: ids } })` — under a Drizzle
   provider, `repoFor(Employee)` must return a *different* implementation
   (`DrizzleEmployeeRepository`) since this method is Mikro-specific. So
   every domain repo that touches `this.em` multiplies per-adapter work and
   weakens the swap guarantee. **Mitigation:** domain repos expose an
   interface (`IEmployeeRepository extends IBaseRepository<Employee>`) so
   each adapter supplies its own; keep `this.em` usage inside domain repos
   only when the port genuinely can't express the query.
8. **Test runner** — **Decision: adopt vitest** (Task 1.6).
9. **Verification depth** — **Decision: each migrated service gets ≥1
   fake-backed spec** (happy path + error path) in addition to build+smoke.

### Smaller details settled during review — settle inline per task

10. **Batch persists** — `em.persist(array)` is used (e.g. `employeeService`
    persists `employeeRoles[]`, `scopes[]`). Port methods are singular;
    either loop `createNew` (extra flushes — acceptable inside
    `transactional`) or add `saveAll(entities: M[])`/`createAll` to the port.
    **Suggested:** add `saveAll` in Task 1.1 — it's a one-line loop in the
    adapter and keeps call sites clean.
11. **Domain-repo typing on `repoFor`** — `repoFor(Employee)` returns
    `IBaseRepository<Employee>`, which hides `findPrivilegeGrants`. Options:
    generic overload `repoFor<T, R extends IBaseRepository<T>>(e): R` with a
    cast in the provider, or call-site casts. **Suggested:** typed overload
    keyed off the domain-registry map (`repoFor(Employee) → EmployeeRepository`).
12. **`transactional` lives on the repo, but transactions span repos** —
    `repoFor(User).transactional(...)` works (RequestContext rebind) but reads
    oddly. **Suggested:** also expose `provider.transactional(work)` that
    delegates to an internal repo — nicer call-site semantics for multi-repo
    transactions like `createUser`.
13. **Seeders/migrations are out of scope** — `db/mikro/seeders/runSeeders.ts`
    uses `em` directly. **Decision needed but low stakes:** recommended
    leaving seeders/migrations Mikro-only (they're ORM tooling, not app
    runtime) — document as intentional.
14. **Port param-order inconsistency** — `search(name, value, sortBy, order)`
    vs `findWherePagedSorted(criteria, page, size, orderBy, orderDesc)` order
    args differently. Cosmetic; normalize during Phase 1 if desired.

---

## Files Summary

### Files to Create

| File | Purpose |
| ---- | ------- |
| `backend/src/db/repositories/IRepositoryProvider.ts` | provider port + `EntityRef` + `queryRaw` |
| `backend/src/db/repositories/provider.ts` | §8.1 registry: `getRepositoryProvider`/`setRepositoryProvider`, `REPOSITORY_DRIVER` |
| `backend/src/db/repositories/InMemoryRepositoryProvider.ts` | canonical test fake |
| `backend/src/db/mikro/MikroOrmRepositoryProvider.ts` | Mikro adapter incl. domain-repo registry + `queryRaw` |
| `backend/vitest.config.ts` | vitest config with `@/*` alias |
| `backend/src/db/repositories/__tests__/*.spec.ts` | fake conformance + per-service specs |

### Files to Modify

| File | Changes |
| ---- | ------- |
| `backend/src/db/mikro/repositories/IBaseRepository.ts` | `FindManyOptions`, `fields` on `FindOneOptions`, `save`, `reference` |
| `backend/src/db/mikro/repositories/MikroOrmBaseRepository.ts` | implement options mapping + `save` + `reference` |
| `backend/package.json` | vitest devDep + `test` script |
| `backend/src/services/**/*.ts` (42 files) | replace `em` usage with `repoFor` per Phase 2–5 |
| `AGENTS.md` | new service→repository pattern rule |

### Files to Delete

| File | Reason |
| ---- | ------ |
| — | none (Criteria.ts already repurposed; Database.ts stays — provider uses it) |
