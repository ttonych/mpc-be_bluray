# Fork changelog

[Русский](../ru/CHANGELOG.md) · [Project overview](../../README.md)

This file covers this fork. The original MPC-BE history remains in
[Changelog.txt](../Changelog.txt).

## 1.9.1-bluray.7

- Fixed missing audio when switching from a Blu-ray menu to an intro or feature
  and when returning to the menu with MPC Audio Renderer in WASAPI exclusive mode.

## 1.9.1-bluray.6

- Fixed the UHD video size reported to BD-J applications, preventing a null-size
  error when a disc menu sets the video region before UHD playback.

## 1.9.1-bluray.5

- Fixed the BD-J scene-selection panel remaining over the film when a chapter
  starts playing.

## 1.9.1-bluray.4

- Fixed the seek bar showing the previous Blu-ray’s title when a new disc used
  the same drive and playlist number. The current disc supplies the title for
  menu playback and direct playlist playback even when history is enabled.

## 1.9.1-bluray.3

- Fixed a madVR crash when a Blu-ray menu switched playlists with the internal
  decoder in D3D11 native mode. MPC-BE keeps the renderer when the next
  playlist opens in the same video window.
- In D3D11 native mode, keep the internal decoder’s device, immediate context
  and synchronization mutex alive across playlist changes on the same adapter.
  Each playlist negotiates its own codec, output format and decoding surfaces.
- Verified chapter marks on the feature timeline and documented how to restore
  them in an existing profile. The fresh portable profile enables them by default.

## 1.9.1-bluray.2

Base: official MPC-BE 1.9.1; libbluray 1.5.0 with local `mouse-page-v1`,
`playmark-seek-v1` and `bdj-toggle-v1` patches. See the release notes for
publication status and validation of the cloud-built ZIP.

- Preserved explicitly selected Blu-ray settings when their translated label
  matches the default, including the Russian unlimited viewer-age preset.

- Corrected faded HDMV menu graphics on HDR Blu-ray discs. Indexed menu colours
  now use the associated video's BT.2020/PQ conversion for the madVR bitmap OSD,
  including palette updates and transitions between SDR and HDR clips.

- Fixed a buffer overrun when one read spans three or more playlist files.
  Short Blu-ray startup clips could corrupt memory and crash playback or Java.
  Added guarded regression coverage for reads across multiple files and EOF.

- Simplified Java settings to show the found or running version and folder.
  Added portable `jre` discovery and shared Java 21 x64/AWT validation for settings
  and disc startup. Manual selection takes priority; changing a running JVM
  requires restarting the player.

- Fixed missing BD-J menu graphics after a language change or return from the
  film when navigation seeks exactly to a playmark. libbluray now preserves
  all marks mapped to the packet at that position.
- Corrected an unsafe Windows process-state rewrite in a disabled compatibility
  hook, with error and buffer checks. The hook is not compiled into these builds;
  that correction does not explain or fix their observed Java crashes.
- Fixed premature unmounting of Blu-ray ISO images between playlists, which caused
  “File not found” after an introductory clip. The player now keeps its image
  mounted until the disc is closed.

## 1.9.1-bluray.1

Base: official MPC-BE 1.9.1; libbluray 1.5.0 with local `mouse-page-v1` and
`bdj-toggle-v1` patches. See the release notes for publication status and ZIP validation results.

- Added HDMV and BD-J menu navigation, adapted for use with the madVR video renderer.
- Added menu/top-menu controls, disc track selection, chapter marks and OSD.
- Added separately stored soundtracks for still menus, with volume and playback controls.
- Fixed a crash when retrying a failed read from a standalone media file; persistent
  read failures now return an error after one retry.
- Corrected mouse coordinates with letterboxing and added a restricted HDMV
  submenu return path for compatible menu authoring patterns.
- Added startup menu graphics and still-image handling; improved gallery timing,
  RLE validation, graphics lifetime handling and HDR menu brightness.
- Added disc-change detection, disc title updates and filtering of chapter marks
  in menus/background playback.
- Added Blu-ray settings tabs and a readable disc-data list, with reset and rename.
- Added external Java configuration; tested with Temurin JRE 21.0.12.1+1 x64.
- Added isolated portable profiles and optional settings import, with Russian
  and English interface resources.
- Added the fork version to the title, About dialog and EXE properties; update
  checks use this fork, including published prereleases.
- Added offline English/Russian HTML instructions to the ZIP.
- Added maintained libbluray patches, component tests, publication checks,
  manual GitHub Actions build configuration and bilingual documentation.

The tested video renderer is madVR 210 x64: update 210 applied over the base
madVR package. See the [user guide](USAGE.md#setup-and-madvr) for both downloads
and the installation order.

Local playback checks on the official 1.9.1 base: Baby Boom (HDMV) and Ford v
Ferrari (BD-J). Earlier development checks also covered selected BD/UHD/3D-disc
menus, stills and navigation; they are not a complete retest on this base.
The first GitHub Actions build passed compilation, component tests and package
integrity checks. Playback validation belongs to each specific release ZIP;
see its release notes.

Seamless playlist transitions, BD-Live, PiP playback and full stereoscopic output
validation remain outside this release's completed work. See the
[current limits](../../README.md#current-limits).
