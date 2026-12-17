---
name: migrate-acs
description: Move a fleet from another ACS to Herder. Inventory what the old ACS runs and when, decide what to port, replace or drop, convert it, and cut over in cohorts that can be rolled back. Use when asked to migrate from, assess or replace an ACS other than GenieACS (which has its own skill, migrate-genieacs).
---

# Migrate from another ACS

Goal: everything the old ACS does to the fleet is accounted for. Each
behaviour is ported to config in the operator's fork, replaced by
something Herder already does, or dropped for a reason the operator
agreed to. The fleet then moves in cohorts, and the old ACS can still
reach every device until the last cohort has settled.

GenieACS has its own skill, `migrate-genieacs`, because its
configuration is code read through a public API. Read its sections 2
(the replay model) and 5 (validate and evaluate) before converting
anything here: the Herder side is the same whatever the source.

## 0. Preconditions

`HERDER_API` and `HERDER_TOKEN` set (check; ask the operator for
whichever is missing before any call); the config fork located; every
model in the fleet onboarded (`onboard-vendor`). A converted rule that
writes a canonical the device's profile does not bind fails as
`canonical_unmapped`, so onboarding comes first.

Plan the cutover (section 6) before converting anything. A cohort
pointed at Herder before its credentials were imported cannot be
rolled back by connection request.

## 1. What to ask the old ACS for

Commercial ACSs keep three things apart, and a migration needs all
three:

| Thing | The question it answers | Usually called |
|-------|-------------------------|----------------|
| Definitions | What does this task do when it runs? | Task templates, scripts, workflows, configuration profiles |
| Bindings | When does it run, and on which devices? | Group or profile assignments, policies, event triggers (bootstrap, boot, every inform, schedule), desk buttons, API callers |
| State | What did earlier tasks leave behind? | Device properties or attributes, group membership, files (firmware, configuration files) |

An export of definitions alone cannot say what runs. A template's own
run settings ("run once", "repeat", "also on bootstrap") are the
defaults offered when someone schedules it, not evidence that anything
does. Report a definition as "set up to run on bootstrap when
scheduled" until the binding has been read.

Ask the operator for, or read through the old ACS's API where they
give access:

1. **Every binding**: for each group, profile or policy, what it runs,
   on which trigger, and how many devices it covers. This is the
   answer to "what runs on bootstrap, on inform and on demand".
2. **Desk actions**: which tasks the support desk can start from a
   device page, and which are actually used.
3. **External callers**: every system that starts tasks through the
   API (the OSS, a provisioning portal, a wrapper service). Search
   their code for task names. A task called only by one of them moves
   when that caller moves.
4. **Device properties**: the key names in use and a count per key.
   Values stay with the operator.
5. **Files**: firmware images and configuration files, with the device
   types each is assigned to.
6. **Credentials**: per device, the connection request credential and
   the credential the CPE presents to the ACS (section 6).

Never paste an export into the fork, a PR or a report. Task bodies
carry passwords as literals. Count them, name the tasks that hold
them, and hand them to the operator to rotate.

A product's own examples are usually most of an export. Tasks in the
root or default tenant that the operator did not write and nothing
binds are not migration scope; say how many there are and move on.

## 2. Inventory

One row per task that survives the cut above:

| Task | Bound by | Devices reached | What it writes and reads | Inputs | Properties and groups touched | Herder home (section 3) | Port, replace or drop |
|------|----------|-----------------|--------------------------|--------|-------------------------------|--------------------------|-----------------------|

Fold versions of one job (`_new`, `_v2`, `_staging`, one copy per
vendor) into one row and ask which is live. Name test tasks, empty
ones and ones that were themselves a migration step (pointing devices
at another ACS) and propose dropping them.

## 3. Where each thing goes

### When it runs

