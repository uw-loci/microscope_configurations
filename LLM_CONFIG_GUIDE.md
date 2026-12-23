# LLM-authorable microscope config guide

This guide is written for an LLM (and any human) that needs to take a working Micro-Manager system and produce a QPSC configuration for it without reading the Java/Python source. The goal is that if you can run `Configurator.exe` and click through your hardware once, you should be able to hand this guide plus the resulting Micro-Manager config file to an LLM and get back a working QPSC YAML.

QPSC reads three YAML files per scope:

1. **`config_<SCOPE>.yml`** — the primary config. Microscope identity, hardware (objectives + detectors), modalities, acquisition profiles.
2. **`autofocus_<SCOPE>.yml`** — per-objective autofocus hardware parameters (step count, search range, sweep drift check settings) plus a v2 strategy library and per-modality bindings.
3. **`imageprocessing_<SCOPE>.yml`** — optional. Imaging profiles (exposure, gain, white balance) and background correction settings. Can be omitted until you need it.

Shared resources live in `resources_LOCI.yml`. Objective and detector definitions are pulled from there by ID so the same hardware entry can be referenced from multiple scopes.

---

## 1. config_\<SCOPE\>.yml skeleton

```yaml
microscope:
  name: SCOPE_NAME            # e.g. OWS3, CAMM, PPM
  type: Multimodal            # free-text category
  detector_in_use: null       # set at runtime
  objective_in_use: null      # set at runtime
  modality: null              # set at runtime

# Shared hardware, looked up by ID from resources_LOCI.yml.
slide_size_um: { X: 75000, Y: 25000 }    # physical slide dimensions

stage_limits:                            # MUST be MicroManager coordinates,
  xlimit: { low: -37500, high: 37500 }   #   not the scope's own stage readout.
  ylimit: { low: -12500, high: 12500 }   # low/high are numeric min/max labels;
  zlimit: { low: -5000, high: 5000 }     #   QPSC tolerates either ordering.

available_objectives:
  - 0.5NA_AIR_10x           # IDs resolved via resources_LOCI.yml
  - 1.4NA_OIL_60x

available_detectors:
  - HAMAMATSU_DCAM_01       # IDs resolved via resources_LOCI.yml
```

### Modalities block

Each **modality** is a class of imaging ("brightfield", "widefield fluorescence", "polarized light", "laser scanning"). Add one entry per modality you care about. Every modality has a `type`, an `illumination` block, and optionally a `channels:` library for multi-channel work.

```yaml
modalities:
  Brightfield:
    type: brightfield
    illumination:
      device: DiaLamp           # MM device label
      type: device_property     # or "config_group"
      state_property: State     # what property toggles on/off
      intensity_property: Intensity  # what property sets brightness
      max_intensity: 2100.0
      label: Transmitted lamp

  Fluorescence:
    type: widefield
    illumination:
      device: LappMainBranch1
      type: device_property
      state_property: State
      intensity_property: State
      max_intensity: 1.0
      label: Epi LED

    # Vendor-agnostic multi-channel library. Any MM-controlled illuminator
    # can be described as a list of ConfigGroup presets + direct device
    # property writes. Nothing in QPSC's base layer needs to know what
    # "DLED" or "CoolLED" or "Lumencor" is -- everything goes through MMCore.
    channels:
      - id: DAPI                                  # short, filesystem-safe
        display_name: DAPI (385 nm)               # user-facing
        exposure_ms: 100
        # intensity_property points at the ONE device property that is
        # the "brightness knob" for this channel. The acquisition dialog
        # exposes this as a spinner the user can tweak per-channel.
        intensity_property: { device: DLED, property: Intensity-385nm }
        # ConfigGroup presets applied in order before the snap. Use this
        # for turrets, shutters, light path selectors.
        mm_setup_presets:
          - { group: Filter Turret, preset: Single photon LED-DA FI TR Cy5-B }
        # Raw property writes applied in order before the snap. Use this
        # for vendors that expose wavelength as a property rather than a
        # preset-selectable state.
        device_properties:
          - { device: DLED, property: Intensity-385nm, value: 25 }
          - { device: DLED, property: Intensity-475nm, value: 0 }
          - { device: DLED, property: Intensity-550nm, value: 0 }
          - { device: DLED, property: Intensity-621nm, value: 0 }
        # Optional dumb-sleep fallback for hardware whose isBusy() reports
        # done too early (some serial LED controllers). Only add if you
        # actually see race conditions between property write and snap.
        settle_ms: 50
      - id: FITC
        display_name: FITC (475 nm)
        exposure_ms: 80
        intensity_property: { device: DLED, property: Intensity-475nm }
        mm_setup_presets:
          - { group: Filter Turret, preset: Single photon LED-DA FI TR Cy5-B }
        device_properties:
          - { device: DLED, property: Intensity-385nm, value: 0 }
          - { device: DLED, property: Intensity-475nm, value: 30 }
          - { device: DLED, property: Intensity-550nm, value: 0 }
          - { device: DLED, property: Intensity-621nm, value: 0 }
      # ... TRITC, Cy5 analogous

  BF_IF:
    # Combined brightfield + immunofluorescence on a single-camera scope.
    # The brightfield channel uses the same camera as the IF channels.
    # type: bf_if (NOT widefield) gives the UI a distinct entry and lets
    # future BF-specific defaults (background correction, image type)
    # attach without touching the pure-IF code path.
    type: bf_if
    illumination:
      device: LappMainBranch1
      type: device_property
      state_property: State
      intensity_property: State
      max_intensity: 1.0
      label: Epi LED
    channels:
      - id: BF
        display_name: Brightfield
        exposure_ms: 10
        # The BF channel's brightness knob points at the transmitted lamp
        # instead of a DLED wavelength. The acquisition dialog spinner
        # exposes whichever property is named here.
        intensity_property: { device: DiaLamp, property: Intensity }
        # The "BF Camera" Light Path preset routes the image to the BF
        # port AND toggles DiaLamp State=1 on this example scope. The
        # Epi Shutter preset defensively closes the epi path so no LED
        # light leaks into the BF exposure.
        mm_setup_presets:
          - { group: Light Path, preset: 2-R100 (BF Camera) }
          - { group: Epi Shutter, preset: Closed }
        device_properties:
          - { device: DiaLamp, property: Intensity, value: 500 }
          # Defensive: zero every epi LED during BF integration so a
          # stuck LED state can't contaminate the brightfield image.
          - { device: DLED, property: Intensity-385nm, value: 0 }
          - { device: DLED, property: Intensity-475nm, value: 0 }
          - { device: DLED, property: Intensity-550nm, value: 0 }
          - { device: DLED, property: Intensity-621nm, value: 0 }
      - id: FITC
        display_name: FITC (475 nm)
        exposure_ms: 80
        intensity_property: { device: DLED, property: Intensity-475nm }
        mm_setup_presets:
          - { group: Light Path, preset: 2-R100 (Epi Camera) }
          - { group: Epi Shutter, preset: Open }
          - { group: Filter Turret, preset: Single photon LED-DA FI TR Cy5-B }
        device_properties:
          # Transmitted lamp fully off during epi acquisition
          - { device: DiaLamp, property: State, value: 0 }
          - { device: DLED, property: Intensity-475nm, value: 30 }

  # Polarized-light microscopy (PPM). Uses a rotation stage instead of
  # a channel library. Angles are defined as rotation_angles; exposures
  # come from imageprocessing_*.yml after WB calibration.
  ppm:
    type: polarized
    # Set to "NA" to disable polarization optics and use brightfield only.
    # Read by: microscope_control/hardware/pycromanager.py (_find_rotation_stage_config)
    optics: 1
    # PIZ rotation stage calibration offset. Written by Polarizer Calibration.
    # Read by: microscope_control/hardware/pycromanager.py (_create_rotation_stage)
    pizstage_offset: 50280.0
    rotation_stage:
      device: LOCI_STAGE_PI_001
      type: polarizer
    rotation_angles:
      - { name: negative,  tick: -7 }
      - { name: crossed,   tick: 0 }
      - { name: positive,  tick: 7 }
      - { name: uncrossed, tick: 90 }
```

