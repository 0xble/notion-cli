# Maintenance

## Background

Maintained fork: `0xble/notion-cli` of `lox/notion-cli`; the maintained branch is
`main`. The named upstream branch means upstream's live default branch, resolved on
every run before fetching; it is not statically pinned to `main`. Canonical checkout:
`/Users/brianle/Repos/notion-cli`. Accepted upstream
baseline: `aa6f492f0f70175ceb6620b213f4a5ee2c347024` (fetched 2026-09-09). Publish
only to `origin`; never push to `upstream`.

## Preserve

- Profile-scoped OAuth/API configuration remains portable, serialized, and reports
  refreshable authentication honestly.
- Official API search, local-image upload, page properties/icons, and data-source
  reads retain their tests; source sync, publication, installation, and runtime
  activation are separate stages, each with its own proof.

## Active patches

All entries are active; source differences were confirmed against upstream's
then-current default branch on 2026-09-09.

Read every linked support file on every maintenance run. This root is the sole
enrolled contract; support files extend its shared Preserve, Update, and Verify
requirements with the complete patch records and focused proof.

| Unit | Required behavior | Load when | Contract |
| --- | --- | --- | --- |
| Authentication | Portable profiles and serialized, truthful authentication | Every maintenance run; also scoped authentication authoring | [Details](maintenance/authentication.md) |
| Official API | Safe image uploads, data-source reads, full properties, icons, and search | Every maintenance run; also scoped API authoring | [Details](maintenance/official-api.md) |
| Distribution | Fork version and installation flow | Every maintenance run; also scoped distribution authoring | [Details](maintenance/distribution.md) |

## Update

Every run resolves upstream's live default branch before fetching it, then fetches
`origin` and `upstream` separately, reconciles `main` onto latest
`upstream/$UPSTREAM_DEFAULT`, preserves only active recorded patches, live-checks
each typed upstream record, and runs `mise run test && mise run build` before
publication. Update this contract with any patch addition/change/retirement;
missing or stale coverage blocks publication. Immediately before `Updated` or
`Already current`, resolve and fetch upstream's live default branch again and require
zero upstream-only commits; otherwise fix and retry.
Resolve conflicts with a recorded patch in the fork PR, keeping upstream behavior plus the patch's intent and adding or keeping its regression test. Fix failing gates and retry under the normal reviewed path, never weakening a test or gate. Publish to `origin`, then run
the repository install path and verify the installed command. Escalate to Brian only when a patch's intent cannot be preserved, the same fix fails twice, rollback fires twice, or the change crosses money, credentials, production-customer systems, or routing outside this contract.

## Verify

Require a fresh final fetch with zero upstream-only commits and, after publication,
local `main` SHA equal to `origin/main`. After installation, require installed/runtime
SHA proof.
