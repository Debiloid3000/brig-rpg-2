# BRIG GameMenu input and localization handoff

## Status

Implementation is committed on `fix/legacy-gamemode-menu-input-localization`, based on
`feature/legacy-gamemode-foundation` at `51d3c6bf55cbeb0f4432be3cbacd1480a2eac83d`.
The original source branch is unchanged.

Code/build/test changes are present through commit
`7187e2fdbe0d7a2f9f7862429c3481bd7c690a65`. GitHub Actions CI was observed running
for that commit; record the final job conclusions after they complete.

## Reported symptom

The Half-Life main GameMenu displayed raw localization keys such as
`#BRIG_GameMenu_Play` and `#BRIG_GameMenu_Multiplayer`. The two BRIG entries did
not open the custom BRIG menu, while stock GameUI entries such as Options, Load
Game, and Quit continued to operate.

## Findings

1. The source branch stores the active menu definition and both language catalogs
   under `_folder/brig/resource/`: `gamemenu.res`,
   `gameui_english.txt`, and `gameui_russian.txt`.
2. The Visual Studio client post-build event previously copied the client DLL,
   its PDB, and `network/delta.lst`, but did not copy those three GameUI resources
   into `BRIG_GAME_DIR/resource`. A developer build could therefore update the
   client DLL while leaving the installed menu definition/localization files stale.
   The release packager already includes the audited `_folder/brig` resources.
3. The two GameMenu callbacks were registered during exported `Initialize()`,
   unlike the rest of the client/HUD command registration lifecycle. They are now
   registered from `HUD_Init()` alongside the ordinary HUD/client commands.

## Changes made

- `cl_dll/cdll_int.cpp`: moved `brig_menu_play` and
  `brig_menu_multiplayer` registration from `CL_InitClient()` to `HUD_Init()`.
- `projects/vs2019/hl_cdll.vcxproj`: both Debug and Release client post-build
  events now copy `gamemenu.res`, `gameui_english.txt`, and
  `gameui_russian.txt` from the repository resource folder to the installed
  mod's `resource` directory. The existing `BRIG_GAME_DIR` guard still controls
  whether automatic installation occurs.
- `tests/test_gameui_menu.py`: added regression checks for HUD_Init command
  registration, both locale catalogs' top-level GameUI/BRIG keys, and resource
  synchronization from both client build configurations.
- `BUILDING.md`: documented the additional post-build resource copy.

## Build/install path

For an unpacked Steam Half-Life install, set `BRIG_GAME_DIR` to the actual
`Half-Life/brig` directory before building the client project. Build Win32
Debug or Release with post-build events enabled. The following installed files
must be refreshed from the repository:

```text
Half-Life/brig/resource/gamemenu.res
Half-Life/brig/resource/gameui_english.txt
Half-Life/brig/resource/gameui_russian.txt
```

The CI release packaging command deliberately disables post-build installation;
the ZIP packager instead stages the complete audited `_folder/brig` tree, so the
resources are included in the release archive.

## Verification still required

- Confirm GitHub Actions Win32, Linux-x86 GCC, Linux-x86 Clang, and Asset integrity
  jobs reach successful conclusions for the code revision.
- On a real `steam_legacy` Half-Life installation, verify the BRIG Play and
  Multiplayer GameMenu items open the custom menu by mouse and keyboard.
- Verify Russian and English GameUI labels resolve, then test the inner BRIG page
  buttons, Options, Load Game, and Quit.

A real graphical Steam Half-Life smoke test was not performed in this workspace.
Do not mark the menu runtime-verified until that manual check is complete.

## Continuation point

Start from branch `fix/legacy-gamemode-menu-input-localization` and inspect the
latest CI results for commit `7187e2fdbe0d7a2f9f7862429c3481bd7c690a65`.
Do not reset or modify `feature/legacy-gamemode-foundation`; it is the unchanged
source branch for this fix.
