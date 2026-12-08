# Hook Inventory — Random Treasure Drop

## Plugin metadata

| Field | Value |
|---|---|
| Plugin name | Random Treasure Drop |
| Plugin ID | random-treasure-drop |
| Release version | 1.1.47 |
| Inventory updated | 2026-12-08 |
| Source revision | Release runtime/config SHA-256 51c6ed8f5e859fdd407a2f3b8f6523b92683f8b0d009486de75d2b1295e74285 |
| D2R build(s) audited | D2R 3.3.93847; D2R 3.4.95032 (prior runtime validation) |
| D2RLoader SDK / Plugin ABI | SDK 0.5.0, ABI 5 |
| Audit status | Partial |

## Scope and method

Inspected src/plugin.cpp, src/native_drop_signatures.hpp, README.md, and CMakeLists.txt. The plugin installs one guarded native inline hook and calls validated native helpers directly. The shared mutex coordinates loose file installation and does not install an OS hook.

## Hook sites

| Site ID | Type | Target | Address / identifier | Operation | Guard / validation | Source reference | Notes |
|---|---|---|---|---|---|---|---|
| H-01 | Inline | DropTreasureClass | RVA 0x4404F0 | InstallInlineHook intercepts Treasure Class drops and applies configured bonus-drop rules | Executable-region check, expected hook bytes, and helper/layout signature checks; no explicit game-version gate | src/plugin.cpp — InstallDropHook | No hook-site changes from v0.1.43. |

## Known collision overlaps

| Other plugin | Shared target | Relationship | Evidence / notes |
|---|---|---|---|

None identified in the current inventory; this is not a compatibility guarantee.

## Audit notes

The expected native signatures and helper RVAs were originally validated against D2R 3.3.93847. D2R 3.4.95032 runtime logs from the prior compatibility update confirmed the hook installed and produced a bonus drop. The v1.1.43 installer has not been tested in game.

The 1.1.45 SDK and installation-token update does not change hook sites or native signatures. Installation checks were exercised in isolated fixtures; in-game validation of this build remains pending.

Release 1.1.45 source review: TOML installation completion and configuration mirroring add no native hook, patch, vtable, or OS input-hook targets. Hook-site changes since the previous release: none. Startup completion was checked in the testing environment; the existing native validation limits above still apply.

Release 1.1.45 review: no native hook, patch, vtable, or OS input/message hook targets changed. Existing validation limits remain applicable.

2026-12-06 optimization refresh: Indexes selected rules by Treasure Class row while preserving rule order, random rolls and table-revision checks. The interception-site table and native byte-contract sources were compared with the baseline and are unchanged. SDK 0.5.0 / ABI 5 retained by user decision. Live testing is pending.

ABI 5 migration (2026-12-06): source-owned hook sites and expected-byte witnesses are retained from this plugin's own baseline. Rebuilt for D2RLoader 1.4.0-beta. Existing audit limitations remain; in-game verification is pending.


Release preparation 2026-12-08: verified against the authoritative repaired source. Native profiles, assembly adapters, interception addresses and expected byte contracts are unchanged. Only the normal-probability Release build is distributed.
