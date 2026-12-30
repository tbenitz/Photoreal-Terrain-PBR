# Field Atlas · Terrain materials

241 material sets with 723 JPEG maps. Each set includes color, a tangent-space normal map and a packed ARM map.

[Viewer file](docs/index.html) · [GitHub Pages viewer](https://tbenitz.github.io/Photoreal-Terrain-PBR/) · [Asset catalog](catalog/) · [Credits](credits/)

![Terrain materials viewer](preview.jpg)

## Open the viewer

On GitHub, open [docs/index.html](docs/index.html), select **Download raw file** and open the saved HTML in Chrome. The viewer bundles its thumbnails and libraries. It needs an internet connection to fetch the selected asset from this public repository.

To publish the viewer, go to [Settings → Pages](https://github.com/tbenitz/Photoreal-Terrain-PBR/settings/pages), choose **Deploy from a branch**, select **main** and **/docs**, then save. The Pages link and the tabs for the other collections work once their sites are published. Only the small viewer belongs in the published folder.

## Explore

Search by name, creator or tag, filter by pack, or select a thumbnail. Use the left and right arrow keys to step through results. Press **R** to reset or **F** for full screen. The address ends in the selected asset ID so you can bookmark it.

Try a sphere, tile or cube. Adjust the light, exposure and tiling, then use the PBR menu to inspect the individual maps. In PBR mode, Get ZIP packages all three maps. Individual map views download a single JPEG. Use sRGB for color and linear sampling for both remaining maps. Normal maps are OpenGL-style. The ARM channels store ambient occlusion in red, roughness in green and metallic in blue.

## Packs

| Collection | Assets | Files and provenance |
| --- | ---: | --- |
| 04 Natural Ground | 110 | [JSON](catalog/04-Natural-Ground.json) · [Sources](credits/04-Natural-Ground.md) · [SHA-256](checksums/04-Natural-Ground.sha256) |
| 05 Stone and Streets | 131 | [JSON](catalog/05-Stone-and-Streets.json) · [Sources](credits/05-Stone-and-Streets.md) · [SHA-256](checksums/05-Stone-and-Streets.sha256) |

## Use the assets

The file paths in each catalog are relative to the repository root. An example is [surfaces/mossy_rock/color.jpg](surfaces/mossy_rock/color.jpg). To use it from a browser, prepend `https://raw.githubusercontent.com/tbenitz/Photoreal-Terrain-PBR/main/` to the path. For production, copy the assets you need into your project or pin the URL to a commit.

Each asset is [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The credits include the original authors, source URLs and preparation notes. The embedded Three.js library and fflate library retain their MIT notices in the HTML. The collection is independently compiled.

To verify a local checkout, run `cat checksums/*.sha256 | sha256sum -c -` from the repository root.

## Related collections

- [Photoreal-Nature-3D](https://github.com/tbenitz/Photoreal-Nature-3D)
- [Photoreal-Skies-HDRI](https://github.com/tbenitz/Photoreal-Skies-HDRI)