### Acquisition profiles

Profiles pin a modality to a specific objective + detector and declare the final runtime values. The profile name is the **enhanced modality key**: `<ModalityName>_<Objective>`.

```yaml
acquisition_profiles:
  Brightfield_10x:
    modality: Brightfield
    detector: HAMAMATSU_DCAM_01
    objective: 0.5NA_AIR_10x
    mm_setup_presets:
      - { group: Light Path, preset: 3-R100 (BF Camera) }
      - { group: Dia Shutter, preset: Open }
    exposure_ms: 5
    illumination_intensity: 500

  Fluorescence_10x:
    modality: Fluorescence
    detector: HAMAMATSU_DCAM_01
    objective: 0.5NA_AIR_10x
    # Profile-level presets run ONCE before the channel loop. Use for
    # shutters / light paths / channel selectors that DON'T change
    # between channels.
    mm_setup_presets:
      - { group: Light Path, preset: 2-R100 (Epi Camera) }
      - { group: Epi Shutter, preset: Open }
      - { group: 'Epi Channel: Laser/LED (LAPP)', preset: Epi LED (DLEDI) }
    illumination_intensity: 1.0
    # Optional: which channels this profile offers, and per-channel
    # exposure overrides. Omit to use all channels from the modality's
    # library at their default exposure.
    channels: [DAPI, FITC, TRITC, Cy5]
    channel_overrides:
      Cy5:
        exposure_ms: 200     # 10x needs longer Cy5 exposure

  BF_IF_10x:
    modality: BF_IF
    detector: HAMAMATSU_DCAM_01
    objective: 0.5NA_AIR_10x
    mm_setup_presets:
      - { group: Epi Shutter, preset: Open }
    channels: [BF, FITC, TRITC, Cy5]
    channel_overrides:
      BF:
        # Lower intensity for the 10x BF step (calibrated per-objective).
        # This merges into the BF channel's device_properties list,
        # overriding the DiaLamp Intensity value from the library default.
        device_properties:
          - { device: DiaLamp, property: Intensity, value: 70 }
```

### Profile-key resolution and same-magnification objectives

At runtime QPSC (`MicroscopeConfigManager.resolveProfileKey`) and the server
(`microscope_control.config.resolve_profile_key`) pick a profile for a modality,
an objective and the camera Micro-Manager has active, by one rule:

1. Only the active camera's profiles (`detector` equal to it) and profiles with no
   `detector` are candidates.
2. Among them, the first profile in file order whose `modality` field matches
   (ignoring case) and whose `objective` field equals the objective id exactly.
3. Otherwise the key is matched by name: a key equal to the modality, else
   `<Modality>_<suffix>` where `<suffix>` is a **case-insensitive substring of the
   objective id, longest match wins** (the first in file order on a tie).