| Old ACS | Herder | Notes |
|---------|--------|-------|
| Run on bootstrap, or "now and on bootstrap" for a group | `ProvisioningRule` with `triggers: [first_contact]`, plus `boot` where a reboot can undo it | The existing fleet is reached on its next matching session. |
| Run on every inform, or repeat | `triggers: [periodic]` | Herder diffs before it writes, so a device already in the desired state is sent nothing. |
| A schedule or maintenance window | `window` and `timezone` on the rule; a fleet job with a cron expression for a recurring fleet-wide operation | Outside its window a rule is skipped, not deferred. |
| A group or profile as the target | `deviceSelector` on `group_path:<path>`, `tag:<name>`, `meta:<key>`, or the model (`productClass`, `oui`) | |
| A desk button | `ActionProfile`, run from the device page's Actions section with typed inputs; or a module field when the desk edits a value | |
| A task an external system starts | That system calls Herder's API instead: a module write (`PATCH /api/v1/devices/{id}/modules/{module}`), `PATCH /api/v1/devices/{id}/parameters`, an action run, or a metadata `PATCH` a rule acts on | |
| Platform housekeeping (data model refresh, network map collection) | Nothing | Discovery, telemetry profiles and topology rules do it. |
| Priority | `spec.priority` | Every matching rule runs; priority orders them. |

### What it does

| Old ACS | Herder |
|---------|--------|
| Set parameters | `device.set(canonical, value)` in a script, or `desired.parameters` when every value is fixed. Raw vendor paths stay raw in a rule whose selector names the model. |
| Read a parameter to decide | `device.get`, or `device.fetch` when the decision needs a live value |
| Refresh a subtree | A TelemetryProfile, or nothing: every section of the device page refreshes |
| Add or delete an object instance | `device.ensureObject(search, params)`, `device.removeObject(path)`, matched by keys, never by an index the CPE assigned |
| Join or leave a group | `device.addToGroup`, `device.removeFromGroup`, or a tag when the group only marks "done" |
| Read a device property | `device.metadata[key]` |
| Call an external HTTP service | `ExternalService` plus `provision.call`; Herder holds the credential |
| Wait on the device (start a diagnostic, poll, read the result) | `ActionProfile` steps: `set`, `awaitParam`, `collect` |
| Reboot, factory reset, firmware upgrade | `device.reboot`, `device.factoryReset`, `device.upgradeFirmware`, each keyed on its cause |
| Throughput, ping, traceroute diagnostics | The bundled `speedtest`, `ping` and `traceroute` actions, with the operator's test server in config |
| Push a configuration file | First, survey for the parameters the file changes and set those. Otherwise catalogue it with `file_type: "3 Vendor Configuration File"` and push it with a `Download` task or a fleet job. |

Device properties hold four kinds of thing, and each goes somewhere
different. Scripts cannot write metadata.

- **Facts the operator owns** (a package, an account reference):
  metadata, written by the OSS with `PATCH /api/v1/devices/{id}`,
  selectable as `meta:<key>`, shaped by a `DeviceField`.
