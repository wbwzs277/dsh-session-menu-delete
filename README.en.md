# dsh-session-menu-delete

Adds a **Delete session** item to the three-dot menu on session rows in the DeepSeek Harness (DSH) Web GUI, right below **Archive session**. After confirmation, it permanently removes the session's on-disk record and projection cache, and immediately removes the row from the sidebar.

DSH only ships **Archive** — archiving hides the row while the JSONL logs keep accumulating on disk. This plugin fills that gap.

> **Deletion is permanent.** There is no trash and no recovery path. Do not use this if you want reversible deletion.

- Fully local: the host half listens on loopback only, makes no outbound requests.
- No edits to the profile's `cordis.patch.yml`: ships its own bundle patch.
- Platforms: Windows / macOS / Linux (no platform-specific APIs).

[中文](README.md) | English

## Install

Clone to a path **without spaces** (Windows `link:` + `pnpm install` creates a junction; spaces or special characters can break it):

```bash
git clone https://github.com/Dcmwfg/dsh-session-menu-delete.git
```

Then edit two places in the profile's `package.json`:

```jsonc
// ~/.dsh/profiles/desktop/package.json
"dependencies": {
  // Point at the cloned directory (use forward slashes on Windows)
  "dsh-session-menu-delete": "link:/path/to/dsh-session-menu-delete"
},
"dsh": {
  "profile": {
    "bundles": [
      // ...existing entries...
      "dsh-session-menu-delete"
    ]
  }
}
```

Profile directory: `%USERPROFILE%\.dsh\profiles\desktop` on Windows, `~/.dsh/profiles/desktop` on macOS / Linux.

Run `pnpm install` in the profile directory, then restart DSH. The **Delete session** item appears in the three-dot menu on session rows.

The plugin's own `cordis.patch.yml` (`- insert:` entry) is loaded by the bundle patch mechanism, so **do not** edit the profile's `cordis.patch.yml`.

### Try it without installing

Run the self-tests against temporary directories and dummy sessions created inside your real `.dsh` (`real-home-test` creates and removes its own dummy sessions):

```bash
cd dsh-session-menu-delete
node scripts/selftest.mjs
```

## Uninstall

1. Remove `"dsh-session-menu-delete"` from `dsh.profile.bundles`;
2. Remove the matching entry from `dependencies`;
3. Run `pnpm install` in the profile directory and restart DSH.

The menu item disappears. **Deleted sessions do not come back** — there is no trash.

## Usage

Sidebar → "…" on a session row → Delete session → permanently delete.

## Implementation

The client half (`lib/client.js`) registers two slots:

- `sidebar.workspaces.session.menu.item`, order `440`: the menu item.
- `shell.overlay`: the confirmation dialog.

The host half (`lib/index.js`) starts a loopback-only route:

- `GET  /api/dsh-session-menu-delete/health`
- `POST /api/dsh-session-menu-delete/delete` with `{ "sessionId": "<uuid>" }`

Deletion order (must not change):

1. If the session is live, detach it via `sessions.liveEntryFor()` + `detachEntered()`, then detach the agent;
2. Wait 800 ms for the persistence writer's drain to finish;
3. Remove `<DSH_HOME>/sessions/<workspaceKey>/<id>/` and `storages/session_projcache/sessions/<id>.json`;
4. Wait 400 ms and delete the projection cache again + `table.delete(id)` (the cache service writes back once asynchronously on `session/disposed`);
5. `ctx.emit('api-session/removed', id)`.

Both directory names and cache file names come in two forms: bare UUID and `session-<uuid>` (used for unnamed new sessions). The plugin looks up the exact id first and then the alternate form — both spellings refer to the same session. **If the directory is missing and only the cache is found, the route does not report success**; it returns 500 `partial`, because deleting only the cache makes the row reappear on refresh.

## Self-tests

```bash
node --check lib/index.js && node --check lib/client.js
node scripts/selftest.mjs       # 40 checks: paths, log-name versions, two name forms, live detection, deletion, origin guard
node scripts/route-test.mjs     # 14 checks: real HTTP routes + 403 guard (temporary directory only)
node scripts/client-test.mjs    # 30 checks: client rendering and POST contract
node scripts/real-home-test.mjs #  9 checks: dummy sessions under the real DSH_HOME
```

## Compatibility

DSH has no public "session file operations" API. This plugin relies on sidebar slots, the session directory layout, and in-memory session services. The first two are stable contracts; the last is internal.

**Log file names are not hard-coded.** The host generates names that follow the format version (`session.jsonl` / `session.vN.jsonl`, plus `.zstd` when compressed) and resolves them by scanning the directory for the highest version. The plugin uses the same rule, so old v3 sessions can be deleted and future v5/v6 formats keep working as long as the naming rule holds.

**Internal APIs used** (no public contract; a host refactor may break them):

| Location | Use | Failure symptom |
| --- | --- | --- |
| `sessions.liveEntryFor()` / `detachEntered()` | Detect and detach live sessions | Live sessions cannot be deleted (409 with reason); cold sessions unaffected |
| `agents.store?.get?.()` / `agents.detachEntered()` | Detach agent | Optional; failure does not affect disk deletion |
| `ctx.get('sessionProjectionCache')` `table` | Delete projection cache entry directly | Optional; degrades to deleting the JSON file only |

The first two use optional chaining and fallbacks, so the plugin degrades rather than crashes when the host drops them. **Worst case: disk is deleted but the sidebar row stays until refresh; no other session data is lost.**

**Disk layout assumptions**: `<DSH_HOME>/sessions/<workspaceKey>/<sessionId>/` (bare UUID or `session-<uuid>`) and `<DSH_HOME>/storages/session_projcache/sessions/<id>.json` (same two forms). `DSH_HOME` resolves in order: injected config → `DSH_HOME` → `DSH_HOME_DIR` → `~/.dsh`, and the directory must contain at least one of `sessions` / `storages` / `profiles`.

**Slots required** (official client extension points; renaming hides the menu item):

- `sidebar.workspaces.session.menu.item` (list, scope root) — session row three-dot menu; pin / rename / fork / archive / session-id live in the same slot. This plugin uses order `440`, after archive (`400`).
- `shell.overlay` — confirmation dialog.

The host half declares `inject = ['webServer']`, so it **only runs in desktop / dsh web builds that provide a web server**. In CLI-only builds the service is absent and the plugin simply does not start.

## Boundaries

- Only deletes cold sessions or live sessions that can be safely detached; otherwise returns 409 and leaves the disk untouched.
- At least one of the session directory or projection cache must exist; **cache-only returns 500 partial** to avoid pretending the deletion succeeded.
- Loopback + same-origin checks only; external origins get 403. Loopback accepts `127.0.0.0/8`, `::1`, IPv4-mapped addresses and `localhost`; when DSH configures `trustedHosts`, the host reported by `webServer.getOrigin()` is also allowed.
- Does not touch `workspace.json`: the client's `deriveFlat` skips rows missing from `list.byId[id]`.

## License

MIT — see [LICENSE](LICENSE).