So a profile that carries `modality` and `objective` fields can have any key, and a
two-camera config keeps one profile set per camera (for example, the second camera's
keys suffixed `_oryx`). Profiles without those fields rely on the key. That is why
OWS3 uses short magnification-only keys (`Brightfield_60x`, `Fluorescence_40x`): `60x`
is a substring of `1.4NA_OIL_60x`, so the lens resolves to that profile.

The catch: when **two objectives share a magnification** (OWS3 has both
`1.4NA_OIL_60x` and `1.2NA_WATER_60x`), a bare `_60x` key is ambiguous and the
longest-substring rule can only pick one of them. Disambiguate by giving the
second objective a key with a longer suffix that is a substring of ONLY that
objective's id. OWS3 does this with `Brightfield_water_60x` /
`Fluorescence_water_60x`: `water_60x` is a substring of `1.2NA_WATER_60x` (length
9, beats `60x`) but not of `1.4NA_OIL_60x`, so the water lens routes to the new
profiles and the oil 60x keeps mapping to `Brightfield_60x` / `Fluorescence_60x`.
Pick the suffix from the objective id's own text (here `WATER_60x`), not an
arbitrary label -- it has to literally appear in the id to match.


### Per-camera values: `per_detector`

A microscope with two cameras keeps ONE config. Any value that depends on the camera
goes in a `per_detector` mapping beside the shared value, keyed by detector ID (every
key must be in `hardware.detectors`; the config checks refuse others). The example is the
LC-PolScope config as it was with two cameras; since December 2026 that config lists the
Hamamatsu only, and `tests/fixtures/config_TwoCamera.yml` keeps the two-camera form:

```yaml
modalities:
  lcpolscope:
    channels:
    - id: State0
      exposure_ms: 141.5                 # shared default
      device_properties:
      - device: MeadowlarkLC
        property: Wavelength             # shared: stays in the base only
        value: 549.0
      - device: MeadowlarkLC
        property: Retardance LC-A [in waves]
        value: 0.256
      per_detector:
        LCPS_DETECTOR_HAMAMATSU_FLASH_001:
          exposure_ms: 141.5
          device_properties:             # merged by (device, property)
          - device: MeadowlarkLC
            property: Retardance LC-A [in waves]
            value: 0.256
        LCPS_DETECTOR_FLIR_ORYX_001:
          exposure_ms: 30
          device_properties:
          - device: MeadowlarkLC
            property: Retardance LC-A [in waves]
            value: 0.2504
hardware:
  objectives:
  - id: LCPS_OBJECTIVE_20X_POL_001
    mm_preset: {group: Objective, preset: 20x, motorized: false}
    per_detector:
      LCPS_DETECTOR_HAMAMATSU_FLASH_001:
        mm_preset:
          group: Objective
      LCPS_DETECTOR_FLIR_ORYX_001:
        mm_preset:
          group: Objective Lens          # merged: preset and motorized stay
```

Rules for writing them: **block style only** (one key per line, `device_properties` as a
block list), because QPSC's ConfigYamlEditor edits these blocks as text; and **every
camera's block holds every camera-specific field** (here exposure_ms and the retardances),
because the calibration writers update a field in the active camera's block only when the
block already has it. Shared values (Wavelength, state_order) stay in the base. Every
profile of a two-camera config carries explicit `modality`, `objective` and `detector`
fields: the second camera's suffixed keys resolve only through those fields.

When that camera is active its entry is merged into the mapping that holds it: a
scalar is replaced, a mapping is merged key by key, and a `device_properties` list is
merged by `(device, property)` (a matching entry replaced in place, a new one
appended). A camera with no entry uses the shared values. `per_detector` works at any
depth, including inside each item of a list such as `channels` or `objectives`.
Values already keyed by detector need no `per_detector`: `pixel_size_xy_um`,
`imaging_profiles` in `imageprocessing_<scope>.yml`, and a profile's `detector` field.

### `stage.polarity` (required)

Which stage axes move opposite to the visual convention for a positive command:
`NORMAL`, `INVERT_X`, `INVERT_Y` or `INVERT_XY`. QPSC reads it for tile order,
the alignment's directions, the Live Viewer arrows and double-click, and the Stage
Map. It is a fact about this stage, so it lives here; until 2026-10-27 it was a
QuPath preference, and a QuPath that switched microscopes carried one rig's value
to the next. Missing means `NORMAL` with a warning in the QuPath log.

```yaml
stage:
  polarity: INVERT_XY   # OWS3; PPM NORMAL; LC-PolScope INVERT_Y
```

Measure it at the scope; Live Viewer > Calibrate Directions > Manual override
writes it here.

### Backward compat

If a Fluorescence profile has **no `channels:` list** AND the modality has **no channel library**, the system falls back to the original single-snap path. This is how brightfield-only and laser-scanning modalities stay unchanged.

### Retracted safe Z (`stage.safe_z_um`)

The Z autofocus retracts to before approaching the sample. **Safety-critical**:
it must be clear of the SHORTEST working distance among objectives that can be
mounted for the insert and modality in question.

Declaring it also declares the approach **direction** -- the scan runs from here
toward wherever focus lies -- so nothing downstream has to infer upright vs
inverted or stage polarity. Those are easy to get backwards, and getting them
backwards is a collision, which is why this is measured at the scope rather than
derived.

There is no default. An unset value disables approach-from-safe-Z rather than
guessing, because a guessed retraction could be on the wrong side of the sample.

```yaml
stage:
  focus:
    # Sign of Z that INCREASES objective-sample separation.
    retract_sign: positive     # or: negative
```

