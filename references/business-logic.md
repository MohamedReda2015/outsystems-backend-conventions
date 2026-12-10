# Business logic, actions and transactions

Rules: `BLG-01` … `BLG-10`, `BTX-01` … `BTX-07`. Builds on the architecture skill's `DAT-04`, `DAT-05`, `DAT-12`, `SEC-01`, `SEC-09`, `SEC-11`.

## Contents
1. The anatomy of a public BL action
2. Service Action or Server Action?
3. Use-case write actions (no mass assignment)
4. Validation
5. Transactions
6. Concurrency
7. Idempotency
8. State transitions and workflows
9. Read actions and pagination
10. Functions, reuse and flow style (10b Convert to Reactive, 10c fixed layer chain, 10d report bad dependencies)
11. ODC notes

## 1. The anatomy of a public BL action (`BLG-01`)
```
Request_Submit (public Service Action, BL/ServiceActions/Request)        ← thin: ≤ ~15 nodes
  1. Authorize    CheckRequestClerkRole(GetUserId())  → else raise NotAuthorizedException
  2. Validate     Request_ValidateSubmit(RequestId)   → ActionResult; if not IsSuccess → return it
  3. Execute      Request_Submit_Logic(RequestId, Comment)    (private Server Action)
  4. Map/return   ActionResult (+ ids / Structure)
  Exception handlers: ValidationException → ActionResult; others propagate (logged at boundary)

Request_Submit_Logic (private Server Action, BL/PrivateActions/Request)   ← all steps, ONE transaction
  load record (with ownership filter) → check state → Request_Update (CS) → RequestHistory_Create (CS)
  → enqueue notification (outbox) → return
```
Why: the public contract stays stable while `_Logic` can be rebuilt; all writes commit or roll back together; authorization can't be skipped by another entry point because `_Logic` is private.

