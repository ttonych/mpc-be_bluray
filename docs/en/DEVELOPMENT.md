# Development and maintenance

[Русский](../ru/DEVELOPMENT.md) · [Project overview](../../README.md)

Repository rules: [AGENTS.md](../../AGENTS.md). Priorities and pending release
checks: [ROADMAP.md](../../ROADMAP.md).

## Layout and versions

MPC-BE source and its upstream Git history stay at the repository root.
The `bluray` folder holds integration build tools, probes, local patches and
[pinned versions](../../bluray/versions.json). Downloaded libbluray source and
build dependencies are ignored, generated files. There is no separate libbluray
fork repository at this stage.
The `bluray/ports/libudfread` vcpkg overlay uses VideoLAN's official 1.2.0 release
archive and its published SHA-512, because GitLab's generated archive can return
an HTML bot challenge. It retains the pinned vcpkg port's MSVC patch; the library
version is unchanged. The port's MIT notice is in `bluray/ports/LICENSE.txt`
and is included in the player package as `licenses/vcpkg-port.txt`.
Reconsider a separate library repository only if the maintained changes need
to serve another player, such as a future MPC-HC integration.

The current base is upstream **1.9.1**, commit
`d2c7b28a22ffe5ddd72632c9076d594ac6d2178f`. The first fork version is
`1.9.1-bluray.1`; another release on that base becomes `1.9.1-bluray.2`, and a
release on a new base starts at, for example, `1.9.2-bluray.1`.
The current source uses `1.9.1-bluray.7` in the title, About dialog and EXE
product version. The published first-release ZIP retains its original version.
`include/BlurayVersion.h` and `bluray/versions.json` must agree; the build and
packager check this. Numeric upstream file versions are retained for resource-DLL
compatibility. Update checks read this fork's published releases, including prereleases.
The repository name is `mpc-be_bluray`; the display name is **MPC-BE
Blu-ray**, identified as an unofficial modification. The former `1.9.1 dev` base
has been replaced by the official release; the fork version has no `dev` suffix.

