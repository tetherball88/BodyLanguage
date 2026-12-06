# Changelog

All notable changes to TT BodyLanguage will be documented in this file.

## v2.4.3

### Faster Startup (Background Body Template Indexing) & MIT CommonLibVR Migration

### Changed

- **Asynchronous Startup Body Template Indexing** *(thanks to @27Bslash6, PR #6)*
  - Moved startup NIF/TRI body template parsing out of the synchronous `kDataLoaded` callback onto a below-normal-priority background worker thread, eliminating multi-second game startup stalls before reaching the main menu on large modlists.
  - Kept humanoid skin form discovery (`TESForm` scanning) on the main thread during `kDataLoaded` for safe compatibility with keyword distributors, while any actor evaluated before background indexing finishes continues to build its template on demand via the existing thread-safe cache.

- **SKSE Runtime & Compatibility**
  - Rebuilt `BodyLanguage.dll` against MIT-licensed `FatelessAI/CommonLibVR` with Address Library v5 support (covering Skyrim SE `1.5.97`, AE `1.6.x` / `1.7.x`, and VR).

## v2.4.2

### Hotfix: Exposure Prompt Inline Thoughts Compatibility

### Fixed

- **Fixed Exposure Prompt Tag & Formatting Conflicts (`0501_exposure.prompt`)**
  - Updated `0501_exposure.prompt` to explicitly specify `<internal_thought>...</internal_thought>` placement after the spoken line when SkyrimNet's inline internal thoughts (`allow_inline_internal_thoughts`) are enabled outside `thoughts` and `book` render modes.
  - Omitted the internal-reasoning instruction when inline internal thoughts are disabled (or in `thoughts`/`book` modes), preventing models from inventing non-standard reasoning tags that leak into spoken dialogue/TTS or producing malformed narration.

## v2.4.1

### Hotfix: Non-Playable Clothing Detection & Faster Startup Indexing

### Fixed

- **Fixed False Naked Detection on Non-Playable NPC Clothing**
  - Fixed a bug where NPCs wearing `Non-Playable` clothing or dresses with `0` armor rating (such as NPC-only outfit overhauls, SPID/unlootable dress distributions, and vanilla non-playable robes) were falsely reported as naked.
  - Distinguished real garments (via armor rating/type, standard clothing/armor keywords, ground world models, or named items with value/weight) from bare skin records, genital addons, and invisible utility items, and ensured worn-slot lookup skips ignored skin/overlay items rather than stopping on the first slot match.

- **Prevented Startup Indexer From Scanning Non-Playable Outfits & Creature Meshes**
  - Tightened startup humanoid body-skin indexing (`NifRingIndexer`) to exclude non-playable garments and unrelated creature races/meshes, reducing game-load initialization time on large modlists.

## v2.4.0

### Standalone Modder Public API (C++ & Papyrus), Optional SkyrimNet & Prompt Caching

### Added

- **Public C/C++ SKSE Plugin API (`SKSE_Source/include/BodyLanguageAPI.h`)**
  - Added a standalone, single-header C/C++ public API (`API v1`) loaded via `GetProcAddress` with pure C ABI POD structs and caller-owned buffers (safe across `/MT`, `/MD`, and MSVC toolsets, with `noexcept` + SEH boundary protection).
  - Exposes real-time 3D body measurements (`cm`), dimensionless anthropometric ratios, pregnancy and muscle-tone indices, all classified body-part size tiers, height, clothed/naked/beast-form/exclusion state, TNG/SOS genital metrics, natural-language descriptions, full/compact JSON exports, and cache invalidation.

- **Public Papyrus Native API (`Scripts/Source/BodyLanguage.psc`)**
  - Added native Papyrus global functions under `BodyLanguage` allowing any Skyrim mod to query body-part size tiers (`GetBreastSize`, `GetButtSize`, `GetThighSize`, `GetWaistSize`, `GetBellySize`, `GetArmSize`, `GetFrameSize`, `GetShoulderBreadth`, `GetChestSize`, `GetPhysiqueCondition`, `GetBodyPartTier`), measurements in centimeters (`GetBodyMeasurementCm`, `GetHeightScale`, `GetEstimatedHeightCm`), anthropometric ratios (`GetBodyRatio`, `GetPregnancyScore`, `GetToneIndex`), TNG/SOS genital info (`HasGenitals`, `GetGenitalSize`, `GetGenitalState`, `GetGenitalAddon`, `GetGenitalLengthCm`, `GetGenitalGirthCm`), full/short descriptions, JSON payloads, and cache invalidation (`InvalidateActorCache`).

### Changed

- **Standalone Mode (SkyrimNet Now Optional)**
  - `SkyrimNet` is no longer a hard requirement — when `SkyrimNet.dll` is not detected at `kPostPostLoad`, SkyrimNet decorator registration is skipped cleanly with zero overhead while the full C++ and Papyrus body-analysis APIs remain available to other mods.
  - Decoupled structured 3D geometry/classification caching from natural-language prose rendering so API queries share the thread-safe 15-second per-actor cache and skip prose generation unless a text description is requested.

- **Improved SkyrimNet Prompt Caching (`stable` Render Mode)**
  - Updated `0401_appearance_body_shape.prompt` and all `body_language` subprompts (`0001_body.prompt`, `0005_skin_features.prompt`, `0010_height.prompt`, `0020_genitals.prompt`) to support SkyrimNet's `stable` render mode and `stable_split` prompt caching, avoiding redundant re-rendering in `full` mode when `stable_split` is active.

## v2.3.0

### Body-Part Tiers Decorator & Recalibrated Genital Size Tiers

### Added

- **Structured Body-Part Classification Decorator (`ttlb_get_body_parts`)**
  - Added a new native SkyrimNet decorator `ttlb_get_body_parts(actor)` returning a JSON object (`{"valid": bool, "isFemale": bool, "breasts": "...", "butt": "...", "thighs": "..."}`) with the actor's cached classification tiers for downstream prompts and mod integrations.
  - Returns `{"valid":false}` for excluded NPCs and transformed beast forms.

### Changed

- **Recalibrated Genital Size Tier Cutoffs (`geometryThresholds.json`)**
  - Updated the default `XS`–`XL` length cutoffs (`xs_max_cm`: `14.2`, `s_max_cm`: `15.9`, `m_max_cm`: `18.4`, `l_max_cm`: `21.7`, `xl_max_cm`: `26.0`) to align more closely with standard TNG scale tiers (`0.80x`–`1.40x`), and updated `USER_CUSTOMIZATION.md` accordingly.

## v2.2.4

### Hotfix: SkyrimNet Background Thread Crash & Performance Fix

### Fixed

- **Fixed Access Violation Crash in SkyrimNet Background Callbacks**
  - Fixed a multi-threaded Access Violation (`Attempted to write memory at 0x9`) inside `ttlb_get_short_body_description` and other SkyrimNet decorators when multiple background worker threads evaluated nearby NPCs simultaneously after loading a save.
  - Replaced engine string-pool (`BSFixedString`) allocations, live shader smart-pointer refcount writes, and container-initializing inventory lookups with strictly read-only, thread-safe queries.
  - Synchronized RaceMenu (`SKEE`) morph queries, uncached actor evaluations, and on-demand normal-map/mesh decoding to eliminate post-load cache stampedes, and added hardware exception (`SEH`) boundary protection across all SkyrimNet callbacks.

## v2.2.3

### Hotfix: Startup Hang Fix for Custom Race Mods

### Fixed

- **Fixed Infinite Loading Screen Hang with Custom Race Mods**
  - Fixed an infinite loop during game startup and runtime evaluation when mods (such as custom follower or custom player race mods) define races with self-referencing or cyclic `Armor Race` (`RNAM`) or face-template (`TPLT`) records.
  - Optimized startup humanoid body-skin scanning for faster initialization on large modlists.

## v2.2.2

### Hotfix: Child NPC Explicit Exclusion

- **Excluded Child NPCs from All Body Prompts**
  - Child NPCs are now automatically excluded from the `Body shape` prompt section and all subprompts (body state, skin features, height, and anatomy) in addition to 3D mesh evaluation.

## v2.2.1

### Hotfix: Female Genital Detection Fix

### Fixed

- **Fixed False Male Genital Descriptions on Female NPCs**
  - Fixed a bug where naked female NPCs without a genital addon equipped could falsely receive a male genital description.
  - Prevented female characters from being assigned genital descriptions from unequipped items carried in their inventory.
  - Improved 3D mesh filtering to prevent non-genital meshes from being misidentified during anatomy evaluation.

## v2.2.0

### Beast Form Support, Dynamic Anatomy Evaluation, NPC Exclusions & Accurate Height Detection

### Added

- **Werewolf, Vampire Lord & Werebear Descriptions (`BeastParts.json`)**
  - Added dedicated full and short body descriptions for characters transformed into **Werewolves**, **Vampire Lords**, and **Werebears**, with distinct male and female phrasing customizable in `SKSE/Plugins/BodyLanguage/bodyConfigs/BeastParts.json`.
  - Automatically hides human height and racial skin-feature lines while a character is transformed into a beast form.
  - Added `Werewolf`, `Vampire Lord`, and `Werebear` anatomy descriptions to `tngAddons.json`.

- **NPC Exclusion List (`BodyLanguage.ini`)**
  - Added an `[Exclusions]` section (`ExcludedNPCs=`) in `SKSE/Plugins/BodyLanguage.ini` to exclude specific characters from body evaluation and omit their `Body shape` description block entirely (ideal for characters who already have custom hand-written appearance bios).
  - Supports excluding the player character (`player`), specific NPCs by plugin and FormID (`Plugin.esp:ShortFormID`), or by EditorID (`DLC1Serana`).

### Changed

- **Real-Time Genital Size, State & Addon Detection**
  - Genital size is now measured directly from the character's 3D anatomy and live in-game scaling (in cm/inches) rather than relying solely on static keywords or faction ranks, working out of the box with TNG, SOS, and custom addons.
  - Descriptions now automatically distinguish between **flaccid** and **erect** states in real time.
  - Added **`XXL`** and **`XXXL`** size tiers in `0020_genitals.prompt` and customizable centimeter cutoffs in `geometryThresholds.json` (with options to toggle character height scaling and flaccid length compensation).

- **More Accurate Character Height Descriptions**
  - Height descriptions now calculate each character's true in-game stature by combining racial height, NPC base height, reference scale, and live RaceMenu/skeleton height sliders instead of relying on SkyrimNet's default height value.

## v2.1.0

### Improved Body Classification, Roleplay Descriptions & Visual Blueprint Tooling

### Added

- **Offline Testing & Visual Blueprint Suite (`utility_scripts/`)**
  - Added an interactive HTML visual blueprint generator (`generate_visual_report.py` -> `body_visual_report.html`) with side-by-side Sagittal, Front Silhouette, and Top-Down cross-section views, organized into tabs by body type (`3BA`, `HIMBO`, `ALL`).
  - Added a 3D ground-truth analyzer (`analyze_body_samples.py`) and automated C++ DLL test runner (`test_body_logic.py`) with 30 reference presets (`19` 3BA female and `11` HIMBO male) and a prebuilt `BodyLanguage.dll` so presets can be tested without compiling C++.

### Changed

- **Natural, Roleplay-Friendly Body Descriptions (`FemaleParts.json` & `MaleParts.json`)**
  - Rewrote female and male body part descriptions to use natural, visual language instead of clinical/anatomical terminology, making descriptions read smoothly for roleplay LLMs.
  - Short descriptions for pregnant characters now automatically include the pregnant belly instead of skipping it.
- **Refined Female & Male Proportion Accuracy**
  - **Breast Size Detection:** Breast volume now measures true forward breast projection independent of ribcage/back width, so broad-chested or athletic women are no longer misclassified as having oversized breasts, and deep cleavage is properly accounted for.
  - **Pregnancy vs. Chubby/Heavy Builds:** Improved pregnancy detection for both baked BodySlide meshes and runtime morphs, and separated lower-belly overhang from hip measurements so a large or pregnant belly no longer inflates hip size or distorts stomach curvature.
  - **Male Chest & Midsection Accuracy:** Male chest measurements now capture full upper-chest and back breadth rather than female bust-apex points, and heavy-bellied male builds with wide hips are now accurately recognized as `potbellied` instead of `straight`.
  - **Shoulder & Arm Calibration:** Recalibrated shoulder, waist, hip, and upper-arm thresholds against real-world proportions across slim, curvy, chubby, pregnant, and muscular presets.

## v2.0.0

### Real-Time 3D Geometry & Normal-Map Analysis Engine

This release replaces the preset-based BodySlide XML scanner and pre-hashed RSV texture archive system with a **real-time, mod-agnostic 3D geometry and normal-map analysis engine**. Instead of relying on static preset lookup tables or external `.7z` archive scans, `BodyLanguage` now inspects each NPC's actual 3D body mesh (`.nif`), active `.tri` morph sliders via RaceMenu (`skee64.dll`), live XPMSE skeleton bone scales, and object-space normal maps (`_msn.dds`) directly through Skyrim's Virtual File System (supporting both loose files and BSA archives).

### Added

- **Mod-Agnostic 3D Body Geometry Engine (`src/Geometry/`)**
  - **`NifTriParser`** (`NifTriParser.h` / `NifTriParser.cpp`): Streams `_0.nif`, `_1.nif`, and `.tri` files (`PIRT`/`TRIP` formats) directly via `RE::BSResourceNiBinaryStream` and `nifly`, extracting vertex coordinates, UVs, skin bone weights, `BODYTRI` paths, and shader texture sets.
  - **`NifRingIndexer` & `BodyTemplateCache`** (`NifRingIndexer.h` / `NifRingIndexer.cpp` / `BodyTemplateCache.h`): Automatically discovers adult humanoid race skins (`TESRace`), custom follower skins (`TESNPC`), and standalone body armors (`TESObjectARMO` on Slot 32) at `kDataLoaded` (with on-demand fallback for dynamically swapped skins) and slices each mesh into **10 anatomical cross-section rings × 8 compass directions (80 landmark vertices)**.
  - **`ActorBodyEvaluator`** (`ActorBodyEvaluator.h` / `ActorBodyEvaluator.cpp`): Reconstructs an actor's live 80-vertex naked body topology on demand by combining:
    1. Exact continuous actor weight interpolation ($w \in [0, 100]$) between `_0.nif` and `_1.nif`.
    2. All active `SKEE::IBodyMorphInterface` (`skee64.dll`) morph sliders (supporting OBody NG, BodyChange, Fertility Mode, Buffpocalypse, and manual RaceMenu morphs without requiring OBody API coupling).
    3. Live 3D XPMSE bone scales (`NPC L/R Breast`, `NPC Belly`, `NPC L/R Butt`, upper/lower limbs).
  - **Pregnancy vs. Systemic Build Isolation**: Automatically identifies localized belly morphs (`.tri` sliders concentrated in Ring 5 or tagged with pregnancy keywords) and `NPC Belly` node scaling (`pregnancyBellyScore` / $S_{\text{preg}}$), preventing pregnant slender or athletic characters from being misclassified as overweight.
  - **Real-World Anthropometric Logging**: Logs both dimensionless body ratios and approximate real-world measurements (`cm` and `inches`) per evaluated actor in `BodyLanguage.log`.

- **On-Demand Normal Map Muscularity Analyzer (`src/Texture/`)**
  - **`NormalMapAnalyzer`** (`NormalMapAnalyzer.h` / `NormalMapAnalyzer.cpp`): Streams the actor's active object-space normal map (`_msn.dds`) from the 3D scene graph, `BGSTextureSet`, or base NIF via Skyrim's VFS.
  - Decodes the $256 \times 256$ mipmap level via `DirectXTex` (supporting BC1–BC7 block decompression) and runs a 2D high-pass Laplacian filter over the mesh's `abdomenUV` ($75\%$) and `deltoidUV` ($25\%$) regions to compute muscle definition ($S_{\text{tex\_tone}} \in [0, 1]$), cached per texture path.
  - Configurable `SmoothBaseline` and `RippedBaseline` thresholds in `SKSE/Plugins/BodyLanguage.ini`.

- **Unified Physique Classifier & Expanded Phrase System (`src/Description/`)**
  - **`PhysiqueClassifier`** (`PhysiqueClassifier.h` / `PhysiqueClassifier.cpp`): Combines geometric tone ($45\%$), normal-map muscle definition ($40\%$), and morph slider keywords ($15\%$) into a unified tone index ($I_{\text{tone}} \in [-1, +1]$).
  - Added `SKSE/Plugins/BodyLanguage/geometryThresholds.json` for fully customizable, sex-specific anthropometric ratio cutoffs (`shoulder_breadth`, `chest_prominence`, `waist_to_hip`, `glute_girth`, `thigh_girth`, `arm_girth`, `belly_drop`, `pregnancy_score`, `body_mass_index`, `tone_index`).
  - Overhauled `SKSE/Plugins/BodyLanguage/bodyConfigs/FemaleParts.json` and `MaleParts.json` with expanded regional categories (`belly` including `pregnant_early`/`pregnant_mid`/`pregnant_full`, `arms`, male `shoulder_breadth`, `stature_frame`, `chest`, `midsection`, `glutes`, etc.) and distinct `clothed` vs. `naked` phrasing for both `full` and `short` descriptions.
  - Added thread-safe `ActorDescriptionCache` in `BodyDescription.cpp` with a 15-second TTL and automatic state invalidation when clothing state (`isNaked`), 3D load state (`has3D`), or actor weight changes, plus cache flush on save load / new game.

- **Modular SkyrimNet Subcomponent Prompts & Keyword-Based RSV Skin Features**
  - Split `0401_appearance_body_shape.prompt` into modular subcomponents under `SKSE/Plugins/SkyrimNet/external/tetherball88.bodylanguage/prompts/submodules/body_language/`:
    - `0001_body.prompt` — Core clothed/naked state and C++ `ttlb_get_full_body_description` / `ttlb_get_short_body_description` integration.
    - `0005_skin_features.prompt` & `SKSE/Plugins/SkyrimNet/jsonData/skinFeatures.json` — Instant SPID keyword-based Racial Skin Variance (RSV) skin complexion descriptions (`RSVnord`, `RSVbreton`, `RSVimperial`, `RSVredguard`, `RSVhighelf`, `RSVdarkelf`, `RSVwoodelf`, `RSVorc`, `RSVfantasymer`, `RSVvampirebeast`, `RSVdremora`, `RSVasian`) with both `clothed` and `naked` variants for male and female NPCs.
    - `0010_height.prompt` — Height tier descriptions driven by `heightRanges.json`.
    - `0020_genitals.prompt` — *The New Gentleman* (TNG) and *Schlongs of Skyrim* (SOS) size and addon anatomy descriptions assembled in the prompt/JSON from `ttlb_get_genitals`.

- **Native C++ TNG & Schlongs of Skyrim (SOS) Support**
  - Added `ActorBodyEvaluator::EvaluateActorGenitals`, `PhysiqueClassifier::BuildGenitalsJson`, and the `ttlb_get_genitals` SkyrimNet JSON decorator (`{"hasGenitals": true, "size": "XS..XL", "addon": "<addonKey>"}`), keeping all descriptive prose in `0020_genitals.prompt` and `tngAddons.json`.
  - Inspects Slot 52 (`kModPelvisSecondary`) worn addons, inventory addons, SOS factions (`SOS_SchlongifiedFaction` and addon factions), TNG keywords (`TNG_XS..XL`, `TNG_Gentlewoman`, `TNG_Ignored`, `TNG_Excluded`, `TNG_Covering`), and live 3D `NPC GenitalsBase [GenBase]` XPMSE bone scaling directly in C++.
  - Added classic SOS addon descriptions (`VectorPlexus Muscular`, `VectorPlexus Regular`, `Smurf Average`, `TRX - Male`, `ERF - HighPoly`, `Leito`) to `tngAddons.json` and configurable `"genital_size"` cutoffs to `geometryThresholds.json`.

- **Documentation**
  - Added [`ARCHITECTURE.md`](ARCHITECTURE.md) detailing the v2.0 component architecture, lifecycle phases, 10-ring slicing math, and runtime caching pipeline.
  - Added [`USER_CUSTOMIZATION.md`](USER_CUSTOMIZATION.md) providing a complete reference for tuning `geometryThresholds.json`, `FemaleParts.json`, `MaleParts.json`, `BodyLanguage.ini`, `heightRanges.json`, and `tngAddons.json`.

### Changed

- **Zero ESP / Papyrus / External Archive Setup Required**: The mod is now a pure SKSE DLL + SkyrimNet bundle. Users no longer need `TT_BodyLanguage.esp`, `PapyrusUtil`/`StorageUtil`, or `.7z` archive paths in `BodyLanguage.ini`.
- **Native Equipment Nakedness Detection**: `ttlb_is_naked` now evaluates actor equipment slots directly via `ActorBodyEvaluator::IsActorNaked` (checking Slot 32 `kBody` and Slot 46 `kModChestPrimary`), removing the hard runtime dependency on `OBodyAPI.h`.
- **Dependencies (`vcpkg.json` & `CMakeLists.txt`)**: Added `nifly` and `directxtex` for NIF/TRI parsing and DDS mipmap decoding; removed `bit7z` and `xxhash`.

### Removed

- **Legacy ESP & Papyrus Scripts**
  - Removed `TT_BodyLanguage.esp`, `Scripts/Source/TTBL_MainController.psc`, `Scripts/Source/TTBL_PlayerRef.psc`, compiled `.pex` scripts, and `skyrimse.ppj`
- **Legacy Preset Scanner & Archive Hash Scanners**
  - Removed `SliderPresetScanner.h/.cpp`, `OBodyService.h/.cpp`, `extern/OBody-API/OBodyAPI.h`
  - Removed `RsvNormalMapScanner.h/.cpp`, `RsvDiffuseScanner.h/.cpp`, `HashUtils.h/.cpp`
- **Obsolete Slider Maps & Pre-Generated Preset Databases**
  - Removed `SKSE/Plugins/BodyLanguage/bodyConfigs/{3BA,bhunp,himbo}/{SliderGoals,SliderMap}.json`
  - Removed `SKSE/Plugins/SkyrimNet/jsonData/descriptions/{3ba,bhunp,himbo,Example_3ba_manual}.json`
  - Removed `SKSE/Plugins/BodyLanguage/{rsv_normal_map_hashes,rsv_diffuse_hashes,rsvSkinComplexions}.json`

## v1.0.3

### SkyrimNet Beta 25+ External Plugin Layout Migration

- **Migrated to External Plugin Bundle:**
  - Packaged prompts into external plugin layout at `SKSE/Plugins/SkyrimNet/external/tetherball88.bodylanguage/`
  - Added plugin `manifest.json` targeting SkyrimNet `min_skyrimnet_version: "0.25.0"`
  - Relocated `0401_appearance_body_shape.prompt` to `external/tetherball88.bodylanguage/prompts/submodules/character_bio/`
  - Relocated `0501_exposure.prompt` to `external/tetherball88.bodylanguage/prompts/submodules/user_final_instructions/`
  - Cleaned up legacy loose `prompts/` directory while preserving `jsonData/` lookup tables and config files

## v0.1.0

### Major Architectural Overhaul

This release represents a significant refactoring of the body description system, moving from a Papyrus decorator pattern to a lightweight JSON-based modular architecture.

### Added

- **New Modular Body Description System**
  - `SKSE/Plugins/SkyrimNet/jsonData/femaleBodyPartDescriptions.json` - Core modular body part description system
  - 8 body part categories with clothed/naked state variations:
    - `overall_frame` (6 variants: slim_narrow, regular, big, large, hourglass, bulky)
    - `breasts_size` (6 variants: flat, small, medium, large, huge, enormous)
    - `breasts_shape` (7 variants: full_round, perky, saggy, teardrop, wide_set, close_set, pressed)
    - `butt_size` (4 variants: small, medium, large, huge)
    - `butt_shape` (7 variants: flat, regular, round, extremely_round, apple_shaped, dimpled, deep_cleft)
    - `legs_size` (4 variants: thin, regular, big, huge)
    - `legs_shape` (5 variants: regular, toned_athletic, soft_plush, gap, touching)
    - `body_composition` (6 variants: lean, regular, soft, chubby, athletic, muscular)

- **Expanded Body Preset Support**
  - `SKSE/Plugins/SkyrimNet/jsonData/cbbe/cbbeAdditional.json` - 70+ community CBBE/3BA body presets
  - Popular presets including:
    - CBBE Pygmalion
    - Busty Babe
    - My Sensual/Majestic Body series
    - Omikami Hips
    - Tea Body 2024
    - Stellar Blade variants
    - Viper's preset collections (Sweet Embrace, Wildflower, Vintage Muse, etc.)
    - And many more...

- **TNG (The New Gentleman) Support**
  - `SKSE/Plugins/SkyrimNet/jsonData/tngAddons.json` - Male body addon descriptions
  - Added support for [LDD - TNG - Racial Penis Variances - BNP 'n TRX](https://www.nexusmods.com/skyrimspecialedition/mods/143062) addons
  - smart collection of current multipliers plus detecting TNG override keywords for sizes and addons

- **Documentation**
  - `docs/BodyDescriptionSystem.md` - Comprehensive technical documentation for the new system
  - Updated `docs/CBBE_3BA_descriptions.md` - Complete list of supported CBBE presets with file references

### Changed

- **Reorganized File Structure**
  - Moved body descriptions from `SKSE/Plugins/BodyLanguage/bodyDescriptions/` to `SKSE/Plugins/SkyrimNet/jsonData/`
  - Centralized all body-related JSON data in SkyrimNet directory structure

- **Simplified Script Architecture**
  - `Scripts/Source/TTBL_MainController.psc` - Streamlined main controller (removed decorator dependencies)
  - `Scripts/Source/TTBL_MCM.psc` - Simplified MCM menu (63 lines removed)

- **Enhanced Prompt System**
  - `SKSE/Plugins/SkyrimNet/prompts/submodules/character_bio/0401_appearance_body_shape.prompt` - Updated to use new modular description system
  - Dynamic description assembly from body part components
  - Automatic fallback from pre-composed to modular descriptions
  - Improved weight-based description selection (0/50/100 weight points)
  - Enhanced clothed/naked state detection

### Removed

- **Deprecated Papyrus Scripts** (~500 lines of code removed)
  - `Scripts/Source/TTBL_Decorators.psc` - Decorator pattern implementation
  - `Scripts/TTBL_Decorators.pex` - Compiled decorator script
  - `Scripts/Source/TTBL_JCDomain.psc` - JContainers domain management (269 lines)
  - `Scripts/TTBL_JCDomain.pex` - Compiled JCDomain script
  - `Scripts/Source/TTBL_JData.psc` - JContainers data utilities (119 lines)
  - `Scripts/TTBL_JData.pex` - Compiled JData script

- **Deprecated Storage Systems**
  - `SKSE/Plugins/JCData/Domains/TTBL_JCDomain/.placeholder` - JContainers domain storage no longer needed
  - `SKSE/Plugins/BodyLanguage/tngDescriptions/default.json` - Old form-based TNG descriptions

### Technical Improvements

- **No More JContainers Dependency** for body descriptions
- **Zero Papyrus Code Required** to add new body presets
- **Community-Friendly** - Anyone can add presets by editing JSON files
- **Consistent Formatting** - All descriptions follow standardized structure
- **Dynamic Clothing Adaptation** - Descriptions automatically change based on equipped torso armor
- **Reduced Maintenance Burden** - Single source of truth for body part descriptions
- **Better Performance** - Removed unnecessary script overhead

### Migration Notes

For users upgrading from previous versions:
- JContainers domain data is no longer used for body descriptions
- Old decorator scripts are removed
- Existing OBody preset assignments continue to work
- No manual intervention required

### Developer Notes

The new system works as follows:
1. Detects NPC weight (0/50/100 thresholds at 33% and 66%)
2. Checks clothing state (equipped torso armor = clothed)
3. Retrieves OBody preset name via PapyrusUtil
4. Attempts to load pre-composed description from preset JSON
5. Falls back to modular assembly if no pre-composed description exists
6. Combines 8 body part descriptions into coherent sentence

See [docs/BodyDescriptionSystem.md](docs/BodyDescriptionSystem.md) for complete technical documentation.

---

## Previous Versions

### v0.0.4
- body descriptions appear only for speaking npc

### v0.0.3
- Updated for SkyrimNet version Beta 7, rc3

### v0.0.2
- Body descriptions now appear only for speaking NPCs

### v0.0.1
- Added additional validation check

---

## Related Documentation

- [Architecture & Lifecycle Documentation](ARCHITECTURE.md) - Technical architecture and runtime pipeline for v2.0
- [User & Modder Customization Guide](USER_CUSTOMIZATION.md) - Guide for tuning thresholds, phrases, normal-map baselines, and TNG addons
- [Body Description System](docs/BodyDescriptionSystem.md) - Legacy v1.x technical documentation
- [CBBE 3BA Presets](docs/CBBE_3BA_descriptions.md) - Supported CBBE presets
- [BHUNP Presets](docs/BHUNP_descriptions.md) - Supported BHUNP presets
- [HIMBO Presets](docs/HIMBO_descriptions.md) - Supported HIMBO presets
