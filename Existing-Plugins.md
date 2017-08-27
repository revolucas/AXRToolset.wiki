## OGF Viewer
Allows one to edit and save properties contain in a *.ogf file. Only supports CS/CoP format.

Related video: https://www.youtube.com/watch?v=Hyd_GdwJFWA

## Level Viewer

1. _Level Shaders_ tab allows you to edit shader references in 'level' files. If there are too many references they won't display. But you can export these reference to an easy-to-edit ini file then import it after making your changes.

## THM Viewer
Currently, the THM Viewer plugin has three functionalities separated into three tabs:

1. _THM Viewer_ tab allows you to list all the *.thm it finds recursively in a directory. You can filter the search results by All, Diffuse and Bump. Each column displays a specific property of the *.thm. Right-clicking will allow you to edit the properties. Clicking Accept will re-save the *.thm. Open *.DDS button will try to launch the dds with the default application. Copy will copy all the thm properties which will allow you to use the Paste button on other thms.

2. _THM Verify_ tab allows you to scan the input folder for *.thm and *.dds. It can correct common errors in thms, like incorrect width, height, alpha flag, format, mipmap flag, texture type and incorrect pointer name to bumps. It's very important that you only use the **resync_bumpname** option while the input directory is set to the root texture directory. This option needs to determine relative path (ie. act\, mtl\, etc.) to figure out what the bump name should be.

3. _THM Editor_ tab is similar to the THM Viewer tab, except it scans for *.dds recursively in the input directory. It will list it's matching *.thm in the column under the THM field. This allows the ability to find textures that have missing *.thm more easily.

Here are valid property names for each field, keep in mind these options are case sensitive, so enter them exactly as they appear here:

Texture Type (Only one):
* Image
* CubeMap
* BumpMap
* NormalMap
* Terrain

Texture Flags (Accepts list separated by comma):
* GenerateMipMaps
* BinaryAlpha
* AlphaBorder
* ColorBorder
* FadeToColor
* FadeToAlpha
* DitherColor
* DitherEachMIPLevel
* DiffuseDetail
* ImplicitLighted
* HasAlpha
* BumpDetail

Material Type (Only one):
* OrenNayerBlin
* BlinPhong
* PhongMetal
* OrenNayarMetal

Bump Mode (Only one):
* None
* Use
* UseParalax

Texture Format (Only one):
* DXT1
* DXT1a
* DXT3
* DXT5
* 4444
* 1555
* 565
* RGB
* RGBA
* NVHS
* NVHU
* A8
* L8
* A8L8

MIP Filter (Only one):
* Box
* Cubic
* Point
* Triangle
* Quadratic
* Advanced
* Catrom
* Mitchell
* Gaussian
* Sinc
* Bessel
* Hanning
* Hamming
* Blackman
* Kaiser



## TextureCopy
This plugin is designed to mass copy/rename textures. The first feature of this plugin is to copy Call of Pripyat textures and rename them to the old SoC naming scheme according to the _texture_sync.txt_ in SDK. Which will allow the higher quality textures of CoP to be used on SoC levels. The third tab allows you to reduce the size of _bump and _bump# postfixed textures which in my opinion is not noticeable loss of visual quality.

## DBTool
For uncompressing/compressing _*.db_ files for use with _Call of Chernobyl_. It uses **xrCompress.exe** and **converter.exe** from the _Call of Pripyat SDK_.

## Converter
A GUI for using the X-Ray Game Asset Converter (**converter.exe**) to convert OGF to .object, .skls and .bone formats, OGM to .skls format and DDS to TGA converter.

## LTX QuickEdit
Allows you to quickly edit key-value pairs of sections filtered by a selected filters. You can easily create and add your own filters to _scripts\ltx_quickedit\filters_. The input directory is searched recursively and doesn't have to be the absolute path to your unpacked gamedata. The Pattern Matching edit field allows you to use lua pattern matching to filter the results. For tutorials on pattern matching see here: http://wowwiki.wikia.com/wiki/Pattern_matching

Note that configs\environment is ignored by this plugin.

Related video: https://www.youtube.com/watch?v=OxWBv6_5Y3o&index=1&list=PL8LgZO9MiQtoPH-lGuaHf0Ons86NSzKFw

## Trader Editor
Allows you to edit the key-value pairs for the selected item section for the Buy/Sell conditions. Death drop settings can also be changed. The input directory is your Gamadata path in the main settings tab.

This plugin also generates a **valid_item_list.txt** datamined from the input gamedata path, which can be useful for other things. A 'valid' item is an item that is non-quest, tradeable, cost > 0, has an inv_name field and is does not have '_mp' in the section name.

## LTX Tidier
Re-formats a directory of _.ltx_ files. It will remove duplicate entires and comments then re-arrange the sections and keys alphabetically. **WARNING**: It arranges sections alphabetically, this could cause issues with section inheritance if a section inherits from another section within the same _.ltx_.

## Artefact Properties
Generates a list of all artefacts data mined from the configs found in your Gamedata path defined in the main settings tab. It will display all non-zero valued parameters for protections and restoration properties.

## Generate Mesh List
Creates a list of all referenced meshes datamined from the input gamedata path by reading the '_visual_' fields. It will parse all configs as well as _all.spawn_.

Then it will generate a list of all '_unused_' meshes. This means it can't find a _visual = <name>_ anywhere in the configs. If the '_Check existing textures that are used_' checkbox is checked, it will generate a _texture_list.txt_ which contains a list of all textures in-use by the used visuals; do realize that this feature will take quite a bit of time.

**Note**: It does have some errors and generates a lot of <number>.ogf. But these can just be ignored. It also has an issue where top-level meshes can't seem to be recognized, like _meshes\stick_bred.ogf_. The pattern matching needs fixed, if someone knows of a better one, please pull request for it.

## Lua Syntax Check
Scans a directory, recursively, for all _.lua_ and _.script_ files and tries to run them through _luac5.1.exe_ which will display any syntax errors into the debug console.

## ImageMagick
Convert.exe is a command line tool part of the [ImageMagick](http://www.imagemagick.org/) family: 

Convert tool will iterate the input directory and copy to output directory then run convert on the *.dds file. You can specify command line options in the edit box. See [here](http://www.imagemagick.org/script/convert.php) for a list of options. It is slightly faster to use the same path for input and output directory but make sure you have backups in case of mistakes! Make sure the pattern matching field is empty if you want to manipulate all DDS files in the input directory.

The Pattern Matching edit field allows you to use lua pattern matching to filter which *.dds files are manipulated. For tutorials on pattern matching see here: http://wowwiki.wikia.com/wiki/Pattern_matching

You can use the following options when writing dds files:
### -define dds:compression=[option]
* dxt5 (Write the file in the dxt5 format, this is the default value)
* dxt1 (Write the file in the dxt1 format, this will be used automatically when the image has no transparency)
* none (Write the file without compression)
### -define dds:cluster-fit=[option]
* true (Use a slow but very high quality compression method)
* false (Use the range-fit compression method, this is the default)
### -define dds:weight-by-alpha=[option]
* true (Weight the colour by alpha during cluster fit)
* false (This is the default value)
### -define dds:mipmaps=[option]
* number (number of mipmaps ie. dds:mipmaps=5)
* 0 (will disable writing mipmaps in output)