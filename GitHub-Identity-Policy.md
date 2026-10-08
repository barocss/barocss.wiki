# GitHub and Git identity

Direct owner decision: 2026-10-08. Tracking: [Integration operations #674](https://github.com/barocss/barocss/issues/674#issuecomment-6056117607).

All BaroCSS module, Integration and Planner work uses:

- Authenticated GitHub account: `easylogic`.
- Git author and committer name: `easylogic`.
- Git author and committer email: `cyberuls@gmail.com`.

GitHub login and Git commit attribution are separate. Verify both. Each isolated product or Wiki clone must have the correct effective local configuration; the machine-global corporate identity is not the identity for this work. Check author/committer environment overrides and the final commit metadata before pushing Wiki changes.

```sh
git config --local user.name easylogic
git config --local user.email cyberuls@gmail.com
git config --show-origin --get user.name
git config --show-origin --get user.email
git log -1 --format='%H author=%an <%ae> committer=%cn <%ce>'
```

## Audit and evidence boundaries

GitHub connector and CLI logins were verified as `easylogic`. Product common-repository local identity was already correct. The shared Wiki inherited a different global identity; its local configuration was corrected.

At remote Wiki snapshot `1d3ea90637a9583bdb27ac517c3df7db85329962`, all 199 commits dated since 2026-10-06 UTC recorded `jinho.park.s3 <jinho.park.s3@navercorp.com>` as both author and committer. This records the historical finding. The local configuration correction applies to subsequent commits; it does not change those historical Git objects.

Keep immutable native parents and published evidence SHAs. Historical attribution correction requires a separately defined history-rewrite operation and reference migration. This identity instruction does not authorize product publication, a force-push, release, another Work or schedule. Module-selected feature order and Integration-only shared writing remain in effect.
