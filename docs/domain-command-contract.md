# Domain command contract

This contract captures rules shared by SIMMER domain command designs. Load this
file when implementing or reviewing command builders, command handlers, sync
mutation adapters, or offline/mobile replay behavior. Load the specific
`docs/*-domain.md` file only for domain-specific vocabulary and exceptions.

**Every organization write to Postgres is a command.** One model covers every
operation: *this is what I intended to do*, and the server decides whether to do
it. A client never states which tables a write touches, in what order, or
whether a second system is involved.

Identity is there. ADR 0013 decided that profiles, memberships and the
organization's own details become commands too, and every one of them is: three
that touch Postgres and nothing else, and four on `/commands/memberships` that
also settle WorkOS. One surface is still REST and always will be:
`people.listMemberships`, which is a read behind a POST.

## Command shape

- Domain commands represent user intent, not database patches.
- Commands create durable rows with client-generated UUIDs where the client can
  reasonably know the id before submit.
- Commands carry domain actor ids, operational dates/times, and source ids that
  make offline replay and audit attribution explicit.
- Command payloads should be stable enough for optimistic UI metadata, command
  logs, and future mobile queues.

## Validation boundary

Pure domain command builders validate context-free rules:

- required fields;
- enum/value membership;
- number ranges that do not require database state;
- date and timezone shape;
- mutually exclusive fields inside the command payload;
- normalization of empty strings, optional fields, and derived status helpers.

Server command handlers validate context-dependent rules:

- organization ownership and role authorization;
- referenced rows exist and belong to the authorized organization;
- active/inactive lifecycle rules;
- uniqueness and concurrency checks;
- schema-level constraints and foreign keys;
- source geometry lookup and snapshot behavior.

## The write surface

An organization write goes to one endpoint per table, and the body names the
commands it means.

```
POST   /commands/habitats        { intents: ['larvalSurveillance.createHabitat'], … }
PATCH  /commands/habitats/{id}   { intents: ['larvalSurveillance.updateHabitatDetails'], habitat_name: '…' }
DELETE /commands/habitats/{id}   { intents: ['larvalSurveillance.deleteHabitat'] }
```

Fifty-three tables are served this way, carrying 272 of the 281 names in the
vocabulary. The modules are `apps/server/src/table-commands/`, one per table or
per group of tables written together, and `dispatch.ts` is the mechanism they
share. Both the server and the client derive the path from `commandPathFor` in
`packages/sync`, so a route and the URL a collection posts to cannot drift.

**The decomposition is per table, not per domain, because the table is what the
client has.** A write starts as a mutation on a TanStack DB collection, and a
collection is a table. The domain a command belongs to is in the command's own
name, which the body carries, so the path has no use for it.

**`intents` is a list because one save can mean more than one command.**
Renaming a Habitat and redrawing its geometry is `updateHabitatDetails` and
`updateHabitatLocation`. The client cannot send two writes, because TanStack DB
merges two updates to one key and keeps only the later metadata. So it sends
both names over one payload, each builder reads the fields it takes, and
`runCommands` commits the list in one transaction.

Authorization runs on the names, before any builder does. A role that may not
send a command is refused without its payload being validated, which is what
naming the command in the request buys over inferring it from the fields.

### What the answer carries

`{ [key]: row, txid }`, and the row's columns are not a thing a writer decides.
`returnColumns` in `apps/server/src/return-columns.ts` derives one list per table
from that table's generated row schema in `packages/sync`, which is the same list
`sync-shapes.ts` forces on the shape route, so a command response and the sync
stream carry the same columns by construction. `OMIT` and `WITHHELD` are applied
in the schema, which is what keeps `geom`, `geojson`, `deleted_at` and
`deleted_by_profile_id` off every response and a Membership's `invited_email` off
the one that would have carried it.

So a writer passes `returnColumns.<table>` to `.returning(...)` and types its row
as `CommandRow<'<table>'>`. Writing the list out instead is what #635 removed: 43
hand-written lists, 34 of which had drifted from the schema, every one of them by
omitting a column. A migration that adds a column reaches the response the moment
it reaches the schema, and nothing has to be edited twice.

### What a refusal carries

`error` is the code a caller branches on. `reason` is the sentence a person is
shown. `code` is the per-refusal discriminator, present only where one `error`
has several shapes a client acts on differently. That is #795's rule and it now
holds at every producer.