**Declare `stage.focus.retract_sign`, and let everything derive from it.** The
quantity that matters is the objective-sample GAP -- is this position clear,
which way do I approach, is focus drifting toward the retraction point. The
mechanism is irrelevant and deliberately unmodelled: PPM drives the stage, the
Nikon Eclipse on LC-PolScope drives the objective, and in an infinity-corrected
system those are optically equivalent. One declared sign covers both.

Do NOT derive it from `light_path.scope_type` crossed with which element moves.
That is a two-factor sign composition, and this project's sign defects have
almost all been that shape (flip XOR invert; stage polarity XOR camera
orientation). One measured fact beats two composed ones when the failure mode is
a collision.

With it declared, QPSC can PROVE a wrong-side safe Z before anything moves: given
any position where the sample is in focus, `sign(safe_z - focus_z)` must equal
`retract_sign`. Without it, the only guard is a human reading a confirmation
dialog.

**Measure the direction; do not infer it.** Which sign retracts differs per rig
and is not recorded anywhere else in the config. On PPM (measured 2026-08-26)
INCREASING Z moves the stage DOWN, away from the objective, so with samples near
-250 um the retracted position is ~0 um. A first attempt at -500 -- reasoned from
"focus is near -400, so retract further" -- was on the WRONG SIDE, toward the
objective, and `stage.limits.z_um` did not catch it because a wrong-side value is
usually still well inside the envelope. The limits are a backstop, not the check.
The value must also lie inside `stage.limits.z_um`, or every scan window that
tried to reach it would be refused.

```yaml
stage:
  safe_z_um: -500                    # scope-level fallback
  inserts:
    configurations:
      quad_v:
        safe_z_um: -520              # per insert
        safe_z_um_by_modality:
          ppm: -520                  # per insert AND modality
          bf: -495
        z_limit_um: -300             # the OTHER side: closest to the sample, per insert
```

Resolution is most-specific-first: insert+modality, then the modality FAMILY
(`ppm_20x` falls back to a `ppm` key, so magnifications need not be enumerated),
then the insert's own value, then the scope-level one.

**Why three levels.** Sample-plane height differs per insert -- a 35 mm dish, a
96-well plate and a slide are not interchangeable -- and per modality;
fluorescence and brightfield sit at consistent offsets on OWS3.

**`z_limit_um` is the sample-side bound, per insert only.** `stage.limits.z_um` is the
hardware's travel envelope -- on PPM about seven times wider than any focus range -- so
it stops nothing short of the end stop. The insert's `z_limit_um` is the closest the
stage may come to the sample with that insert mounted, measured on the rig (Stage Map >
Calibrate) with the thickest sample it carries in focus and the objective slightly closer
than any focus will need. QPSC refuses Z moves past it and sends it with every streaming
autofocus request (`--z-limit`), where the server narrows its stage limits for that scan
on the side `retract_sign` says is toward the sample. No scope-wide fallback, no default:
an insert without one has no sample-side limit. Added after a 2026-10-26 approach scan
on PPM ran 450 um past the focus plane with nothing but the -720 end stop ahead of it.

**These numbers drift.** Slide thickness varies, inserts get re-seated,
coverslips change batch. QPSC therefore checks every run's achieved focus
positions against the declared value and warns at the end of the run if focus
came within 50 um of it, or fell on both sides of it (which means the retraction
point sits inside the range of sample planes and is no longer a retraction).
Re-measure when that warning appears.

### Motorized objective change (`obj_slider`, `turret_label`, `immersion`)

QPSC's **Change Objective...** dialog (and the server's `OBJSWAP` command) changes
the objective on a motorized turret in a fixed order: retract Z, turn the turret,
then return Z to focus or stay retracted. Every value it uses is measured on the
rig; there are no defaults. A missing or invalid `obj_slider`, `turret_label` or
`immersion` refuses the change: the message names the key and nothing moves. A
missing safe retract Z does not refuse it (see `objective_change_z_um` below).
A Micro-Manager preset (`mm_preset`) whose settings turn the `obj_slider` device
follows the same rules when it is chosen in QPSC.

```yaml
obj_slider: [Nosepiece, Label]          # Micro-Manager device and property that turn the turret
stage:
  z_stage: ZDrive
  focus:
    retract_sign: negative              # see "Retracted safe Z" above
    objective_change_z_um: <measured>   # Z to retract to before the turret turns
    objective_change_z_tolerance_um: <measured>  # optional: largest readback difference at that Z
  limits:
    z_um: {low: 0, high: 2800}
hardware:
  objectives:
    - id: 0.75NA_AIR_20x
      turret_label: '<label>'           # the obj_slider property value holding this objective
      immersion: air                    # air, water or oil
      focus_offset_um: <measured>       # optional
```

- **`turret_label`**: measure with nothing on the stage. Turn the turret to each
  position from Micro-Manager and read which objective comes into the light path.
  Two objectives cannot share a label. The config check compares the labels with
  the allowed values in the scope's `mm_device_properties_<scope>_*.txt` dump.
