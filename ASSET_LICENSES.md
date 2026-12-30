# Luxify Offroad — asset provenance (local test build)

- Poly Haven **Hochsal Forest** HDRI (CC0): https://polyhaven.com/a/hochsal_forest ; 1K and 2K existing files used.
- Poly Haven **Mud Forest** PBR maps (CC0): https://polyhaven.com/a/mud_forest ; existing diffuse/normal/AO-roughness-metalness KTX2 variants.
- Existing Poly Haven **Brown Mud 02**, **Forest Floor**, **Rocky Terrain 02** (CC0): https://polyhaven.com/a/brown_mud_02 , https://polyhaven.com/a/forest_floor , https://polyhaven.com/a/rocky_terrain_02 .
- Poly Haven Pine Forest collection (CC0): https://polyhaven.com/collections/pine_forest/all/collection%3A%20pine_forest . Existing adapted pine_tree_01, pine_sapling_small, grass_medium_01, tree_stump_01, rock_moss_set_01 model and texture data are combined with procedural LOD foliage. See tools/forest-build.mjs.
- Vehicle GLB derived from two models as recorded in embedded GLB extras: RADMATTER12, Mercedes G63 AMG Mansory, https://sketchfab.com/3d-models/mercedes-g63-amg-mansory-c92158ae4faf422e870319d0e92703ac ; AnirudhRao, Mercedes Benz SUV-G550, https://sketchfab.com/3d-models/mercedes-benz-suv-g550-31ac73f5acc148ef8be99f0e0f0dda86 . Embedded metadata declares CC-BY-4.0, https://creativecommons.org/licenses/by/4.0/ . Combined, re-scaled, re-rigged, resurfaced, new trim, interior and instrument work by previous project author. Attribution provided; before public/commercial release independently verify these listings and vehicle branding/trademark rights. This pass did not download additional vehicle assets.
- Existing project v8.ogg and forest.ogg used as engine and ambient loops; verify original generation/license provenance before release. No music added. Existing ridge and foliage atlas provenance should also be documented before publishing.

- V2 engine: real S63 AMG V8 recording by marcelweiss, Freesound 505321, CC0, https://freesound.org/people/marcelweiss/sounds/505321/ . See artifacts/audio-v2-licenses.md for exact derivation. Original procedural road and weather SFX, no music.

- V3 sound uses licensed V8 field recordings and original synthesis; preserve source attribution from public/assets/audio-offroad-v3/ATTRIBUTION.txt. See artifacts/audio-v3-licenses.md. No exact G63 commercial license was verified.

- V6 original engine DSP/texture beds derived from previously licensed V8 recordings; see public/assets/audio-offroad-v6/ATTRIBUTION.txt and artifacts/audio-v6-report.md. No exact G63 recording claim, no new external recordings or music.

- V7 primary motor and road sound uses actual recorded waveforms from S63 AMG (marcelweiss, CC0), an American V8 idle (Lumamorph, CC BY 4.0), RAM 1500 V8 drive (sketchy.dog, CC BY 4.0), and Mercedes petrol automatic driving (stewart.magrath, CC0). Exact G63 recording not verified. Full URLs, licenses, and adaptation notes in public/assets/audio-offroad-v7/ATTRIBUTION.txt (distributed with build). No music added.

- **V8 local preview only**: DEXi Mercedes-Benz G63 engine/exhaust waveform from Wikimedia Commons, https://commons.wikimedia.org/wiki/File:Mercedes-Benz_G63_-_engine_and_exhaust_sound_(YouTube_gQpcuxAI_6U).opus . Commons declares CC BY 3.0 Unported, original license review pending. Recordings were trimmed, leveled, pitch aligned and crossfaded; attribution in public/assets/audio-offroad-v8-local-preview/ATTRIBUTION.txt. Do not publish this audio until original rights verified; prior V7 verified bank retained as revert path.
