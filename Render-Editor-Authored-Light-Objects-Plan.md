# Authored scene light objects

Proposed consumer child of #1029/#1049. Render Editor owns reusable authoring/session controls and app Outliner/Inspector/history/files. GPU and Viewer own the required catalog/frame/program/accepted-state provider subtasks. Preserve active #1443 and #1441; owners choose ready order. This page precedes the child Issue. New APIs and graphics are not available yet.

## Actual missing outcome

Add, select, edit and remove independently identified lights, then Undo/Redo and Save/fresh Open/re-edit with real rendered effects. Existing MeshLighting stores global ambient/directional values and one direction; prepareEngineLightingBindings associates that global lighting with materials. EngineSceneNodeV0 admits group/mesh nodes, and current native files have no light IDs/catalog. Those contracts and #1243 stay unchanged. #1443 composes native body gizmos with existing global lighting and excludes new entities.

## Provider and consumer stages in the linked Issue

1. GPU freezes a typed owned light catalog and source/node references, coordinate/frame and intensity/color units, versions, caps, copying, errors and lifecycle. The first executable rendered profile includes at least two separately identified directional lights with direction, color and intensity. Freeze actual arithmetic and resource/work limits; do not imply a photometric/PBR calibration. Existing global-light/scene versions retain compatibility through an explicit new profile or supported upgrade.
2. GPU supplies actual frame/uniform/program consumption and atomic replacement/recovery/cleanup; Viewer joins current native document/body/source context and exposes truthful accepted light state. Public factory/update/getter names and raw validation must be owner-frozen before code. A CPU catalog is not this rendering stage. Use existing renderer ownership, never a duplicate backend or a legacy-binding cast.
3. Render supplies Add/Edit/Remove, stable light selection, compact direction/color/intensity controls, one authored history transaction and complete versioned native files. Preserve CAD source, geometry identities, materials, camera and unrelated poses. A failed native/display candidate retains prior data/raw/frame or truthfully marks unavailable presentation. Menus expose only actually supported light types.

## Full light inventory retained

Directional objects are the first increment. Point lights additionally require position/frame, distance attenuation/range and actual shader/resource/pose semantics. Spot lights additionally require direction and inner/outer cone policy with actual angular attenuation. Shadowing and advanced physical materials remain separately tracked engine requirements. Freeze and link subsequent native/provider/consumer children in the same parent; do not silently drop point/spot or label global directional editing Add Light.

## One observable authoring flow

After actual provider availability: add two independent directional lights → select/edit each direction/color/intensity with distinct genuine pixels → remove one → Undo/Redo → Save → physical fresh Open → re-edit one → second Save. Observe stable IDs/whole authored file and native source preservation, actual light/program/frame association, invalid/refused input retention, and selected resource/recovery/disposal population. Affected library/app builds plus one short real UI/file run; preserved first failures and exact native/adoption commits. CPU preparation, rendered provider and editor file flow each record their own stage.

Actual graphics eligibility is a dependency. Original #1095/#1183/#1375/#1119 gates remain; successful existing NativeCanvas global-light editing cannot certify this new route or bypass a denied target. Do not promise dates or rendered completion before the provider qualifies. Current #1254/#674 and broad quality/release remain separate.
