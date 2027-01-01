# CLR for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/clr
- Original author(s): cul8er
- Licence: GNU General Public License (per the original extension listing).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **CLR** (2Level) skin (1.1.0.0 by cul8er) to MediaPortal
1.39, x86 and x64. CLR is a 1280x720 skin with its Basic Home menu and plugin
window skins.

## Status

| Item | Value |
|---|---|
| Package | `CLR-1.1.3.12-MP139.mpe1`, 49,264,777 bytes, 2,083 files |
| Extension GUID | `792449bb-88b9-4cd7-87fc-a303b3f24bdc` |
| SHA-256 | `788b146a721df19c23e407e6e5025f7bd3c049095b05f7e4cabfe59a79590392` |
| Version | 1.1.3.12 |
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
- 1.1.3.3: MPEIPlugin compatibility stub controls added to the Extensions layouts where the skin's older layout lacked the bound control ids (myextensions2.xml 9/10/11, myextensions2settings.xml 3, myextensions2info.xml 9); P4 sweep after standalone install into both portable clients: MPEIPlugin window 801 opens on all 21 complete skins x64 and x86 with 0 missing controls, 0 skin errors.
- 1.1.3.2: `myprograms.xml` adapted to the 1.39 MyPrograms layout contract: View-As is a menubutton (control 2), Switch View moves to the views menubutton (control 5), Refresh becomes control 4, and the window carries the invisible sort button stub (control 3). MyPrograms no longer logs missing control ids or button type conversion errors for CLR. P4 sweep after standalone install into both portable clients: MyPrograms window 3 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors.
- 1.1.3.1: `myEmulators.xml` carries the invisible MyEmulators compatibility
  stub control 9 (`headerText`) from the plugin layout; MyEmulators no longer
  logs a missing control id for CLR.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`CLR-1.1.3.3-MP139.mpe1`, then select **CLR** in the skin settings.

Origin and licence: see `NOTICE.md`.

## ShowTimes layout (1.1.3.4)

The skin now owns the ShowTimes layout: `tree/skin/CLR/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package. The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 1.1.3.4 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (1.1.3.5)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/CLR/MyFilms.xml` now has compat stub 2080 typed animation (GUIAnimation) instead of image, which MediaPortal logged as a type conversion error on window load. The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.1.3.5 rebuilt with the replaced layout member(s) (tree/skin/CLR/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.1.3.6)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/CLR/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/CLR: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.1.3.6 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## MyFilms detail layout compatibility (1.1.3.7)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 1.1.3.7 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (1.1.3.8)

Round-2 plugin layout fixes for MediaPortal 1.39: `hiddenmenu_tab_up.png`, `MyConnect4.xml`, `MyFrustration.xml`, `MyHexxagon.xml`, `MyYahtzee.xml`, `SleepControl.xml`, `common.facade.video.xml`, `movingpictures.common.facade.xml`, `mpNZB.xml`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 1.1.3.8 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MailTip footer buttons (1.1.3.10)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 1.1.3.10 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (1.1.3.11)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.1.3.11 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.

## MediaPortal 1.39 REVIEW baseline fixes (1.1.3.12)

MediaPortal 1.39 skin fixes.

* Add complete WorldWeather.xml layout (window 7977) with the contract controls and view panels bound to #WorldWeather.View / #WorldWeather.ConditionView, so Left/Right and Up/Down visibly switch views.
* File Explorer_main.xml: defaultcontrol 1 pointed at a non-existing control; set to the left file list (control 3).
* Package 1.1.3.12 rebuilt with the replaced/added payload members; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86).
