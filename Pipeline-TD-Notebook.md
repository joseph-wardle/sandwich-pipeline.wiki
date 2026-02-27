## USD Asset Pipeline Refinement Work

Top priorities:
- Own Maya and Substance files, ASAP
- Publishing assets shouldn't be two steps: Publish assets using Houdini, but don't require manual export from Houdini unless necessary.
- Correct the Houdini Asset Library integration to make using assets in layout easy

Proposed asset directory structure:

```
assets
└── <asset_name>
    ├── .backup              # copy to here on publish.
    │   ├── asset_builder.v001.hipnc
    │   ├── ...
    │   ├── model.v001.ma
    │   ├── ...
    │   ├── textures.v001.spp
    │   └── ...
    ├── publish
    │   ├── textures
    │   │   ├── _src
    │   │   │   └── <material_name>.<variant_name>.baseColor.<UDIM>.exr
    │   │   └── <material_name>.<variant_name>.baseColor.<UDIM>.tex
    │   ├── asset.usd        # Stable entry point to reference 
    │   ├── geo.usd          # geometry
    │   ├── mtl.usd          # shader networks
    │   ├── payload.usd      # Where real referencing takes place
    │   └── uv.usd           # (optional) opinions applied to geometry
    ├── asset_builder.hipnc
    ├── model.ma
    └── textures.spp
```

Notes:

- Do I need to worry about which model version a substance file was used for? In other words, do I need to version all three source files as a set?
- Publishing from substance or from maya will publish USD output by running the `asset_builder` headless. Only version the `asset_builder` file from inside houdini, when changes are made to the network
- What does publishing a model look like before a substance file is created?

---

I have begun implementing this, but upon beginning work on the Substance Painter tools it is clear there are some holes to fill. Here are some of the problems I see:

- How are geometry variants treated? Material variants? Can you mix and match geometry and material variants? 
- How do we support custom model preparation? Blowups and multi-asset workflows?

Artists need to be able to have a way to use substance files that isnt one to one. 

## Character Pipeline

It doesn't exist!

We need a unified way to work with rigged assets that isn't so fragile.

Problems to solve:
- How to get models to riggers:
	- Riggers often need to restructure shapes and meshes to align with skinning needs, which might be different from the logical organization character models work in. Is there a way to have model republishes be better consumable by rigs without manual conversion?
	- Any other verification that would help in this step?
- How to publish rigs
	- Directory structure
	- How are characters brought into new anim shots?
	- Symlink to most recent rig, but tool for animators to lock to a specific version per shot as needed
- What else?

What if:
- Character models are versioned like normal
- They are grouped by what riggers need (eyes, body, clothes, work with Michael)
- Specific rig model files are generated mostly automatically, but staged in a separate place until a rigger has done any manual clean up they need to and approves it
- There is no separate working rig file. The rig builder is everything. It references the most recent approved rid model file on build. Publish is tied to build, like the tool Michael found used at square bit, with perhaps custom verification scripts
- Rig publishes get versioned like they currently do. 
- If we need to lock a shot to a rig version, that should be done in shotgrid. Michael wants to know when there are rig problems, and worries that making it too convenient to switch versions will make it easier for problems to go unreported

## Discord Reporting Bot

Let's make it convenient to report issues

- Discord bot with one command: `/report` (or perhaps `/pipebot` so people can also make feature requests or whatnot)
- one input, description. Spawns thread I can ask follow up questions if I need errors or screenshots or whatnot.
- Automatically create GitHub issue
	- Automatically label with tags using AI?
	- Automatically add comments from the discord thread?
- Should I provide a link to the GitHub issue?
	- Pro: artists know my priorities my work is transparent
	- Cons: artists know my priorities, and they might not align with theirs

NOTE: Bobo team expressed interest in this, perhaps begin work on this sooner than planned.

other possibilities later:

- Shotgrid web hooks
	- can update departments when shots get published for them
		- have a toggle? maybe want to publish WITHOUT claiming next department can begin work
	- can post turnarounds and playblasts to get people hyped about their work

## Renderman 27 & XPU

Good news: XPU is empirically twice as fast!

Bad news: Our scenes are chonky, and don't fit in VRAM. So only XPU_CPU is viable on bobo

I don't know how feasible it is to fit sandwich scenes in 16 GB VRAM. And some machines on the farm have less than that. But hey, XPU CPU is still twice as fast as RIS CPU.

Pros:
- Faster! Like, with XPU for assets that fit in VRAM, 6x to 10x faster. 
Cons:
- Viewport doesnt update tiles as they draw, you need to wait for the whole first pass, which *feels* less responsive
- Tractor TOPS need to be updated
- LnD Render Layer node needs to be updated (This might need to happen anyways)
- Bobo lookdev node needs to be updated
- People can crash if they select XPU instead of XPU_CPU (VRAM problem)

