---
name: migrate-acs
description: Move a fleet from another ACS to Herder. Inventory what the old ACS runs and when, decide what to port, replace or drop, convert it, and cut over in cohorts that can be rolled back. Use when asked to migrate from, assess or replace an ACS other than GenieACS (which has its own skill, migrate-genieacs), or to pilot and cut live devices over from any ACS.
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

Plan the cutover (section 5) before converting anything. A cohort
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
   the credential the CPE presents to the ACS (section 5).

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

## 4. Scope with the operator, then convert

Put the inventory to the operator with a recommendation per row. What
usually drops out: unbound product examples; what Herder already does
(the seed rules' connection request credentials and inform pacing,
discovery, the device page's refresh controls, the network map, the
bundled diagnostics, address lookup); refresh-only and "store a fact"
tasks; all but the live version of each job; tests and old migration
steps.

Settings that weaken a device (management SSH open, connection
requests accepted from anywhere, a service enabled "for now") are
ported only when the operator says so in this migration. Years of
running on the old ACS do not make them a decision.

Convert what was chosen, in dependency order: mappings, then
`ExternalService` documents, then rules and scripts, then
ActionProfiles. Validate and evaluate every buffer at every trigger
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

## 5. Cut over in cohorts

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

### The first unit of each model

Adoption keeps the old ACS able to summon a device that reached
Herder. It does nothing for a unit that never gets there. A CPE whose
session to the new URL fails, on a certificate it cannot validate, a
firewall, or an admission that refuses it, keeps retrying that URL,
and a connection request from the old ACS only makes it retry sooner.
Neither ACS can bring it back. So before any unit in a subscriber's
home moves:

- **Have a way back that needs neither ACS.** The first unit of every
  model is in a lab or within reach, or can be factory reset by a path
  that is not the ACS (its own GUI over a management network, a vendor
  cloud, a person on site). Find out what a factory reset returns the
  ACS URL to, since a default that points at neither ACS strands the
  unit differently, and whether Herder would admit the unit again
  afterwards (`readmitOnReset` in
  https://docs.herder.ispx.co/guides/auth-policies/).
- **Prove the certificate on that unit.** A CPE validates the ACS
  certificate against the roots in its firmware, which nothing in the
  data model lists, and one that cannot validate it fails its session
  without Herder seeing an attempt. Read what the edge serves, with
  and without a server name, because firmware that sends no SNI is
  given the default certificate
  (https://docs.herder.ispx.co/guides/tls-certificates/):

  ```bash
  openssl s_client -connect <acs-host>:<port> -servername <acs-host> </dev/null 2>/dev/null \
    | openssl x509 -noout -subject -issuer -enddate
  openssl s_client -connect <acs-host>:<port> </dev/null 2>/dev/null \
    | openssl x509 -noout -subject -issuer -enddate
  ```

  The old ACS's URL being `https` with a certificate from the same
  issuer is a good sign and not proof. The proof is a completed session
  from one unit of the model on the URL the fleet will be given. Where
  the chain is unproven for a model and the deployment offers a plain
  HTTP listener, pilot that model on HTTP and prove HTTPS on the unit
  within reach before any other unit is given an `https` URL. The XMPP
  role serves its own certificate, so STARTTLS is a second chain to
  prove.
- **Check the old ACS can write what the move needs.** Set the
  periodic inform interval on the unit from the old ACS and read it
  back. Then confirm `ManagementServer.URL` is writable on that model
  and that the old ACS's product does not refuse or protect it. A plan
  that depends on a write nobody has tried is not a plan.

### Pick the pilot and survey it from the old ACS

One unit per model, and per model one behind carrier NAT and one on a
public address: the source address Herder sees and the path a
connection request takes both differ. A home's extenders move with
their gateway. They sit behind its NAT, their sessions arrive from its
address, and a home split across two ACSs has half a map on each (run
`home-links` after the move).

Read each pilot unit through the old ACS before changing anything, and
keep the answers, because they are also the way back:

| Read | Why |
|------|-----|
| OUI and product class, exactly as the Inform reports them | Admission and selectors match the reported strings, not the name on the box |
| Firmware version | First-contact behaviour and XMPP handling differ by build |
| `ManagementServer.URL`, and whether DHCP supplies it | See below |
| `ManagementServer.PeriodicInformInterval` | The value to restore |
| `ManagementServer.ConnectionRequestURL` | The address family and port a wake has to reach |
| Every instance of `XMPP.Connection.{i}`: `Enable`, `Status`, `Username`, `Domain` | Which instance the old ACS uses, and whether a spare exists |
| `ManagementServer.ConnReqXMPPConnection`, `ConnReqJabberID`, `ConnReqAllowedJabberIDs` | Which instance is in use, and whether it is connected |
| `ManagementServer.STUNEnable`, `UDPConnectionRequestAddress`, `NATDetected` | Whether the old ACS wakes the unit over STUN |

A transport named in the data model is not a transport that is on.
`ConnReqXMPPConnection` pointing at an instance says only that one was
configured. Read the instance's `Enable` and `Status`, and
`ConnReqJabberID`: an empty Jabber ID is configured and not connected.

Ask the operator whether their DHCP servers hand out the ACS URL (a
vendor option, usually 43 or 125). A DHCP-supplied URL can replace a
written one on a reboot or a WAN renew, which is a risk and a way back
at once. While DHCP still names the old ACS, a moved unit can drift
back on its own, and a stranded unit comes home on its next renew.
Leave DHCP alone until the fleet has settled, and expect the DHCP
change to be the real end of the migration.

Record the way back per unit before it moves: the previous URL, the
inform interval, the XMPP and STUN settings above, and a confirmation
from the operator that the old ACS can push its XMPP account again on
demand. The account's password cannot be read back from the CPE.

### The URL the unit is given, and who it lets back in

Decide with the operator how the move is driven, because the two ways
fail differently:

- **A new URL written from the old ACS.** Each unit moves when it is
  told to, which is what makes a pilot possible. Write a name, not an
  address: the certificate is issued to a name, and a name lets the
  ACS move again without touching the fleet. The unit then has to
  resolve it, with the resolvers its management interface uses, which
  on a separate management VLAN are not the subscriber's. Resolve the
  name from that network before the move. An address literal avoids
  the lookup and fails certificate validation unless the certificate
  carries the address.
- **The old name repointed in DNS.** No URL is written, so nothing can
  be piloted unit by unit: every CPE that resolves the name moves as
  its cached answer expires, and the way back is the record. The URL
  did not change, so no CPE sends `0 BOOTSTRAP`, and Herder's
  certificate has to cover the old name. Find out on a unit within
  reach when its firmware resolves the name again, since a CPE that
  resolves only at boot moves only at boot.

Then the address family. A name with both an A and an AAAA record
lets the firmware choose, and a CPE with only an IPv6 management
address has one choice. For each pilot unit, know which family it
will use in each direction:

- **Towards Herder.** The source address Herder sees is IPv4 or IPv6
  accordingly, and an admission on trust needs that family in its
  `sourceRanges`. Herder's CWMP, XMPP and STUN listeners have to
  answer on it.
- **Back to the unit.** `ConnectionRequestURL` carries one address.
  Herder has to route to it in that family, and the access network's
  filters have to pass it.

Last, what the CPE itself lets in. Firmware commonly accepts a
connection request only from certain sources: the address its ACS URL
resolves to, a list the old ACS wrote, or a list built into the
image. The address Herder's requests leave from is not always the one
its URL resolves to.

- Survey the model for the filter (`survey-datamodel`): a remote
  management or access control object, often under a vendor tree.
  Where it is writable, the old ACS adds Herder's address before the
  move, or a Herder rule writes it on the first session.
- A filter built into the firmware is in no data model and no ACS can
  change it. It shows only as a wake that fails from Herder to a unit
  the old ACS wakes at the same address. Prove an HTTP connection
  request from Herder on one unit of each model on a public address
  before relying on it.
- Where a built-in filter refuses Herder, that model is woken over a
  transport the device opens itself, XMPP or STUN, or it waits for a
  firmware build. Say which to the operator; it is not something a
  rule can fix.

### A factory reset sends the unit back

A factory reset puts the ACS URL back to what the firmware or DHCP
gives it. Until Herder answers at that URL, a moved unit that is reset
lands on the old ACS, which runs its bootstrap bindings on it as if it
had never left. Subscribers and support desks reset routers every day,
so over a migration of weeks this is routine, not an edge case. Read
the factory default URL per model first (reset the unit within reach
and read it), then settle two things with the operator.

**During the migration, the old ACS sends moved units on.** On
bootstrap it has to know the unit has moved, write Herder's URL, and
do nothing else to it. What it knows that from is the choice:

| The old ACS learns it from | Use when | Costs |
|----------------------------|----------|-------|
| A marker it keeps itself: a tag, a property or a group, set by the same task that wrote the new URL | The old ACS drives the move, and its device record survives a reset | Nothing outside the old ACS. It knows only the units it moved itself |
| A lookup in the system of record (the CRM or inventory that holds the subscriber's router) | The move is decided outside the old ACS, units are swapped or replaced during the migration, or the old ACS cannot hold a marker | A new dependency on an ACS in its last weeks. The lookup has to answer for a unit it does not know, and fail towards doing nothing |

Prefer the marker where the old ACS permits it. Either way:

- The redirect runs before, and instead of, the old bootstrap
  provisioning. A unit that is provisioned by the old ACS and then
  sent to Herder has been written by both.
- A unit the old ACS has never seen (a new install, a replacement) has
  no marker. Decide where new units go for the length of the
  migration, and tag the ones that start on Herder `adoption:exempt`.
- A reset unit has forgotten the credentials it held. It comes back to
  Herder presenting what it shipped with, and is refused as
  `enrolled_bootstrap` unless the admission that selects it sets
  `readmitOnReset`. That is the operator's decision.
- Prove the whole loop on the unit within reach: move it, reset it,
  and watch it arrive at the old ACS, be sent on, and be admitted and
  provisioned by Herder again.

**At the end, Herder answers at the default URL.** Then a reset unit
reaches Herder directly and the redirect is retired. Which takeover is
possible depends on what the default URL is:

- **A name**: repoint the record at Herder. Herder's certificate has
  to cover that name, and its edge has to answer on the port and path
  the default URL carries. A reset CPE has to be able to resolve the
  name with whatever resolvers it has straight after a reset. One that
  cannot resolve it never reaches any ACS, and nothing on either ACS
  will show why. Check it on the reset unit.
- **An address literal**: DNS cannot help. Herder has to answer at
  that address, by routing it (the same host route advertised from
  Herder's site) or by a translation in front of it. The certificate
  then has to carry whatever the old one did for that address.

Either takeover moves every unit still on the old ACS at once, so it
is the last step of the migration, not a shortcut through it: every
remaining unit's credentials are imported, its model is onboarded, and
its admission does not depend on `0 BOOTSTRAP`, because the URL the
unit holds did not change.

### Two gates, checked separately

A unit reaches Herder only through both, and passing one says nothing
about the other. Check every pilot unit against each.

- **The network path.** From the unit's access network to Herder's
  CWMP port, and back to the unit for whichever wake transport it will
  use: its connection request port for a unit on a public address, the
  XMPP port (5222 unless the firmware carries its own, and a domain
  with an A record and an `_xmpp-client._tcp` SRV record) or STUN on
  UDP 3478 for a unit behind NAT. Test from a host on the same access
  range, not from the office.
- **Admission.** The AuthPolicy that selects the unit's reported OUI
  and product class, and for admission on trust the source address
  Herder will see inside its `sourceRanges`. Behind carrier NAT that
  is the NAT pool's address, not the unit's. A refusal names its
  reason in the CWMP service log, which the API does not expose:
  `source_outside_ranges` is this gate working, and the range is the
  operator's to change, never yours.

Some firmware does not send `0 BOOTSTRAP` after its ACS URL changes
and arrives with `1 BOOT` or `2 PERIODIC` alone, which admission on
trust refuses as `no_bootstrap_event`. Admission for a migrating fleet
cannot depend on the event: use a bootstrap entry with the password
the old ACS set where the operator knows it, or `admitOnAnyInform` for
the length of the rollout, removed afterwards. Both are the operator's
decision.

Other firmware does the opposite and restarts its TR-069 client when
the URL is written. The session with the old ACS ends there, and the
unit arrives at Herder with `0 BOOTSTRAP`, sometimes with `1 BOOT` as
well. Plan for it on the old ACS's side:

- The URL is the last write of its session. Anything queued behind it
  (the marker for a factory reset, a second parameter) is lost with
  the session, so write those first and the URL alone, last.
- The old ACS may record the URL write as failed or unanswered. The
  evidence that it took is the unit's arrival on Herder, not the old
  ACS's task status, so do not let the old ACS retry it.
- On Herder the unit runs every `first_contact` rule, and `boot` rules
  where the event is sent, which is what the rule listing above was
  for.

Note which each pilot model does. It decides the admission the model
needs and what the old ACS's task has to look like.

### Rules that reach the newcomers

A rule with a wide selector applies to a migrated unit on its first
session. List them before any unit connects:

```bash
curl -s "$HERDER_API/api/v1/config/entries?kind=ProvisioningRule" \
  -H "Authorization: Bearer $HERDER_TOKEN"
curl -s "$HERDER_API/api/v1/config/entries/provisioning.herder.io/ProvisioningRule/<name>" \
  -H "Authorization: Bearer $HERDER_TOKEN"
```

Read each enabled rule's `deviceSelector` against the labels the unit
will arrive with: `oui`, `manufacturer`, `productClass`, its
`dataModel:` and `protocol:cwmp`. It has no tag, no metadata and no
group yet, so an empty selector matches it, and so does every
`DoesNotExist` and `NotIn` term. Where a unit of the same model is
already on this Herder, evaluate each rule against it at
`first_contact` and `boot` (`migrate-genieacs` section 5). For every
rule that would match, read what it writes:

- **A rule that writes the ACS URL** sends the unit somewhere else on
  the session that brought it in. Exclude the migrating fleet from it
  before the first unit moves.
- **The seed rules write the periodic inform interval** on every CWMP
  device, so the interval set from the old ACS lasts until the first
  session. See the next subsection.
- **A rule that calls an `ExternalService`** on first contact asks the
  OSS about a device the OSS may not expect from Herder yet.

A new unit is provisioned on its first session, before the OSS or
anyone else can tag it. A `first_contact` rule can tell fleets,
regions or address types apart only by identity. There is no selector
label for the source address or for a region
(https://docs.herder.ispx.co/guides/device-selectors/), so a rule
cannot be scoped to units behind carrier NAT, or to one region,
without a tag or a metadata key that something writes after the first
session. Put what depends on such a fact on `boot` and `periodic`.

### Shorten the inform interval first

A unit whose wakes do not work on Herder is reachable only when it
informs. Before the move, set the periodic inform interval from the
old ACS to a few minutes, so the unit keeps checking in while the wake
path is fixed. Then make Herder keep it: the seed rules write the
interval on the first session, from the `base` and `spread` handed to
`lib/periodic_inform.ts` in the fork, and a fleet value of hours there
undoes the short one at once. Hold the short value for the pilot's
models until wakes are proven, then restore the fleet value.

Herder has no field that says a unit is reachable only by its periodic
inform. Read it from a wake:

```bash
curl -s -X POST "$HERDER_API/api/v1/devices/<id>/connection-request" \
  -H "Authorization: Bearer $HERDER_TOKEN"
curl -s "$HERDER_API/api/v1/tasks?device_id=<id>&limit=5" \
  -H "Authorization: Bearer $HERDER_TOKEN"
curl -s "$HERDER_API/api/v1/devices/<id>" -H "Authorization: Bearer $HERDER_TOKEN"
```

A task that completes within the 30 seconds a CPE has to answer was a
wake. A task still `dispatched`, with an `error_message` and a device
`last_contact` older than the task, was not delivered. A task that
completes only when `last_contact` next moves, one inform interval
later, was collected on the periodic inform: that unit is reachable by
inform alone.

### Wake transports do not carry over

XMPP and STUN settings belong to the ACS that wrote them. The old
ACS's XMPP account is on the old ACS's server and is no use to Herder,
and Herder does not ask a unit over XMPP at a domain it does not
serve. Nothing can be staged from the old ACS. The first contact after
the URL change is opened by the device, and Herder writes its own
account in that session, so three things have to be true beforehand:

1. A rule covers the model. The recipes in herder-public-configs
   (`recipes/xmpp-connection-requests`, `recipes/stun-connection-requests`)
   ship disabled and select a tag nothing has. Adopt the one for the
   transport the old ACS already uses on that model, where Herder
   supports it: that path is the one the firmware is known to keep up.
   Give it a selector the unit matches on identity, since a tag
   arrives too late for the first session.
2. The unit can reach Herder's XMPP or STUN listener (the network
   gate above).
3. The operator accepts what the rule does to the old ACS's settings.
   The XMPP recipe claims a spare connection instance where one
   exists. Some firmware services only the instance it shipped with:
   an added instance takes every write, reports them back, and stays
   at `Status: Disabled` with no fault. On those the old ACS's
   instance is taken over, which overwrites its account. The rollback
   for such a unit is the old ACS pushing its account again, which is
   why that was confirmed above.

Walk the checklist in https://docs.herder.ispx.co/guides/cwmp/ when a
unit has its account and no session. A first dial can take hours on
firmware with a long retry backoff.

### Move one, verify, soak, then widen

Move one unit. Confirm, in this order, and stop at the first that
fails:

1. **It informed.** `GET /api/v1/devices?search=<serial>` shows it,
   with a `last_contact` after the URL change.
2. **It was admitted as planned.** The CWMP service log names the
   policy; its credentials read `origin: adopted`
   (`GET /api/v1/devices/<id>/credentials`).
3. **Its wake transport came up.**
   `GET /api/v1/devices/<id>/events?kind=xmpp_connected`, or
   `kind=stun_bound`.
4. **A connection request from Herder reached it**, read as above.
5. **Its first provisioning wrote what was expected and nothing
   else.** Read the unit's tasks and their payloads against the plan
   evaluate gave for that model, then evaluate again: the plan for a
   second session is empty.

Then soak. The unit is still on Herder after 24 hours, and after a
reboot (`POST /api/v1/devices/<id>/reboot`): `ManagementServer.URL` is
still Herder's, the wake transport came back, and no `silent` event
was recorded. A unit that passes on the day and drifts back on a DHCP
renew has not moved.

Widen by model and by address type, one unit of each before a cohort
of any, and keep the inform interval short for a model until its wakes
are proven.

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

## 6. Report

To the operator: the inventory with each row's outcome; what runs on
bootstrap, on inform and on demand, each with its binding or marked as
a default still to confirm; what was ported, with the evaluation per
rule; what Herder already does; what was dropped and why; credentials
found in task bodies, to rotate; and any `devicePath` you were not
certain of.