- **`objective_change_z_um`**: a Z where every objective clears a slide while
  the turret turns. It must lie inside `stage.limits.z_um`. The change moves Z
  there only in the `retract_sign` direction: when Z is already further
  retracted, it does not move. Z is read back afterwards, and the turret turns
  only when it reads at or beyond the retract Z on the retract side, or short
  of it by no more than `objective_change_z_tolerance_um` (below). Without it (or outside the
  limits, or with no `z_stage` or `retract_sign`) nothing moves until the user
  has moved the focus by hand, away from the sample, so every objective clears
  the slide, and confirmed in QPSC ("Clear - Turn the Turret"); the dialog says
  which way that is in Z from `retract_sign` ("On this microscope, a lower Z
  moves the objective away from the sample"), or that it is not configured. The
  turret then turns, Z is not moved and no focus offsets are applied. A script
  or workflow is refused.
- **`objective_change_z_tolerance_um`** (optional, no default): how far short
  of the retract Z the drive may read back and still count as retracted. A real
  drive settles a little either side of its target. Measure it from the drive's
  own readback at the rig: move to the retract Z several times (from above and
  from below) and note the largest difference between the target and the reading.
  It has to be small against the clearance left at the retract Z. Without it Z is
  compared exactly, and a stop names this key; an invalid or negative value is
  reported and Z is compared exactly.
- **`immersion`**: an immersion change (air, water and oil, in any direction),
  or a turret position that holds no configured objective, stops after the
  retract. QPSC asks the user to add or clean the medium and continues only when
  the user confirms. A script or workflow cannot change immersion: it is refused
  before anything moves.
- **`focus_offset_um`** (optional): with one slide in focus, the Z in focus with
  this objective minus the Z in focus with a reference objective (whose offset
  is 0). After the turret turns, Z goes to (Z before the change) + (new offset -
  old offset). This assumes the sample was in focus before the change. When
  either objective has no offset, or that Z is outside the limits, Z stays
  retracted and the user refocuses.
- After a completed change the server's `objective_in_use` and QPSC's selected
  objective name the new objective, and QPSC lists what is configured for it
  (pixel size, autofocus, exposures) and what is not. The server applies the
  acquisition profile of the active modality for the new objective (lamp,
  `mm_setup_presets`, camera) but never its `mode_positions` and never a preset
  whose Micro-Manager settings would turn the `obj_slider` device; with no
  matching profile nothing is applied and the lamp stays as it was. The camera pixel size comes from Micro-Manager, so the
  Micro-Manager pixel-size presets must follow the turret.

`objective_swap_sequences` (the old per-group step lists) is no longer read.

### Saturation checks (`saturation`)

```yaml
saturation:
  near_full_scale_fraction: 0.98    # tile, background and calibration warnings; streaming AF pre-flight
  autofocus_channel_fraction: 0.96  # a channel whose mean is above this is not used for autofocus scoring
```

Top-level block. Both values are fractions of the camera's real full scale, which the server
works out from the camera's bit depth (4095 for a 12-bit camera, even in 16-bit pixels; 255 for
8-bit images); it is never taken from the image type or guessed from pixel values. The values
above are not measurements: they are the limits the code applied to 8-bit images until
December 2026. A scope without the block, or without one of the two keys, still acquires; the
checks that need the missing value are skipped and the server log says which.

### Streaming-autofocus speed (`stage.streaming_af`, schema v3)

Streaming AF drives the focus stage at a slow velocity while streaming
camera frames, then parabolic-fits the focus peak. The slow value is
hardware-specific and lives in `stage.streaming_af`. **Do not hand-edit
this block** unless you really know your stage -- run the **Re-probe
Stage AF** workflow from the QPSC menu (or the wizard's probe step on
fresh installs) and let the server discover the right values.

```yaml
stage:
  z_stage: ZDrive
  limits: { ... }
  streaming_af:                       # required in v3
    enabled: true                     # false routes streaming AF through Brent
    speed_property: MaxSpeed          # null if no writable speed property
    slow_speed_value: '1'             # raw stage value; unit varies by hardware
    slow_speed_um_per_s: 11.5         # actual velocity in micrometers/second
    normal_speed_value: '100'         # value to restore after the slow sweep
```

**Choosing values per stage class:**

- **Prior 1-100 percent (PPM):** the speed property accepts a unitless
  numeric percentage. `slow_speed_value: '1'` and
  `normal_speed_value: '100'` work; `slow_speed_um_per_s: 11.5` is the
  empirical measurement.
- **Nikon Ti2 mm/sec enum (OWS3):** `Speed` is a fixed enum
  (`'0.50mm/sec'`, `'1.00mm/sec'`, ..., `'5.00mm/sec'`). The slowest
  enum is still 500 um/s -- too fast for streaming AF on this stage,
  so the wizard sets `enabled: false` and streaming AF transparently
  falls back to Brent's method.
- **Stages with no writable speed property:** set
  `speed_property: null` and `enabled: false`. Streaming AF falls back
  to Brent.

**Auto-migration**: configs written before schema v3 (no
`stage.streaming_af`) are auto-migrated on first load with legacy
Prior-style defaults. The QPSC log emits
`[CONFIG] auto-migrated <path>: added stage.streaming_af` and a
one-time UI dialog prompts you to verify with **Re-probe Stage AF**.

---

### XY motion profile (`stage.xy_motion`)

Optional, and about the XY stage rather than the focus stage. It caps how
hard XY is driven, and the cap doubles as the only cheap detector we have
for the stage's origin moving.

```yaml
stage:
  limits: { ... }
  xy_motion:                          # omit entirely to leave XY alone
    properties:                       # MM property -> value held all session
      MaxSpeed: '50'
      Acceleration: '50'
    verify_after_move_um: 5000        # read the profile back after long moves
    drift_tolerance_um: 100           # commanded-vs-reported disagreement
```

**Why cap it.** The Prior XYStage adapter comes up at `MaxSpeed=100` and
`Acceleration=100`, each its own maximum, and a multi-slide run makes
28-85 mm slot-to-slot traverses at that rate -- the one thing a
single-slide run never does. Capping costs almost nothing, because
per-tile steps are ~300 um and dominated by settling, not slew.

