---
name: onboard-vendor
description: The end-to-end workflow for integrating a new CPE vendor into Herder, from first Inform to a shipped vendors/ directory. Use when asked to onboard, integrate, or add support for a device or vendor.
---

# Onboard a vendor

Goal: a `vendors/<name>/` directory in the operator's config fork that
takes their new CPE from baseline coverage to the features the
operator asked for, every buffer validated against the live API
before it is committed. The narrative version is
https://docs.herder.ispx.co/guides/vendor-onboarding/; this is the
operational sequence.

## 0. Preconditions

`HERDER_API` and `HERDER_TOKEN` set (check; ask the operator for
whichever is missing before any call); the config fork located (ask
if unclear); the device informing. Confirm the device and record its
tuple:

```bash
curl -s "$HERDER_API/api/v1/devices?limit=5&search=<serial>" \
  -H "Authorization: Bearer $HERDER_TOKEN"
```

### When the device is not in the list

Herder registers a CPE only after authenticating it, so a unit that
informs but never appears was refused. Ask the operator how the
vendor's units authenticate, and what they want to admit:

| The units ship with | What admits them |
|---------------------|------------------|
| One password on every unit | a factory rule in the deployment's `CWMP_AUTH_FACTORY_FILE`, or an AuthPolicy bootstrap entry that names the password in the credential store |
| A password unique to each unit that the operator does not have | an AuthPolicy that admits them on trust from the operator's access networks |
| A USP bootstrap credential | an AuthPolicy bootstrap entry with the password's argon2id hash |

The guides are https://docs.herder.ispx.co/guides/auth-policies/ and,
for per-unit passwords,
https://docs.herder.ispx.co/guides/per-unit-factory-passwords/.

An AuthPolicy goes in `vendors/<name>/auth.yaml`, selected on the
vendor's `oui` and protocol, and is validated like any other buffer
(step 5). What it admits is the operator's decision: a trust policy's
`sourceRanges` and `window`, whether `readmitOnReset` is set, and the
credential names it uses. Write only what they give you, never widen a
range to make a unit connect, and never put a password in the
repository. The refusal reason is in the CWMP service log, which the
API does not expose; ask the operator for it when an admitted unit
still does not appear.

## 1. Survey

Run the `survey-datamodel` skill. Output: the tuple, the tree, the
vendor prefixes, the writable surface, and the feature inventory:
which standard objects the device has, and which of those things it
keeps under a vendor tree instead.

## 2. Scope: everything the device exposes

The default scope is all of it. Every row of the menu below that the
survey found on the device gets wired in this run, without asking. An
onboarding that wires the half somebody named and stops is how a model
ends up on the fleet with no default gateway on its WAN and its mesh
extenders missing from the map.

