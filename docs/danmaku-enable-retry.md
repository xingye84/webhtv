# Danmaku retry when enabled

## Recovery anchor

- Objective: retry the selected static danmaku source when playback visibility is switched from off to on after a failed load.
- Acceptance: superseded. The underlying regression was the TV switch no longer changing the global preference observed by `spider_dm`.
- Plan: the direct retry implementation was removed and folded into the corrected host/plugin integration change in `danmaku-switch-spider-signal`.
- Files: `app/src/main/java/com/fongmi/android/tv/player/PlayerManager.java`.
- Evidence: the direct static URI retry was removed. `spider_dm` listens for `danmaku_show` changes and clears its attempted-search state when the show state changes.
- The former standalone retry commit is being consolidated into the corrected switch change. Its old local recovery tag remains as a historical reference to that intermediate state.
- Unverified: UI behavior on a device.
- Rollback: revert the task commit.
- Next action: none.
