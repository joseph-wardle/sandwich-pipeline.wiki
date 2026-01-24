Proposed asset directory structure:

```
assets
└── <asset_name>
    ├── .backup                         # copy to here on publish. Do I need to worry about which model version a texture file used?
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
    │   ├── asset.usd                # Stable entry point referenced by shots/envs, metadata
    │   ├── geo.usd                  # geometry
    │   ├── mtl.usd                  # shader networks
    │   ├── payload.usd              # Where real referencing takes place
    │   └── uv.usd                   # optional: opinions applied to geometry
    ├── asset_builder.hipnc
    ├── model.ma
    └── textures.spp
```