**Why it is also the detector.** A Prior controller has no absolute
reference and nothing to home to, so one that restarts resumes with
position 0,0 wherever it happens to be standing. From then on it moves
exactly where commanded and reports exactly that, which is why no
arrival check can see it. Two things can:

- a **readback**: we hold these properties below the controller's own
  defaults for the whole session, so a default back in place is evidence
  of a restart. This is what `verify_after_move_um` triggers.
- a **cross-time comparison**: the position reported before the next
  move must match the position last commanded, since nothing moved in
  between. `drift_tolerance_um` is the threshold, and the check is armed
  only during an acquisition -- outside one, a joystick nudge is a
  legitimate disagreement.

Either one stops the acquisition in progress. Neither corrects anything:
once the origin has moved, the holder calibration, every per-slide
alignment and the stage `TileConfiguration` of data already on disk all
describe a place the sample is not, and recovery is the documented
fiducial procedure.

**Choosing values.** Only cap a property whose direction you have
established. On Prior, `MaxSpeed` and `Acceleration` are 1-100 percent
scales where lower is unambiguously gentler. `SCurve` is NOT -- do not
add it here without measuring which way smooths the motion on your
controller. Pick values clearly below the adapter's defaults, or the
readback has nothing to say.

**Omitting the block** leaves the stage at whatever the adapter came up
with and disables both checks, which is the honest default: with no
declared cap there is no value for a readback to be compared against.

---

## 2. autofocus_\<SCOPE\>.yml (schema v2)

Three required top-level sections, and the optional `z_band`:

```yaml
schema_version: 2

# Per-objective HARDWARE parameters: these are about what the stage and
# objective can safely do. Sample physics (validity gate, brightness
# check) lives in strategies/modalities below.
autofocus_settings:
  - objective: 0.5NA_AIR_10x
    calibrated: true
    n_steps: 9                  # Z positions sampled on initial search
    search_range_um: 15.0       # total Z range in micrometers
    n_tiles: 5                  # AF runs every N tiles
    interp_strength: 100
    interp_kind: quadratic
    score_metric: normalized_variance   # v1 fallback; v2 uses strategy
    texture_threshold: 0.005            # v1 fallback
    tissue_area_threshold: 0.2          # v1 fallback
    sweep_range_um: 12.0                # per-tile drift check range
    sweep_n_steps: 3                    # per-tile drift check steps
    gap_index_multiplier: 3             # force AF after this x n_tiles
    gap_spatial_multiplier: 2.0         # force AF when far from last

# Acquisition Z band (optional): keeps every autofocus near the Z that the
# slide's setup focus points predict. Omit it and the band is off. Do not
# copy another scope's tilt: measure it, or leave the section out.
z_band:
  tissue_height_um: 3.0         # section height variation off the slide's plane
  min_prediction_error_um: 1.0  # smallest one-sigma scatter of one focus point, > 0
  slide_tilt_um_per_mm: 3.0     # usual (RMS) slide tilt along each stage axis

# Strategy LIBRARY: named recipes for "is there enough signal?" +
# "focus score function". Each strategy binds validity_check +
# score_metric + failure mode. Write these once per SCOPE; ported
# unchanged across microscopes unless the sample physics genuinely
# differs.
strategies:
  dense_texture:
    description: >
      H&E, IHC, PPM, confluent IF. Texture stddev AND tissue-area
      mask fraction BOTH above threshold.
    score_metric: laplacian_variance
    validity_check: texture_and_area
    validity_params:
      texture_threshold: 0.010
      tissue_area_threshold: 0.200
      rgb_brightness_threshold: 240.0
      tissue_mask_range: [0.10, 0.90]
      median_floor: 15.0
    on_failure: defer

  sparse_signal:
    description: >
      Beads, pollen, scattered FISH spots on dark background. No area
      gate. Validity = count of bright local maxima above adaptive
      (median + k*MAD) background.
    score_metric: laplacian_variance
    validity_check: bright_spot_count
    validity_params:
      spot_sigma_above_bg: 5.0
      spot_min_separation_px: 8
      min_spots: 3
      min_peak_intensity: 20.0
      bright_pixel_floor: 50.0
    on_failure: proceed

  dark_field:
    description: >
      SHG, LSM, dark-field BF. Whole-FOV gradient magnitude.
    score_metric: brenner_gradient
    validity_check: total_gradient_energy
    validity_params:
      min_gradient_energy: 0.002
    on_failure: proceed

  stained_colour:
    description: >
      H&E, IHC, PPM on a COLOUR detector. Decides tissue by stain
      colour rather than spatial structure.
    score_metric: laplacian_variance
    validity_check: chroma_deviation
    validity_params:
      min_chroma: 28.0
      chroma_area_threshold: 0.15
      saturation_ceiling: 250.0
    on_failure: defer

  manual_only:
    description: >
      Skip auto entirely; always prompts user.
    score_metric: none
    validity_check: always_false
    validity_params: {}
    on_failure: manual

# WHICH TISSUE TEST TO PICK -- structure or colour?
#
# texture_and_area normalises per frame, so its verdict depends on the
# frame's own histogram rather than on what is in the frame. On PPM
# (measured 2026-08-28) it fails in BOTH directions: bare glass passes
# it, because a featureless field's sensor noise stretches to the full
# range and reads as texture ~0.06 against a 0.005 threshold; and a
# tile straddling a tissue edge fails it, because a two-level field
# puts every pixel outside tissue_mask_range and the area term reads
# 0.000. No threshold setting fixes either.
#
# chroma_deviation has neither failure -- it is absolute rather than
# per-frame, and defocus-invariant, so it is the right check wherever
# the decision must be made from an out-of-focus frame (the focus
# approach's tissue gate, FINDTISS, per-tile AF near a section edge).
#
# But it REQUIRES A COLOUR DETECTOR and returns False on every
# monochrome frame. Colour is a property of the DETECTOR, not the
# modality, so before binding stained_colour check what the scope's
# detector actually is:
#
#   colour -> JAI AP-3200T (3-CCD prism), Teledyne MicroPublisher 6
#             (requires_debayering: true)   -- both on PPM
#   mono   -> Hamamatsu DCAM (OWS3), Hamamatsu ORCA-Flash4.0 (LC-PolScope)
#
# Those two scopes stay on dense_texture for that reason. Re-measure
# min_chroma per rig with a Focus Approach Validation pair: samples.csv
# carries chroma_median / chroma_p95 / chroma_frac, and the bar belongs
# above the blank scan's p95 and below the tissue scan's median.

# Per-modality BINDINGS: which strategy each modality uses. Modality
# keys are matched against the modality name via longest-prefix-wins,
# case-insensitive, so "fluorescence" matches "Fluorescence_10x",
# "Fluorescence_20x", etc. Add one binding per modality prefix the
# scope supports.
modalities:
  bf:
    strategy: dense_texture
  brightfield:
    strategy: dense_texture
  ppm:
    strategy: dense_texture
    overrides:
      validity_params:
        tissue_mask_range: [0.05, 0.95]
        texture_threshold: 0.005
  fl:
    strategy: sparse_signal
    overrides:
      validity_params:
        spot_sigma_above_bg: 4.0
        min_spots: 2
  fluorescence:
    strategy: sparse_signal
  bf_if:
    strategy: dense_texture
    overrides:
      validity_params:
        tissue_area_threshold: 0.10
  lsm:
    strategy: dark_field
  shg:
    strategy: dark_field
  '2p':
    strategy: dark_field
  confocal:
    strategy: dark_field
```