- **Facts the device reports** (its WAN address, a line's state): not
  stored. They are parameters, canonicals and telemetry already, and
  `GET /api/v1/devices?address=` finds a device by an address.
- **Markers a task left** ("done once", "the subscriber changed it"):
  tags, with `addTag` and `hasTag`.
- **Secrets** (SIP and WiFi passwords): neither metadata nor tags.
  Read them from the system of record through an `ExternalService` at
  the moment of the write, or write them once through a module field
  marked `secret`.

## 4. Same outcome, simpler shape

Most of what makes an old ACS's configuration hard to read is the old
ACS, not the fleet: a group per firmware build so a task can target
it, a property stamped so a later task can test it, a state machine
across sessions because the ACS cannot read back a write, the same
body copied for every model and every staging group. Port the
outcome, not the mechanism.

The line is exact. **What reaches the device does not change, and
what is collected from it does not change.** The same parameters, with
the same values, on the same devices, and the same readings available
afterwards. What changes is how the devices are chosen (selectors,
label matchers, one rule where there were copies) and the plumbing the
old ACS needed to get there. A value or a path that should change is a
decision for the operator, recorded as theirs and made after the
migration, not inside it.

Patterns, each preserving the outcome:

| The old ACS did | Herder does |
|-----------------|-------------|
| One group per firmware build, each with its own upgrade task to the same release | One firmware pin per model: a rule calling `device.upgradeFirmware("<release>")`, selected on `productClass`, with any build that must not move listed in a `firmwareVersion` `NotIn` term; or a staged rollout |
| A group per package or tier whose only task stamps a property | The OSS writes the package to metadata once; rules select on `meta:<key>` directly |
| A base task per model, re-run on bootstrap, that sets fixed values | A rule with `desired.parameters` and no script. Herder diffs, so running it on a device already right sends nothing |
| The same task copied onto every model's group | One rule whose selector lists the models (`productClass` `In [...]`) |
| One task with `if model == ...` branches over different raw paths | A canonical name bound to each model's path by that model's mapping table, and one rule that writes the canonical. Separate rules per model only where the values differ, not where the paths do |
| A staging copy of each task on a staging group | The same rule, with the staging cohort chosen by a tag. Only a value that genuinely differs gets its own rule |
| A sequence across sessions kept in properties (write, end the session, check next time, write again) | `device.set` with `{ maxAge: 0 }` for a value the device drifts from, or `device.reapply` for a value the firmware honours only on change, each keyed on its cause |
| A task that reads a value and stores it as a property (an address, uptime, line state) | No task. Confirm Herder collects the same value for that model (`GET /api/v1/devices/<id>/parameters?search=<path>` after a session, or the model's TelemetryProfiles), and add it to a TelemetryProfile where it does not. The reading must still be there |
| A reboot decided from properties stored by last night's run | A rule on `periodic` with a `window`, reading the values live and calling `device.reboot({ reason })` |
| A data model refresh scheduled per model | Discovery and the model's TelemetryProfiles, with the same paths covered |

Split by model where the hardware differs: paths in mapping tables,
values in per-model rules or `config`. Never split by firmware build
when a selector term can say it, and never by copy.

### When two fleets share one Herder

A migration often lands a second network's fleet on a Herder that
already runs one: two brands merged, a wholesale region absorbed. The
two usually share models, and OUIs as well, because the same vendor
shipped both. Then a rule written for one fleet on `oui`,
`productClass` or `firmwareVersion` silently reaches the other.

- **Never tell the fleets apart by OUI.** Check the overlap first: from
  each fleet's device list, the OUI and product class pairs that
  appear in both.
- **Use the device's identity where it differs**: a product class
  suffix or a firmware family that only one fleet has. Nothing has to
  be written, and it holds for units Herder has never seen.
- **Otherwise, a fact written once at import**: a metadata key (say
  `network`) set from the old ACS's device list when the credentials
  are imported, and selected as `meta:network`.
- **Every rule names its fleet** once there are two, including the
  rules that were there first. A rule that names only a model is a
  rule for both fleets.
- **Prove it in the config check.** Add rows for each fleet to
  `.herder/fleet.yaml`, with the label that tells them apart
  (`metadata:` or `tags:` on the row). The resolution golden then shows
  any mapping profile, device page, telemetry profile, enrichment rule
  or action that resolves on the wrong fleet's row. Provisioning rules
  are not in that report: evaluate each rule against one device of
  each fleet (`migrate-genieacs` section 5) and confirm `matches` is
  false for the fleet it is not for.

Prove the outcome before the cutover. For each model, take a unit the
old ACS manages and evaluate the new rules against it at each trigger
(`migrate-genieacs` section 5). Every write the old tasks made must
appear in the plan, or already be in place on the device, with the
same value. Every reading the old tasks stored must be readable in
Herder. A difference is a mistake in the port or a decision for the
operator, and it goes in the report either way.

## 5. Scope with the operator, then convert

Put the inventory to the operator with a recommendation per row. What
usually drops out: unbound product examples; what Herder already does
with the same result (the seed rules' connection request credentials,
discovery, the device page's refresh controls, the network map, the
bundled diagnostics, address lookup); tasks that were only plumbing
for section 4's patterns; all but the live version of each job; tests
and old migration steps. "Already does" means the same value on the
device: a fixed periodic inform interval that the seed would spread
differently is kept, as `migrate-genieacs`'s inform example shows,
unless the operator decides otherwise.

Settings that weaken a device (management SSH open, connection
requests accepted from anywhere, a service enabled "for now") are
ported only when the operator says so in this migration. Years of
running on the old ACS do not make them a decision.

Convert what was chosen, in section 4's shapes and in dependency
order: mappings, then `ExternalService` documents, then rules and
scripts, then ActionProfiles. Validate and evaluate every buffer at every trigger
its rule lists (`migrate-genieacs` section 5), and prove each rule on
one device after the sync. Three shapes recur:

- **A per-model base task on bootstrap**: one rule per model, selected
  on `productClass`, `triggers: [first_contact, boot]`, without what
  the seed rules and baseline already do.
- **A service the OSS deploys and the ACS re-applies on bootstrap**
  (a voice line is the usual one): the OSS writes the module for the
  deploy, and a rule on `first_contact` and `boot` reads the service
  from the system of record for the re-apply, so a factory-reset unit
  comes back with its service.
- **A desk procedure**: an ActionProfile with typed inputs and a
  `types` entry for every raw path that is not text.

## 6. Cut over in cohorts

Herder adopts the credentials the old ACS issued instead of writing
its own, so both can reach a device during the move. The guide is
https://docs.herder.ispx.co/guides/migrating-from-an-existing-acs/.

1. `CREDENTIAL_ADOPTION_MIGRATION_MODE=true` on the deployment, before
   it syncs a bundle whose rules ask for credentials.
2. Import both credentials per device with
   `POST /api/v1/adopted-credentials`, up to 500 per call, and read
   every `rejected` row. A credential the old ACS holds only as a hash
   cannot be adopted; those devices move last.
3. Point a cohort at Herder by setting `ManagementServer.URL` from the
   old ACS.
4. Check one device per wave with
   `GET /api/v1/devices/<id>/credentials`: `origin: adopted` means the
   old ACS can still summon it. `issued` across a wave means its
   import missed.
5. `GET /api/v1/devices?tag=adoption:awaiting` lists devices that
   informed before their import; import theirs.

Switch off an old binding for a cohort only after the Herder rule that
replaces it is proven on that cohort. Two ACSs converging one
parameter to different values is a write loop.

## Reading a Coiote DM estate

AVSystem Coiote DM uses these names for the three things in section 1:

- **Definitions**: task templates, per domain. A domain is a tenant.
  The root domain holds the product's own templates beside anything
  the operator added there.
- **Bindings**: tasks scheduled on device groups (including the
  "now and on bootstrap" mode), policies and profiles, Quick Fix
  actions on the device page, and the REST API.
- **State**: device properties, group membership, and resources
  (firmware, configuration files, device photos). A device photo
  becomes a `DeviceArtwork` document.

A template's "Task type", "Run" and run option are its scheduling
defaults, so read the group tasks before saying what runs. Templates
that take task inputs are started by someone, the desk or another
system, and the caller is the thing to find.

## 7. Report

To the operator: the inventory with each row's outcome; what runs on
bootstrap, on inform and on demand, each with its binding or marked as
a default still to confirm; how many old tasks became how many rules,
per model; what was ported, with the evaluation per rule and the
outcome check from section 4; what Herder already does; what was
dropped and why; credentials found in task bodies, to rotate; and
any `devicePath` you were not certain of.
