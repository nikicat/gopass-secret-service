---
status: todo
tags: [bug, store]
---
# A secret that is not one line is mangled when stored

## Goal
A secret's bytes come back exactly as they were stored, and its value can never change the item's attributes.

CreateItem stores the secret with `sec.SetPassword(string(item.Secret))` (internal/store/gopass.go:402, and :452 on update). gopass's `AKV.SetPassword` writes the value verbatim as the first line, newlines included, and `ParseAKV` then takes only line 1 as the password: the rest becomes body, and each later line holding `: ` becomes a key-value pair. So GetItem (gopass.go:363, `sec.Password()`) returns the first line, and a value with a line like `_ss_label: x` or `api: github` rewrites the item's metadata or attributes.

Found 2026-12-08: secrets-dispatcher stores its HTTP proxy CA as a PEM (cert and key), reads back `-----BEGIN CERTIFICATE-----` alone, and so makes a new CA at every start ("the stored CA does not parse"), with a gopass signing prompt for each.

Done means: multi-line, binary and `key: value`-shaped values round-trip with the item's attributes unchanged, in a test.

## Decisions
- Encode on write, decode on read: a value that is not one line of printable UTF-8 is stored base64, marked by a key such as `_ss_encoding: base64`. A plain value is stored as before, so items made with the gopass CLI keep their meaning: the password is line 1, and the body (notes, metadata) is never part of the secret.
- GetItem reports the stored `_ss_content_type` instead of always `text/plain`.

## Ruled out
- GetItem returning the whole stored text: it would hand the body to clients as the secret (the item's `_ss_*` lines, its attributes, a gopass user's notes), the stored text has no boundary between value and body, and the injection through `: ` lines stays.

## Next
Write the round-trip test against GopassStore, then the encoding in CreateItem and its update path, and the decoding in GetItem. Items already mangled (the dispatcher's two CAs) stay so; the dispatcher replaces them at its next start.
