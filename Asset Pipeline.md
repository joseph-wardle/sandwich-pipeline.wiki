# Texturing

## Substance Painter

### Open a Painter Project

Substance Painter projects can be found in the asset directory at `/asset/<ASSET NAME>/textures.spp`. To open (or create) a substance project for an asset, use the "Open Asset" tool in the Substance Painter file toolbar.

![[assets/substance_open_asset.png]]

### Creating New Substance Projects

New Substance Painter projects use the template found at `painter_assets/templates/sandwich_default.spt`. For SKD, this will: 

- Sets your workflow to "PBR - Metallic Roughness Alpha-blend"
- Sets your working resolution to 1k (this can be changed later)
- Sets the normal map format to OpenGL
- Enables the UV Tile Workflow
- Configures the color management to use OIIO and sets the working color space to ACEScg. 

If you are *strong* and *independent* and don't need no man to tell you how to configure your projects, you can set up your own project and use the "Use Currently Open Project" option to use your custom project for the selected asset.

![[assets/substance_create_asset.png]]

When creating a default project, you can select the geometry variant to use as your base, or provide a custom mesh. 

- Geometry variants come from the asset’s `publish/_src` folder.
- If the selected variant is `main` and the specific variant file is missing, the tool will try the default model USD as a fallback.

![[assets/substance_create_default_project.png]]

Once you have your freshly created project, you should configure your texture sets! Here's a little checklist you can go over for each one:

- Adjust the Texture Set Size. Remember, different Texture Sets can be different sizes. Smaller is faster, don't make it bigger than needed.
- Remove any channels you're not using (such as **Opacity** and **Emissive**). Unneeded channels will slow down both the Substance viewport and the final shader in render.
- Add any additional channels you need, such as **Specular level** or **Displacement**.
	- **Specular level** will drive the IOR (reflectivity relative to the normal) of the material. You only need this map if the IOR varies across the texture set. Otherwise you can just set it in Houdini.
	- **Displacement** can be optionally used alongside the Height map. This gives you more control over which height detail is physical displacement (this map), and which height detail is in the normals (height and normal maps).

If you want physical displacement in viewport, in the Shader Settings, scroll down to _Displacement & Tesselation_ and adjust the Scale, Subdivision Count, and Source Channel as needed. 

Finally, make sure that your viewport Display View is set to **Rec.709 - Technical**. It should be by default.

### Publishing Textures

![[assets/substance_publish_textures.png]]

1. Open the publish tool from the pipeline tools menu in Substance Painter.
2. Confirm the asset selection and texture sets.
3. Choose the desired output settings.
4. Run the export.

![[assets/substance_publish_textures_options.png]]

1. Enable/Disable exporting this texture set
2. Texture set name
3. Enable/Disable exporting custom Masks
4. Override the texture set's normal resolution
5. Set the Normal Map source. You can use the combined Normal and Height map data, or just use the Normal data for more fine-grained control.
6. Set the Normal Map type. If your material is shiny with breakup, you should use the Bump Roughness map type. See the below image for how Bump Roughness maps fix distant shiny objects:  
    [](https://camo.githubusercontent.com/1192767c66ca3cd5f61898bed3adfee24025156b95ea9a5eb6044bd5180e75b8/68747470733a2f2f726d616e77696b692e70697861722e636f6d2f646f776e6c6f61642f6174746163686d656e74732f36313630393435322f42756d702d526f7567686e6573732d546561706f74732e6769663f76657273696f6e3d31266d6f64696669636174696f6e446174653d31363231363437393539323032266170693d7632)
7. Set the Displacement Map source. This is disabled by default, but you can use displacement data from either the Height channel or the Displacement channel
8. Info button. Hover over these for explanations of the dropdowns
9. _Obsolete_
10. Type the material variant name here. It must be lower case and have no spaces or dashes
11. Press this button to export textures