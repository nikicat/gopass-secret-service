---
status: todo
tags: [store, unsmell]
---
# The default content type "text/plain" is spelled in five places

## Goal
"text/plain" is written in five places across the gopass and keyring stores and the CLI. One exported const (e.g.
store.DefaultContentType in internal/store/store.go) used by every site.

Found by the /unsmell run 20261208-222159 (finding b1-9).
