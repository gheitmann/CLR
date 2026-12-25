# CLR for MediaPortal 1.39

Unofficial port of the **CLR** (2Level) skin (1.1.0.0 by cul8er) to MediaPortal
1.39, x86 and x64. CLR is a 1280x720 skin with its Basic Home menu and plugin
window skins.

## Status

| Item | Value |
|---|---|
| Package | `CLR-1.1.3.1-MP139.mpe1`, 49,261,872 bytes, 2,081 files |
| Extension GUID | `792449bb-88b9-4cd7-87fc-a303b3f24bdc` |
| SHA-256 | `e7ff219d45be5a13b1c981974090c264fd62053b54f3084a27404acccdda8e07` |
| Version | 1.1.3.1 |
| Source | Original CLR 1.1.0.0 package (link_id=20) |
| Static audit | 510 skin XML files, 0 parse errors in 194 added plugin layouts, 1 unresolved import `common.overlay.xml` (not carried by CLR; no runtime skin error) |
| Client test | x64 and x86 portable clients, skin package alone: 56/56 plugin windows open, 0 skin errors; 3 plugins log missing control ids from CLR's own older layouts (MPEIPlugin, MyPrograms, ShowTimes) |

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
- Basic Home/common time: replaced retired InfoService weather/feed placeholders with
  WorldWeather and WorldNews properties.
- Plugin ownership: 527 plugin layouts and media (from 50 plugin packages, 599
  entries for CLR: 15 already present, 57 divergent existing files kept) are now
  shipped by the skin package. `movingpictures.xml` and `TVSeries.xml` adopted
  the plugins' invisible compatibility stub controls; the CLR designs were kept.
  Plugins that still log missing control ids against CLR's own older layouts keep
  their own layouts until the skin layouts define those controls.
- 1.1.3.1: `myEmulators.xml` carries the invisible MyEmulators compatibility
  stub control 9 (`headerText`) from the plugin layout; MyEmulators no longer
  logs a missing control id for CLR.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`CLR-1.1.3.1-MP139.mpe1`, then select **CLR** in the skin settings.

Origin and licence: see `NOTICE.md`.
