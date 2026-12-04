# EDDN Journal Schema

## Introduction
Here we document how to take data from miscellaneous ED Journal
events and properly structure it for sending to EDDN.

This is the historical "all Journal events" schema that will be deprecated 
in the future.  Please check for a schema specific to the journal event 
under consideration to see if data should be sent on that event specific 
schema instead.

Please consult [EDDN Schemas README](./README-EDDN-schemas.md) for general
documentation for a schema such as this.

## Senders
The primary data source for this schema is the ED Journal events:

  - `Docked`
  - `FSDJump`
  - `Scan`
  - `Location`
  - `SAASignalsFound`
  - `CarrierJump`
  - `CodexEntry` - But see the separate
    [codexentry schema](./codexentry-README.md) documentation.

### Key Renames
Many of the key names have a different case defined in this schema, make
sure you are renaming them as appropriate.

### Elisions
#### Remove _Localised key/values
All keys whose name ends with `_Localised`, i.e. the `Name_Localised`
key/values in Items.

#### Personal data in `Docked` events
The following keys+values should be removed from `Docked` event data:

  - `Wanted`
  - `ActiveFine`
  - `CockpitBreach`

#### Personal data in `FSDJump` events
The following keys+values should be removed from `FSDJump` event data:

- `Wanted`
- `BoostUsed`
- `FuelLevel`
- `FuelUsed`
- `JumpDist`
- `HappiestSystem` from within the list of `Factions`.
- `HomeSystem` from within the list of `Factions`.
- `MyReputation` from within the list of `Factions`.
- `SquadronFaction` from within the list of `Factions`.

####  Personal data in `Location` events
The following keys+values should be removed from `Location` event data:

- `Wanted`
- `Latitude`
- `Longitude`
- `HappiestSystem` from within the list of `Factions`.
- `HomeSystem` from within the list of `Factions`.
- `MyReputation` from within the list of `Factions`.
- `SquadronFaction` from within the list of `Factions`.

### Augmentations
Only add the augmentations documented below.  Even though
`journal-v1.0.json` sets `"additionalProperties": true` to allow new fields
written by the game client, Senders **MUST NOT** inject arbitrary undocumented
keys into `journal/1` messages.

#### gameversion and gamebuild
You **MUST** always set these as per [the relevant section](../docs/Developers.md#gameversions-and-gamebuild)
of the Developers' documentation.

#### horizons flag
You **MUST** add this key/value pair when known from the `LoadGame` event.  If
a `LoadGame` event has not been read for the current session, omit the key (or
defer sending) rather than defaulting it to `false`.

Note caveats in
[docs/Developers.md](../docs/Developers.md#horizons-and-odyssey-flags).

#### odyssey flag
You **MUST** add this key/value pair when present in the `LoadGame` event.  If
absent (such as on Legacy 3.8 clients) or not yet known for the current
session, omit the key rather than sending `false`.

Note caveats in
[docs/Developers.md](../docs/Developers.md#horizons-and-odyssey-flags).

#### StarSystem
If not already present, you MUST add a `StarSystem` string containing the
name of the system from the last `FSDJump`, `CarrierJump`, or `Location` event.

**You MUST apply a location cross-check, as per
[Other data augmentations](../docs/Developers.md#other-data-augmentations).**

This should only apply to `SAASignalsFound` events.

#### StarPos
If not already present, you  MUST add a `StarPos` array containing the
system co-ordinates from the last `FSDJump`, `CarrierJump`, or `Location`
event.

**You MUST apply a location cross-check, as per
[Other data augmentations](../docs/Developers.md#other-data-augmentations).**

This should only apply to `Docked`, `Scan` and `SAASignalsFound` events.

#### Body and BodyType (optional, `Docked` at planetary stations only)
When handling a `Docked` event that does not already contain `Body` and
`BodyType`, Senders **MAY** optionally add `Body` and `BodyType` (with
`BodyType` set to `"Planet"`) **only** when the player is docked at a
planetary surface station or settlement and the tracked body is that planet.

- Do **NOT** add `Body` or `BodyType` to `Docked` for non-planetary stations
  (such as orbital stations or Fleet Carriers) or when the tracked `BodyType`
  is not `"Planet"` (for example, `"Station"`).
- Clear tracked planetary body state on `LeaveBody`, `StartJump`, `FSDJump`,
  and `CarrierJump` so a previous planet is never attached to a later dock.
- This augmentation is optional: Senders may omit it, and Listeners should
  handle `Docked` messages both with and without planetary `Body`/`BodyType`.
