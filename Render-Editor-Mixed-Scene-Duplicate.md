# Duplicate a mixed workspace scene

Issue: [#1153](https://github.com/barocss/barocss/issues/1153). [Native completion receipt](https://github.com/barocss/barocss/issues/1153#issuecomment-6093591602).

Status: **merged; integration validation pending**. Exact availability: `b097ba52ab6c27e6698816c8949c86dd0a9f4540`. Native receipts and first failures remain unchanged.

## User workflow

Select Duplicate scene in the toolbar or File menu. If there are drafts, use the existing Apply, Discard or Cancel dialog first. Enter a title in the Duplicate scene dialog, then select Duplicate. Cancel keeps the current scene. The copy opens only when its complete preview succeeds.

The copy has a new host document ID, route, file name and editor revision0. It starts with no inherited Undo/Redo and no download status. The original remains in Workspace. Edit the copy, use Undo/Redo, or switch back to the original. Save each scene to keep its own file. Workspace is local to the tab. Project activation and Open start current-editor history; separate persistent per-project history stacks are not added.

Enter a nonblank title of up to128 code points or256 UTF-16 code units. Raw Unicode and surrounding whitespace are preserved. Empty and oversized values stay visible but cannot create a copy. The default adds ` copy`; it is never truncated. If this default exceeds the limit, enter a shorter title.

Cancel returns focus to the persistent Duplicate scene toolbar trigger. Help → Duplicate scene explains identities, draft resolution and file behavior. The dialog also has a collapsed Help section. Closing Help keeps existing source and raw Position drafts and returns focus to Help.

## Original authority

`duplicateRenderMixedDocument(input:unknown,documentId:string,title:string):RenderMixedDocumentV1` is an additive root API. The caller provides a valid new host ID different from the original. Existing document copying and actual `prepareRenderMixedDocument` qualify the complete result. Only host document ID, title and editor revision0 change. The result is copied and deeply frozen.

Both complete original sources, native model/Surface/object IDs, asset ID and declared source revision, selected Surface, camera, display and profile remain exact. The host ID is separate from the Source1 scene ID and Source0 native IDs. The helper does not rewrite source, mint native identities, mutate input, create a workspace or present a frame. Existing provider codes and actual causes propagate on refusal. Declared asset revisions are associations, not historical content certificates.

The host checks a new UUID host ID against cached document identities. It freezes the current accepted/draft snapshot, project, file/native read tokens and disposal when the dialog opens. Project navigation invalidates that baseline; typing does not remove the stale message. Cancel and reopen to choose current authority. Other file/import/rename/history/source navigation actions cannot run through the duplication dialog.

Actual full-frame `controller.open` must succeed before the host adds or selects a workspace entry. A presentation refusal keeps original source, revision, route and pixels. It keeps the raw title and permits a retained-preview retry. An unavailable preview requires Cancel and restore. There is no phantom copy on failure. Existing invalid hidden Position, source and camera guards still apply before duplication.

## Desktop scope and actual evidence

The minimum supported desktop workspace is1000 ×760 CSS pixels. The same bounded flow observed normal, invalid title, hidden Position guard and retained preview failure. Duplicate/Open/Save, Source Apply and footer state were within the viewport. Smaller CSS rules do not establish mobile support.

| Item | Native evidence |
| --- | --- |
| Frozen parent | `6cb37048c08ee5c99266111d4fd710636b38e25f` |
| Clean child | `80e3516c096368240a49b8c981885f7d59fd9fe5` |
| Native range | Two easylogic commits; six owned package/app paths |
| Worktree / branch | `/Users/user/.codex/worktrees/render-editor-duplicate/barocss`; `codex/render-editor-duplicate-1153` |
| Package and app builds | Both first runs passed at `e11d362e`; all product blobs match final child; only the flow selector changed |
| Source/API flow |209 own src inputs, own dist0, fourteen real input/title/ID/source/ref/profile refusals; Unicode128 and copied/frozen qualification |
| Dialog and Help | Invalid raw title, Cancel/focus, stale route, Help close and hidden raw Position preservation |
| Draft resolution | Hidden invalid Position refused actual Apply; Cancel retained draft; Discard restored source; Apply accepted original revision16 before the copy |
| Real presentation refusal | Controlled third actual GL buffer null kept original16/route/hash/title/project count/raw title; no phantom copy; Duplicate retry passed |
| Independent editor state | Copy0/new identity/route/Not downloaded/empty history; edit1/Undo2/Redo3; original16 remained byte-identical after copy edits |
| Real files |1825-byte original →1857-byte copy0 → editedcopy3 → fresh native-picker Open3/re-edit4 →1856-byte Save |
| Cold native authority | Both original sources, complete F64 model/weights/knots/IDs, selectedfront, assetrevision1 and Curve signed zero preserved |
| Actual browser | Chrome/WebGL2, viewport1000×760, no page errors |
| Manifest | `/Users/user/.barocss-ai/v3/render-editor-1153/handoff-80e3516c.json` |
| SHA256 | `be0f3fea72c8c9f04ca266223c8939cbeb3299824f4a36097bf66667adac984a` |

The first browser driver counted workspace entries with a role locator while the Duplicate dialog was open. The modal correctly excludes the background through ARIA-hidden, so this count was0. Original revision15 and route remained. This did not establish a product failure. The driver now counts the retained DOM inventory. Only the flow changed, and its bounded rerun passed. Both first build runs and both CPU qualification runs passed. The first failed receipt and screenshot are preserved.

Evidence: `/Users/user/.barocss-ai/v3/render-editor-1153/evidence/`. Final receipt: `modal-inventory-flow/duplicate-scene-flow.json`. First receipt: `first-native-flow/duplicate-scene-flow.json`. Rerun with installed Node22 and the existing `PLAYWRIGHT_CLI_PATH`: `node apps/render-editor/duplicate-scene-flow.mjs --output <new-directory>`. The flow owns and cleans strict port52061. No dependencies are downloaded.

## Adoption and remaining work

Sole Integration received the exact native delta once. Delivery-tool acceptance is separate from merge and recipient acknowledgment. The frozen parent contains Title1136. Point1143 nativec776e14e is absent from this parent and is not a dependency. Preserve point/title/duplicate Help and README sections when adopting; do not copy or reapply earlier native ranges. Existing restored1130 preview52055 and nativeTitle preview52057 remain unchanged.

This is workspace-document duplication in the existing one-Sphere/one-Surface mixed profile. Native asset duplication, source/entity renaming, removal, broader multiasset/Curve display and other profiles remain separate work under1048/1029. Controlled GL failure is a fault test, not a natural device claim. No integrated screen/file/recovery, compiled-reader, packed, IME, device, mobile, global geometry, picking or publication acceptance follows from this native result.
