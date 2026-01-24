### USD Asset Pipeline Refinement Work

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
    │   ├── asset_builder.v002.hipnc
    │   ├── asset_builder.v003.hipnc
    │   ├── model.v001.ma
    │   ├── model.v002.ma
    │   ├── model.v003.ma
    │   ├── model.v004.ma
    │   ├── textures.v001.spp
    │   └── textures.v002.spp
    ├── publish
    │   ├── textures
    │   │   ├── _src
    │   │   │   ├── <material_name>.<variant_name>.baseColor.<UDIM>.exr
    │   │   │   ├── <material_name>.<variant_name>.bump.<UDIM>.exr
    │   │   │   └── <material_name>.<variant_name>.metallic.<UDIM>.exr
    │   │   ├── <material_name>.<variant_name>.baseColor.<UDIM>.tex
    │   │   ├── <material_name>.<variant_name>.bump.<UDIM>.tex
    │   │   └── <material_name>.<variant_name>.metallic.<UDIM>.tex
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

### Character Pipeline

It doesn't exist!

We need a unified way to work with rigged assets that isn't so fragile.

Problems to solve:
- How to get models to riggers:
	- Riggers often need to restructure shapes and meshes to align with skinning needs, which might be different from the logical organization character models work in. Is there a way to have model republishes be better consumable by rigs without manual conversion?
	- Any other verifications that would help in this step?
- How to publish rigs
	- Directory structure
	- How are characters brought into new anim shots?
	- Symlink to most recent rig, but tool for animators to lock to a specific version per shot as needed
- What else?

### Discord Reporting Bot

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

### Renderman 27 & XPU