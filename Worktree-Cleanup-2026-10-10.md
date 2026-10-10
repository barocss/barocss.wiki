# Worktree cleanup — 2026-10-10, Canvas2D recovery copies

Removed four clean, inactive recovery working copies. Every HEAD is an ancestor of local develop `75d6469a7b950283a9a424491c6a664867b77697`. No force removal was used.

This cleanup does not complete pending integrated browser, font, file, PNG or recovery validation. Native receipts and their original scope remain unchanged.

| Historical directory under `/Users/user/.barocss-ai/v3/wt/` | Preserved HEAD | Exact recovery ref |
|---|---|---|
| `canvas2d-application-1037-native` | `5f24d057970e2812752020bfe7b0b7c358ab2d9e` | `refs/worktree-cleanup/20261010-final/cd6c14c25af3d14c` |
| `canvas2d-nested-masks-1054-native` | `e63258e097554853711b08f2effded7b64bcdf64` | `refs/worktree-cleanup/20261010-final/987d64ac6b249c53` |
| `canvas2d-rgb-matrix-1109-native` | `5c07610ccdaa237d4036fcc74a69dd03d7c7a233` | `refs/worktree-cleanup/20261010-final/e9a0bc1d6d616902` |
| `canvas2d-text-1011-native` | `c4ee321a729b7b0143c92c3612dd02250ce61954` | `refs/worktree-cleanup/20261010-final/72bd8ed9543dcc88` |

All existing named branches and tracked evidence remain in the shared Git object database. Four exact recovery refs were checked. These copies had no uncommitted or ignored files. Open-file checks and 7,991 inspected symlinks found no active use or incoming dependency.

Restore a historical copy at a **new** directory from the primary checkout:

```sh
git -C /Users/user/github/barocss/barocss worktree add --detach NEW_DIRECTORY EXACT_RECOVERY_REF
```

The former directories above are historical evidence locations, not current runnable directories. Recreate the exact native commit if an isolated historical flow is needed. Do not treat its scene version, compiler graph or native result as current Integration acceptance.

Primary and Integration trees, current author checkouts, dirty helpers, ten locked entries, paused #629 and protected Review/Release work remain. Integration HEAD and the inherited render manifest and kiosk recordings were unchanged.

Local audit: `/Users/user/.barocss-ai/v3/worktree-cleanup-20261010-final/report.md`. This contains inventory, before/after state, preserved refs, tracked-tree manifests and hashes.
