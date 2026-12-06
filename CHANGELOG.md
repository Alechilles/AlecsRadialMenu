# Changelog

## Unreleased

- Added Hytale Update 8 support: one jar now runs on Hytale `0.7.x` and `0.8.x`. Support for Update 5 and Update 6 (`0.5.x` and `0.6.x`) is dropped.
- Fixed the translation keys for the example item and the example NPC name, which the server could not find.

## 2.0.5 - Update Checker Compatibility Hotfix - 2026-10-13

- Added the CurseForge project ID to the plugin manifest so update checkers can identify the project without a manual mapping.
- Configured the same project ID for Gradle manifest generation.

## 2.0.4 - Hytale 0.7 Compatibility Hotfix - 2026-10-13

- Added Hytale Update 7 compatibility, including stable `0.7.0` and the `0.7.0-pre.4` pre-release, while retaining Update 5 and Update 6 support.

## 2.0.3
- Removed 106 unused legacy, experimental, duplicate-state, and full-wheel UI textures. The built-in wheel now ships eight normal slices, eight hover slices, and one center texture.
- Disabled vector and custom color rendering until Noesis UI is available. Old `Vector` values fall back to the default texture mode, and custom texture folders remain supported.
- Reused each built-in normal slice for the pressed state. Hover uses a separate, clearly brighter texture.

## 2.0.2
- Confirmed stable Hytale `0.6.0` support with the declared server range `>=0.5.0 <0.7.0`.

## 2.0.1
- Removed automatic selection and execution chat messages so menu actions only show configured feedback.
- Updated the bundled mod and telemetry consent icons to use Alec's Radial Menu branding.
- Expanded declared Hytale Server compatibility to `>=0.5.0 <0.7.0` and aligned the build and manifest values.

## 2.0.0
- Added NPC-opened radial menus with target-aware options for state changes, named instruction results, and registered Java actions.
- Added the `OpenRadialMenu` NPC action and the consuming `RadialMenuResult` sensor, with shipped NPC role and menu examples.
- Added target-aware NPC methods and handlers to the public Java API.
- Added availability rules that keep NPC-only options visible but disabled when no valid NPC target exists.
- Added asset-editor tooltips for radial menu configuration fields.
- Added a complete wiki for installation, menu authoring, NPC integration, Java API use, compatibility, and troubleshooting.
- Added an Ice Staff interaction to the basic example menu.
- Updated NPC integration for the Hytale Update 6 API and declared the required NPC states.
- Fixed NPC menu boundary handling, deferred builder-context validation, localized interaction prompts, and qualified NPC hint keys.
- Migrated builds to the shared Gradle workspace and moved release publishing to the central local publisher.

## 1.0.0
- Fixed armed radial interactions failing because their active Hytale interaction context was used after its tick ended.
- Added native `RunInteraction` radial options that can execute Hytale `RootInteraction` assets immediately or arm them for the radial item's next primary click.
- Moved the telemetry descriptor to `Server/Telemetry/project.json`, updated it to the current stats descriptor schema, and removed dev endpoint overrides so Alec's Telemetry uses its default hosted endpoint.
- Fixed the Git Bash Maven wrapper to resolve Java from `JAVA_HOME` or `PATH` instead of a removed JDK installation.
- Added project licensing information.
- Added project icons for distribution pages.

## 0.2.0
- Added configurable radial menu visuals, including texture-set prefixes, geometry, state colors, labels, and texture/vector render modes.
- Added the default texture wheel with aligned Figma-exported slices, focused hover textures, cropped client-side hover hit targets, and a matching center panel.
- Added menu catalog validation coverage for visual configuration and texture completeness.
- Added HStats integration and asset-pack coordination support.
- Added a telemetry consent icon and stats descriptor so Alec's Radial Menu can opt into hosted usage summaries through the shared telemetry consent flow.
- Updated the example radial menu to use the new default texture wheel with practical starter commands.
- Updated hosted telemetry stats routing to the current Alec telemetry ingest endpoint used by the shared rollout.
- Fixed Hytale Update 5 compatibility for JOML vectors and player messaging.
- Fixed default wheel label alignment around the slice centers.
- Fixed the close button layout so its full visible area can hover and click.

## 0.1.0
- Initial standalone radial menu module.
- Added `RadialMenuConfig` asset family with asset-key menu IDs.
- Added `RadialMenuInteraction` item interaction (`OpenMenu`, `ExecuteSelected`).
- Added `RadialMenuApi` for API open/execute and custom action handler registration.
- Added built-in actions `ExecuteCommand` and `InvokeRegisteredAction`.
- Added two execution modes (`SelectAndArm`, `SelectAndRun`) with per-binding override support.
