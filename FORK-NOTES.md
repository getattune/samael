# Attune fork of `samael`

Upstream: https://github.com/njaremko/samael

This fork lives at `getattune/samael`. We track upstream `master` and carry a small set of patches that haven't been released or merged. The branch `attune-saml-fixes` is the canonical branch consumed by `core_api`.

`core_api/Cargo.toml` should pin to a specific commit sha on this branch, not the branch name.

## Patches we carry

| Source | Issue / PR | What it fixes | Commit on our branch |
|---|---|---|---|
| Upstream PR [#85](https://github.com/njaremko/samael/pull/85), merged 2026-03-23 | Linux `c_char` ABI mismatch | `cargo build` failure on `aarch64-unknown-linux-gnu` and `x86_64-unknown-linux-gnu` (the production target) due to `*const i8` casts that assume signed `c_char`. | `f879f19` (inherited from upstream master) |
| Out-of-tree commit by Mike Burgess (turbot.com) referenced from upstream issue [#82](https://github.com/njaremko/samael/issues/82) | `xmlsec 1.2.3x` requires `xmlSecAddIDs` for child-node ID resolution | `Crypto::reduce_xml_to_signed` calls `verify_node` directly instead of `verify_document`, so xmlsec 1.2.3x can't resolve `URI="#xxx"` references to child elements (e.g. the inner `<saml:Assertion ID="…">` of a doubly-signed Okta response). Affects Ubuntu 22.04 (ships `libxmlsec1 1.2.33`) and Debian 12+. | `82e59c1` |

## How we acquired the #82 fix

The fix exists on `turbot/master` (https://github.com/turbot/samael) — Mike Burgess of Turbot pushed it on 2026-04-14 without opening a PR. We added `turbot` as a remote, fetched their `master`, and based our `attune-saml-fixes` branch on it.

## Upkeep

- **Each upstream release** (next will be 0.0.21 per Issue #91): rebase `attune-saml-fixes` onto the new tag. Drop any patches whose fix has been merged upstream.
- **Each upstream master push**: optional rebase if relevant. The patches we carry are small enough that rebases should be near-trivial; if a rebase is complex, that's a signal upstream changed something we care about — investigate before resolving.
- **Watch upstream Issue #82** for a merged PR. When it merges and a release ships, drop our patch.
- **Watch upstream Issue #91** for a release announcement. Once released, we can pin to crates.io instead of git for the c_char fix.

## Pinning convention

In `core_api/Cargo.toml`:

```toml
samael = { git = "https://github.com/getattune/samael", rev = "<full 40-char sha>", features = ["xmlsec"] }
```

**Never use a branch name as the rev.** A future force-push could change what the branch points at. Always pin a full sha.

## CI for this fork

TBD. The fork is small enough that running `cargo test --features xmlsec` on Ubuntu 22.04 (the production target) via GitHub Actions is the right baseline. Defer until first incident requires it.

## Security considerations

This fork's branch is small enough to fit in a single code review. Before any rebase that touches `src/crypto/xmlsec/*` or the SP/IdP signing/verification paths, a security-aware review is required. The patches we carry are auditable — keep them that way.
