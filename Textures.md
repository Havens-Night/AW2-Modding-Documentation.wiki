Alan Wake 2 textures are just plain DDS files, however they use `.tex` extension, to view and export textures easily you can use this [Noesis Plugin](https://github.com/SilverEzredes/fmt_AW2_TEX-Noesis-Plugin)

Once exported as `.dds` you can use either [Intel Texture Works](https://www.intel.com/content/www/us/en/developer/articles/tool/intel-texture-works-plugin.html) or [Nvidia Texture Tools](https://developer.nvidia.com/texture-tools-exporter) to edit the DDS files in Photoshop.
- The DDS compression format must be the same as the original, you can see the format in Noesis' Debug Log when you open a `.tex` file.
- After exporting from Photoshop just change the file extension back to `.tex`

## Texture Guide:
`_d = DIFFUSE_ALBEDO`

`_n = NORMAL`

`_s = SMOOTHNESS`

`_sa = SPECULAR_ALBEDO`

`_e = EMISSIVE`

`_dt = DETAIL`

> [!warning]
> Some `.tex` files are actually video files, to be more specific Bink Video files. Noesis will throw the following error when trying to view these:

> [ERROR: Invalid magic! This is a Bink video file.]

  - You can view and edit these video files by renaming the `.tex` extension to `.bk2` and opening them with [RAD Video Tools](https://www.radgametools.com/bnkdown.htm)