## Web Interface

This idea came from Chris. It sounds appealing, but I dont know how serious to pursue it yet.

Basically, instead of launching maya, then clicking load asset, you just find the asset in a web browser on a locally hosted python server and you can click the model button. This makes it easier to open assets in multiple DCCs at a time (like substance and houdini for shaders) and lets you republish assets wihtout opening DCCs. This could be extended to wrap ShotGrid data

## Other ideas:

- Integrated locks? If a department has been locked for a shot, any republishing comes with a big flashing warning
- Rigging: Model -> rig model -> build system. Use shotgrid for rig versioning if needed

## Requested wish list items from other departments:

- Turn off all objects button in houdini (thought this already existed)
- automatically turn off renderview when loading a houdini file (this should be less important after some other changes
- Crash recovery in our custom houdini
- Animators, animate on twos
- 

---

# SKD Houdini HDA Wiring Checklist

Use this while editing HDAs in Houdini.  
This checklist follows `SKD_HOUDINI_PHASE0_SPEC.md`.

## 1. Preflight

- [ ] Confirm you are editing definitions in the pipeline HSITE OTL location.
- [ ] Confirm target node types:
  - [ ] `skd::main::SKD_MatLib::1.0`
  - [ ] `skd::main::SKD_ComponentPublish::1.0`
- [ ] Confirm this is a hard cutover build (no legacy Bobo compatibility work).

## 2. Create `SKD_MatLib`

- [ ] Duplicate `dbclark::main::Bobo_MatLib::1.0` to `skd::main::SKD_MatLib::1.0`.
- [ ] Set label to `SKD Material Library`.
- [ ] Save/commit the new definition.

## 3. `SKD_MatLib` Parm Interface

Keep:

- [ ] `geo_var` (string menu)
- [ ] `mat_var` (string menu)

Add:

- [ ] `rebuild_materials` (button)
- [ ] `build_usd_preview` (toggle, default on)
- [ ] `auto_rebuild` (toggle, default on)

Remove:

- [ ] `textureset`
- [ ] `base_path` (if present)
- [ ] `variant_name` (if present)
- [ ] `variant_id` (if present)

## 4. `SKD_MatLib` PythonModule

Replace module body with this wrapper layer:

```python
from __future__ import annotations

import hou
from pipe.h import shading


def on_created(kwargs: dict) -> None:
    shading.matlib_on_created(kwargs["node"])


def geo_variant_menu(kwargs: dict) -> list[str]:
    return shading.matlib_geo_variant_menu(kwargs["node"])


def mat_variant_menu(kwargs: dict) -> list[str]:
    return shading.matlib_mat_variant_menu(kwargs["node"])


def on_variant_changed(kwargs: dict) -> None:
    shading.matlib_on_variant_changed(kwargs["node"])


def rebuild_materials(kwargs: dict) -> None:
    shading.matlib_rebuild(kwargs["node"])
```

## 5. `SKD_MatLib` Callback Wiring

OnCreated event script:

- [ ] `hou.phm().on_created(kwargs)`

`geo_var` menu script:

- [ ] 
```python
menu = hou.phm().geo_variant_menu(kwargs)
return menu if menu else ["", ""]
```

`mat_var` menu script:

- [ ] 
```python
menu = hou.phm().mat_variant_menu(kwargs)
return menu if menu else ["", ""]
```

`geo_var` callback:

- [ ] `hou.phm().on_variant_changed(kwargs)`

`mat_var` callback:

- [ ] `hou.phm().on_variant_changed(kwargs)`

`rebuild_materials` callback:

- [ ] `hou.phm().rebuild_materials(kwargs)`

## 6. `SKD_MatLib` Internal Node Contract

- [ ] Ensure one child `materiallibrary` exists named exactly `Material_Library`.
- [ ] Ensure generated networks will be created under this child.
- [ ] Do not hardcode any manual texture-set parm references in internal expressions.

## 7. Create `SKD_ComponentPublish`

Recommended base:

- [ ] Create a new LOP HDA that wraps a `componentoutput`.

Required type:

- [ ] `skd::main::SKD_ComponentPublish::1.0`

Required internal child:

- [ ] `componentoutput` named exactly `COMPONENT_OUT`

Basic internal wiring:

- [ ] HDA input 0 -> `COMPONENT_OUT` input 0
- [ ] HDA input 1 -> `COMPONENT_OUT` input 1 (if used for env/stage merge in your graph)
- [ ] HDA output reads from `COMPONENT_OUT`

## 8. `SKD_ComponentPublish` Default Internal Parm Values

On `COMPONENT_OUT`:

- [ ] Set `lopoutput` to:
```hscript
$HIP/publish/`chs("filename")`
```
- [ ] `localize = 0`
- [ ] thumbnail settings set to your current pipeline defaults (camera/renderer/mode)

## 9. `SKD_ComponentPublish` Parm Interface

Add exposed parms:

- [ ] `publish` (button)
- [ ] `register_gallery` (toggle, default on)
- [ ] `dedupe_gallery` (toggle, default on)
- [ ] `turnaround_hook_enabled` (toggle, default off)
- [ ] `turnaround_hook_name` (string, disabled when toggle off)
- [ ] `publish_status` (read-only string)

## 10. `SKD_ComponentPublish` PythonModule

Use this wrapper layer:

```python
from __future__ import annotations

from pipe.h import publish as skd_publish


def on_created(kwargs: dict) -> None:
    skd_publish.component_publish_on_created(kwargs["node"])


def publish(kwargs: dict) -> None:
    skd_publish.component_publish_execute(kwargs["node"])
```

## 11. `SKD_ComponentPublish` Callback Wiring

OnCreated event script:

- [ ] `hou.phm().on_created(kwargs)`

`publish` button callback:

- [ ] `hou.phm().publish(kwargs)`

## 12. Node Layout Wiring Check (after HDA save)

When updating builder/layout tools later, confirm graphs now instantiate:

- [ ] `skd::main::SKD_MatLib::1.0`
- [ ] `skd::main::SKD_ComponentPublish::1.0`

and no longer instantiate:

- [ ] `dbclark::main::Bobo_MatLib`
- [ ] raw top-level `componentoutput` as publish entrypoint

## 13. Manual Validation Pass

For one known-good asset with published model + textures:

- [ ] `SKD_MatLib` menus show geo/material variants.
- [ ] Clicking `rebuild_materials` generates multiple networks when multiple texture sets exist.
- [ ] Layered RenderMan graph is built (PxrLayer -> PxrLayerMixer -> PxrLayerSurface).
- [ ] USD Preview Surface materials are generated from `_preview` textures.
- [ ] No manual texture-set entry is required.

For publish:

- [ ] `publish` writes USD package under `publish`, not `export`.
- [ ] `.backup` receives versioned `asset_builder.hipnc` backup on changed publish.
- [ ] `asset_manifest.json` has `dcc.houdini` publish entry.
- [ ] Asset gallery registration runs and duplicate rows are not left behind.

## 14. Done Criteria

- [ ] Both SKD HDAs save cleanly and instantiate in Solaris without callback errors.
- [ ] Required internal node names are exact (`Material_Library`, `COMPONENT_OUT`).
- [ ] All callback strings match this checklist exactly.
- [ ] Validation pass succeeds on at least one production asset.

---

# SKD Houdini Asset Pipeline Refactor: Phase 0 Spec

Date: 2026-02-11
Status: Locked for implementation

## 1. Purpose

Phase 0 defines the hard-cutover contract for the Houdini asset pipeline refactor.

- No backward compatibility shims.
- No dual-path behavior.
- New SKD HDAs and Python contracts become the only supported system when shipped.

This document locks:

- HDA operator responsibilities.
- Python callback API used by HDAs.
- Data/path conventions for material generation.
- Publish contract (backup, manifest, output location, gallery dedupe).
- Error handling and acceptance criteria.

## 2. Scope

In scope:

- `SKD_MatLib` behavior and wiring contract.
- `SKD_ComponentPublish` behavior and wiring contract.
- Contracts for Python modules that HDAs call (`pipe.h.shading`, `pipe.h.publish`).
- Publish semantics using canonical asset path and versioning systems.

Out of scope for Phase 0:

- Final implementation of all logic.
- ShotGrid/Tractor turnaround execution (hook point only).
- Automatic variant-network graph generation (separate feature track).

## 3. Hard Cutover Decisions

1. Bobo nodes are not part of the new flow.
2. All new assets/scenes use SKD nodes only.
3. Publish output target is `publish`, not `export`.
4. Houdini publish backups use `backup_if_changed(..., dcc="houdini")`.
5. `textureset` manual entry is removed from MatLib.

## 4. Operator Contract

### 4.1 Required SKD operators

1. `skd::main::SKD_MatLib::1.0`
2. `skd::main::SKD_ComponentPublish::1.0`

### 4.2 Required stable internal node names

These names are contract-critical and Python code may depend on them:

1. `SKD_MatLib` child material library: `Material_Library`
2. `SKD_ComponentPublish` child component output: `COMPONENT_OUT`

## 5. Python Callback API Contract

## 5.1 `pipe.h.shading` callback surface

`SKD_MatLib` HDA callbacks call these functions:

1. `matlib_on_created(node: hou.LopNode) -> None`
2. `matlib_geo_variant_menu(node: hou.LopNode) -> list[str]`
3. `matlib_mat_variant_menu(node: hou.LopNode) -> list[str]`
4. `matlib_on_variant_changed(node: hou.LopNode) -> None`
5. `matlib_rebuild(node: hou.LopNode) -> None`

Menu return format:

- `[id1, label1, id2, label2, ...]`

## 5.2 `pipe.h.publish` callback surface

`SKD_ComponentPublish` HDA callbacks call these functions:

1. `component_publish_on_created(node: hou.LopNode) -> None`
2. `component_publish_execute(node: hou.LopNode) -> dict[str, object]`

`component_publish_execute` returns structured status for UI/log use:

1. `status`: `success` or `failed`
2. `message`: user-facing summary
3. `warnings`: list of warning strings
4. `errors`: list of error strings

## 6. MatLib Data Contract

## 6.1 Texture source of truth

Material generation must derive data from:

1. `publish/tex/<geo_variant>/<mat_variant>/<layer>/`
2. `publish/tex/<geo_variant>/<mat_variant>/<layer>/_src/`
3. `publish/tex/<geo_variant>/<mat_variant>/<layer>/_preview/`
4. `publish/tex/<geo_variant>/<mat_variant>/<layer>/mat.json`

Path conventions come from `pipe.asset.paths`.

## 6.2 Texture set discovery

Rules:

1. Primary source: `mat.json` (`MaterialInfo.tex_sets`).
2. Fallback source: parse texture-set prefixes from filenames if `mat.json` missing.
3. Manual texture-set text entry is not supported.

## 6.3 Layering behavior

For each discovered texture set:

1. Build one `PxrLayer` per layer directory.
2. Connect all layers into one `PxrLayerMixer`.
3. Feed mixer into one `PxrLayerSurface`.
4. Apply deterministic naming using texture-set and layer names.

## 6.4 Material count behavior

For each texture set, generate:

1. One RenderMan layered material network.
2. One USD Preview Surface material network (using `_preview` outputs when available).

Result: more than one material network per material library is required behavior.

## 7. Publish Contract

## 7.1 Publish target

`SKD_ComponentPublish` must drive `COMPONENT_OUT` with output under:

1. `$HIP/publish/...`

`$HIP/export/...` is invalid for the new system.

## 7.2 Publish sequence

Required sequence:

1. Preflight (asset context, required nodes, save state, output path sanity).
2. Execute component write (`COMPONENT_OUT`).
3. On successful write, create backup with:
   - `backup_if_changed`
   - `dcc="houdini"`
   - source: current `.hipnc` file
   - backup dir: asset `.backup`
   - manifest: asset `asset_manifest.json`
4. Register/update asset gallery entry.
5. Dedupe gallery entries.
6. Return structured result.

## 7.3 Manifest metadata requirements

Houdini publish manifest entry must include:

1. Publish path.
2. Geometry/material variant context when available.
3. Whether backup was created or skipped.

## 7.4 Asset gallery dedupe requirements

Dedupe strategy:

1. Primary key: canonicalized `item_file`.
2. Secondary key fallback: `(name, parent_id)` when needed.
3. Keep most recent valid record.
4. Remove or mark redundant rows and dependent metadata/tag joins consistently.

## 7.5 Future hook point

`SKD_ComponentPublish` must expose a disabled-by-default hook point for future turnaround automation:

1. Tractor dispatch.
2. ShotGrid upload.

No farm execution in this phase.

## 8. HDA Parm Contract

## 8.1 `SKD_MatLib` required exposed parms

1. `geo_var` (menu string)
2. `mat_var` (menu string)
3. `rebuild_materials` (button)
4. `build_usd_preview` (toggle, default on)
5. `auto_rebuild` (toggle, default on)

Forbidden exposed parm:

1. `textureset`

## 8.2 `SKD_ComponentPublish` required exposed parms

1. `publish` (button)
2. `register_gallery` (toggle, default on)
3. `dedupe_gallery` (toggle, default on)
4. `turnaround_hook_enabled` (toggle, default off)
5. `turnaround_hook_name` (string, hidden/disabled unless enabled)
6. `publish_status` (read-only string)

## 9. Error Contract

Hard errors (publish/material build fails):

1. Missing required internal child node (`Material_Library` or `COMPONENT_OUT`).
2. Missing publish texture root for selected variant.
3. Missing asset context/root path needed for manifest/backup.
4. Component write failure.

Warnings (non-fatal):

1. Missing preview textures for some texture sets.
2. Missing optional maps (e.g. emissive/displacement).
3. Partial variant data where at least one valid material is still generated.

## 10. Acceptance Criteria For Phase 0 Completion

Phase 0 is complete when:

1. This spec and the wiring checklist are finalized and used as implementation source of truth.
2. SKD HDA names, parm names, callback names, and internal node names are fixed.
3. No unresolved ambiguity remains on:
   - where logic lives (repo vs HDA),
   - publish output location,
   - backup/manifest behavior,
   - gallery dedupe behavior.
