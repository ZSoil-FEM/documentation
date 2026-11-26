# ZSoil `.inp` File Format — v26.98 / ZSoil 2027 differences

**ZSoil 2027 = program versions v26.9x.** This document lists only what differs in `.inp` files written or read by v26.9x (checked against v26.98). It is a companion to **`inp-file-format.md`** (same folder), which documents the v26 format as written by v26.0x (e.g. 26.03 / 26.05) and stays the single reference for everything not listed here. Both versions are in use: when writing or editing a v26.9x file, read the base reference for structure and apply the sections below on top of it.

> **Maintenance rule:** shared-format findings go into `inp-file-format.md`. Only add something here when v26.9x actually behaves differently, and give the base section it overrides.

## Contents

- [0. Summary of differences](#0-summary-of-differences)
- [0.1 Writing v26.98 files with the ZSoilPy preprocessor binding](#01-writing-v2698-files-with-the-zsoilpy-preprocessor-binding)
- [0.2 Reading an existing `.inp` with ZSoilPy](#02-reading-an-existing-inp-with-zsoilpy)
- [1. Version line](#1-version-line-overrides-base-31) (overrides base §3.1)
- [2. Driver records](#2-driver-records-overrides-base-35) (overrides base §3.5)
- [3. `.iph` fluid heads](#3-iph-fluid-heads-overrides-base-84) (overrides base §8.4)

## 0. Summary of differences

Confirmed on 2026-11-26 by generating a 2-D plane-strain Deformation+Flow excavation model, opening it in the ZSoil 2027 v26.98 GUI, and compiling it headlessly (`Z_Soil.exe <file>.inp /S`). Each item cost at least one failed GUI open or `.dat` compile to discover.

| Area | v26.0x (base reference) | v26.98 / ZSoil 2027 | Symptom when wrong | Details |
|---|---|---|---|---|
| Version line | `@GeoDev_SARL_version: 26 9.05 26.03` | `@GeoDev_SARL_version: 26.98 26.98 26.98` — the first field is the full program version, not just `26` | — | §1 |
| `DRIVERS` record line 2 | 7 fields | **8 fields**: `<type> <flow> <t_start> <t_end> <dt> <mult> 0 0` | GUI: *"Problem occurred during reading data for System configuration. Please check data before RAM_MAXIMUM keyword."* | §2 |
| `DRIVERS` `<flow>` field (Deformation+Flow projects) | — | init driver `-1`, time-dependent drivers `4` (= "Driven Load + Steady state flow") | GUI: *"Improper drivers for this problem type will be updated or deleted"* — the whole driver set is replaced by one default `0→1` step | §2 |
| `DRIVERS` init record line 3 | `Default` | `Default` — **must not be empty** | same "improper drivers" message | §2 |
| `.iph` (pressure/fluid heads) | `<id> <head> <LF> <γw> <n> <EF>` + node list | `<id> FLHEAD_BC <head> <LF> <γw> <n> <EF>` + node list + label line | with ≥2 sets: `.dat` writer fails, *"error in .iph file structure"*; works without the label lines | §3 |

### 0.1 Writing v26.98 files with the ZSoilPy preprocessor binding

ZSoil 2027 ships a Python binding to its preprocessor data model, `ZSoilPy.pyd` (in `<install>\_internal`, CPython 3.12 / NumPy 2.x; manual: `Documentation\Rep-ZSoilDataPy.pdf`). `ZSgeom.save_as()` writes a v26.98 `.inp`, with these known gaps (all as of v26.98):

- **Never set `data.job_type.problem_type` from a script.** Setting it, e.g. to `DEFORMATION_FLOW`, runs ZSoil's driver-consistency check, which opens a **modal** *"Improper drivers for this problem type will be updated or deleted"* message box. The script blocks there (near-zero CPU) until someone clicks OK on the desktop. Write the problem type into the saved text instead: the line `<analysis> <problem>` after the units block, problem `0` = deformation, `1` = deformation + flow. Then apply the two D+F side effects yourself: `Default` control set → fluid residual tolerance `1e-4`, absolute max iterations `200`, increase-step flag `1`, step amplification `1.25`; and `ELEM_BIN_RSL` → `34484735` (deformation-only: `930303`).
- **Header dimension:** line 2 is written as `3 # dimension 2 or 3` even for a 2-D model (`get_ndm()` returns 2). Patch it to `2`. Also, `data.job_type.analysis_type` must be set **before** `ZSgeom()` is constructed, otherwise the model really is 3-D.
- **Drivers are not exposed:** the file gets `DRIVERS 0` (init driver only); write the block yourself in the v26.98 format (§2).
- **Fluid-head labels:** `save_as()` (like the GUI) writes the `.iph` label line that breaks the `.dat` compile when there are ≥2 sets; strip it (§3).
- **Truss materials:** only `ELASTIC`, `MOHR_COULOMB` and `BEAM` can be created. A material created as `ELASTIC` and used only by trusses is written as `Truss/Cable`, and one used as an anchor-head interface as `Fixed anchor zone interface`. Their cross-section can't be set through the API (`TypeError: Material does not use a geometry group`); patch the material's `GEOM-> <area> 0 <out-of-plane spacing>` line in the text.
- **Solid BCs:** `SolidBCParameters` has no constructor; use `Model.create_solid_bc_on_box()` for standard box conditions.
- **Beams on an existing mesh:** use `model.nodes.get_node(x, y, z)` for the end nodes of `beams.create_element_by_nodes()`; `model.points.get()` returns other points and the beams land on wrong nodes. `BeamsManager.create_on_edges(edges, params)` rejects a 5-int parameter list ("vector too long"). Beam section: modify `material.geometry.cross_section` (a rectangle, `height`/`width`; returned by value, assign it back).
- **Interfaces on both sides of a beam:** `zs.InterfaceStr2.create(beam.get_edges()[0], plist, plist, True, True)` with `plist = ContactParamList(1); plist.clear(); plist.append(ContactParam(material, ef, ulf, attribute))`. On save this writes `.ics` `C_L2` records attached to the soil edge on each side and splits the wall nodes, like the GUI. Two differences from a GUI-made wall: (1) called beam by beam, it also splits the **wall tip**, so the wall foot hangs on interface friction; link the tip nodes (see "Wall tip" below). (2) The contact material can only be created as `ELASTIC`. It is then written as `Contact` with defaults (`ELAS-> 0.01 0.01 0`, `NONL->` line 2 `0 0 0 1 0`, `INIS-> 1 1 …`, base-table friction factors `0.6 0 0`) under which the run diverged as soon as the interfaces activated. With the GUI's values (`ELAS-> 0.1 0.1 0`, `NONL->` line 2 `28 0 0 1 0`, `INIS-> 0 0 …`, `FLOW-> 1 1 1 1 0 0 1 0 0 2 3.37e+38 1 0 0 1 2 0`, base-table `0.6 0.6 0.6 0`) it converged. Field meanings not decoded.
- **Impermeable wall interface:** switch the `Contact` material's **Flow data group off**: the 5th flag of `BUTTONS=` goes to `0` (`BUTTONS= 1 1 0 0 0 0 1 …`). The `FLOW->` values are then irrelevant. Don't make it impermeable through the `FLOW->` fields: with the flow group on and `FLOW-> 0  0  1  0 …` (the "impermeable surface" option) on both sides of a beam wall, the wall nodes keep isolated pore-pressure DOFs (null pivots, *"floating contact/seepage elements"*), and a D+F excavation diverged. With the flow group off on both sides, it solves without null pivots. `InterfaceStr2.create(edge, side1, side2, …)` takes one `ContactParamList` per side. For a beam drawn top-down, side 1 was the +x side.
- **Wall tip (singular interface nodes):** interfaces created beam by beam also split the wall-tip node. Reproduce the GUI's "link" of the singular interface nodes with `model.interface_node_links.create(last_beam, soil_element_at_tip, tip_node, True)`. On save this writes a `.glk` record `<id> <beam elem> <continuum elem> 1 1 1`, and beam, soil and both interface sides share one tip node; the other node is dropped and the following nodes renumbered. The result was identical to a GUI-linked file. Don't re-point records to the soil node by text instead: the GUI splits the tip again on the next save.
- **Fixed anchor zone interface:** `NONL->` line 2 is `<grout body diameter [m]> <ultimate shear stress τ [kPa]> 0` (direct input). ZSoilPy writes `0.1  1e+38  0`, i.e. unlimited bond. Pull-out capacity = π·D·L_fix·τ, per anchor. Truss forces read back from the results are per anchor (they equal the prestress force), not per metre run.
- **Adding a material by text:** besides the header's `# number of materials`, also raise the `NUM_MATERIALS= <n>` line that precedes the material blocks, and insert the new block after the last `MATERIAL` block, before the trailing `NUM_MATERIALS= 0`. Otherwise the GUI/headless run stops with *"Problem occured during reading data. Please check data before NUM_MATERIALS= keyword."* as a modal box.
- **HS-small materials:** not creatable either. Create the material as `MOHR_COULOMB` (density, flow and K0 are written normally), then rewrite the type line to `HS-small strain stiffness`, set the 10th `BUTTONS=` flag to `1`, and replace the `ELAS->` group (MC: 4 lines; HSS: the 16-field line + one line of 8 zeros) and the `NONL->` group (MC: 3 lines; HSS: 6 lines, base §4.3). With the automatic H, M flag on (`NONL->` line 4, field 7 = `1`), the `.dat` compiler evaluates the cap parameters even when line 2 has `0 0` for `H M`: read them back from the compiled `PROP … HARD_SOIL` `NONL` group (3rd data line, fields 4–5) if the GUI should display them.
- **Material replacement:** `StdParameters(initial_material, first_repl_material, second_repl_material, existence_function, unloading_function)`. The element record then reads `… <mat> <repl1> <repl2> <EF> …`, and the existence function needs one interval per material, e.g. `[[0, 1.5], [1.5, 1e36]]`: initial material on the first interval, first replacement from 1.5 on. Compiles and solves headlessly.
- **Pressure head on edges** (prepro "pressure head", `.iwh` `FSHEAD_BC`): `model.press_heads.create_solid_press_head(edges, water_height, 10.0, -1, lf, ef, ulf, pressure_bc_enabled, surface_load_enabled)`. `ElemPart` has no parent-element reference, so take edges from the elements (`element.get_edges()`) or `model.edges_in_box()` (returns the shared edge once per adjacent element).

### 0.2 Reading an existing `.inp` with ZSoilPy

Checked on 2026-11-26 with a small 3-D continuum model: the same file saved by v26.06 and by v26.98 loaded identically, so reading does not depend on the file's version line.

- **Use `ZSgeom.import_inp(path)`.** `load_from_file(path)` and `read_inp(path, flag)` left the model empty (no nodes, no elements).
- **Set the analysis type before constructing `ZSgeom`.** `import_inp` does not change the model's dimension: if the default `PLANE_STRAIN` is active, a 3-D file loads into a 2-D model (`get_ndm()` = 2) and element access later crashes. Read header line 2 (`<2|3> # dimension 2 or 3`) first, and for `3` set `zs.data.job_type.analysis_type = zs.AnalysisType.DIMENSIONAL_3` before `ZSgeom()`.
- **Keep every list returned by `elements()` alive.** The Python list returned by a manager's `elements()` (for `nodes`, `continuum3d`, `continuum2d`, …) owns its element wrappers. When the list is garbage-collected, the underlying model objects are destroyed, and the next access to that manager or another one fails with `RuntimeError: Access violation - no RTTI data!` or a hard crash (exit code `0xC0000005`). This includes a list that was only used inline, e.g. `len(mgr.elements())`. Call `elements()` once per manager and keep a reference for the rest of the script (e.g. append each list to a module-level list).
- **Don't call `elements()` on an empty manager**; check `len(mgr)` first. `len()` on a manager is safe at any time.
- **Interpreter shutdown can crash** after a model was read (access violation during teardown, after all output). Flush output and end the script with `os._exit(0)` if a clean exit code matters, e.g. in batch use.
- **Element parameters:** on an imported element, `get_parameters()` returns a list `[material, 1st replacement material, 2nd replacement material, existence function, unloading function]`, not a `StdParameters` object.
- **Materials are not loaded into `zs.data.materials`** by `import_inp` (`size()` stays `0`, although `ZSgeom.count_defined_materials()` reports them). Read material data from the file's `MATERIAL` blocks instead (base reference §4).
- **Node coordinates:** `[list(n.coordinates) for n in nodes]` with `nodes = model.nodes.elements()` (kept alive as above). `NodesManager` is not subscriptable.

Minimal reader:

```python
import os, sys
import ZSoilPy as zs                      # import set-up as in 0.1

def read_model(path):
    with open(path, encoding="latin-1") as f:
        ndm = int(f.read().split("\n")[1].split()[0])
    zs.init_prep()
    zs.data.initialize_protection()
    if ndm == 3:
        zs.data.job_type.analysis_type = zs.AnalysisType.DIMENSIONAL_3
    model = zs.ZSgeom()
    model.initialise()
    model.import_inp(path)
    return model

KEEP = []                                 # element lists must outlive every later access
model = read_model(sys.argv[1])
for name in ("nodes", "continuum3d", "continuum2d", "beams", "shells", "trusses"):
    mgr = getattr(model, name)
    if len(mgr):
        KEEP.append(mgr.elements())
        print(name, len(KEEP[-1]))
sys.stdout.flush()
os._exit(0)                               # avoid the teardown crash
```

## 1. Version line (overrides base §3.1)

Files written by v26.9x carry the full program version in the first field too — e.g. `@GeoDev_SARL_version: 26.98 26.98 26.98` for a file created and saved by v26.98, or `26.98 25.04 26.98` for a file created by 25.04 and last saved by v26.98. The record layouts in §0 follow the version of the program that writes/reads the file, so a v26.98-versioned header with v26.0x-style 7-field drivers is rejected.

## 2. Driver records (overrides base §3.5)

The base reference's `DRIVERS <n>` record structure (3 lines per driver, an uncounted init driver, the 4 trailing boilerplate lines) is unchanged. What changed is the numeric line 2, which now has **8 fields** (v26.0x: 7):

```
<type> <flow> <t_start> <t_end> <dt> <mult> 0 0
```

- `<type>`: 0-indexed `DriversType` as in the base §3.5 (`0` = initial state, `2` = time dependent, `4` = dynamics).
- `<flow>`: the flow option, which depends on the project's problem type. Deformation-only projects use `0`. In **Deformation+Flow** projects the GUI writes `-1` on the init driver and `4` on time-dependent drivers. The solver log prints the latter as *"Driver Option: Driven Load+Steady state flow"*. A dynamics driver in a D+F project was seen with `2`.
- The last two fields have been `0 0` in every v26.98 file seen.

GUI-written v26.98 records (line 1 = `CONTROL` set name, line 3 = `Default`):

| Driver | Deformation only | Deformation + Flow |
|---|---|---|
| Initial state | `Default` / `0 0 0.5 1 1 1 0 0` / `Default` | `Default` / `0 -1 1 1 1 1 0 0` / `Default` |
| Time dependent, 0→1, dt 1 | `<ctrl>` / `2 0 0 1 1 1 0 0` / `Default` | `<ctrl>` / `2 4 0 1 1 1 0 0` / `Default` |

Failure modes (all confirmed 2026-11-26):

- **7-field lines** in a v26.98-versioned file: the GUI cannot open the file — *"Problem occurred during reading data for System configuration. Please check data before RAM_MAXIMUM keyword."*
- **`<flow>` = `0` on time-dependent drivers in a D+F project**, or an **empty line 3** on the init record: on opening, *"Improper drivers for this problem type will be updated or deleted"*. The GUI then discards the **entire** driver set and substitutes a single default `2 4 0 1 1 1 0 0` step. A GUI re-save of such a "corrected" file can leave the empty init line 3 behind, so don't copy driver blocks from a file the GUI has just corrected.
- A full 9-step D+F set (`2 4 t t+1 dt 1 0 0`, dt 1 or 0.25, `Default` control) written in this format opens cleanly and compiles and solves headlessly.

## 3. `.iph` fluid heads (overrides base §8.4)

The base §8.4 lists `.iph` among the field-BC markers without a populated example. Unlike the other `i`-markers, `.iph` *is* populated in practice: it holds one record per hydraulic-head definition (GUI: fluid head BC on nodes; ZSoilPy: `model.fluid_heads.create(nodes, FluidHeadParameters)`).

v26.0x layout (from a 26.03/26.05 file):
```
.iph
1 -3.000000000000e+00 0 1.000000000000e+01 32 0
907 891 875 859 681 680 679 678 677 676 675 674
673 247 231 215 199 183 167 151 135 119 103 87
71 55 39 24 20 16 10 9
                                   <- blank line ends the block
```
`<id> <head> <LF> <γw> <nnodes> <EF>`, then `nnodes` node ids, 12 per line.

**v26.98 / ZSoil 2027 layout** (written identically by the GUI and by ZSoilPy `save_as()`):
```
.iph
1 FLHEAD_BC 1.000000000000e+00 2 1.000000000000e+01 21 20
1153 1154 1155 1156 1157 1158 1159 1160 1161 1162 1163 1164
1165 1166 1167 1168 1169 1170 1171 1172 1173
No name                            <- label line
5 FLHEAD_BC -3.000000000000e+00 0 1.000000000000e+01 50 0
...
```
`<id> FLHEAD_BC <head> <LF> <γw> <nnodes> <EF>`, then the node ids, then a label line. `<head>` is the head elevation (m) multiplied by load function `<LF>` (with `LF = 0` it is constant); e.g. `head = 1` with a "dewatering" LF whose values are the water-table elevations (-3, -4.8, …) gives a staged drawdown.

> **v26.98 bug — label lines break `.dat` compilation.** With **two or more** `.iph` sets, the label lines make the `.dat` writer stop with *"error in .iph file structure"* (headless: a 0-byte `.dat`). This happens even though the GUI writes the labels itself and opens such a file without complaint. A file with a single set and its label compiles. **Removing all label lines** (keeping the `FLHEAD_BC` header and node lines) compiles and solves correctly. Converting to the v26.0x layout (dropping `FLHEAD_BC`) also compiles but is misread: the run diverged at the first step, so don't do that. All three variants verified headlessly on 2026-11-26.
