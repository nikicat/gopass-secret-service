---
status: todo
tags: [bug, store, unsmell]
---
# GopassStore.locked is a map with no lock

## Goal
GopassStore.locked is written by LockCollection/UnlockCollection and read by GetCollection, and no mutex guards it
(cacheMu guards only metaCache). If godbus dispatches method calls concurrently (check), this is a data race and a
possible "concurrent map writes" crash. Done means: a race-checked test of concurrent lock/unlock/get, and the map
guarded by its own mutex or a sync.Map.

Where: internal/store/gopass.go (GopassStore.locked). Found by the /unsmell run 20261208-222159 (finding b1-11).
