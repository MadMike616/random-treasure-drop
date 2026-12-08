# Build and compatibility

Version 1.1.47; author MadMike; MIT license.

This source uses official PluginSDK 0.4.0 at `0c9b99a032c88d6326f791b0b097eec80f943c4e` and Plugin ABI 5. Use that revision when building. Loader 1.4.1-beta is the compatibility target; required runtime services, native bytes and layouts are validated individually.

Build Release for Windows x64 using the plugin's documented toolchain and resource-generation steps. Keep existing configuration, saved orders, filters, notes, collection storage and character saves when updating. Configuration templates belong in source; generated default TOMLs and completion tokens are not install-package assets.

The release-preparation review found no additional worthwhile runtime optimization beyond the retained caching, bounded callbacks and prior tested repairs. No new behavior-changing optimization was added solely for this release. Native/OS interception sites are recorded in HOOK_INVENTORY.md.
