# RRFSv2 YAML Convention

## 1. Indentation

Use **2 spaces** for indentation consistently. Extra or fewer spaces are not allowed.

> **Note:** This is not strictly enforced currently due to historic reasons, but strict YAML lint will be enabled in the future.

## 2. Comments and Spacing

- Comments should be either **trailing comments** (on the same line as code) or **aligned with the corresponding YAML block** they describe.
- Use **one empty line** to separate YAML blocks when needed to improve readability.

## 3. Obs Space Naming

All obs space names follow the convention **`platform_X###`**:

| Component | Description | Example |
|-----------|-------------|---------|
| `platform` | Observation platform (usually the BUFR message type) | `aircar`, `adpsfc`, `adpupa` |
| `X` | Observation variable | `t`, `q`, `uv`, `ps` |
| `###` | Observation BUFR type (if available) | `133`, `187`, `120`|

**Notes:**
- For conventional observations, refer to [convinfo](https://github.com/NOAA-EMC/rrfs-workflow/blob/rrfs-mpas-jedi/fix/jedi/convinfo.rrfs): `platform` = "msgtype" column, `X` = "otype" column, `###` = "type" column.
- Some observations (e.g., `refl10cm`, `gnss_ztd`) do not have BUFR types.
- Radiance observations follow the "sensor/instr/sat" (SIS) column of [satinfo](https://github.com/NOAA-EMC/rrfs-workflow/blob/rrfs-mpas-jedi/fix/jedi/satinfo.rrfs).
- For satellite winds, an extra suffix "satelliteID" is added, for example, `satwnd_uv245_270`.

## 4. File References

All file references in YAML should use **relative paths** to the current JEDI run directory. Do not use absolute paths or Jinja2 templates. Required files are linked to the run directory by the workflow at runtime.

This improves readability and maintainability.

## 5. Filter Identifier

Every filter must have an **`identifier`** section with a unique name, enabling easy reference, modification, and removal:

```yaml
identifier:
  name: TimeWindowCheck
  logging: false
  diagnostic flag new: false
```

**Naming rules:**
- Use **CamelCase**, consistent with JEDI ObsFunction naming.
- Comments should use "**Remove**" instead of "Reject" for filters that reduce obs space.
- A filter identifier may be similar to the filter type (e.g., `Polygon Check`) or the ObsFunction applied. That's expected. As long as identifiers are unique within each obs space, we are fine.

**Logging/diagnostic flags:**
- Both default to `false`. They will be selectively enabled based on real-time diagnostic needs.
- For filters that will never need logging or diagnostics, these lines may be omitted.

**List of current filter identifiers**
```
NewLoopReset
PolygonCheck
ObsInvalidCheck
ObsTypeCheck
QcMarkerCheck
TimeWindowCheck
RegionalDomainCheck
ObsErrorInit
ObsErrorFactorPressureCheck
ObsErrorFactorConventional
ObsErrorFactorQm3_
ObsErrorFactorHighAltitude
ObsErrorBoundsCheck
ObsValueBoundsCheck
TempObsErrorData
ObsErrorMinForGEC
ObsErrorMaxForGEC
GrossErrorCheck
GrossErrorCheckQm3_  # if the name ends with a number, add a trailing _
ObsErrorCopyBack
```

## 6. Filter Ordering and `NewLoopReset`

The **first filter** in each obs space must be `AcceptList` for outer-loop reset. It clears all QC flags from the previous outer loop so QC starts fresh:

```yaml
- filter: AcceptList
  apply at iterations: 1
  identifier:
    name: NewLoopReset
```

The **second filter** is usually `PolygonCheck`.     
All `reduce obs space` filters should be placed before other filters.

## 7. Reduce Obs Space Filters

Filters using `action: reduce obs space` permanently remove observations before analysis. They:
- Apply **only at outer loop 0** (no `apply at iterations` needed since that is the default).
- Must be placed **immediately after** `NewLoopReset`, before all other filters.

Standard ordering:
```yaml
PolygonCheck             # Remove obs outside the regional domain polygon
ObsInvalidCheck          # Remove obs with invalid ObsValue
ObsTypeCheck             # Remove obs of other ObsTypes
TimeWindowCheck          # Remove obs outside the time window
QcMarkerCheck            # Remove obs with QualityMarker > 3
GaussianThinning         # Spatial/temporal thinning
# Additional reduce filters for satellite DA (following GSI QC)
```

> **Note:** `ObsErrorBoundsCheck` and `ObsValueBoundsCheck` use `action: reject` instead of `reduce obs space`, since we may still want to examine their O−B values.

## 8. Iteration Control

All filters (except `reduce obs space` filters) must specify **`apply at iterations: 0,1`** immediately after `- filter:`:

```yaml
- filter: Background Check
  apply at iterations: 0,1
  identifier:
    name: GrossErrorCheck
  ...
```

This ensures filters are applied in every outer loop iteration.

## 9. Derived variables
Sometimes, for certain filters to work correctly, we need to first generate intermediate variables using the "variable assignment" filter.     

In this situation, it is always preferable to put the new variables under the `DerivedData/` group, for example, `assignments.name: DerivedData/CLWRetFromObs`. 

There is no need to distinguish whether a variable is metadata or data, since the distinction can sometimes be difficult to define clearly. The exceptions are (1). the `DerivedObsValues` group, which receives special treatment in the JEDI operator. (2). Some data is clearly metadata and we want to assign them into the `MetaData` group to be consistent with other metadata and to be correctly used in JEDI (e.g., MetaData/sensorCentralWavenumber). (3). Modifications to variables from other groups such as MetaData, it would be a good idea to store any corrected versions in variables from the DerivedMetaData group (e.g., DerivedMetaData/cloudFree).

## 10. Filter Key Ordering

Within each filter block, keys should appear in the following order:

1. `- filter: <FilterType>` — always first
2. `apply at iterations:` — if needed (omit for reduce obs space filters and a few filers for some radiance data (e.g., wavenumber assignment filter and variable transforms filer (Transform radiance to brightness temperature))
3. `identifier:` — the identifier section
4. Filter-specific keys (`filter variables`, `where`, `test variables`, `threshold`, etc.)
5. `action:` — always last (if present)

## 11. YAML Generation Pipeline

YAMLs are generated through a two-stage pipeline to support different experiments, different use cases, and different applications (RRFS, RTMA, AR-PS, global, etc.).

### Stage 1: `smart_superyaml.py` — assemble at experiment setup time

At experiment setup time, after running `setup_rocoto.py`, the following are fixed:

- Experiment domain (e.g., CONUS, Alaska, global)
- DA type (JEDIVAR, GETKF, HOFX)
- top level GETKF configuration (one-step or two-step)

`smart_superyaml.py` assembles a **complete super YAML file** based on the experiment setup and application needs (for example, global applications don't need the `PolygonCheck` and `RegionalDomainCheck` filters) and places it under `${expdir}/config`.

### Stage 2: `yaml_finalize` — finalize cycle-dependent parts at runtime

This modifies configurations that **change between cycles** at runtime (e.g., dates, cycle-specific settings).

It can also switch between **3DVAR**, **3DEnVAR**, and **hybrid 3DEnVar** to facilitate developmental testing without re-running the full experiment setup.