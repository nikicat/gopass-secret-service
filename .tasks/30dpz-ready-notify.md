---
status: todo
tags: [bug]
---
# The service tells systemd it is ready only once it serves its collections

## Goal
Under systemd the service runs as `Type=simple`, so systemd counts it as started
when its process starts. A unit ordered `After=` it can then call
`org.freedesktop.secrets` before the service owns the name. After a reboot on
2026-12-10, secrets-dispatcher did this a few milliseconds early, and its call
failed. On a private bus, `Type=dbus` cannot help, because systemd watches only
the session bus.

The name is also taken before the collections are exported
(`internal/service/service.go`, `Start`). A client that calls as soon as the
name appears can find no default collection.

Done when the service sends `READY=1` to `$NOTIFY_SOCKET` after it has
exported its collections and aliases, and a unit with `Type=notify` starts its
dependents only then. Without `$NOTIFY_SOCKET`, as when D-Bus activates it,
nothing changes.

## Next
Send the notification at the end of `Start`, with `github.com/coreos/go-systemd/v22/daemon`'s
`SdNotify` or a few lines over the socket, and document `Type=notify` for the
unit in the README.