### Rules

- `schema_version: 2` makes the v2 loader active. Without it, every modality gets `dense_texture (v1 compat)` built from the flat fields in `autofocus_settings`.
- Hardware params (per-objective rows) should vary by objective; sample physics params (strategies) should vary by sample type. Don't mix them.
- Modality keys in `modalities:` are matched longest-prefix-wins, case-insensitive. `Fluorescence_10x` matches both `fl` and `fluorescence` — the longer one wins, so `fluorescence` takes effect.
- The `--af-strategy` CLI flag can override any binding at acquisition time; the Advanced panel dropdown in the Java dialogs emits this flag.

---

## 3. Worked examples

### Example A — single LED + filter wheel (Zeiss Colibri style)

```yaml
channels:
  - id: DAPI
    display_name: DAPI
    exposure_ms: 100
    intensity_property: { device: Colibri, property: Intensity-405 }
    mm_setup_presets:
      # The filter wheel changes per channel -- one preset per channel's
      # filter cube position.
      - { group: Reflector, preset: Position 1 - DAPI }
    device_properties:
      - { device: Colibri, property: Intensity-405, value: 30 }
      - { device: Colibri, property: Intensity-488, value: 0 }
```

### Example B — transmitted lamp + epi LEDs (BF + IF combo)

Already shown in the `BF_IF` example above. Key points: the `BF` channel points `intensity_property` at the transmitted lamp, and the IF channels point it at the LED wavelength driver. The light path ConfigGroup is different for BF (camera-side lamp path) vs IF (epi path).

### Example C — multi-channel LED (CoolLED pE-4000, Lumencor Spectra-X)

Same shape as the DLED example: each channel writes intensity to its own wavelength property, zeroing the others. The ConfigGroup presets can be omitted if there's a shared multi-band filter cube (like OWS3) or included if the turret changes per channel.

---

## 4. Validation checklist

After writing the YAML, verify:

1. **QPSC Java can parse it.** Launch QuPath with the QPSC extension and open the BoundingBox workflow. The modality dropdown should list your modalities; selecting Fluorescence should populate the channel picker with your channel IDs.
2. **Python server can parse it.** Run a short dryrun acquisition. Look for the `Autofocus strategy resolved: ...` log line — it should name the strategy you expect for the modality.
3. **Channel hardware state actually changes.** Open Micro-Manager's Device Property Browser during acquisition. For each channel snap, confirm that:
   - The `mm_setup_presets` list is applied (filter turret at the right preset).
   - Only the expected wavelength property is non-zero.
4. **Stitch produces the expected number of channels.** Run a 2x2 tile acquisition, wait for stitch + merge, open the result in QuPath. The image should have N channels matching your selected channel count, not 1.
5. **AF strategy binding actually fires.** Open `tile_measurements.json` after a run and check the `af_strategy` field on each tile -- it should match the binding you configured.

---

## 5. Cross-modality hygiene (important)

**Every channel entry must fully establish its hardware state, not deltas from
some previous state.** This is load-bearing whenever a scope has more than one
modality that writes to the same hardware, because the user can freely switch
between acquisitions with no enforced teardown in between.

The rule: any hardware that *another modality on this scope* can leave in a
non-default state must be explicitly clobbered by every channel in this
modality, not assumed to be reset somewhere else. The clearest case is the
transmitted (brightfield) lamp on a combined BF / IF scope:

- If you run a Brightfield acquisition first, the BF profile turns `DiaLamp
  State=1` and sets an intensity.
- If you then run a pure Fluorescence acquisition, there is no automatic
  teardown step between the two. The Fluorescence profile-level presets
  switch the light path and open the epi shutter, but nothing in the profile
  touches `DiaLamp State`.
