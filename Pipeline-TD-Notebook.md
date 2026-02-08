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