A domain builder's rejection is `400 { error: 'invalid_command', reason,
issues }`. `reason` says which command was refused and `issues` names each path
and what is wrong with it, so a form can point at the field. The sentence used
to sit in a sibling `message`, which meant a caller reading `reason` got nothing
from the one refusal every write can raise (#928). `message` inside an `issues`
entry is a different field and is unchanged: it is the sentence for one path
rather than for the command.

Two refusals still carry their sentence in `message`, `delete_blocked` and
`acknowledgement_required`, and that is tracked separately.

### Declaring a command takes two halves

A `TableCommands` declares its `table`, its `run` config, and an `intents` map
from each command name it accepts to a builder. Adding a command means adding
both halves, and neither half fails usefully on its own:

- A name in no table's `intents` map is unreachable. The route answers 400,
  saying that table does not accept it. That is the mechanism behind the 501
  stubs #163 removed.
- A name in an `intents` map that the domain writer's `switch` does not handle
  is a 500 that names neither half. The builder runs, the write reaches the
  writer, and the writer throws `Unsupported`.

The second gap is invisible to the compiler, so
`tests/unit/table-commands/writer-coverage.test.ts` walks every (table, intent)
pair on the surface and asserts the writer recognizes each one. It found
`missionDispatch.moveMissionItems`, which the `missions` route accepted and
`writeMissionCommand` had never heard of.

### The nine commands that are not on it

Seven are `organizationSettings.*`. They write one row's `settings` JSON
document rather than columns, so there is no column diff to read an intent off
and no row id to dispatch on. Each has its own route, `PATCH
/organization-settings/{aspect}`, gated on its own floor from
`COMMAND_PERMISSIONS`. Do not fold these into the table surface. The dispatch
has nothing to give them.

The other two write more rows than one, and answer with more than one row:

- `weather.commitWeatherSummaryImport` at `POST
  /commands/weather_summaries/import` is station-scoped and answers per-row
  results.
- `publicEngagement.generateMissionNotifications` names a Mission, writes as
  many `mission_notifications` rows as the spatial match turns up, and answers
  with the set.

`runCommands` answers `{ row, txid }`, which is where both of those stop fitting.
A command whose result is a set rather than a row gets its own route for the same
reason.

### Where a new command goes

The per-table surface. Always, unless the command is one of the shapes above.

There is no second write surface to choose between any more. There used to be:
twelve per-domain route families under `apps/server/src/*-commands/`, where
`POST /larval-surveillance/habitats` was `createHabitat` and a PATCH beside it
decided between five commands by reading which fields arrived. That inference is
what the per-table surface exists to remove, because an extra key in a body
became an extra command and the payload's shape was load-bearing in a way
nothing stated. Both surfaces called the same writers, the same permission map
and the same transaction, so neither could disagree with the other, and by the
end 111 of the older surface's 120 registrations answered requests nothing in
this monorepo made. #634 deleted those 111 and a 112th, the one PATCH `apps/web`
still sent, whose two callers moved onto `/commands/habitats` with the commands
they mean named. Every writer stayed. They live under
`apps/server/src/writers/` now, named for what they are rather than for a route
family, and nothing under that directory registers a route.

What is left outside the table surface, each saying why in its own module:

- The six creates `apps/admin` seeds a new Organization with, in
  `organization-seed-routes.ts`, over `/foundation/*` and
  `/adult-surveillance/traps`. **Nothing else belongs there.** Moving them onto
  the table surface is a change to `apps/admin` that nobody has made yet.
- `GET /larval-surveillance/samples/awaiting` in `larval-surveillance-reads.ts`,
  which is a read.
- `POST /commands/mission_notifications/generate`, one of the nine above.

## Column names in a command body

A body's keys are two languages, and the case is what tells them apart.

- **`snake_case` names a column.** Usually a column of the record being
  written.
- **`camelCase` names anything else**: an acknowledgement
  (`acknowledgedRegionDelete`), an instruction (`locationSource`, `geometry`), or
  an argument that becomes a different record (`resolutionCommentId`).

`publicEngagement.closeServiceRequest` reads `payload.closed_at`, a column of the
Service Request, beside `payload.resolutionCommentId`, which becomes a Comment.
The command that records a Habitat Inspection reads `payload.assignment_item_id`
beside `payload.completedAt`, which closes the Assignment Item. Spelling
everything `snake_case` is not available. Of the 277 keys the handlers read, 87
are `camelCase` and have no column to be named after, and inventing one for each
would make them look like columns.

The conversion happens in the builder, and it belongs there. `packages/domain`
must not know the schema, and this is the validation boundary the section above
describes.

A handful of `snake_case` keys are columns of another record. A Mission planned
from a Route arrives with the stops it is made of; an Assignment created from a
Route carries `route_id`. Those stay `snake_case`, because they are column
names and a reader would take a `camelCase` spelling for an instruction. The
module's own "Field names" section says which of its keys are not its columns.

A child set that travels whole is spelled the same way. A Treatment is written
with its Chemical Applications and their batch links in one request, so
`controlOperations.recordTreatment` and `controlOperations.reviseTreatmentLines`
on `/commands/treatments` carry an `applications` list of rows keyed by their
own columns (`insecticide_id`, `amount_applied`, `application_unit_id`), each
with an `application_batches` list of its own. A revise sends the full set the
parent should have, and the server diffs it against what is stored: an id it
has not seen inserts, a stored id updates, and a stored live row missing from
the list soft-deletes. Sending the set rather than one change per child is what
makes the save one replay-safe request, so a save that also edits the header
names both intents in one PATCH. `docs/treatment-spec.md` has the rules the
final set is checked against.

### The compiler checks it

The rule above is a type. `CommandPayload<TTable, TArgument>` in
`apps/server/src/command-payload.ts` is the body a builder is handed, and its
keys are that table's columns, the acknowledgement vocabulary, and the keys the
table declares. Everything else is a compile error at the property access.

- The columns come from `SimmerDatabase` in `packages/db/src/tables.ts`, which
  is generated from `packages/db/schema.sql` (ADR 0004), less the ones the
  server owns.
- The acknowledgements come from `ACKNOWLEDGEMENTS` in `packages/domain`, so
  every table carries them and a misspelled flag does not compile.
- Everything else is `TArgument`, a union each table names at its factory's
  return type. That is the declaration site those keys did not have, and it is
  where the module's "Field names" section is written down as code.

A table declares its arguments once, as a named type beside the factory:

```ts
type HabitatArgument = 'locationSource' | 'inspection_id' | 'sourceHabitatIds';

export function habitatTableCommands(
	db: CommandDb,
): TableCommands<'habitats', LarvalSurveillanceCommand, HabitatRow, HabitatArgument> {
```

A factory serving several tables at once names the union, and `ColumnOf` is
distributive, so it answers to every column any of them has. `org-lookups.ts` is
the case: three catalogs, one reader, and `custom_schema` on two of them.

Two faults this closes, and the second is the one worth having:

1. A typo, at the moment it is written.
2. A column a later migration renames or drops, where the handler keeps reading
   the old name and quietly stops receiving a value. The migration moves
   `schema.sql`, `pnpm generate:table-types` moves `tables.ts`, and the build
   fails at every handler still reading the old name.

**Presence is `=== undefined`, not `in`.** A body's key that is absent and one
carrying `null` are different writes, so a partial update reads presence. `'key'
in payload` takes any string, so it is checked by nothing; `payload.key !==
undefined` goes through the property access the compiler checks, and answers the
same question, because `JSON.parse` never produces `undefined`.

**A reader shared by several tables takes the values, not the payload.**
`readEntityTarget(payload.entity_type, payload.entity_id)` and
`drawnGeometry(payload.locationSource)` are spelled in the module whose table has
the column, which is the only place the compiler can check them.

This replaced `pnpm check:command-columns`, a script that read the same
`snake_case` keys out of the handler source and compared them against the
generated row schemas (#426). It carried a hardcoded table count and an allowlist
of keys naming another record, and it could see neither the `camelCase` half nor
a reader that took a loose record. It did one thing the type did not, which was
to read the client's row schemas and so refuse a handler reading
`payload.deleted_at` or `payload.geom` off a body. `ServerOwnedColumns` is that
half, back as a type and derived from the schema rather than from what a client
happens to be sent (#478).

### The columns a body may not name

A table's columns are not all of them. `ServerOwnedColumns` in
`packages/db/src/tables.ts` names, per table, what the server computes inside the
write's own transaction, and `ColumnOf` subtracts it. Reading one off a body is a
`tsc` error naming the column, so the value a handler uses is the one the server
resolved and never the one the caller sent.

- `organization_id` is the organization scope, set from `AuthContext`. This is
  the sharp one: a handler reading it off a body would let a caller name another
  organization's id.
- `created_at`, `updated_at` and `deleted_at` are the row's clock. A delete is a
  named command, not a timestamp arriving.
- `created_by_profile_id` and `updated_by_profile_id` are who made the row and
  who last touched it, both resolved from the session.
- `geom` is geometry, snapshotted from a domain location source. A body carries
  `locationSource` or `geometry` instead.
- Whatever the database fills: the `geojson` stored generated column, and the
  `lat`, `lng` and `geom_type` the `set_owned_centroid()` trigger owns.

One column near that line stays. `id` is client-generated, which is what makes a
create replay-safe.

It reaches the typed surface and stops there. The six operator seed creates in
`organization-seed-routes.ts` hold a `Record<string, unknown>`, so a key read off
one of those is checked by nothing, which is the same limit this section's parent
states for the `camelCase` half. Moving them onto `/commands/{table}` is what
would bring them under the rule.

The set is generated, not hand-kept. `SERVER_OWNED` in
`scripts/generate-table-types.mjs` is the rule and the reasons; the generator
reads it against `schema.sql` and emits the per-table answer, so `pnpm
check:table-types` covers it and a new table with an `organization_id` is
subtracted the day its migration lands. A column added to the rule that a live
handler reads is a build failure at that handler, which is the argument for
leaving it out rather than a licence to carve an exception into the type.

The client strips its own list on the way out, before a body is ever sent:
`serverOwnedColumns` in
`packages/sync/src/collections/functions/command-request.ts`, applied by both
write paths. One list for every table, and deliberately wider than any one
table's answer, because a name it strips that the table does not have costs
nothing. Its reason is not the server's: the endpoints ignore what they do not
read, so this is about keeping a no-op detectable. An edit form stamps
`updated_at` and `updated_by_profile_id` on every save so the optimistic row
looks right, and without the strip an edit that changed nothing would still be a
request. `pnpm check:server-owned-columns` holds the two lists to each other:
every name the server owns by name is stripped or kept off every client by `OMIT`
in `scripts/generate-table-schemas.mjs`, and every name the client strips is one
the server owns or one the centroid trigger writes. It runs in CI's `verify` job.
Before it existed the two had drifted in both directions and nothing said so
(#648).

`ServerOwnedColumns` is not `scripts/withheld-columns.mjs`. That file names
columns kept out of the Electric shape and the search index, a question about who
receives a value; this is a question about who writes one. `invited_email` is
withheld from every client and is still a column `/commands/memberships` reads
off a body.

## Delete policy

Deleting a record is never just the one row. Each domain doc states, per
deletable record, which rows go with it, which survive with their link cleared,
and which references refuse the delete outright.

That policy lives as data in `packages/db/src/domains/record-deletion.ts`, not
in the handlers. A delete command case calls `applyRecordDeletion` inside its
transaction before soft-deleting its own row; the same registry answers
`GET /records/:recordType/:recordId/delete-impact`, which the detail page's
danger zone reads to state the consequences and to refuse the delete before the
user commits. One source means the warning and the write cannot drift apart.

Adding a deletable record type means adding its rules to that registry, not
hand-rolling cleanup in the handler. A blocked delete answers 409 with the same
entry shape the impact read returns, so a client that raced a new reference can
still name what stopped it.

### Confirmations

A cascade or a detach can also need the caller to have confirmed it. Each rule
in the registry names the `acknowledged*` flag it rides on, or `null` when the
delete performs it unasked, and `applyRecordDeletion` refuses the delete when a
covered rule matches rows and its flag is not `true`. The flag names are the
ones the matching delete command already declares, so the registry and the
command vocabulary spell them the same way.

The refusal is `409 acknowledgement_required`, with the flag that would let the
delete through and the same entry shape the impact read returns. It is not
`delete_blocked`: a blocked delete cannot proceed until the organization deals
with the referring records, while this one proceeds the moment the request
arrives again with the flag set. One flag per refusal, because a form asks one
question at a time.

A client withholds a confirmation by sending the flag as `false`. Absent means
confirmed, which is what every endpoint did before any of them was read, so a
client that has never heard of a flag behaves as it always did. `acknowledged`
in `apps/server/src/command-payload.ts` is the one reading of that convention.

Six flags read the other way, and the reader takes the flag's name so no call
site chooses. `EXPLICIT_ACKNOWLEDGEMENTS` in `apps/server/src/acknowledgements.ts`
names them with the reason for each: a duplicate trap code is a collision the
caller could not have seen, the three mission ones are a stop being closed
against what the plan said, and the two weather import ones answer for rows the
caller has not seen either. Absent is not an answer to a question the body was
written before. A flag added to the vocabulary takes the default, so the
exception is the thing that has to be argued for (#426).

The flag on a rule is required rather than optional. A new consequence cannot
reach the registry without someone deciding whether the organization is asked
about it, which is the hole #165 describes: fifty-nine flags were declared,
carried into the write, and read by nothing.

### The other mechanisms, and the map

The registry is one of seven ways an acknowledgement gets read, and it is the
only one that describes a record delete. Four more raise the same 409:

- **A count.** A write that turns on how many rows are there. Four of them
  remove what they counted: marking a collection zero-result drops its species
  counts, correcting an application's insecticide drops the batch links that no
  longer match, retiring a habitat takes it off its routes, deleting a weather
  station destroys its summaries. The fifth counts what is already there and
  removes none of it: a second record against an assignment stop that is already
  complete. `assertClearanceAcknowledged` in
  `packages/db/src/domains/record-deletion.ts` counts the rows and refuses, and
  a caller that is not removing them supplies its own sentence. These are
  deliberately not a fourth `ReferenceEffect`: the registry's rules are read
  twice, once to say what a delete would cost and once to perform it, and a rule
  no delete performs would make the impact read answer with consequences that
  never happen.
- **A state.** The record's own condition rather than what hangs off it: the
  request is closed, the trap already has a pending collection, the stop names a
  different trap than the record does. `requireStateAcknowledgement` in
  `apps/server/src/acknowledgements.ts` refuses. There is nothing to count, so
  `consequences` is an empty list rather than a missing field, and `message`
  carries the whole answer. The client keys its wording off `flag`, which it has
  to do anyway: two counted refusals under one code need two different
  sentences.
- **A citation.** Rows that already read under the value being changed: the four
  hundred collections behind a renamed collection method, the summaries behind a
  moved weather station, every organization's counts behind a renamed species.
  Nothing in the schema snapshots a label onto the rows that use it, so a rename
  is retroactive. `assertHistoryAcknowledged` in
  `packages/db/src/domains/record-history.ts` counts and refuses; the citing
  tables come from `citingRules`, which reads them out of the delete registry,
  so there is no second table map. **Any citing row asks, and there is no time
  bound.** A bound would be a second policy with a number in it that nobody can
  defend, and it would have to be explained on every screen that hits it.
  Nothing citing the row asks nothing, which is the case that keeps a same-day
  correction quiet.
- **A collision.** Rows that already carry the value being written. One flag,
  `acknowledgedDuplicateTrapCode`: trap codes are indexed but not unique, so two
  traps may legitimately share one and the collision is a question rather than a
  rule. `assertNoColliding` counts the traps already carrying the code. Kept out
  of the citation check on purpose: those rows compete with the value rather
  than reading under it. It is one of the four that refuse unless the flag is
  explicitly `true`, because a collision cannot arrive pre-answered.

The last two mechanisms are the pure command builder, which pushes a validation
issue unless the flag is `true` and so answers `400 invalid_command` naming the
flag's path, and the weather import's own assessment, which counts the rows that
would update or fail before it commits anything.

A guard reads its flag at **every** door. The per-domain endpoints that predated
`/commands/{table}` used to hard-code several of these to `true`, which is the
two-doors-different-locks state #182 found: the refusal existed and one route
could never reach it. Those endpoints are gone (#634), and every door left passes
the caller's answer through `acknowledged`.

Which mechanism reads which flag is `ACKNOWLEDGEMENT_MECHANISMS` in
`apps/server/src/acknowledgements.ts`, a total map over the vocabulary in
`packages/domain/src/acknowledgements.ts`. An entry may also be `unchecked`,
naming the issue that will settle it. `pnpm check:acknowledgements` asserts the
map, the vocabulary and the flags on command payloads name the same set, and
ratchets `UNCHECKED_ACKNOWLEDGEMENTS` so a flag cannot be added without somebody
deciding. Three remain, all of them mission flags still labelled #316 that are
in fact already read, through a bespoke 400 rather than the settled 409, so
relabelling them alone would move the ratchet with no guard written.

### Catalogs are block-only

The registry covers the catalogs as well as the operational records, and every
catalog rule is a `block`. None cascades, none detaches. Delete means the record
should never have existed, so a live referrer is proof that it did and the
organization wanted Deactivate. The block reaches catalog children too: an
Insecticide with a Batch needs the Batch deleted first.

Catalog deletes call `assertRecordDeletable` rather than `applyRecordDeletion`,
which is the same check without the cascade and detach writes there is nothing
for them to do. It takes a `DbExecutor`, so the writers in `packages/db` can
call it without being retyped.

The three operator-global catalogs (Unit, Genus, Species) cannot use the
registry, because every query in it scopes by `organization_id` and those rows
have none. Their block counts across every organization, reports one total, and
names no organization. `units` also carries a hand-written check against
`organizations.settings -> 'unitDefaults'`, because that reference is a code
string in a JSON document and a rule that counts rows cannot see it.

### The same question, forwards

A delete asks whether anything refers to a row. A write asks whether it may
refer to one. `packages/db/src/domains/write-references.ts` answers the second
and shares the first's registry, so a catalog gets both directions or neither.

`assertWriteReferences` refuses a write naming a row it may not use. The body is
`{ error: 'reference_refused', code, reference, reason }`, where `code` is
`missing` or `inactive`, `reference` names the catalog record type or the table,
and `reason` is the sentence a person is shown. Missing answers 404 and inactive
409; missing does not distinguish
"another organization's" from "no such row", because telling them apart would
make the refusal a way to probe for ids.

Pass `write: { kind: 'update', table, recordId }` on an update and
`{ kind: 'create' }` on a create. The stored row is read once and any reference
already holding that value is skipped, so only a reference whose value
**changes** is gated and a historical record stays editable after its product
retires. Gating on the payload id without that comparison refuses unchanged
values, and nothing shows it until something is deactivated in production. The
two shapes are a union rather than optional fields for that reason.

Every foreign key pointing at a catalog needs a rule, and
`write-reference-coverage.integration.test.ts` asks the live schema whether one
exists. The registry is a hand-written list and cannot notice what it omits; a
column added by a later `alter table` is invisible to anything reading the
migration text, which is how `missions.notification_type_id` first got missed.

Two catalog references are deliberately not gated, both marked at the site: a
habitat type copied from the Habitat being inspected, and a method the mission
plan supplied. Neither is a new choice.

### A record reference is the same rule, minus `is_active`

A catalog is not the only thing a body names an id in. An Address, a Habitat, an
Inspection, a Profile arrive the same way, and until #200 nothing checked whose
they were: a foreign key is satisfied by the row existing anywhere, so org A
could file a Chemical Application against org B's Equipment and get a 201.

A **record** reference qualifies when the row belongs to the writing
organization and is not soft-deleted. There is no third condition, because there
is no `is_active` on an operational record and no meaning for one.

Writers do not list these. They come off the row being written:

- `checkedValues` wraps an insert's own object,
  `.values(await checkedValues(trx, organizationId, { … }))`, and gates every
  column in it that `RECORD_REFERENCE_COLUMNS` knows.
- `updateRow` runs the same check on the patch, so an update through it is
  covered without a line of its own.

Taking the references from the values rather than from a per-writer list buys
two properties a list cannot have: a reference cannot be forgotten once the
column is being written, and it cannot name a column the table does not have,
which matters because the update path reads the stored value back.

`pnpm check:write-references` asserts every write that names one of those columns
goes through one of the two seams. Its allowlist is for a column set from
`AuthContext` rather than a payload, such as the actor who completed a stop.

The two weather tables are outside all of this. Their `organization_id` is
nullable, kept that way for a provider-owned station, and `organization_id = $1`
compares unequal to null, so this gate would read a global station as belonging
to nobody and refuse it. `weather-commands/shared.ts` writes that predicate out
itself.

## Offline and sync

- Offline queues store domain commands, not DB-shaped patches.
- Read/sync rows may expose database representation details, but commands should
  carry domain concepts.
- Inactive non-deleted lookup rows should remain syncable when historical
  records need labels, but they should not be offered for new selection.
- Detailed Electric/TanStack DB shape policy belongs in `docs/sync.md` unless a
  domain doc records a specific exception.

## Commands that span two systems

Most commands commit in one Kysely transaction, including the three identity
commands ADR 0013's first slice moved, which write Postgres and nothing else.
Four others cannot, because the grant a session is refreshed against lives in
WorkOS rather than in Postgres: `identity.invite`, `identity.reinvite`,
`identity.changeRole` and `identity.endMembership`. ADR 0013 admits these to the
vocabulary under seven rules.

All four are on `/commands/memberships`, and what carries the WorkOS half is
`run.secondSystem` on that table alone: a `before` the command runner calls
ahead of the transaction, and an `after` it calls once that has committed. Which
hook a command uses is which side of the write its second system belongs on, so
the ordering rule below is the shape of the code rather than a comment beside
it. Nothing WorkOS-shaped runs inside the transaction.

`identity.reinvite` is both sides at once and sits in `after`, because the
refusal that matters to it is the Postgres one: a Membership that is not holding
an invitation answers 409, and revoking ahead of that would kill a live link for
a command that never happened.

- **Postgres orders the write.** The row is written first on a create and last
  on a revoke. Revoking in Postgres first leaves somebody who reads as removed
  and can still sign in.

- **A client-generated id is what makes a retry safe.** The replay to defend
  against is a retry inside one live request, not an offline queue. Nothing
  queues an identity write offline, `apps/web` is online-only, and `apps/mobile`
  signs in and nothing else. The client mints every id the command creates, so a
  retry that lost its answer collides on the primary key, and the server returns
  the row that is already there instead of calling WorkOS twice. A spanning
  command whose rows are keyed by the server is not retry-safe and must not be
  built. If an identity write ever does queue offline, this rule is the one that
  no longer holds, and the decision is a new one.

- **The natural key refuses a race.** A collision on a minted id is the caller's
  own retry. A collision on a uniqueness rule the schema owns, carrying a
  different id, is two admins asking for the same thing at once, and the server
  refuses it and names who holds it. For an invitation that rule is
  `memberships_organization_invited_email_unique`, which is one live invitation
  per address per organization.

- **An overwrite is its own command.** Where a second call is sometimes a retry
  to swallow and sometimes a deliberate redo, no key can tell them apart.
  `identity.invite` creates and refuses a collision. `identity.reinvite`
  overwrites a Membership that is already invited, revokes the WorkOS invitation
  it replaces, and is reached from the invited row rather than from the invite
  dialog. Splitting them is what lets the minted id mean one thing.

- **Replacing a grant revokes before it issues.** The second system decides
  whether it will hold two of a thing at once, and WorkOS will not: one
  invitation per address per organization, and a send while one is pending is
  refused. `identity.reinvite` sent first and revoked last, which read as the
  safe order and was in fact an order in which the command could never succeed
  (#218), because the only rows the command is offered on are the rows holding an
  invitation. So the revoke goes first.

  What that costs is a window where the person holds no grant at all: the old
  one is gone and the new one has not issued. Nothing closes it. A restore is
  another call that can fail the same way, and the failure it is restoring from
  is usually the second system being unreachable. What is owed instead is two
  things. The row must end saying only what the second system actually finished,
  which for a re-invitation means clearing `workos_invitation_id` the moment the
  revoke lands, so a retry finds nothing to revoke and the Membership never
  names a dead link. And the failure must be legible: one server log line naming
  the row, the organization and the grant that was revoked, because no screen
  shows the difference between "the re-invitation failed" and "the re-invitation
  failed and took their link with it".

- **No optimistic row for the half the client cannot see.** Apply optimistically
  to what the command fully determines; never invent a status only the second
  system decides. Sync reflects the result once both have settled.

- **The domain doc names the second system**, and says what a partial failure
  leaves behind. A half-applied spanning command is an access bug, not a data
  bug, and it will not look like one.

A command that does not span two systems must not be written as though it might.
The rules above are a cost, not a template.

## Location sources

Location-bearing commands carry a domain location source. The source may be
explicit GeoJSON geometry or an allowed same-organization locatable record.
Server handlers store explicit geometry directly on the target row or snapshot
the source record's owned geometry inside the authorized transaction.

Domain docs own the allowed source flows for each workflow.

## Module shape

`packages/domain` should expose stable top-level public seams while allowing
large domains to split implementation internally. Shared primitives belong in
domain-neutral modules only when at least two domains need the same concept.

Domain tests should live near the package's domain tests and cover builders,
normalizers, derived status helpers, and boundary cases that do not require a
database. Server handler and persistence behavior should be tested where the
handler or database layer owns it.