- If the Fluorescence **channels** don't explicitly write `DiaLamp State=0`,
  the transmitted lamp stays lit during every IF exposure. The IF images
  still acquire, but brightness and background are wrong and the user is
  blind to the cause.

Fix: every Fluorescence channel on such a scope must include
`{ device: DiaLamp, property: State, value: 0 }` in `device_properties`,
alongside the LED intensity writes. Likewise every brightfield-style channel
must write `{ device: <LED>, property: Intensity, value: 0 }` for any LED that
an IF modality might have left on -- even if the scope "always" switches the
light path first, don't rely on the Light Path preset to zero the LED as a
side-effect. Write it explicitly.

`config_OWS3.yml` is the reference: the `BF_IF` modality's IF channels and the
standalone `Fluorescence` modality's channels both write `DiaLamp State=0`,
and the BF channel inside `BF_IF` writes every DLED intensity to zero. Copy
that pattern for any new scope with multiple modalities targeting the same
hardware family.

A channel is only a "state delta" in one narrow, documented case: channels
that acquire on a multi-band dichroic where the cube doesn't physically move.
In that case the cube preset is a no-op in practice, but it still lives
inside every channel entry for schema uniformity -- do not remove it for "tidy
YAML" reasons.

---

## 6. Common mistakes

- **Using camelCase MMCore method names in vendor docs.** Vendor manuals often say `setConfig`, `setProperty`, `waitForDevice`. Pycromanager's MMCore wrapper uses snake_case (`set_config`, `set_property`, `wait_for_device`). QPSC's Java and Python sides both use the snake_case names internally -- but if you're debugging a failing preset, look for `AttributeError: 'mmcorej_CMMCore' object has no attribute 'setConfig'` in the server log.
- **Profile key vs base modality name.** Channel library lookups, AF strategy bindings, and stitcher branch selection all need the *enhanced profile name* (`Fluorescence_10x`), not the base modality name (`Fluorescence`). Use `ObjectiveUtils.createEnhancedFolderName()` from the Java side if you're composing keys in code.
- **Forgetting to restart Pycromanager after changing the MM config.** MMCore caches the config groups at startup; hot-reloading is not reliable. Kill and restart the server when the MM config changes.
- **Using non-ASCII characters in YAML values.** Windows cp1252 encoding will mangle degree signs, mu symbols, and arrows. Use `deg`, `um`, and `->` in all logging strings and comments.
- **Pointing `intensity_property` at a property that isn't in `device_properties`.** The dialog's intensity spinner reads the value from the property write matching the `intensity_property` pair. If they don't match, the spinner shows an empty or zero value.
- **Writing channels as state deltas instead of state establishers.** See section 5. If a previous modality can leave hardware lit, every channel in every modality must clobber it. Do not rely on the profile's `mm_setup_presets` side-effects to reset state -- write it explicitly.

---

## 7. Related files

- Java-side channel types: `qupath-extension-qpsc/src/main/java/qupath/ext/qpsc/modality/Channel.java`
- Python-side strategy types: `microscope_control/microscope_control/autofocus/strategies.py`

## 3. imageprocessing_\<SCOPE\>.yml: background correction

One base folder per scope, and an enabled/method pair per modality. QPSC files flat-field
backgrounds by **background profile** (one set per sample setup: slide carrier, slide source,
orientation, mounting medium), then by hardware:

```yaml
background_correction:
  base_folder: D:/2025QPSC/data/background_tiles   # profiles live under <base_folder>/profiles/<id>/
  brightfield:
    enabled: true
    method: divide          # divide | none
  ppm:
    enabled: true
    method: divide
  lcpolscope:
    enabled: true
    method: none            # the five states are applied inside the reconstruction, never divided
```

On disk: `{base_folder}/profiles/{profile id}/{detector}/{modality family}/{magnification}/[{wb mode} | {acquisition profile}]/`,
with `{angle}.tif` or `background.tif` for angle modalities, `{channel id}.tif` for channel
modalities, a `background_settings.yml` in each folder and a `profile.yml` in the profile
folder. Background Collection writes `base_folder` and the modality's `enabled` the first time
it runs, so a new scope may leave `base_folder` empty. Folders directly under `base_folder`
(the layout from before profiles) are not read; QPSC's Background Profiles dialog moves them
into a profile. A `background_correction` block inside `config_<SCOPE>.yml`'s modalities is
not read by anything.

`method` is `divide` or `none`. `none` with `enabled: true` saves the tiles raw, with no
flat-field correction; QPSC asks for confirmation before such a run, and the run's log and
tile metadata record that the tiles are uncorrected. The checks in this repository accept only
`divide` in a committed `imageprocessing_<SCOPE>.yml`. `divide` computes `image * mean(background) / background` (the
image is divided by the empty-field image and keeps its brightness); fluorescence uses it too,
with one background per in-use channel. The usual full correction is
`(raw - dark) / (flat - dark)` (Model 2014 for fluorescence; Marty 2007 for brightfield, where
the image is divided by the blank field, not reduced by it): `divide` is the flat half, and the
dark half is the offset of a flat-field profile, `(raw - offset) / flatfield + offset`. Never
write `subtract`: it was removed in December 2026 because it never subtracted anything, and the
server refuses an acquisition that asks for it.

- Model MA (2014). Intensity calibration and flat-field correction for fluorescence microscopes.
  *Current Protocols in Cytometry* 68. doi:10.1002/0471142956.cy1014s68
- Marty GD (2007). Blank-field correction for achieving a uniform white background in brightfield
  digital photomicrographs. *BioTechniques* 42(6):716-720. doi:10.2144/000112488
