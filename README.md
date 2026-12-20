# CLR for MediaPortal 1.39

Unofficial port of the **CLR** (2Level) skin (1.1.0.0 by cul8er) to MediaPortal
1.39, x86 and x64. CLR is a 1280x720 skin with its Basic Home menu and plugin
window skins.

## Status

| Item | Value |
|---|---|
| Package | `CLR-1.1.1.0-MP139.mpe1`, 33,993,504 bytes, 1,554 files |
| Extension GUID | `792449bb-88b9-4cd7-87fc-a303b3f24bdc` |
| SHA-256 | `26d2331cd774f80c2e522fb61b9b8beaefbbc92861fd37fca335eda032cac13b` |
| Version | 1.1.0.999 |
| Source | Original CLR 1.1.0.0 package (link_id=20) |
| Static audit | 315 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts |
| Client test | x64 and x86: `Main: Skin is CLR using theme Skin default`; Basic Home renders horizontal menu (Photos selected), clock and background; InfoService weather/RSS placeholders are unfilled because the legacy plugin is not bundled |

## Port changes

- Skin `references.xml` version raised from 1.1.0.0 to 1.4.0.0 so MediaPortal
  1.39 accepts CLR instead of falling back to Titan.
- Added minimal `common.overlays2.xml` and `common.window1.xml` include stubs
  for legacy plugin window XMLs.
- Mapped unknown font names (`dingbats`, `font101`, `font28`) to existing CLR
  fonts; bundled CLR fonts are installed to `%Fonts%`.
- Copied available missing textures from the 1.39 reference skins and mirrored
  skin-root textures into `Media\`; remaining unresolved names are
  plugin-provided or legacy plugin window assets.
- Included default `%Config%\CLR.xml`.
- Legacy bundled plugins (FanartHandler, XFactorMusicInfo, SkinTranslations)
  and `CLRMenuEditor.exe` are omitted; existing 1.39 installations are used.

- Legacy `<type>togglebutton</type>` controls mapped to `<type>button</type>`
  (unknown control in 1.39).

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`CLR-1.1.1.0-MP139.mpe1`, then select **CLR** in the skin settings.

Origin and licence: see `NOTICE.md`.
