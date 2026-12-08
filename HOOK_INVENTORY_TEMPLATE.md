# Hook Inventory — <Plugin Name>

## Plugin metadata

| Field | Value |
|---|---|
| Plugin name | <Name> |
| Plugin ID | <Loader plugin ID> |
| Release version | <Version or Unreleased> |
| Inventory updated | <YYYY-MM-DD> |
| Source revision | <Commit hash, tag, or working-tree identifier> |
| D2R build(s) audited | <Build identifier(s), or Not validated> |
| D2RLoader SDK / Plugin ABI | <Version(s), or Not recorded> |
| Audit status | <Complete, Partial, or Unknown> |

## Scope and method

List inspected directories/files and plugin-owned native/OS interception sites: inline detours, CALL/JMP redirects, byte/NOP patches, vtable/shared-slot replacements, MinHook targets, and Win32 input/message hooks. Count ordinary SDK lifecycle/panel/draw/input callbacks only if they install/replace such targets; do not report helper function calls as hook sites.
In Address / identifier, use hex RVAs (RVA 0x123456), Signature: <stable signature name>, or Dynamic: <source symbol / discovery rule>. Use N/A only for targets without native addresses, e.g. Win32 hooks.

## Hook sites

Use one row per discrete target/site. For completed audits with no direct hooks, keep the table header and write “No direct hook sites found in the audit.” below it. If source is unavailable, write “Unknown — <reason>” below the table instead; never use the no-hooks statement for an incomplete audit.

| Site ID | Type | Target | Address / identifier | Operation | Guard / validation | Source reference | Notes |
|---|---|---|---|---|---|---|---|
| H-01 | <Inline / CALL / JMP / byte patch / NOP / vtable / shared slot / MinHook / Win32 input-message / other> | <Function, slot, API target, or message hook> | <RVA 0x... / Signature: ... / Dynamic: ... / N/A> | <What is installed or changed> | <Expected bytes, structure checks, state gate, or Not documented> | <Relative path + function/symbol> | <Optional collision or lifecycle detail> |

## Known collision overlaps

List only overlaps supported by the current source audit, naming the other plugin and shared target. If none: “None identified in the current inventory; this is not a compatibility guarantee.”

| Other plugin | Shared target | Relationship | Evidence / notes |
|---|---|---|---|
| <Plugin name or None> | <RVA, symbol, slot, or OS hook> | <Same entry / same bytes / possible shared channel> | <Source path or reason> |

## Audit notes

Record limitations, unverified builds, dynamic sites, external sidecars, and other maintainer details. If none, write “None.”
