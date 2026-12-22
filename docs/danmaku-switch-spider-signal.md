# Danmaku switch signal for spider_dm

## Recovery anchor

- Objective: preserve per-series TV danmaku visibility while emitting the global `danmaku_show` transitions which `spider_dm` uses to resume automatic matching.
- Acceptance: closing a TV series stores its closed exception and sets global `danmaku_show` false; opening removes the exception, enables global loading, and sets global show true; switching to a non-closed series restores show true; no direct static source retry is added in the player.
- Plan: implementation and compile verification complete; leanback and mobile arm64 debug Java targets passed.
- Files: `PlayerManager.java`, leanback `VideoActivity.java`, this record, and the superseded `danmaku-enable-retry.md` record.
- Evidence: `../spider_dm` at `394183668f253280ec29aeaa0233ef5f13027ae9`, `Danmu.java` `HostWatch.refresh()` compares `danmaku_show` and clears automatic attempt state when it changes. The TV switch previously stopped updating that preference, so the watcher saw no transition on re-enable.
- Unverified: device behavior. The Android build used `ANDROID_HOME=/home/parallels/Android/Sdk`; repository `local.properties` still points to another machine.
- Rollback: revert this task commit.
- Next action: no further action.
