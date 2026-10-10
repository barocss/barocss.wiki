# Mixed Object Contextual Inspector

Status: prepared bounded Render Editor child of #1048/#1029. Not implemented. Actual #1122 native740c998e is merged1b8707a8 with later integrated validation pending.

## Real user gap and current code

At fixed740c998e, `mixed-react.tsx` object-row selection calls local `select(kind)`, changes the source tab and focuses the textarea. The row's aria-pressed follows that source target. Inspector Native asset/Surface controls remain visible regardless. The saved ordinary author screen shows orb selected while rear Surface properties are presented. This is a real source-backed contextual-inspector mismatch, not a missing renderer/picking backend.

Use existing `setDraftDisplay`, `setDraftAssetReference`, `setDraftSource`, snapshot inventory and complete-frame Apply. No matching render-editor inspector/mixed selection Issue was found. #1049 material backend remains separate.

## Functional and commercial screen contract

- Selecting the Sphere row displays the actual object's name/type and an explicit Edit source action. No radius/pose AST writer, guessed metadata or fake interactive control.
- Selecting Surface displays its actual original selected Surface, existing selector, Position XYZ, color and advanced asset settings. Camera stays common View controls, visually separate from object properties.
- Source-target selection is local authoring UI; it changes no native source, frame, history, file dirty identity or rendered hit/highlight state. Precise picking is not implemented by a pressed row.
- If the draft Surface target differs from the accepted target, use concise pending/accepted status tied to actual state. Do not present staged properties as applied geometry.
- Switching targets must preserve hidden raw Position minus/empty/invalid text, source drafts and accepted state. Do not unmount/reset raw-field state or omit hidden invalid fields from complete-frame Apply/file guards. Hidden controls must not remain keyboard-focusable.
- Keep source editor navigation and object-row/inspector state consistent. Explicit Edit source focuses the corresponding source editor; ordinary object selection has a clear keyboard/focus policy frozen before code. Help returns focus and retains raw input.
- Existing oneSphere/oneSurface, scene-unit XYZ±1000 and actual transformed-coordinate/zero-loss/source limits remain. No source/session/document schema/provider/root/lock/manifest changes.

Use existing shadcn composition and restrained controls. Normal task UI has names/properties/units/actions and concise errors; explanations of local selection, native/display authority and limits stay in contextual Help/manual. The primary freezes exact local state lifetime/selection-draft transitions, paths and actual driver before code. No generic selection framework or new public engine API.

## One actual focused flow

Proposed new `apps/render-editor/contextual-inspector-flow.mjs`, affected package/app build and ONE actual source/API/file/browser flow. Orb↔Surface via click/keyboard: pressed row and visible inspector agree, camera remains, selection-only pixels/history/source unchanged. Leave raw '-' or empty Position text, switch away/back, preserve exact raw data/validity and the declared focus path. Invalid hidden fields still block Apply/Save transitions. Correct and Apply Surface once; native sources/IDs/Sphere/camera/history/file follow current rules. Ordinary/failure views and Help close observed in this same flow. Save/fresh Open and re-edit use the existing native codec; selected UI state is not silently made document authority.

Record immutable clean parent/child, first failures, actual public/source/compiled evidence and limits. Integration merges once and later current-provider UI/recovery checks are separate. No full-device/IME/whole-gallery/campaign/picking/release/publication claim.


Tracking: [#1130](https://github.com/barocss/barocss/issues/1130); Render Editor owns before-code freeze and its own work order.
