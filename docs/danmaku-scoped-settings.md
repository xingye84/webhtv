# Danmaku scoped settings

## Recovery anchor

- Objective: save timing offsets per episode by default, support a whole-series offset, and save TV playback visibility as a per-series closed exception while keeping the global load switch global.
- Acceptance: episode offset defaults to 0 and a zero edit removes its record; setting the whole series to 0 removes all episode offsets for that series; the TV toggle closes only the current series; opening a series turns on global danmaku loading and removes that series' closed exception; the mobile playback visibility toggle keeps its current global behavior.
- Plan: implementation and verification complete; scoped preference records are capped at 100 per category; both leanback and mobile arm64 debug Java compilation passed; UI/device behavior remains unverified on hardware.
- Files: `DanmakuSetting`, `PlayerManager`, danmaku dialogs/panel, TV/mobile `VideoActivity`, timing layouts, strings, history cleanup, and this document.
- Evidence: inspected worktree at `18db80861e46b492bb2c71bed145183137bf632d`; local playback/load flow inspected; Android storage guidance read on 2026-12-22; `:app:compileLeanbackArm64_v8aDebugJavaWithJavac` and `:app:compileMobileArm64_v8aDebugJavaWithJavac` passed with `ANDROID_HOME=/home/parallels/Android/Sdk`.
- Code commit: `acff3d38cff817cb4b6536a22faf37eba94905ae`.
- Recovery tag: `recovery/danmaku-scoped-settings/20261222155612-acff3d38cff8`.
- Cap commit, amended to the 100-record limits: `0add83f29aba44ac4b1a441fe3afb72d598e6dfe`.
- Cap recovery tag: `recovery/danmaku-scoped-settings/20261222161838-0add83f29aba`.
- Follow-up: cap offset records and closed-series exceptions at 100 each, evicting the oldest modified record when a category exceeds its cap. The cap adjustment is folded into the preceding cap commit. Both leanback and mobile arm64 debug Java compilation passed after this change.
- Unverified: live UI behavior on a TV or phone; Android build still prints the repository's stale `sdk.dir` warning because `local.properties` points to a different machine.
- Rollback: revert the task commit to `18db80861e46b492bb2c71bed145183137bf632d`.
- Next action: commit this recovery record.

## Decision review

### Existing flow

- `DanmakuSetting.getTimeOffsetMs()` reads the single `danmaku_time_offset` preference. `getConfig()` applies it to the Media3 danmaku controller for all playback.
- `PlayerManager.configureDanmakuController()` initializes renderer visibility from global `DanmakuSetting.isShow()`.
- The mobile player button toggles that global visibility value.
- The TV danmaku panel currently changes global load and visibility together. The settings screen can turn global loading off without clearing the stored visibility value.
- `VideoActivity.getHistoryKey()` identifies a title by source, content ID, and config ID. Episode selection additionally has a flag and episode name.

### Evidence

| Source | Revision/date | Grade | Supported claim and decision impact | Caveats |
| --- | --- | --- | --- | --- |
| `app/src/main/java/com/fongmi/android/tv/setting/DanmakuSetting.java`, `PlayerManager.java`, `ui/dialog/DanmakuDialog.java`; `app/src/{leanback,mobile}/java/.../VideoActivity.java` | Worktree at `18db80861e46b492bb2c71bed145183137bf632d`, read 2026-12-22 | A | Confirms offset and visibility are global today, and identifies the TV and mobile entry points to preserve or change. | Local behavior evidence only. |
| `third_party/sources/media/libraries/ui_danmaku/src/main/java/androidx/media3/ui/danmaku/DanmakuConfig.java`, `DanmakuController.java`, `DanmakuView.java` | Bundled Media3 source at current worktree HEAD, read 2026-12-22 | A | `timeOffsetMs` is a runtime config input used for activation and source-window selection. Scope should be resolved in WebHTV and passed through the existing config API. | The library does not define persistence or title/episode identity. |
| Android `SharedPreferences` API reference, https://developer.android.com/reference/android/content/SharedPreferences | Read 2026-12-22 | A | Android recommends DataStore for small new preference data and Room for relational/larger data. A single structured value can keep this small preference set grouped and enumerable. | SharedPreferences remains synchronous and has no transaction guarantees beyond editor updates. Existing app preference writes use `apply()`. |
| Android Room migration guide, https://developer.android.com/training/data-storage/room/migrating-db-versions | Read 2026-12-22 | A | A Room schema change needs an explicit migration path. This is a real cost if scoped settings are put in the existing database. | Migration correctness must be verified if Room is selected. |
| Bundled DanmakuFlameMaster-derived code under `app/src/main/java/master/flame/danmaku/` | Current worktree, read 2026-12-22 | B | The older renderer separates timing/rendering behavior from app preferences, consistent with resolving scope at the app boundary. | It is not the active Media3 renderer and does not decide preference scope. |
| Upstream PRs/issues/reverts for the Media3 danmaku component | Not applicable | N/A | No upstream API or playback behavior change is proposed. The component already accepts a time offset. | This work changes WebHTV persistence and UI policy only. |
| External benchmarks, papers, and field reports | Not applicable | N/A | The change adds no rendering algorithm, performance, or timing accuracy proposal. | Existing runtime config path is retained. |

### Options

1. **No change.** Keep global timing and visibility. This has no migration or UI cost but continues to apply an offset across unrelated shows.
2. **Unmodified component behavior.** Keep passing one global `timeOffsetMs` and one global visibility boolean. The bundled component has no per-title persistence model, so this cannot meet the requested scope.
3. **WebHTV scoped preferences.** Resolve an episode or series offset from stable playback identity, then pass the resolved value through the existing `DanmakuConfig`. Keep mobile visibility behavior global. On TV, store only series IDs explicitly closed, defaulting to visible while global loading is enabled. Turning a series on enables global loading as requested.

### Recommendation

Use option 3. Keep nonzero episode offsets and series offsets as separate settings. Zero removes an episode record. Setting a series offset to zero clears that series offset and all its episode offset records. The TV closed-series exception list is independent from the global load setting. The mobile playback button remains global.

Store scoped offsets and closed-series exceptions in structured default preference values. This matches the small size of the records, avoids a database schema/backup migration, and permits enumerating/removing a title's records when its history entry is deleted. Keep at most 100 offset records and 100 closed-series records, evicting the oldest modified record in that category. On first scoped read, clear the legacy global offset once so previously unset titles resolve to 0.

### Acceptance criteria

- New and previously unset episodes resolve to 0 ms.
- Editing a nonzero episode offset affects only that episode unless whole-series mode is selected.
- A series-wide nonzero offset applies to every episode of the same source/content/config identity.
- Setting the selected scope to 0 removes its stored offset. Setting the whole series to 0 removes all offsets for that series.
- TV off records only the current series as closed and leaves global loading enabled. TV on removes its closed record and enables global loading.
- A globally disabled load state makes TV playback effectively off until a TV on action enables it.
- Mobile playback visibility behavior remains global.
- History deletion clears associated scoped records.

### Rollback

Revert the task commit. The renderer continues to accept the same `DanmakuConfig` API, so no binary or upstream rollback is needed.