Use `main` for reviewed, tested code, with short `feature/`, `fix/` and `update/`
branches. A permanent develop branch is not needed. The source repository is
public. The current prerelease is [1.9.1-bluray.7](https://github.com/ttonych/mpc-be_bluray/releases/tag/1.9.1-bluray.7).

## Branches and release flow

Work locally on the appropriate short branch, run relevant tests, then send the
prepared changes as a PR. Review the diff and passing checks before merging into
`main`; delete the merged branch afterward. Branch protection requires PRs and
a passing `source-check`, including for administrators. Force pushes and branch
deletion are disabled. A second person's approval is not required.

The release sequence is:

1. Develop and test locally, review the PR, then merge into `main`.
2. Run the full Actions build manually for the chosen commit in `main`, using
   the same build scripts as local development.
3. Create a draft Release for that exact commit, with the resulting ZIP, SHA-256,
   component versions and English/Russian release notes. Leave the Release
   unpublished until validation is complete.
4. Test that cloud-built ZIP with madVR, HDMV, BD-J and a clean portable profile.
5. Publish the same ZIP and checksum, with its matching source tag. Do not rebuild
   or substitute files after testing; any change requires another candidate check.

The current workflow only uploads Actions artifacts. Draft creation and publication
are separate release steps and are not automated by the build workflow.
Download and preserve the ZIP and its checksum before the artifacts' 14-day
retention expires. Public releases use cloud-built binaries; local packages
remain for development and diagnosis.

## Local build

Prerequisites:

- Windows x64, Git, PowerShell 7 (`pwsh`), Python 3.13 and `7z` on PATH.
- Visual Studio 2022 with Desktop development with C++, MSVC v143, ATL/MFC and
  Windows SDK `10.0.19041.0` (or explicitly pass an installed SDK to the build script).
- JDK 21 containing `bin/javac.exe`, for compiling libbluray's Java classes.
  Playback only needs the JRE described in the [user guide](USAGE.md#java-for-bd-j).

Clone this fork using its GitHub clone URL, then run these commands from its root.
Set `$jdkRoot` to your JDK folder; the example path is only a placeholder.

```powershell
git submodule update --init --recursive
git config core.hooksPath .githooks
$jdkRoot = 'C:\Java\jdk-21'
./bluray/tools/prepare-dependencies.ps1
./bluray/tools/build-libbluray.ps1 -DependencyRoot "$PWD/bluray/build/vcpkg_installed/x64-windows"
./bluray/tools/build-bdj.ps1 -JavaHome $jdkRoot
./bluray/tools/test-components.ps1 -JavaHome $jdkRoot
./bluray/tools/build-player.ps1
```

Dependency preparation downloads the pinned MPC-BE GCC/MSYS toolchain and builds
the vcpkg manifest at its pinned baseline. Existing vcpkg checkouts with another
revision are rejected. The libbluray and Ant source archives have checksum checks.
Python build packages are pinned in
[requirements-build.txt](../../bluray/tools/requirements-build.txt).
See the retained [upstream build instructions](../Compilation.txt) for context;
the commands above are the entry point for this fork.

`build-player.ps1` supports `-SdkVersion`, `-ToolchainRoot` and `-RuntimeDirectory`.
An existing toolchain can also be supplied through `MPCBE_MSYS`. All paths are
local configuration; do not commit a machine-specific environment file.

| Output | Location |
| --- | --- |
| libbluray DLL, JARs and probes | `bluray/out/libbluray-1.5.0-x64` |
| Player and Russian resource DLL | `bluray/out/mpc-be-bluray-x64` |
| Player build log | `bluray/diagnostics/logs/player-build.log` |
| Player intermediate files / symbols | `_bin` |
| Test results and fixtures | `bluray/build` and `bluray/diagnostics` |

Existing player INI files are retained by the build. Default builds set
`BlurayPortableTest=true`: an isolated INI profile with first-run import.
`build-player.ps1 -StandardProfile` uses the ordinary MPC-BE profile policy for
future standard distribution; the portable test packager rejects that mode.
It is not the mode used for the initial public test package.

## Checks and packaging

`test-components.ps1` runs the synthetic C++ checks, native/Java patch regression suites,
HAVi and UHD/HD video-size tests against the built JAR, and publication-checker
tests. It needs no disc.
Disc-specific probes include `test-mouse-submenus.ps1 -Disc 'V:\'` for Baby Boom
and `test-menu-background.ps1 -KingdomDisc 'V:\'` for The Kingdom. Use the matching
disc; these are not generic disc validators. `test-hdmv.ps1 -Disc 'V:\'` exercises
HDMV navigation. Logs and generated fixtures remain local.

Playback checks must use **madVR**, the renderer this integration was adapted for.
Check an HDMV and a BD-J disc: introduction/stills, menu selection, film start,
track selection, top/pop-up menus, chapter keys, window scaling and disc changes.
Include a fresh portable profile and both interface languages when changing UI
or import code. Component tests alone cannot verify visible video, audio or HDR.

To check audio, select MPC Audio Renderer in WASAPI exclusive mode. On a disc
with menu audio and a separate intro, start the feature from the menu, let the
intro finish, then return to the menu from the feature. At each step, check
for sound before selecting any track manually and confirm MPC Audio Renderer
is in the filter list. The `audio_selected` event only confirms stream selection
in the splitter.

For a public candidate, review and commit the source, rebuild, then package:

```powershell
python bluray/tools/check-public-tree.py
python -m pip install --require-hashes -r bluray/tools/requirements-package.txt
python bluray/tools/test-package-docs.py
python bluray/tools/package-player.py
```

For local experiments only, `package-player.py --allow-dirty` accepts a build
marked with uncommitted changes and adds `-local` to its name. Packages go to
`bluray/out/packages`; existing archives are not overwritten. The packager checks
program hashes, selects an explicit program file set and creates a clean INI.
Java, madVR, personal profiles, disc data, logs and debugging symbols are excluded.

The packager renders the overview, user guide and changelog in both languages
as offline HTML from the same Markdown sources. Local links and anchors are
validated; maintainer-only documents link to the exact build commit on GitHub.
`Readme.html` and `Readme.ru.html` are the entry points. The pinned renderer is in
`requirements-package.txt`. Use `--output-dir` for a separate output folder.
Source changes after a clean build are rejected; rebuild the reviewed commit.

## GitHub Actions

- [Quick checks](../../.github/workflows/bluray-checks.yml) run on pull requests
  or manually. They check publication inputs and the checker itself, authored
  Markdown links/examples, and the fork's RU/EN resource IDs, format arguments
  and dialog controls. Translation quality and visual layout still need review.
  Run `python bluray/tools/check-docs-and-resources.py` for the same documentation
  and resource checks locally.
- [Full build](../../.github/workflows/bluray-build.yml) runs only when manually
  requested, on `windows-2022`. It builds native libbluray, Java components,
  component tests, MPC-BE and Russian resources, then uploads a ZIP and checksum.
- Ordinary pushes do not start a full build. Develop and test locally, then
  request a release candidate after the reviewed changes are merged into `main`.
- The workflow has read-only repository permissions and does not publish a
  GitHub Release. Artifacts are retained for 14 days.

Actions are pinned by commit. Dependency downloads, the vcpkg baseline and build
versions are pinned separately. This does not claim bit-for-bit reproducibility.
The JDK bootstrap downloads the exact Temurin 21.0.12.1+1 archive and checks its
SHA-256; `setup-java` cannot parse this four-part version.

The [first successful hosted build](https://github.com/ttonych/mpc-be_bluray/actions/runs/35601595821)
compiled the dependencies, libbluray, both JARs, MPC-BE and Russian resources,
passed the component tests and packaged commit
`c11fe3ba13a6588616091b1f58b92e2c138c3c05`. The downloaded ZIP's SHA-256,
all 36 file entries and clean portable profile were verified. This historical
Actions candidate was not published; its playback was not validated.
Its SHA-256 is `a67afb8c037f21b8d10abb2be9576f990c83872aea3389ff90f4de586cf42e2b`.
The published build and its validation are recorded below.

## First published prerelease

[Build 35619821494](https://github.com/ttonych/mpc-be_bluray/actions/runs/35619821494)
completed on 2026-09-21 for commit
`c6710779318cc73b2679ad7f79b5e3ae767dd41e`. It includes the separate menu audio
and bounded file-read recovery fixes. Compilation, component tests and packaging
passed. The downloaded 43-file ZIP passed hash, exact file-set, clean-profile
and offline-link checks. EXE product version is `1.9.1-bluray.1`; player and
Russian resource numeric versions match at `1.9.1.16`.

SHA-256: `8a5b3f2a69b4c7be4f3205f442f0bf55aec6404c0ab449b7d482211d61ee5bc3`.

RU/EN first-run and About windows passed inspection. Setup cancellation preserved
the seed INI. Registry import left source values and key timestamps unchanged;
manual import from a synthetic INI retained preferences without changing its
source and cleared history and shared BD-J paths. Program files still match
the cloud manifest. Grand Prix reached its menu and started its separate audio
graph successfully. The tester confirmed this exact ZIP on A Knight’s Tale
(BD-J) and Baby Boom (HDMV): menus, film start and menu recall. Grand Prix also
passed menu music, pause/resume and film-start checks.

[Release 1.9.1-bluray.1](https://github.com/ttonych/mpc-be_bluray/releases/tag/1.9.1-bluray.1) was published on 2026-09-21
as a prerelease with this same ZIP and checksum. Its source tag resolves to the
build commit; public access and asset digests were verified.
The previous candidate from run 35607517684 passed A Knight’s Tale and Baby Boom
user checks but lacked the Grand Prix fixes and was not published.
This documentation update does not rebuild or replace the release ZIP.

## Second prerelease

[Build 36602524325](https://github.com/ttonych/mpc-be_bluray/actions/runs/36602524325)
completed on 2026-09-29 for commit
`06f315fc2d9056a175b859984773dccb59745bfd`, version `1.9.1-bluray.2`.
Local and cloud component tests, x64/Russian builds and publication checks passed.
The exact 45-file ZIP passed its checksum, manifest, clean-profile, license,
patch-provenance and offline-link checks. It was published on 2026-09-29 as
[prerelease 1.9.1-bluray.2](https://github.com/ttonych/mpc-be_bluray/releases/tag/1.9.1-bluray.2)
with bilingual notes, without rebuilding or replacing the validated ZIP.
Both public assets were downloaded without authentication and their hashes
verified; the source tag resolves to the build commit. These documentation
updates do not change the release files.

SHA-256: `8e0c4cc0c3398039e1c9b179a5ed32b53a1180d939bec245e063f1be3328e5ff`.

Separate copies extracted from this archive were checked with madVR 210 x64
and external Eclipse Temurin JRE 21.0.12.1+1:

- Streets of Fire: HDR HDMV menu colours, chapter selection, film start,
  popup and top-menu return.
- Baby Boom: opening the ISO directly, both introductory clips, main menu,
  film start and top-menu return. The image stayed mounted across playlists
  and was released on disc close; the pre-existing user mount was preserved.
- Casino Royale (2006): initial Blu-ray notice, BD-J menu, film start, popup
  and top-menu return. The loaded JVM came from the test player's `jre` folder.
- RU/EN first-run screens and default profiles; Java settings with found,
  running and missing-runtime states, manual selection and the restart notice.
  The English manual choice persisted, while cancelling the Russian change
  preserved automatic discovery. First-run completion persisted in both profiles.

Program hashes still matched the archive after testing. Source registry values
and key timestamps remained unchanged; test players and their ISO mounts were
closed. The original crash disc, full-film playback, all-disc compatibility,
stereoscopic output and broader HDR accuracy were not revalidated in this run.
The reader fix also has 320 guarded-read cases and prior local disc checks;
those remain distinct from this archive's playback evidence.

## Third prerelease

[Build 42634398294](https://github.com/ttonych/mpc-be_bluray/actions/runs/42634398294) produced the portable x64 ZIP for commit
`d1b36d8650db1486947a1e5187470d2eb32e9317`. Both public assets matched the
tested downloads and the tag resolved to the build commit on 2026-11-09.
The ZIP SHA-256 is `a576e437f62e99e29f71fc0f0707e8b0522e7cf701eec4904c9d258598aa41d6`.

The 45-file archive passed manifest, clean-profile and offline-link checks.
First-run setup completed in Russian and English on separate extractions.
With madVR and the internal D3D11 native decoder, the player started each
feature from the disc menu, opened the pop-up and returned to the top menu.

| Disc | Native connections on one device | Interior seek-bar marks matching the playlist |
| --- | ---: | ---: |
| The Outpost (HDMV) | 8 | 16 of 16 |
| Memoirs of a Geisha (BD-J with Temurin 21 x64) | 5 | 15 of 15 |

Playback state and navigation logs confirmed the transitions. Captures of the
seek bar confirmed the marks during feature playback and their absence in the
top menu. Testing covered short playback samples on one graphics adapter.

## Fourth prerelease

[Build 42995633999](https://github.com/ttonych/mpc-be_bluray/actions/runs/42995633999) produced the portable x64 archive for commit `5ea941fb0d42c9a307937cc3cdb5475f58a30488`.
The public ZIP and checksum matched the tested draft. ZIP SHA-256 is `460a00278b76b40f875ca1864478a596848d314c3d40f792eff4e2f2705fffdb`.

The 45-file archive passed manifest and offline-guide checks. First-run setup completed in Russian and English on clean profiles.
With madVR and history enabled, the same player reopened the same playlist path after a switch from *Anyone but You* to *The Outpost*. The seek bar and the history entry both showed the second title. The published .3 build kept the first title under the same conditions.

BD-J startup with Java 21, the first menu playlist and direct feature playback were checked on *Anyone but You*. On *The Outpost* (HDMV), the player started the feature from the menu, opened the pop-up and returned to the top menu. The timeline matched all 16 interior chapter marks. Testing covered short playback samples.

## Fifth prerelease

[Build 43189486550](https://github.com/ttonych/mpc-be_bluray/actions/runs/43189486550) built commit `b42b8d4d9e11ffb04b4cf97eba99e63e7eff9f10`. The public ZIP and checksum matched the validated draft assets. ZIP SHA-256 is `3fc26ef136305cebc6f7650feab5aa528d75b8e3de6ad7a8e47181b97d4d5967`.

The 47-file archive passed manifest and offline-link checks. First-run setup passed in clean Russian and English profiles. The container repaint regression passed against the packaged JAR.

Both original ISO images were opened as read-only BDMV folders. On *Anyone but You* with madVR and Java 21, the panel cleared after three chapter choices from the top menu and one from the pop-up. On *The Outpost* (HDMV), the feature started, the pop-up opened and navigation returned to the top menu. All 16 interior timeline marks matched the chapter positions on each disc. Reopening the same playlist path after switching discs updated the title in the player and in history. These checks used short playback samples.

## Sixth prerelease

[GitHub Actions build 46141933694](https://github.com/ttonych/mpc-be_bluray/actions/runs/46141933694) built commit `8c39171a03c373f9554cd72ff2dc56b2764373c5`. The public ZIP and checksum matched the two draft assets tested before publication. ZIP SHA-256 is `0bb5474e06ad1dbbf5f524c353ecbd9a74727b767b4b09c59b956015639a3029`.

All 49 archive entries, their manifests, offline links and clean RU/EN first-run profiles were checked. The packaged core JAR passed the UHD, HD, unknown-format and HAVi tests. With madVR and Java 21, *One Night Only* UHD completed three feature starts and three returns to an interactive top menu. Chapter 2 of 21 opened at 00:04:52. On *Baby Boom* (HDMV), the film, pop-up menu and top-menu return worked with madVR.

## Seventh prerelease

[GitHub Actions run 48947231174](https://github.com/ttonych/mpc-be_bluray/actions/runs/48947231174) built commit `779bfb2364018defd7ba81c61321c09c31ac4094`. Both public downloads matched the draft assets tested before publication. The ZIP SHA-256 is `ad9fc42b90808ab09f00c832d5b844fa9e1202d1b186c53dcf6b168a20ea4675`.

On *Gladiator* UHD (BD-J), choosing the extended edition in `.6` switched the player to DirectSound during Ridley Scott’s introduction. The audio session became inactive. With `.7`, madVR and Java 21, MPC Audio Renderer stayed connected and the exclusive WASAPI session was active in the top menu, in the 29.49-second introduction, in the feature and on return to the menu. The feature started automatically without using `AUD`.

The test device did not expose exclusive-mode signal levels to the Windows session meter. A separate shared-mode run measured a nonzero signal in all 137 samples taken near the start, middle and end of the introduction.

On *Baby Boom* (HDMV), a read-only ISO view with preloaded menu files passed the feature, pop-up menu and top-menu return checks with madVR. All 49 ZIP entries, offline links and clean Russian and English first-run profiles passed verification. The packaged core JAR passed the video size, container repaint and HAVi toggle tests.

## Updating MPC-BE

Keep `origin` for this fork and `upstream` for the original MPC-BE repository.
Preserve upstream history and merge a selected official release tag into an
`update/` branch. Do not replace the repository with a snapshot of upstream files.
For example, use `update/mpc-be-1.9.2` when adopting that release. Do not auto-merge
upstream releases or advance the base without local playback validation.
Update submodules to that tag's recorded revisions, resolve integration changes,
and update `bluray/versions.json` and both language changelogs.

Check the native version resources, package name and `update_revision.cmd`.
The revision script intentionally selects numeric upstream tags, excluding
hyphenated fork tags, so a fork tag does not break upstream revision parsing.
Run local tests and playback checks, review the PR, then merge the tested change
to `main`. Build and test the cloud candidate before tagging a public release.

## Updating libbluray

Still-menu primary audio uses `bd_read_mpls` and the pinned 1.5.0
`mpls_data.h` / `uo_mask_table.h` headers under `include/libbluray/bdnav`.
These are unmodified upstream headers, including their license notices. Their
structure layout is not a stable public ABI: review it when changing libbluray.
The player accepts only the pinned library version. The original STN entries
are needed because 1.5.0 title info repeats the first stream’s subpath ID and
does not expose the subclip ID. No additional library patch is required.

Use a separate `update/libbluray-<version>` branch and a reviewed PR, following
the same local-first process as MPC-BE updates.

The [local patches](../../bluray/patches/README.en.md) have base/result hashes
and regression tests. They have not been submitted to or accepted by upstream.
Before changing libbluray, check whether upstream has fixed the original cause.
Remove a patch only after its regression test passes without it, or port it
deliberately to the new source and review the changed behavior.

Update the source archive/hash, patch manifests, vendored API headers and versioned
paths/names in build scripts, the package allowlist and Java integration. Use
`rg '1\.5\.0' bluray include/libbluray src/apps/mplayerc` to locate version-specific
references. Rebuild DLLs and both JARs together, run patch/HAVi/component checks,
then repeat HDMV and BD-J playback checks. Refresh licenses and dependency pins
when required. Never use patch `--export` merely to silence an unexpected hash error.

## Publication and personal data

The pre-push hook runs `check-public-tree.py` when enabled by the local Git config
above. The checker scans new working files and introduced Git blobs, including
content removed by later commits. It detects common secrets, local paths and
unwanted artifacts; it cannot prove that all text is anonymous.

Review new commits and their author name/email before pushing. Use the intended
public identity, for example a GitHub noreply address. Keep profiles, logs,
screenshots, disc files, Java runtimes, private saves and machine paths out of
commits. Preserve upstream author attribution and license notices.

Before a release, check the version label, packaged documentation and proposed
history, run the cloud build and test its ZIP. Publish
the tested package with its checksum and matching source tag as a prerelease.
Keep English and Russian instructions/changelogs synchronized.