## 2. Service Action or Server Action? (`BLG-02`)
| Use | When |
|---|---|
| **Service Action** (public, BL) | Contract consumed by **other apps or teams**; you want weak references and independent deployments. |
| **Public Server Action** (BL) | Consumers in the **same app** that need the work inside **their** transaction, or high-frequency calls where REST overhead matters. |
| **Private Server Action** | `_Logic`, `_Validate`, `_Map`, helpers. The default for everything that isn't a contract. |
| **Server Action in CS** | CRUD wrappers. Never a Service Action (writes must join the caller's transaction). |
| **Client-called server action** (in CW/FE) | One per user action; calls exactly one BL entry point (`PERF-15`). |

Service Action facts to design around:
- Own process, own transaction, REST call inside the same environment. A caller's rollback does **not** undo it.
- Passed context: UserId, TenantId, Locale, Request Key. Session variables are **not** passed.
- Consumers can get `CommunicationException` (timeout, network) — the work **may or may not** have happened. Hence idempotency (§7).
- Official: user and communication exceptions raised by a Service Action **can be caught** by consumers. Custom exception **types** are not public across modules, and forum reports show consumers handling them as a generic user exception (or a 500) — verify on your platform version. So anything the caller must branch on is returned as a code in `ActionResult`, never inferred from an exception type.
- Payloads are serialized: keep them small; never pass binaries you can pass by id.

## 3. Use-case write actions (`BLG-03`, `SEC-11`)
Never expose "save this whole record". Expose what the business does:
```
Order_UpdateDeliveryDate(OrderId, DeliveryDate)       ✔
Order_Save(OrderSaveInput {OrderId, DeliveryDate, Notes})   ✔ (only editable fields)
Order_CreateOrUpdate(Order record)                    ✘ client can set Status, Total, OwnerId…
```
The action: authorize → load the current record **on the server** (with ownership filter) → check status allows the change → assign only the allowed fields → CRUD wrapper → history/audit.

## 4. Validation (`BLG-04`)
Order (cheapest and most security-relevant first):
1. **Authorization**: role (`Check<Role>Role(GetUserId())`) and record ownership/ACL.
2. **Existence**: the record exists, is not soft-deleted, and is visible to this user (else `NotFoundException` — don't reveal that it exists).
3. **State**: the current status allows this action.
4. **Input rules**: mandatory, length, format, range, allowed values (static entity membership).
5. **Cross-record rules**: uniqueness, limits, overlaps, budget.

Rules:
- Re-validate **everything** on the server; client validation is only UX.
- One `<Concept>_Validate<UseCase>` returns an `ActionResult` with **all** field errors at once (`Errors[] {Field, Code, Message}`) so the UI can show them together. Reuse it from every write path (UI, API, import).
- Entity **invariants** (mandatory, format, referential integrity, uniqueness) may also be enforced in the CS wrapper as a last line of defence.
- Trim text, normalize case/phone/email formats in one helper before validating and storing.
- Never trust ids in a `SaveInput`: re-resolve parent and owner on the server.

## 5. Transactions (`BTX-01` … `BTX-03`, `BTX-06`)
Platform behaviour:
- A server request starts transactions on database access and normally commits on successful completion. Separate Service Actions, explicit commits and external connections break a single atomic unit; database isolation also affects read connections.
- An exception handler with **Abort Transaction = Yes** rolls back; an unhandled exception rolls back too.
- `CommitTransaction` commits what's done so far; `AbortTransaction` rolls back. Both start a new transaction. Transactions can't be nested; commit or rollback releases all locks.
- There is **no distributed transaction**: other database catalogs, external databases and integrations commit independently.
- Isolation depends on the database. On SQL Server, Azure SQL and MySQL, writes run in their own transaction (reads see uncommitted data in the same request). On Oracle, PostgreSQL and Aurora PostgreSQL there is one shared Read Committed transaction. ODC is read committed too.

House rules:
- **BTX-01** Multi-step writes live in **one** private Server Action behind one public entry point. If a flow must span several Service Actions (different apps), design **compensation** (e.g. `Payment_Refund` for `Payment_Capture`) and record which step completed.
- **BTX-02** `CommitTransaction` only in timers, batch jobs and long processes (per batch), never in BL use-case actions or CRUD wrappers. A public action that commits or aborts ends its description with `[commit transaction]` / `[abort transaction]` (`DAT-12`).
- **BTX-03** Handlers in write flows keep Abort Transaction = Yes. If you need a **failure record** to survive the rollback, write it to the platform log (`LogMessage`/`LogError`, not rolled back) or call the logging action after `AbortTransaction`. A row written to your own entity before the rollback is lost with it.
- **BTX-07** Verify the handoff boundary: a receiver in another transaction may require committed data (the official transaction guidance calls this out for processes/web services on Read Committed databases). Identify the installed API’s trigger/visibility behavior. Keep business writes and durable dispatch intent together where supported; if a commit before dispatch is required, document partial-success recovery. Do not commit every use case early for assumed portability. See `verification-and-reliability.md`.
- **BTX-06** No external call (REST, SOAP, email, SMS, file store) while the transaction holds row locks or after a `Get…ForUpdate`. Commit first, or write an **outbox** row in the same transaction and let a timer send it (async-processing.md §4). Otherwise: long locks, and an external side effect that a rollback can't undo.

## 6. Concurrency (`BTX-04`)
| Situation | Pattern |
|---|---|
| Two users edit the same record | **Optimistic**: return a `Version` token; update only if the stored version still matches, then increment it atomically. Use a conditional update and inspect affected rows, or lock with `Get<Entity>ForUpdate` before comparison and keep the lock through the write. Return `CONCURRENT_UPDATE` on mismatch. An unlocked read followed by an update is insufficient; timestamps require verified precision. |
| Sequence numbers, counters, balances, stock, quota | **Pessimistic**: `Get<Entity>ForUpdate(Id)` locks the row until the transaction ends. Keep the window short; no external calls inside it. |
| "Only one may exist" (one open request per customer) | **Unique index** + catch the database exception → `ConflictException` / `ActionResult` code. Never only "check then insert". |
| Status transition races (approve vs cancel) | Conditional update: re-read with `ForUpdate`, check the current status, then update. |
| Reference numbers (`REQ-2026-000123`) | A `Sequence` entity per prefix/year, incremented with `GetSequenceForUpdate` in the same transaction as the insert. Never `MAX(Id)+1`. |
| Serialize a whole operation (one import per customer at a time) | **Semaphore entity**: one row per key; `Get…ForUpdate` on it at the start; other requests wait. Protects only code that follows the convention. |

`Get<Entity>ForUpdate` facts: it is the generated entity action for locking an existing row; it locks **one row** for update/delete (others can still read it); the lock lasts until the **transaction** ends (end of request, or `CommitTransaction`). It can't hold a record while a user is editing a screen — that's what the optimistic check is for. Duplicate rows from concurrent API calls are stopped by a unique index, not by checking first.

## 7. Idempotency (`BTX-05`)
Anything that may run twice must produce the same result:
- **Timers** (platform retries failed runs), **BPT activities** (retried on error), **Service Actions** after a `CommunicationException`, **exposed APIs** (client retries), **double clicks**.
- Techniques: natural key + unique index; an **idempotency key** (client- or caller-generated GUID stored with the result; a repeated key returns the stored result); state checks ("already Submitted → return success with the same id"); upserts by external id in sync jobs.
- Outbound calls that create things at the provider send an idempotency key when the provider supports it.

## 8. State transitions and workflows (`BLG-05`)
- Status is a **static entity** (`RequestStatus`), referenced by record name, never by literal id (`DAT-07`).
- Keep a **transition table** — in code (one action per transition with an explicit "from" check) or in an entity `RequestTransition {FromStatusId, Action, ToStatusId, RoleName}` for configurable flows.
- One action per business event: `Request_Submit`, `Request_Approve`, `Request_Reject(Reason)`, `Request_Return(Comment)`. No `Request_SetStatus(StatusId)` reachable from the client.
- Each transition writes a `RequestHistory` row (status, actor, timestamp, comment) in the same transaction.
- Side effects (notifications, integrations) are enqueued, not executed inline (§5 `BTX-06`).
- BPT: use for long-running, human-in-the-loop workflows with waits and timeouts; keep automatic activities small and idempotent; process in a Core module next to the entity. For simple "on create, do X" use **Light BPT** (an event-triggered process with one automatic activity).

## 9. Read actions and pagination (`BLG-10`)
- Return purpose-built Structures (`Summary` for lists, `Detail` for one record). Never entity records to the client (`DAT-04`, `PERF-10`).
- Lists take `StartIndex` and `MaxRecords` (cap `MaxRecords` on the server, e.g. 100) and return `TotalCount`. Sort fields come from an allow-list, never raw text into SQL.
- Filter by the user **inside** the query (`GetUserId()`, ACL join), not after fetching.
- `_Get` raises `NotFoundException` when the record is missing **or** not visible — same message, so ids can't be probed.

## 10. Functions, reuse and flow style
- **BLG-06** Business rules only in BL. CS: invariants. IS/API: mapping and transport. SQL: data shaping only.
- **BLG-07** `Function = Yes` only for pure, cheap calculations (no queries, no writes, no integration calls), since functions are evaluated wherever the expression is used — including inside loops and per row.
- **BLG-08** Expected business outcomes → `ActionResult` codes. Unexpected → exceptions. Don't return a `Success` boolean that callers can ignore for unexpected failures.
- **BLG-09** One rule, one place: extract shared logic to a private action (`MNT-01`) instead of copying flows between Create and Update.
- Flows top-to-bottom, error branches to the right, labelled Ifs and Assigns, actions under ~40 nodes (`MNT-03`).

### Flow layout and labels (`BLG-11`)
- The happy path is one straight vertical line from Start to End. **If: True goes down, False goes right**; the False branch ends in its own End or Raise Exception.
- **For Each: the Cycle connector leaves to the right**; the body runs down on the right and returns above the loop; when the cycle ends the flow continues down.
- Only vertical and horizontal connectors, no crossings and nothing hidden behind nodes. Route around with empty Assigns labelled `Dummy` at the corners.
- Guard clauses first, then the work. Beyond ~20 nodes or 3 nested Ifs, use a Switch or extract a private action.
- Write conditions so True is the expected path. Label every If as a question (`Has attachments?`) or an Is/Has name, every Switch by its subject, every Assign by what it sets. Never leave `If1`, `Assign1`, `Aggregate1`.
- Through the Service Studio MCP, lay out every new or changed flow before `omlMerge` (the official skill treats layout as a completion gate).

### Built-ins before loops before JavaScript (`BLG-12`)
Take the first option that does the job:
1. An expression with built-in functions (`If()`, `Trim`, `AddDays`, `FormatDateTime`, `TextToIntegerValidate`…).
2. A System list action: `ListAny`, `ListAll`, `ListIndexOf`, `ListFilter`, `ListSort`, `ListDistinct`, `ListAppendAll`.
3. The aggregate itself: filters, sorts, calculated attributes, Group By, Max. Records.
4. Flow nodes.
5. A JavaScript node, client side only, for what the platform can't do (`JSC-*` in the frontend skill).

A For Each is for **doing work** on each item; one that only searches, checks or filters a list is replaced by a list action or an aggregate filter. A choice between two values is `If(condition, a, b)` in one Assign, not an If node with two Assigns.

## 10b. After Convert to Reactive (`BLG-13`)
Service Studio's GA **Convert to Reactive** clones a Traditional module and converts it. Server code that ran inside screen preparations becomes BL read actions called by data actions, and server actions the Reactive UI now calls become REST endpoints: give each the authorize → validate → `_Logic` → map shape of a public BL entry point (`BLG-01`, `BSC-01`), and move any business rule the Traditional screen enforced on the server into BL.

## 10c. The fixed layer chain (`BLG-14`)
The order is fixed and never changes: `_BL` consumes `_CS`; `_CW` consumes `_BL` only; `_Front_End` consumes `_CW` only. No module references a layer above it, and no module skips a layer (a `_CW` reading `_CS` entities or calling CS CRUD, or a `_Front_End` calling a BL action, is a violation even when it would be shorter). There is no relaxed mode for this rule.

The `_BL` ↔ `_CW` contract is made of BL Structures only:
- every input and output of a BL action the `_CW` calls is a Structure (or a basic type), defined in `_BL`;
- no entity, entity record or list of entity records in those signatures, and no Structure that is a 1:1 copy of an entity: each Structure carries only the fields that screen or block needs;
- the `_BL` maps entity records to Structures (`<Concept>_Map<From>To<To>`) before returning, and maps Structures to CRUD calls on the way in (`BLG-03`).

When a `_CW` needs data that no BL action returns, add a BL read action with its own Structure; never add a CS reference to the `_CW`.

## 10d. Report bad dependencies (`BLG-15`)
On every build, change or review, check the references of the applications and modules involved and report to the user every dependency of these three kinds, at application level and at module level, including ones that were there before your work:
- **Cyclic**: two or more modules or apps that reference each other directly or through a chain (A → B → C → A).
- **Side**: a reference between modules or apps on the same layer that the canvas forbids (End-User → End-User; a strong reference between Core apps of different teams).
- **Upward**: a lower layer referencing a higher one (CS → BL, BL → CW, CW → Front_End; Foundation → Core; Core → End-User).

For each one report: level (application or module), the two names, the direction (who references whom) and the kind. Use `getReferrers`, the module references, or `scripts/check-backend.mjs` / the architecture skill's validator when an inventory is available. Report only: do not restructure or republish another team's module or app unless the user asks.

## 11. ODC notes
ODC has no modules: the units are **apps** (Web, Mobile, Workflow, Agentic) and **libraries**. The same intent applies, with these differences (official *ODC for O11 developers*, *Service actions*, *Implement events*, *Use timers*):

| O11 | ODC |
|---|---|
| Modules in an app, strong references | Apps deploy alone; **libraries** are versioned, released in the Portal, and bundled into each consuming app |
| Public server actions anywhere | Public server actions **only in libraries** (Foundation-like, stateless). Between apps, use **Service Actions** (same portfolio) or REST |
| Entities Public + Expose Read-Only | Public entities of an app are **always read-only** to consumers. Cross-app references get delete rule **Ignore** and **no database FK**: check existence and clean up orphans in logic |
| Site properties | **Settings** per stage, read-only at runtime, changed only in the Portal; **secret** settings for credentials |
| Extensions (C#) | **External libraries** (C# SDK), with their own execution and payload limits |
| BPT / Light BPT | **Workflows** for human processes; **events** for event-driven async work; **timers** |
| DB isolation varies | Read committed: commit same-transaction data before triggering an ODC event that reads it; recover failures after commit (`BTX-07`) |

Rules:
- Every cross-app call is remote: Service Action rules (own transaction, idempotency, small payloads, compensation, `CommunicationException`) apply to all of them. Prefer structures over entities in their signatures.
- **Events** (`BAS-09`): parameters of basic types only (pass ids, not records), payload ≤ 10 KB, handlers order-independent, idempotent and finished within 2 minutes, `All Exceptions` handled on both sides.
- **Timers**: 20-minute default timeout; 3 automatic retries that you **can't** change, each resetting the timeout (worst case 4 × timeout); one instance per timer at a time. Same batch / checkpoint / wake pattern (`BAS-01`, `BAS-07`).
- Client-called server logic has a request timeout (default 10 s, raise to at most 60 s): anything longer goes async (queue entity + event + polling), as the official AI-call pattern shows.
- Platform limits (exposed REST method, service action wait, external library calls, event queue size) change between releases: read the current ODC limits page before designing around a number.