The operator narrows the scope by saying so in the request ("identity
and firmware only"). When they have, what was left out is waived in
their name in step 7, so the gate records the decision instead of
forgetting it. Never narrow it yourself.

The menu, in the platform's words:

| Feature | On the device page | Standard objects the baseline binds | Vendor work when the survey says otherwise |
|---------|--------------------|-------------------------------------|--------------------------------------------|
| Interfaces | ports view: WAN and LAN link state, MACs, counters, addressing, DHCP server | `Ethernet.Interface.{i}` with the WAN found by `Upstream` (TR-181), `WANDevice` and `LANEthernetInterfaceConfig` (TR-098) | a `ports` list in the vendor DeviceProfile naming the sockets the model has; an `interfaces-<vendor>` table only when the firmware does not report `Upstream` truthfully |
| Monitoring | telemetry and dashboards | the baseline TelemetryProfiles for the data model | a TelemetryProfile for `X_*` leaves worth streaming |
| WiFi clients | per-client signal and rates, the experience score | `AccessPoint.{i}.AssociatedDevice.{i}.SignalStrength` | a labels rule when signal is an `X_*` leaf or the radio-to-band index differs |
| Network map | topology: gateway, mesh nodes, hosts | `WiFi.MultiAP`, `WiFi.DataElements`, `Hosts.Host` | a topology rule over the vendor mesh table |
| WiFi scan | neighbour survey as an operator-run action | `WiFi.NeighboringWiFiDiagnostic` | mapping table, ActionProfile and normalizer over the vendor tree |
| Port forwards | service module | `NAT.PortMapping.{i}` | a `nat-<vendor>` table when the object lives elsewhere |
| Remote access | service module: enable, port, credentials, allow-list, idle timeout | `UserInterface.RemoteAccess` (four leaves) | a `remote-access-<vendor>` table for the login and whatever ACL, timeout and live status the vendor exposes |
| Voice | Voice section, shown where a line is enabled: registration, number, SIP account | TR-104 issue 2 (`Services.VoiceService.{i}.CallControl`) and issue 1 (`VoiceProfile`) on TR-181, TR-104 on TR-098 | a `voice-<vendor>` table when the lines live under a vendor tree |
| Software modules | installed apps and `InstallDU` campaigns | `SoftwareModules.` | nothing, unless the firmware keeps its units elsewhere |
| Compliance | CVE feed findings and vendor advisories | nothing | a CpeBinding, and an Advisory per vendor notice |
| Firmware | campaign readiness | `DeviceInfo.SoftwareVersion`, Download | identity exactness and one device before any cohort |
| Diagnostics | ping, traceroute, DNS, speed test as actions | `IP.Diagnostics.*`, TR-143 | an ActionProfile over the vendor tree when the diagnostic lives there |

Take nothing off the menu yourself. A feature the survey could not
find is unknown, with what it would take to settle it, never absent:
the survey reads a cache. Before a "this vendor cannot" line is
written anywhere, it clears the bar in `survey-datamodel`'s section on
absence.

## 3. Gaps

Run the `mapping-gaps` skill. Output: unmapped reserved canonicals
per feature with candidate paths and table skeletons. Coverage
reports the reserved vocabulary only; the operator-defined
namespaces the features above run on (`canonical.interface.*`,
`canonical.wifi.*`, `canonical.nat.*`, `canonical.mgmt.remote_access.*`)
show their gaps per feature, in the recipes below.

## 4. Write the vendor directory

In the config fork, `vendors/<name>/`, modelled on `vendors/arris/`:

- **The fleet row first.** `.herder/fleet.yaml` in the config repo
  lists every device family the bundle knows as the label set Herder
  derives for it (oui, manufacturer, productClass, dataModels,
  protocols). Add the new tuple from the survey before writing any
  document, so the golden in step 6 has a row to move.
- **MappingProfile** named `<vendor>-<family>`: selector on
  `productClass` values (the model; an OUI changes between purchase
  batches and a manufacturer string is free text, so neither alone
  names the hardware, and the config repo's lint refuses a `vendors/`
  selector without the model), priority 50 or higher (highest
  priority number wins), listing the baseline tables that fit plus the
  new vendor tables. **Binding is single-profile: the winning
  profile's table list is the device's complete mapping vocabulary.**
  A vendor profile that names only its own tables strips the device of
  every baseline binding, connection-request URL included; restate
  each baseline table the device still needs. On a TR-181 CWMP device
  the list to restate is `baseline-tr181-cwmp`'s, not `baseline-tr181`'s:
  the second has no `mgmt-tr181` and a USP-only reason for it. Where a
  recipe below replaces a baseline table with a vendor one, list the
  vendor table instead, never both.
- **MappingTables** from step 3 and from the recipes.
- **AuthPolicy** in `auth.yaml`, only when step 0 needed one.
- Then the recipe for every feature the survey found.

Multi-document files are the convention: one `<vendor>.yaml` holding
the profile and its tables reads better than five fragments. Scripts
are TypeScript against `types/sdk.d.ts`; check each one the way the
config repo README describes (per file, never a repo-wide tsconfig).
Every `devicePath` comes from the survey. No invented paths.

### Interfaces

The baseline `interfaces-tr181` table finds the WAN as the Ethernet
interface reporting `Upstream` true and the LAN ports as the ones
reporting false, so a standard tree needs no table. Check
`Device.Ethernet.Interface.{i}.Upstream` in the survey: when the
firmware reports it truthfully, the work is the page, not the
mapping. Name the model's sockets once, in the vendor DeviceProfile's
`ports` (see "The device page" below), with the `alias` each one
reports, because the alias survives a firmware that renumbers the
table and an index does not.

Only when `Upstream` is missing or wrong on this firmware, copy
`baseline/tr181/interfaces.yaml`, pin the WAN entries to the uplink
the survey found, name it `interfaces-<vendor>` with a comment naming
the firmware, and list it in the profile in place of
`interfaces-tr181`. TR-098 has the split in the object names and
rarely needs either.

### Monitoring

The baseline TelemetryProfiles for the data model already stream the
standard counters. A vendor TelemetryProfile carries only what the
baseline cannot: `X_*` leaves with a reader (mesh backhaul signal,
per-node state, vendor error counters), all `interval: 0` unless a
leaf only changes when polled. The exclusion list in
`vendors/arris/arris.yaml` is the rule set: nothing that is a SET,
no passphrases, no diagnostic triggers, nothing the baseline already
collects. Vendor priority beats the baseline on conflicting paths.

### WiFi clients, network map, WiFi scan

The `wifi-experience` skill owns these three. In short: a labels
rule only when signal lives under an `X_*` leaf or the band index
differs; a topology rule when the mesh lives under a vendor table;
and for the scan a vendor mapping table that mirrors
`baseline/tr181/wifi-scan.yaml`'s left-hand side, listed in the
profile in place of the standard table, with an ActionProfile whose
`collect` names the vendor subtree.

### Port forwards

The `port-forwards` module runs over `canonical.nat.port_forward`,
bound by `nat-tr181` or `nat-tr098`. A vendor table is needed only
when the mapping object is pinned somewhere the baseline does not
look (`vendors/arris/nat.yaml` pins `WANIPConnection.2`); when it
is, list the vendor table instead of the baseline one.

### Remote access

The `remote-access` module reads `canonical.mgmt.remote_access.*`.
The baseline binds `enable`, `port`, `protocol` and
`supported_protocols` from `UserInterface.RemoteAccess`. The rest is
vendor knowledge: `username` and `password` from the account the
remote UI actually authenticates (`Device.Users.User.{n}` on TR-181,
`UserInterface.User.{n}` on TR-098, or the vendor's own), and any
`acl`, `idle_timeout` and `status` leaves the survey turned up.
Model on `vendors/arris/remote-access.yaml`; it is an additional
table, listed beside the baseline one. Record what empty means for
the ACL; on the ARRIS it means allow any.

### Compliance

A `CpeBinding` (shape in `platform/compliance/compliance.yaml`)
scoped to `manufacturer` plus `productClass`, with the product's
feed identity as `cpe:2.3:o:<vendor>:<product>_firmware`, written
unescaped. The compliance role fetches a new product on the next
config reconcile and the sweep runs on every config change, so
findings appear within minutes, not at the daily refresh. Versions
compare segment by segment and a dot and an underscore both end a
segment, so a router that writes `3.0.0.4.388_23110` matches records
the feed writes as `3.0.0.4.388.23748`; any other decoration needs
`versionExtract`. A vendor notice that never became a CVE is an
`Advisory` in the same file, fenced by an exact `In` list when the
firmware strings are not semver.

### Firmware

The `firmware-readiness` skill: identity exact to the byte, a
selector proved before any image is scoped, one device before any
cohort.

### Diagnostics

`platform/actions/` already runs ping, traceroute, DNS, speed tests
and the rest through canonicals on both data models. A vendor
ActionProfile is needed only when the diagnostic lives under a
vendor tree or takes a vendor input (`vendors/arris/ping.yaml`),
and then only `collect`, `normalize` and the selector differ.

Herder offers a device only the actions its discovered model can run:
a profile whose objects the model lacks is passed over, and a
capability with nothing left is not listed. A diagnostic missing from
`GET /api/v1/devices/<id>/actions` on a surveyed device is the model
saying so; check the survey before writing a profile for it. A raw
path a vendor profile writes that is not text needs its type in
`types`, or a gateway that checks types refuses the whole step.

### The device page

`DeviceProfile` decides which sections the device page shows.
`baseline-tr181-ui` and `baseline-tr098-ui` already cover a standard
tree. A vendor profile `extends` the baseline and says only what
differs, unlike a MappingProfile, which replaces:

- `ports`: the sockets and radios the model has, each with the
  `alias` the CPE reports for it. The faceplate and the network map
  both name their nodes from this list.
- `dropSections`: what the hardware does not have. A section that can
  never fill on this model is removed, not left empty.
- `sections`: a section added, or one replaced by key.
- `showWhen` on a section: show it only on units that report what it
  shows (the baseline's Voice section appears only where a line is
  enabled).

`vendors/sagemcom/device-profile.yaml` in herder-public-configs is a
worked example: one gateway with one LAN socket and a voice line, and
extenders whose gateway-shaped WAN group would have been wrong rather
than empty.

## 5. Validate every buffer

Before any commit, per document, against the domain named by the
kind's registry entry (`domain` in
https://docs.herder.ispx.co/schemas/kinds.json). Look the domain up
for every kind; never infer it from the group name. The trap that
catches everyone: `EnrichmentRule` lives in the `telemetry_enrichment`
domain, not `telemetry`, and validating against the wrong domain
reports the kind as undeclared.

```bash
curl -s -X POST "$HERDER_API/api/v1/config/mapping/validate" \
  -H "Authorization: Bearer $HERDER_TOKEN" -H 'Content-Type: application/json' \
  -d '{"body": "<the YAML document>"}'
```

`{"ok": true, "errors": []}` or a 200 with the errors listed; a 4xx is
a transport problem, not a verdict. For a script, send the buffer with
its repo path as `name` and the file content as `body` against the
domain that owns it; the response carries the transpiler's type errors
with line and column in the message:

```bash
curl -s -X POST "$HERDER_API/api/v1/config/provisioning/validate" \
  -H "Authorization: Bearer $HERDER_TOKEN" -H 'Content-Type: application/json' \
  -d '{"name": "platform/provisioning/boot.ts", "body": "<the script source>"}'
```

Passing `name` matters: the validator overlays the buffer on the
stored bundle, so cross-file breakage (a YAML referencing the script,
another table colliding on a name) surfaces now instead of at sync.

One overlay limit to know: only the one buffer overlays. A document
referencing a script that is new in the same change reports the
script as missing until the source has synced both files; validate
the script buffer by itself (that works), and re-run the document's
validation after the sync. `GET /api/v1/config/sources` shows
per-domain sync status when in doubt.

## 6. Ship, verify the binding, then verify each feature

Before the commit, the whole-repository check, which is what the
config repo's CI runs on the PR. The buffer validation in step 5
proved each document on its own; this proves the directory did not
move anything for another vendor's hardware. Use the image tag the
config repo's `.github/workflows/check.yml` pins, so the check you run
is the one CI runs:

```bash
IMAGE=$(grep -oE 'ghcr.io/ispx-limited/herder-community:v[0-9.]+' .github/workflows/check.yml)
docker run --rm -v "$PWD:/bundle" "$IMAGE" \
  herder config resolve /bundle --fleet /bundle/.herder/fleet.yaml \
  --golden /bundle/.herder/resolution.golden.yaml --update
git diff --stat .herder/resolution.golden.yaml
```

Read the golden diff. The only rows that may change are the device
you added to the fleet in step 4. A row moving for any other device
is the new directory capturing that hardware, an equal-priority tie,
or a telemetry path taken from another profile: narrow the selector
or move the priority until the diff is only your rows. Then run what
CI runs, which is validate, lint and resolve over one load, and
commit the golden with the directory:

```bash
docker run --rm -v "$PWD:/bundle" "$IMAGE" \
  herder config check /bundle --fleet /bundle/.herder/fleet.yaml \
  --golden /bundle/.herder/resolution.golden.yaml
```

Commit, push, let the config source sync. The binding says which
profile won and why, and it is the first thing to check after the
sync:

```bash
curl -s "$HERDER_API/api/v1/devices/<device_id>/mapping-binding" \
  -H "Authorization: Bearer $HERDER_TOKEN"
```

If the baseline still binds, the usual causes are priority (highest
number wins) and a selector that does not match the device's labels.
Then re-read coverage: the mapped names report `bound`, and what is
still `unmapped` is the honest remaining list.

Then each feature, against the device, not against the files:

| Feature | Proof |
|---------|-------|
| Interfaces | `POST /api/v1/devices/<id>/canonical-resolve` with `{"patterns": ["canonical.interface.wan.*", "canonical.interface.lan.*"], "include_values": true}` resolves to the upstream port's paths and values |
| Monitoring | the vendor paths appear in `GET /api/v1/devices/<id>/parameters?search=X_` after a session |
| WiFi clients | `GET /api/v1/devices/<id>/labeled-telemetry?metric=wifi.client.rssi` has rows (allow an inform cycle) |
| Network map | `GET /api/v1/devices/<id>/topology` lists the nodes and edges the mesh table describes, and a phone joining and leaving moves on it as `wifi-experience` "Prove the map with a real client" describes |
| WiFi scan | `POST /api/v1/devices/<id>/actions/wifi_scan` is 202; `GET /api/v1/action-runs/<run_id>` walks to completed with a neighbour count |
| Port forwards | `GET /api/v1/devices/<id>/modules/port-forwards` resolves every field; a `POST .../collections/port_forward` with `{"fields": {...}}` lands as a new instance in the parameters |
| Remote access | `GET /api/v1/devices/<id>/modules/remote-access` resolves the fields the vendor table added |
| Voice | on a unit with a line, `GET /api/v1/devices/<id>/modules/voice` resolves status, number and SIP account, and the page shows the Voice section |
| Compliance | `GET /api/v1/devices/<id>/compliance` lists the findings for the reported firmware after the sweep |
| Firmware | the checks in `firmware-readiness` |
| Diagnostics | the action's run reaches completed with a result |
| Device page | `GET /api/v1/devices/<id>/ui-profile` names the expected sections |

That table proves the features you built. It does not prove the page,
because it starts from the list of what you built: a section rendering
that this hardware can never fill, and a capability the device reports
that no section shows, both pass it. Finish with `surface-audit`, which
starts from the page instead and runs across several units so a model's
answer is not one unit's.

## 7. The gate

Run the `parity-gate` skill: `tools/parity.py <serial> --run-actions`
with the config repository's waivers file. Work every FAIL to a wired
path or a waiver with evidence, ship, and run it again. Repeat until it
exits 0 on three units of the model. The steps above are how you get
there; the gate is what says you have.

Report to the operator: the gate's last line for each unit, what was
wired, each waiver with its evidence, and anything still unknown with
what would settle it. Do not report a model as onboarded while the
gate fails.

## Protocol note

Check `protocols` on the device row in step 0. The flow above is
protocol-agnostic; where CWMP and USP genuinely diverge (discovery,
task delivery, telemetry shape, firmware), the divergence is noted in
the skill that owns that stage.
