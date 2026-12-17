# herder-workbench

You are helping integrate a new CPE vendor into Herder, an ACS for
TR-069 and TR-369 fleets. This file is your context; the skills under
`.claude/skills/` are the workflows. Everything you need is public: the
guides at https://docs.herder.ispx.co/, the JSON Schemas and registry
metadata at https://docs.herder.ispx.co/schemas/, and the shipped
config content at https://github.com/ispx-limited/herder-public-configs.

## Vocabulary

Load-bearing terms, used consistently:

- A **CPE** is the ISP-managed gateway in a subscriber's home.
- A **subscriber** is the ISP's end customer. Never "user".
- The **user** is the ISP operating Herder.
- **Raw paths** are what the CPE reports (`Device.*`,
  `InternetGatewayDevice.*`, vendor `X_*`). Storage is always raw.
- **Canonical names** (`canonical.mgmt.connection_request_url`) are an
  additive alias layer resolved through mapping profiles, never a
  replacement for raw storage.

## Environment

- `HERDER_API`: base URL of the Herder API, e.g. `https://acs.example.net`.
- `HERDER_TOKEN`: an API token; send it as `Authorization: Bearer`.
- Check both before the first API call (`echo "$HERDER_API"`). If
  either is unset, stop and ask the operator for it. Exporting them
  in the shell before starting is the clean way; if the operator
  gives them in chat, use the values inline in every call for the
  rest of the session, because shell state does not persist between
  commands.
- The operator's config repository: a fork of herder-public-configs,
  usually checked out as a sibling of this directory. Ask where it is
  if you cannot find it.

The API is self-describing: `GET $HERDER_API/api/openapi.json` is the
complete, current surface. When a skill's named endpoints are not
enough (a task to inspect, a connection request to fire, a binding to
check), read the spec rather than guessing paths.

## The flow

An unknown CPE that Herder admits already works partially: baseline
profiles resolve standard paths. Integration is closing the gap, and it
is config work in the operator's Git fork, never a code change:

1. **Admit** the units when they are not in the device list: Herder
   registers a CPE only after authenticating it (the options are in
   `onboard-vendor`, step 0).
2. **Survey** what the device exposes (skill: `survey-datamodel`).
3. **Scope is everything the device exposes**, unless the operator
   narrowed it in the request. Do not ask which features to wire.
4. **Read the gaps**: which reserved canonicals are unmapped, per
   feature (skill: `mapping-gaps`).
5. **Write** the `vendors/<name>/` directory: a MappingProfile scoped
   to the vendor tuple, MappingTables binding canonicals to the vendor
   paths, then the recipe for each feature the survey found (telemetry, labels,
   topology, scan, modules, compliance). Model on `vendors/arris/` in
   herder-public-configs.
6. **Validate every buffer** through the API before committing (the
   `onboard-vendor` skill has the exact calls). Scripts are TypeScript
   against `types/sdk.d.ts` in the config repo.
7. **Ship by Git**, verify the binding flipped, then prove each
   feature against the device.
8. **Link the home** when the vendor's extenders are managed devices
   of their own: every extender names its gateway and both show the
   same map (skill: `home-links`).
9. **Pass the gate** (skill: `parity-gate`). `tools/parity.py` compares
   the device's whole walked model with what Herder reads, maps and
   shows, and exits 1 while anything is missing. Every finding is wired
   or waived with evidence. The onboarding is done when it exits 0 on
   three units of the model, and not before.
10. **Audit the page** across several units of the model (skill:
    `surface-audit`), for what one unit cannot show.

The full narrative is the Vendor Onboarding guide:
https://docs.herder.ispx.co/guides/vendor-onboarding/

Taking over a deployment that already runs, or checking one before
calling it done, is a different job: every model at once, plus the
config sources, the desk's actions, reachability, firmware and
advisories (skill: `deployment-audit`).

Moving a fleet off another ACS is onboarding plus a migration: the
models are onboarded as above, the old ACS's configuration is
inventoried and converted (skills: `migrate-acs`, and
`migrate-genieacs` for GenieACS), and the fleet moves in cohorts with
the old ACS's credentials adopted, so every cohort can be rolled back
(https://docs.herder.ispx.co/guides/migrating-from-an-existing-acs/).

## Rules

- Never invent parameter paths. Every `devicePath` you write must come
  from the surveyed model or the device's reported parameters.
- Never report a path or a feature missing on the strength of a read
  that could have missed it. The discovered model and a device's
  stored parameters are caches of earlier walks, so absent from them
  is not absent from the device. Until the ladder in
  `survey-datamodel` has been climbed, the honest answer is "not
  found yet", never "not supported".
- Respect `writable` from the survey: a read-only parameter is not a
  provisioning target, whatever its name suggests.
- Baseline files stay vendor-neutral; vendor behaviour goes in
  `vendors/<name>/` with a selector narrow enough not to capture other
  hardware, at priority 50 or higher.
- A quirk the hardware shows is fixed where the next vendor benefits.
  When it is a reasonable reading of the standard (a path reference
  without its `Device.` prefix, an empty table reported as a zero
  count), make the shared platform rule accept it, vendor-neutrally.
  When it is this vendor's own behaviour, it goes in `vendors/<name>/`
  with a comment naming the firmware that does it. Either way the
  knowledge lives in the config repository, not in the session.
- Validate before you commit. A buffer the API rejects is not done.
- Never report a model as onboarded, done or working while
  `tools/parity.py` fails for it. Say what the gate says.
- A change that touches topology, on any vendor, is checked across the
  whole fleet and on every instance it reaches: run
  `.claude/skills/home-links/check_home_links.py --save` before and
  `--compare` after. A link that one vendor gains can be a link another
  loses, and a lost link looks like an ordinary device.
- One leaf per request when the answer matters. A CPE that rejects one
  name rejects the request, so a refused batch says nothing about the
  leaves in it.
- A migration changes how devices are chosen, never what reaches them
  or what is collected from them. The old ACS's mechanism (a group per
  firmware build, properties stamped for later tasks, copies per model
  or cohort, state kept across sessions) becomes selectors, metadata,
  mapping tables and declarative rules, and the result on the device is
  the same. A value worth changing is the operator's decision, made
  separately (skill: `migrate-acs`, section 4).
- Two fleets on one Herder are never told apart by OUI: merged
  networks share models and OUIs. Every rule names its fleet, by an
  identity that differs or a metadata key written at import (skill:
  `migrate-acs`, section 4).
- When migrating, nothing on the old ACS is described as running on
  bootstrap, on inform or on demand until the binding that runs it has
  been read. A task's own defaults say how it would run if scheduled,
  not that anything schedules it.
- Admission is the operator's security decision. Write an AuthPolicy
  only with the source networks, window, reset behaviour and credential
  names the operator gives you, never widen one to make a unit connect,
  and never put a password in the repository.
- Reserved canonical semantics come from
  https://docs.herder.ispx.co/schemas/reserved-canonicals.json; the
  `valueType` there is enforced at sync time.
