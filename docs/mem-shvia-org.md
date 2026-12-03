# mem.shvia.org — the memory server

> **Status:** `ACTIVE` · Production runs the published `3.7.0` Docker image
> on schema V117. The service and panel checks passed on 3 December 2026 at
> about 20:00 UTC. The release uses the upstream tag at `e1ddfb344`.
> [Upstream release](https://github.com/akitaonrails/ai-memory/releases/tag/v3.7.0)
> · no fork release yet for `v3.7.0`

| | |
|---|---|
| Machine | `blue3site`, `100.64.100.125`, office network only |
| Access | `ssh samir@100.64.100.125`, then `sudo` |
| Public address | `https://mem.shvia.org`, an Apache vhost on the same machine proxying to `http://127.0.0.1:49374/` |
| Deploy | `docker compose` in `/srv/ai-memory`. `docker-compose.yml` holds the bearer token (mode 600); `./data` is bind-mounted at `/data` |
| Image | `akitaonrails/ai-memory:3.7.0`, pinned to `sha256:4ef5995c047af523114ad6f661448b241aa17a6c8260453f48a2ba3334a330d7` |
| Data | The SQLite database is on schema V117 and was about 55.4 GB at V115. `/srv` is 344.5 GiB with about 225.8 GB free after the cutover. `vgsys00` has 78 GiB of unallocated space. |

**Not** `shvia-site` (`100.64.100.242`, the app server), and **not** `170.233.231.20`
(the public IP, which appears in `AI_MEMORY_ALLOWED_HOSTS` and was once read as the
address). `deploy/ai-memory-servidor.md` in shvia-web still names `shvia-site` and
`2.0.0`.

## Production upgrade to 3.7.0, 3 December 2026 UTC

- 3.7.0 adds two migrations. V116 creates an empty
  `consolidation_chunk_progress` table, and V117 indexes
  `session_consolidation_jobs`. 3.6.1 refuses a V117 store with "memory
  database schema is newer than this ai-memory build", which a local Docker
  rehearsal confirmed. A rollback therefore needs the V115 file as well as the
  old image.
- `upgrade-3.7.0.sh` ran on `webs` as the `systemd-run` unit
  `aimem-upgrade-370`, starting at 19:51:29 UTC. It stopped 3.6.1 and checked
  that the WAL was empty. It then took a reflink copy of the stopped V115
  store into `upgrade-3.7.0/rollback-v115/` and wrote a cold archive of
  `data/` and the Compose file. The archive,
  `backup-3.6.1-20261203T195129Z-pre-v3.7.0.tar.zst` (1,376,920,192 bytes),
  passed a full read and has a SHA-256 sidecar.
- 3.7.0 applied V116 and V117 within milliseconds and reached health 7 s after
  start. The service was down for 267 s in all. The log since start had no
  `ERROR` lines. It printed the expected boot notice that no pre-migration
  package existed.
- Checks from the workstation after the switch all passed:
  - MCP `initialize` reports 3.7.0.
  - `/api/v1/workspaces` answers 401 without the token and 200 with it,
    listing 3 workspaces.
  - MCP search works.
  - Hook events queued on the workstation during the stop were delivered.
- The `samirhv.com.br` AI-MEMORY dashboard counts were at or above those of
  1 December, 22:05 UTC: 1,323,747 observations, 505 pages, 3,387 sessions,
  197 projects and 266 open handoffs. Embeddings were the exception, going
  from 6,278 to 6,215 over the two days. That drop has not been traced.
- To roll back to 3.6.1, which drops everything 3.7.0 wrote:
  1. Stop the service.
  2. Move `data/db/memory.sqlite*` aside.
  3. Run `cp -a --reflink=always upgrade-3.7.0/rollback-v115/memory.sqlite data/db/memory.sqlite`.
  4. Restore `upgrade-3.7.0/docker-compose.yml.3.6.1` and start the service.

  The reflink copy shares blocks with the live store, and it grows as 3.7.0
  rewrites pages. Remove it once 3.7.0 has run stably.
- Following the run has three catches:
  - `tail -f run.log` right after `systemd-run` can fail with "no such file"
    before systemd creates the log.
  - `--collect` removes the unit when it exits, so `systemctl status` then
    reports it as not found.
  - Only root can read `run.log`.

## Production patch upgrade, 26 November 2026 UTC

- The 3.6.0 service stopped at 11:58:28 UTC. The cold archive of the
  checkpointed V115 store and Compose configuration passed a full read and
  SHA-256 verification before Compose switched to 3.6.1. The archive
  `backup-3.6.0-20261126T115828Z-pre-v3.6.1.tar.zst`, its checksum, and the
  original Compose file are in the root-only 3.6.1 upgrade directory under
  `/srv/ai-memory`.
- All 115 SQL migrations match 3.6.0. The new image started on the same V115
  data directory. Checks passed for health, authentication, workspace listing,
  search and MCP through loopback and Apache, plus the deployed
  `ai-memory-web` schema probe and the public HTTPS health endpoint. The
  container reached healthy in 4 minutes, and all checks completed in
  5 minutes and 36 seconds from the stop.
- For an image rollback, restore the saved 3.6.0 Compose configuration and
  recreate the service with the cached, digest-pinned 3.6.0 image over the
  current V115 data. The cold archive is available for data recovery.

## Storage expansion and the 3.6.0 rehearsal, 24–25 November 2026

Hyper-V added a 328 GiB virtual disk to `blue3site`. The new physical volume
joined `vgsys00`. The existing XFS filesystem at `/srv` grew by about 250 GiB
to 344.5 GiB while the service stayed online. The volume group has **78 GiB of
unallocated extents** for future use. LVM metadata was saved under `/root`
before the change.

A brief stop of about ten seconds produced a reflink copy of the checkpointed
V99 store. The old service resumed while a verified compressed archive of
that copy was restored to a separate directory. The digest-pinned 3.6.0 image
migrated the restored database, starting at 46.43 GB, through V115 with no
published ports. The database and WAL peaked at about 69.78 GB together. The
migrations reached HTTP health in about 2 h 35 min. The SQLite `quick_check`,
record counts, authenticated search and MCP, and the deployed
`ai-memory-web` schema probe passed on the migrated copy.

## Production cutover, 25 November 2026 UTC

- The 3.4.2 container stopped at 01:38:43 UTC. A new checkpointed V99 archive
  was verified and restored into an isolated directory. The archive preserves
  the Compose configuration and has a verified SHA-256 sidecar. The original
  V99 data directory was retained for rollback.
- The restored copy started migrations at 01:43:03 UTC. The database and WAL
  peaked at 69.78 GB together. The session, observation, latest-page, and
  handoff counts matched the pre-migration store. The Compose service exposed
  3.6.0 after the isolated V115 checks passed.
- The new container started at 04:06:42 UTC. Checks through loopback and Apache
  passed for health, authentication, workspace listing, search, and MCP. The
  `ai-memory-web` schema probe also passed. The public health endpoint returned
  HTTP 200 from the workstation. The cutover took 2 h 28 min 54 s through
  acceptance.
- The verified archive `backup-3.4.2-20261125T013844Z-pre-v3.6.0.tar.zst`, its
  checksum, the earlier Compose file, and the original `rollback-v99-data`
  directory are in the root-only 3.6.0 upgrade directory under `/srv/ai-memory`.
  Before reverting, preserve the V115 data and reconcile writes accepted after
  the switch. Restore the V99 data and earlier Compose file before starting
  3.4.2. Rehearsal containers and uncompressed rehearsal copies were removed
  after the production checks.

## The machine, measured on 02/11/2026

`blue3site` is a **Hyper-V guest** (the ACPI tables read `VRTUAL MICROSFT`), and it
is not dedicated to this server.

| | |
|---|---|
| CPU | 8 vCPU: Intel Xeon Silver 4214R @ 2.40 GHz, 1 socket, 4 cores × 2 threads as the guest sees it |
| Memory | 7.7 GiB (7,850 MB) and 1.9 GiB of swap, none in use. About 6.8 GB of it is page cache, mostly the database |
| Disk | One 126 GB virtual disk, LVM: `/srv` 94.5 GB (69 GB used), `/` 7.6 GB (79% used), `/var` 7.6 GB, `/var/log` 11.4 GB, `/tmp` 1.9 GB, `/boot` 976 MB |
| Also on it | Apache, PHP-FPM 8.4, MariaDB, `notes-server`, `fail2ban`. The `ai-memory` container is the only Docker container |
| ai-memory footprint | 250 MiB of memory and 0.4% CPU a minute after the 3.3.1 start. CPU and memory pressure (PSI) read 0; IO pressure read 4 to 6% only while the cold backup ran |

What limits this server is **IO and the one-way, offline upgrade**, not CPU or
memory: a 45 GB SQLite file on a single virtual disk, with the only backups on
the same volume (`/srv`). An upgrade needs the container stopped for the backup,
so the downtime is the backup time (about 2 min 40 s of `tar` plus 50 s of
verification on 02/11).

On 02/11/2026 the guest restarted twice within two minutes, the first time
abruptly (below). The cause is not established. The guest journal shows no panic,
no out-of-memory kill and no disk error (the `fd0` I/O error is the virtual
floppy), so the place to look is the Hyper-V host, which this repository cannot see.

The guest restarted once more on 04/11/2026 at 16:42 (-03): the journal of the
previous boot ends at 16:42:17 and the next boot starts at 16:42:29, so it was an
orderly restart this time. The container came back by itself (`Up 25 hours` the
next day) and the log holds no `ERROR` line. The cause is not established either.

## The clients, measured on 15/11/2026

What the server holds says which client machine and agent still report, which a
client's own configuration cannot. Read-only, on the live database (`PRAGMA
query_only`), grouping `sessions` by `agent_kind` and by the first part of `cwd`
(`/home/` is the Linux workstation, `/Users/` the MacBook):

| Origin | Sessions | Last one |
|---|---|---|
| Claude Code, Linux workstation (`samirb3`) | 1,705 | live (observations arriving seconds ago) |
| Claude Code, MacBook | 1,043 | **10/09/2026**: nothing for 66 days |
| Codex, any machine | **0, ever** | n/a |
| `other` without a `cwd` (ShvIA Web chat turns: only `user-message` and `assistant-response` events) | 403 | 06/11/2026, in bursts on 20/10, 02/11 and 06/11 |

A session id is stored as the raw 16 bytes of the UUID, so `hex(id)` finds it; that
was checked against the session that ran the query before trusting an empty result
for Codex.

**Codex captured nothing because its hooks had no server URL.** Every hook was
`trusted` (asked from `codex app-server`, `hooks/list`), but they were the Claude
Code scripts, and those read `AI_MEMORY_HOOK_URL`, defaulting to
`http://127.0.0.1:49374`, where nothing listens. Claude Code gets that variable
from the `env` block of its `settings.json`; Codex runs hooks from its app-server
daemon, which is started detached and inherited the shell's `AI_MEMORY_SERVER_URL`
and token but not `AI_MEMORY_HOOK_URL` (`shell_environment_policy.set` in Codex's
`config.toml` applies to the commands Codex runs, not to its hooks). The scripts
would also have recorded every Codex session as `claude-code`.

**What the `3.4.7` client changed, tested before it touched anything.** A throwaway
`3.4.2` server with an empty store and the generated hooks of `3.4.7` in a fake
`HOME`: both agents' events were stored by the old server, with `agent_kind`
`codex` and `claude-code` respectively, four observations each and no error. The
installer bakes `AI_MEMORY_HOOK_URL=<url>` into each hook command (shell hooks) or
the server URL (native hooks), so the daemon's environment no longer matters, and
`ai-memory upgrade` re-stages only the agents that already have a directory under
`~/.local/share/ai-memory/hooks/`: Codex had none, so it needed its own
`install-hooks --agent codex --apply`.

Two traps found on the way. The installer **adds** the new Codex hooks next to the
old script entries instead of replacing them, so the old ones have to be removed by
hand or every event is captured twice, one of them as the wrong agent. And the
wrapper forwards `CLAUDE_CONFIG_DIR` into its container: a test of `install-hooks`
in a fake `HOME` must unset `CLAUDE_CONFIG_DIR` and `CODEX_HOME`, or the installer
targets the real path (here it was stopped only by a permission error).

Done on the workstation: wrapper, image and native client on `3.4.7`; Claude Code
hooks refreshed in both configuration directories (`~/.claude` and
`~/.claude-pessoal`, the `env` block kept); Codex hooks replaced by the seven native
`--agent codex` ones. Codex reports them as `modified` and skips them until the
person trusts them in `/hooks`, which is the person's decision; until then it
captures nothing, as before. Still open: that trust, the MacBook (silent since
10/09, no access from here), and the ShvIA side: `anna` exports only when
`AI_MEMORY_URL` is set, which it is not, and ShvIA Web sends through each person's
`ai_memory_servers` row, checked with `shvia:ai-memory:verificar-destinos`.

## Agents wired on the workstation, 30 November 2026

The server had been moved to `3.6.1` by then; the native client on the workstation
stayed at `3.4.7` and worked against it. Everything below was written with
`ai-memory install-hooks` or `install-mcp` (`--server-url https://mem.shvia.org
--apply`); the replaced files are copied to
`~/.local/share/ai-memory/backup-clientes-20261130/` (names start with a dot, so
list it with `ls -a`).

| Agent | What was written | Checked with a real session |
|---|---|---|
| Claude Code, three config dirs (`~/.claude`, `~/.claude-pessoal`, `~/.claude-blue3`) | already wired on 15/11: ten shell hooks and an `env` block each, plus the HTTP MCP entry | yes: `claude-pessoal` and `claude-blue3` are capturing live; the default dir had no session in 48 h, its config checks out |
| Codex | seven native hooks (15/11) | **no**: Codex reports them `modified` and skips them until the person trusts them in `/hooks` |
| Grok CLI | `~/.grok/hooks/ai-memory.json`, `~/.grok/rules/ai-memory-handoff.md`, `[mcp_servers.ai-memory]` in `config.toml` | yes: one headless prompt gave an `agent_kind: grok` session with seven observations |
| OpenCode 2.0.31 | plugin `~/.config/opencode/plugins/ai-memory-opencode2.ts`, `opencode.json` with `mcp.servers` | yes: one prompt gave an `open-code` session with three observations |
| Cursor | wired and then **removed the same day**, because the person does not use it: the hooks file, the staged hook scripts and the `ai-memory` entry of `~/.cursor/mcp.json` are gone (the entry had been added on 27/11 and read `${env:AI_MEMORY_AUTH_TOKEN}`) | not applicable; the app itself is still installed |
| Claude Desktop | `mcpServers.ai-memory` through `npx -y mcp-remote` (the other keys are untouched) | no: needs a full quit and relaunch; the same bearer token answers 200 on `/mcp` |

Two properties worth knowing. Native hooks read the bearer token from
`~/.local/share/ai-memory/auth-token` (mode 600), not from the environment, so they
work for an app opened outside a terminal; an MCP entry that reads
`${env:AI_MEMORY_AUTH_TOKEN}` (the removed Cursor one did) fails with 401 unless the
app is started from a shell that loaded the token. The MCP entries for Grok, OpenCode and Claude
Desktop hold the token inline in files of mode 600, like the Claude Code and Codex
configs already did.

**Not wired:** Grok Bot (`/opt/Grok Bot`, an Electron agent that uses the machine
through a local exec daemon). It keeps its own `~/.grokbot/settings.json` with an
empty `mcpBoxServers` list and has no hook or MCP file the installer knows. Hermes,
Copilot CLI and VS Code showed no use in the last two months, and Gemini is not
installed. The MacBook is in the next section; the other machines are still unchecked.

## Agents wired on the MacBook, 30 November 2026

The MacBook had no client, no hooks and no MCP entry: its last session on the
server was from 10/09/2026. Installed the release client pinned to the server's
version (`AI_MEMORY_VERSION=3.6.1 sh install.sh`, checksum verified, into
`~/.local/lib/ai-memory` with a link in `~/.local/bin`) and **no local server**
(`ai-memory setup` was not run). The bearer came from the workstation over SSH
into a shell variable, never printed or pasted; `install-hooks --apply` stored it in
`~/Library/Application Support/ai-memory/auth-token` (mode 600). The startup log
line of every command reads `server_url=http://127.0.0.1:49374/`; it is printed
before the flag is applied, and the written files hold `mem.shvia.org` and no
loopback address.

| Agent | What was written | Checked with a real session |
|---|---|---|
| Claude Code (`~/.claude`) | native hooks in `settings.json`, HTTP MCP entry in `~/.claude.json` | yes: a one-word prompt through `claude-me` gave a `claude-code` session from `/Users/samir` with start, prompt, stop and end |
| `claude-me`, `claude-b3` | nothing separate: both shell functions only move the credential store (`CLAUDE_SECURESTORAGE_CONFIG_DIR`) and read the same `~/.claude/settings.json` | covered by the row above |
| Codex | seven native hooks in a new `~/.codex/hooks.json`, MCP entry in `config.toml` | no: waits for the person to trust the hooks in `/hooks` |
| OpenCode | plugin `~/.config/opencode/plugins/ai-memory.ts` (the installer probed the version and chose the V1 plugin), new `opencode.json` | not yet |
| Claude Desktop | `mcpServers.ai-memory` through `npx -y mcp-remote` | not yet: needs a full quit and relaunch |

**Not wired:** Grok Bot.app (same as on the workstation), SShvTerm.app (unknown
whether it runs an agent). ShvIA.app's Claude engine ignores the person's
settings (`settingSources: []`); shvia-desktop PR #258 (1.45.0) makes its runner
forward events through the native hook found in this `settings.json`.

## Rehearsal for 3.4.2 to 3.4.4, 09/11/2026: it does not fit the disk

The range is `v3.4.2` to `v3.4.4` (two releases, 161 commits) and brings two
migrations. **V100** is the owner's PR #2019 (merged upstream on 06/11 with three
maintainer commits on top): it adds two generated columns, `title_parts` and
`body_parts`, to `pages` and `observations` and drops and rebuilds both full-text
indexes to index them, so `alpha` finds `foo-bar-alpha`. V101 adds a `manual` flag
to handoffs and is instant. The same range also carries nine security advisories
(see the end of this section).

Rehearsal on a workstation, from the cold backup taken before the `3.4.2`
upgrade (schema 88, 45.8 GB, sha256 checked), brought to `3.4.2` and then to
`3.4.4`; no backup at schema 99 exists, so the first step repeats V97 to V99. The
token was a fake one and the copy was deleted afterwards:

| | Result |
|---|---|
| `3.4.2` start to "ready" (V97 to V99) | **11 min 40 s**. The rehearsal of 05/11, from another backup, took 7 min 38 s, so the same workstation varies by about 50% between runs. `memory.sqlite` went from 45,820,325,888 to 46,416,343,040 bytes, **+596 MB**, exactly what production grew on 05/11 (the 05/11 rehearsal had grown 7 MB; the reason for the difference was not found) |
| `3.4.4` start to "ready" (V100, V101) | **22 min 40 s** (1,360 s) |
| Write-ahead log | grew to **14.26 GB** (14,255,776,832 bytes), against 5.37 GB for V97, then the checkpoint cut it to 64 MB. At that moment the database file was already 54,647,263,232 bytes, **+8.23 GB**, with the whole log still on disk: the peak is about **22.5 GB above the current database** |
| Index tables (sum of the `*_fts_*` shadow tables) | `pages_fts_data` 5,048,233,984 to 13,641,101,312 bytes (**2.7 times**, not the "roughly twice" of the changelog); `observations_fts_data` 288,391,168 to 513,912,832 (1.8 times). Between the start and V99 they had moved by 4 MB, which is why the 596 MB of V97 is not index |
| Container | its writable layer stayed at 0 B: V100 writes only under `data/db` |
| Counts | 867 latest pages (61,285 versions), 3,127 sessions, 887,167 observations; workspaces `default` 144 / 824, `samirhv-shvia` 24 / 41, `shvia` 2 / 2. The version count read 61,283 after the first start and 61,285 after the second, with the same 867 latest pages (not checked further) |
| Index | `status`: FTS 61,285 / 61,285 pages and 887,167 / 887,167 observations, 0 latest pages missing an embedding. `PRAGMA quick_check` `ok` and the FTS5 `integrity-check` `ok` on both indexes (25 min 52 s on the 54.6 GB file) |
| HTTP and search | `workspaces` 200, `search` 200, 401 without the token, MCP `initialize` 200. Queries returned `sqlite` 4, `memory` 50 (the limit), `ai-memory` 50, `upgrade` 2, `docker-compose` 1, `compose` 1, `run-managed` 0, `zebrafinch` 0. They were not compared with `3.4.2` on the same data, so this shows that search answers, not that V100 finds the parts of a word; upstream's tests cover that |

**What it means for production.**

- **Disk.** The peak is about 22.5 GB above the database, the cold backup adds
  0.9 GB, and the script's watchdog stops the container below 4 GB free: about
  **27.5 GB free are needed, and `/srv` has 24**, with no free extent in the volume
  group (`VFree 0`). Run as it is, the migration would hit the watchdog near its
  end, after more than an hour down. It would not be applied until the virtual disk
  is larger. Afterwards the database is about 54.6 GB and `/srv` would have about
  15 GB free, so the extra space is not only for this run.
- **Time.** 22 min 40 s times the 3.5 to 4.2 seen on V97 is 79 to 95 minutes, plus
  about 4 minutes of cold backup: **85 to 100 minutes down**. An estimate, not a
  measurement, and the workstation's own variation (above) is wide.
- **State.** `/srv/ai-memory/upgrade-3.4.4.sh` is on the server (mode 700) and
  has **not been run**. Against `upgrade-3.4.2.sh` it differs in the header, the tags
  (`3.4.2` to `3.4.4`), the expected schema (101) and the wait (14,400 s instead of
  5,400 s). The server is still on `3.4.2`.

**Security advisories in the range.** `v3.4.3` lists one and `v3.4.4` eight. Read
from the changelog only, not from the code or the severity ratings: those that
touch the server image are the cross-project leak in session consolidation
(GHSA-xfgc-hc4c-wj7h), the capture sanitizer letting a key glued to a word through
(GHSA-6pmr-q79m-87vp, which does not rewrite text already stored) and browser
caching of restricted `/api/v1` reads (GHSA-462j-m6hw-9gpf, relevant only to a shared
browser profile). The others concern the client (`ai-memory upgrade`, `ai-memory run`,
the macOS app) or `ai-memory restore`, which the rollback here does not use.

## Rehearsal for 3.3.1 to 3.4.2, 05/11/2026

The range is `v3.3.1` to `v3.4.2` (five releases): three new migrations, V97 to
V99. V98 creates `query_page_signals`, a small table, and V99 adds a nullable
`observations.file_path` with a partial index; neither rewrites a table. **V97
drops and rebuilds `pages_fts` and `observations_fts`** to stop treating `/` as a
token character, so `ops.rs` and `ops` now match `crates/store/src/ops.rs`. That
rebuild reads every page version and every observation, which is why this range
is minutes and the last one was seconds.

Rehearsal on a workstation, on the cold backup taken just before the `3.3.1`
upgrade (schema 88, 45.7 GB), first brought to `3.3.1` and then to `3.4.2`. The
token was a fake one and the copy was deleted afterwards:

| | Result |
|---|---|
| `3.3.1` on the copy (V89 to V96) | applied within about a second; the counts were those of production on 02/11: 909 latest pages, 3,089 sessions, 839,396 observations |
| `3.4.2` start to "ready" (V97 to V99) | **7 min 38 s** (20:40:14 to 20:47:52 UTC). The log has no per-migration times, but V98 and V99 are instant by their text, so this is V97 |
| Write-ahead log | grew steadily to **5.37 GB** at the end of V97, then the checkpoint cut it back to 64 MB. `memory.sqlite` went from 45,736,001,536 to 45,743,325,184 bytes, **7 MB more**: the pages freed by the dropped indexes are reused. The workstation's free space dipped by up to 15 GB in the last minute and came back; I could not attribute all of it to the WAL, so treat 5.4 GB as the floor and 15 GB as the ceiling. On the server's XFS `/srv` (about 24 GB free once the backup is written) the script's watchdog stops the container below 4 GB |
| Restart with nothing to migrate | healthy in **7 s**, no `ERROR` in the log |
| Counts after | 909 latest pages, 3,089 sessions, 839,396 observations, workspaces `default` 138 / 866, `samirhv-shvia` 24 / 41, `shvia` 1 / 2: the same as before |
| Index | `status`: FTS 61,172 / 61,172 pages and 839,396 / 839,396 observations, 0 latest pages missing an embedding. `PRAGMA quick_check` `ok`, and the FTS5 `integrity-check` `ok` on both indexes |
| New tokenizer | `observations_fts` matched the phrase `memory sqlite` in 182 observations, `docker-compose yml` in 738 and `src main rs` in 573 |
| HTTP | `workspaces` and `search` 200, 401 without the token, MCP `initialize` 200 (`serverInfo` `3.4.2`, 27 `memory_*` tools). A bare `server/discover` POST answers `-32601`, as the `3.3.1` production log already shows for the probes clients send |
| Search API | seven queries (`sqlite`, `memory.sqlite`, `docker-compose.yml`, `upgrade-3.2.8.sh`, `src/main.rs`, `ai-memory`, `memory sqlite`) returned the same number of hits as production's `3.3.1`: 4, 0, 0, 0, 0, 5, 5 |
| `ai-memory-web` probe | `array ()` with the **deployed** `0.1.6` code against schema 99, plus a positive control (a missing database path made it list the failures). The first run listed failures against the production database path, because the copied tree carried the production `bootstrap/cache/config.php`, which pins it; deleting that cache file in the copy made the probe read the rehearsal database |
| Client `2.5.2` | its shell hooks stored one session with 5 observations (`session-start`, `user-prompt`, `post-tool-use`, `stop`, `session-end`) in `default/ensaio-hooks-teste`, created the summary page, left the spool empty, and redacted a fake `db_password` inside a Claude Code-shaped tool result (the `3.3.3` fix) |

After the start the server ran its scheduled maintenance, which is not a fault:
the forget sweep evicted 52 pages, the hollow-project sweep removed 4 empty
project rows and 432 abandoned sessions were closed, so `default` read 135 / 814
afterwards. The copy was three days older than the clock, and production's own
sweep had evicted 25 pages at 15:08 UTC that day. The count of page versions also
rose by 143 across the two starts (61,029 to 61,172) with the same 909 latest
pages: the earliest rows touched were per-project `index.md` pages written at
20:40:00 UTC, so I take them to be regenerated indexes. That was not checked
further, because the copy is gone.

**What it means for production.** The server runs about 3.5 to 4 times slower
than this workstation (V77 to V88 took 4 min 34 s here and about 16 min there),
so V97 should take **27 to 32 minutes**, plus about 4 minutes of cold backup and
verification: **roughly 31 to 36 minutes down**, against 4 minutes for `3.3.1`.
`/srv/ai-memory/upgrade-3.4.2.sh` is the `3.3.1` script with the tags changed and
the expected schema 99 (it was only copied and syntax-checked; the diff against
the `3.3.1` one is the header comments and that one line). The run itself, below, took 35 min 13 s: V97 was 4.2 times slower
than on the workstation, a little past the 3.5 to 4 assumed here.

## Upgrading: 3.3.1 to 3.4.2 on 05/11/2026

`/srv/ai-memory/upgrade-3.4.2.sh` is the `3.3.1` script with the two tags and the
expected schema (99) changed; the diff against it is its header comments and that
one line. The owner started it from the root console of `blue3site` with the same
`systemd-run` command as before. **The first attempt was typed in the root console
of the application server (`shvia-site`) by mistake**: `blue3site` was untouched
(no unit, no log, the container still on `3.3.1` and healthy), and the run that
counts started a few minutes later, at 21:15:31 UTC. The prompt of the console
(`root@blue3site`) is what to check before pasting.

| Step (UTC) | Time |
|---|---|
| Image pulled, server stopped | 21:15:36 to 21:15:41 |
| Cold backup written and verified | 21:15:43 to 21:19:05 (3 min 22 s), `backup-3.3.1-20261105-181536.tar.zst`, 873 MiB |
| `3.4.2` started, V97 to V99 running | 21:19:06 to 21:50:54, **31 min 48 s** (the rehearsal had taken 7 min 38 s: 4.2 times slower here) |
| API answering 200, then healthy | 21:51:05, then 21:51:36; `DONE` at 21:51:40 |

Downtime: **35 min 13 s** (21:15:41 to 21:50:54), against the 31 to 36 minutes
the rehearsal predicted. The migration was disk-bound here: the container read
the database cold at 6% CPU with IO pressure near 60%, and the write-ahead log
grew at about 3 to 4 MB/s up to **5.98 GB** (the rehearsal peaked at 5.37 GB on a
database 5% smaller), then the checkpoint cut it to 64 MB. `/srv` free space went
from 25 GB to 17 GB at the lowest and came back to 24 GB. The database file grew
from 45,820,325,888 to 46,416,343,040 bytes.

Checks, before and after, directly and through Apache: `workspaces` 200, `search`
200, 401 without the token, MCP `initialize` 200. Workspaces `default` 144 / 824,
`samirhv-shvia` 24 / 41 and `shvia` 2 / 2 on both sides. Counts: 867 latest pages,
3,127 sessions, 887,167 observations before and after; schema 88 is now **99**.
`status` after the start: FTS 61,323 / 61,323 pages and 887,171 / 887,171
observations, 5,037 embeddings with 0 latest pages missing one, the spool empty,
9 hook events accepted and 9 stored with none failed. The container log has no
`ERROR` line and one `WARN` (the standing one about the non-loopback plain-HTTP
bind). The `ai-memory-web` probe printed `array ()`. This session's own MCP tools
(`memory_status`, `memory_query`) answered through `mem.shvia.org`. The container
then used 345 MiB and 0.03% CPU.

Rollback, not needed: stop; delete `data/db`;
`zstd -dc --long=27 backup-3.3.1-20261105-181536.tar.zst | tar -C /srv/ai-memory -xf - data`;
restore `docker-compose.yml.bak-20261105-181536-pre-3.4.2`; start with the `3.3.1`
image. The migrations are forward only. The archives now on the machine are the
`2.1.2`, `2.6.6`, two `3.2.8` and this `3.3.1` one (about 4.9 GB on the same volume
as the database); none was deleted.

**Still to do.** The clients on each machine are `2.x` (this workstation's is
`2.5.2`); they work with this server until `ai-memory upgrade` runs there. The
`3.3.3` redaction fix only covers what is stored from now on: whether earlier
observations hold a password printed by a tool was not checked.

## Upgrading: 3.2.8 to 3.3.1 on 02/11/2026

The range was `v3.2.8` to `v3.3.1`: eight new migrations, V89 to V96. V89 rebuilds
`sessions` (about 3,000 rows) and V95 rebuilds `agent_messages` (empty); the other
six add columns, indexes or small side tables. None touches `observations` or
`pages`, which is why this was seconds and not the sixteen minutes of V77 to V88.

**Rehearsal**, on a workstation, on a copy of the 27/10 cold backup (the 2.6.6
state), first brought to `3.2.8` and then to `3.3.1`:

| | Result |
|---|---|
| Start to "ready" on `3.3.1` | **2.1 s** (V89 to V96 applied together). On `3.2.8` the same copy had taken 4 min 34 s |
| Counts before and after | identical: 895 latest pages (60,659 versions), 794,307 observations, 3,063 sessions; workspaces `default` 122 / 852, `samirhv-shvia` 23 / 41, `shvia` 1 / 2 |
| HTTP | `workspaces` and `search` 200, 401 without the token, MCP `initialize` 200 |
| Index | FTS complete (60,752 / 60,752 pages; 794,311 / 794,311 observations), 0 latest pages missing an embedding |
| Wiki on disk | 0 of 46,929 files modified by the start |
| `ai-memory-web` probe | `array ()` with the **deployed** `0.1.6` code, plus a positive control (a missing database path made it report failures) |
| Client `2.5.2` | its shell hooks (`session-start`, `user-prompt-submit`, `post-tool-use`, `session-end`) stored one `claude-code` session with 4 observations and left the spool empty |

The native `ai-memory hook` subcommand of `2.5.2` failed with "error sending
request" before opening a socket, against a `3.2.8` server just the same, so it is
not a `3.3.x` regression. It is not what the machines run (their hooks are the
shell scripts), and it stayed untested.

**Production**, in three runs of `upgrade-3.3.1.sh` (all UTC):

| Run | What happened |
|---|---|
| 15:36:22 | Aborted at 15:41:35 in the backup step. `tar` reported that `memory.sqlite-wal` and `-shm` had been removed while it read, and that `data/db` changed; the script treated any `tar` warning as a failure, removed the partial archive and started `3.2.8` again. Nothing else had changed. Down 5 min 7 s |
| 15:43:41 | The backup finished (15:48:50). The VM stopped abruptly at about 15:49:47: the journal ends with no shutdown messages, and the cause is not established. It booted at 15:50:49, shut down in an orderly way at 15:51:13 and booted again at 15:54:50. The container had been stopped by the script, so it was started by hand between the two boots; the memory server was out of service for about 12 minutes. The data was intact (the same counts as before, FTS complete) and the archive that finished before the reset verified (`zstd -t`, `memory.sqlite` at its full 45,733,642,240 bytes) |
| 16:34:02 | **Completed**, started by the owner from the root console with the same `systemd-run` command. Stop 16:34:04; `tar` 16:34:06 to 16:36:47; verified and `backup ok: 850M` at 16:37:38; `3.3.1` started 16:37:38 and answered at 16:38:22; healthy 16:39:14; `DONE` 16:39:31 |

Downtime of the last run: **about 4 min 18 s** (16:34:04 to 16:38:22). The
checks matched before and after, directly and through Apache: `workspaces` 200,
`search` 200, 401 without the token, MCP `initialize` 200; workspaces
`default` 138 / 866, `samirhv-shvia` 24 / 41, `shvia` 1 / 2. Counts: 909 latest
pages, 3,089 sessions and schema 88 before; 909, 3,089 and schema **96** after,
with observations 839,396 and 839,418 (events that arrived in between). The
`ai-memory-web` probe printed `array ()`. After the start, `status` showed FTS
complete, 0 errors in the container log and 45 events accepted and stored with
none failed; this session's own MCP tools (`memory_status`, `memory_query`)
answered through `mem.shvia.org`.

What the two interrupted runs changed in the script, now in
`/srv/ai-memory/upgrade-3.3.1.sh`:

- The "before" numbers come from `ai-memory status` on the **running** server.
  Nothing opens the database file while it is stopped: any `sqlite3` or PHP reader
  that does so creates and removes `-wal` and `-shm` files, which is what `tar`
  tripped on. (A read-only query run by hand during the final backup did create
  empty ones, with the database's owner and group, so the container could use them.)
- The backup excludes `memory.sqlite-wal` and `memory.sqlite-shm`, after checking
  that no non-empty WAL exists. It accepts `tar` exit status 1 only if the size
  and modification time of `memory.sqlite` did not change during the copy, and it
  checks that the archive lists `memory.sqlite` at its full size.
- It is launched with `systemd-run` and a log file, never as a background job of
  an SSH session: the first launch left the SSH session hanging, and a unit
  survives the session dropping.

Rollback, not needed: stop; delete `data/db`;
`zstd -dc --long=27 backup-3.2.8-20261102-133402.tar.zst | tar -C /srv/ai-memory -xf - data`;
restore the `docker-compose.yml.bak-…-pre-3.3.1` the script wrote; start with the
`3.2.8` image. A `3.2.x` binary refuses a store migrated to `3.3.x`. The archive of
the interrupted second run (`backup-3.2.8-20261102-124341.tar.zst`, 849 MB,
verified) is also on the machine, 50 minutes older.

**Still to do: the clients.** The machines keep their `2.x` clients, which work
with this server (shown above), until `ai-memory upgrade` runs on each. `ai-memory
status` from `3.x` warns when client and server differ in major version.

## Upgrading: what worked on 27/10/2026, from 2.6.6 to 3.2.8

`/srv/ai-memory/upgrade-3.2.8.sh`, with its log next to it, ran the procedure
below unattended. All times UTC.

| Step | Time |
|---|---|
| Image pulled while 2.6.6 still served | 21:44:14 |
| Checks before, then stop | 21:44:19 – 21:44:20 |
| Cold backup `backup-2.6.6-20261027-184414.tar.zst`, verified | 21:44:22 – 21:49:27, **825 MB** |
| `3.2.8` started; V77 to V88 | 21:49:27 – **22:05:58**, when the API answered |
| Checks after and the `ai-memory-web` probe | 22:05:58 – 22:06:02, all green |

Down for **21 minutes 38 seconds**: 5 for the backup, 16 for the migrations. The
rehearsal had predicted about 15 for the migrations. Free space stayed at 28 GB,
and the WAL was empty until the server came up. The container reports
`unhealthy` while it migrates, as it did on 13/10; that is the API not answering
yet, not a failure.

- Before and after, directly and through Apache: `workspaces` and `search` 200,
  401 without the token, MCP `initialize` 200. Workspaces: default 136 / 950,
  samirhv-shvia 23 / 41, shvia 1 / 2, the same on both sides.
- `refinery_schema_history` ends at 88, and the `ai-memory-web` probe printed
  `array ()`.
- `status` after: 993 latest pages (60,759 versions), 3,063 sessions, 794,432
  observations, FTS complete, `auth: bearer token`.
- While the server was down, Apache answered the hooks with 500 and 502. From the
  first minute back the hooks flushed what they had held: 125 events accepted
  and stored, none failed, in the first minute.

Rollback, which was not needed: stop; delete `data/db`;
`zstd -dc --long=27 backup-2.6.6-20261027-184414.tar.zst | tar -C /srv/ai-memory -xf - data`;
restore `docker-compose.yml.bak-20261027-184414-pre-3.2.8`; `docker compose up -d`.
A 2.x binary refuses a store migrated to 3.x. The `2.6.6` image is still on the
machine.

**Still to do: the clients.** Each machine with the hooks keeps its own 2.x
client until `ai-memory upgrade` runs there.

## The 3.2.8 rehearsal, 27/10/2026

The fork moved onto `v3.2.8` (version `0.3.0`). Before touching the server, the
upgrade was rehearsed on a workstation, on a copy of the 13/10 cold backup
(`backup-2.1.2-20261013-142356.tar.zst`, checksum verified), first brought to
`2.6.6` the way production is, then started on `3.2.8`:

| | Result |
|---|---|
| Migrations | V77 to V88, applied on the first start; `refinery_schema_history` ends at 88 |
| Time to the API answering | **4 min 17 s** on the workstation. The same machine ran the 2.6.6 step in 9 min 31 s, which took 38 min on the server, so expect roughly **15 minutes** there, plus the five-minute backup |
| Extra disk | none: the database stayed at 43 GB through the migration |
| Counts | the same before and after: 1,437 pages (60,199 versions), 2,955 sessions, 655,798 observations, FTS complete |
| Checks | `workspaces`, `search` and MCP `initialize` 200 with the bearer, 401 without it; workspaces default 125 / 1,392, samirhv-shvia 21 / 41, shvia 1 / 4 |
| `ai-memory-web` | the schema probe returns `array ()` against schema 88, in 1.4 s |
| Auth | `AI_MEMORY_AUTH_TOKEN` in the environment still authenticates; `status` now prints `auth: bearer token` |

The probe needs PHP with `pdo_sqlite`; the workstation has none, so it ran in
`php:8.4-cli`. A probe that cannot open the database reports `could not find
driver` for every read, which is a missing tool, not a schema answer.

What changes for clients: nothing has to change first. Upgrade the server, then
run `ai-memory upgrade` on each machine with the hooks. In 3.x `memory_query`
also searches observations by default; `[retrieval] observation_stream = false`
restores the 2.x ranking.

The script is `upgrade-3.2.8.sh`, the 2.6.6 one with the tags changed, the image
pulled before the stop so the download is not downtime, and the
`ai-memory-web` probe added to the after-checks.

## Upgrading: what worked on 13/10/2026, from 2.1.2 to 2.6.6

The script is on the server, `/srv/ai-memory/upgrade-2.6.6.sh`, with its log next
to it. It is the template for the next upgrade: change the two tags.

1. Run the checks below, stop the container, and confirm that nothing else holds
   the database open.
2. **Take a cold backup, compressed and verified, on `/srv` itself:**
   `tar --exclude=data/logs -cf - data docker-compose.yml | zstd -3 --long=27 -T0`,
   then `zstd -t --long=27`. The data compresses about 60:1. 45 GB became
   751 MB in five minutes, so it fits on the same disk with room to spare.
   Decompressing needs `--long=27` too.
3. Switch the tag in `docker-compose.yml`, `docker compose up -d`, and watch free
   space. The API answers nothing until the startup migrations finish. The
   script stops the container below 4 GB free.
4. Run the checks again. The service was down for **38 minutes** (17:24 to
   18:02 UTC). The V62 backfill took 33 of them: 60,199 page versions in 13
   batches, slowing from 30 s to 8 min a batch. Extra disk peaked near 3 GB.

Rollback, which was not needed: stop; delete `data/db`;
`zstd -dc --long=27 backup-2.1.2-20261013-142356.tar.zst | tar -C /srv/ai-memory -xf - data`;
restore `docker-compose.yml.bak-20261013-142356-pre-2.6.6`; `docker compose up -d`.
A pre-2.6 binary does not open a migrated database. The `2.1.2` image is still on
the machine.

## What not to do: the first attempt, same day

It was rolled back after 14 minutes, with nothing lost. The backup was a reflink
copy of `data/` (XFS: instant, no space used at first). After a reflink copy,
**every page the migration writes costs new disk**, because the live file stops
sharing those blocks with the copy, and V62 rewrites every page version. On top
of that, a `dbstat` scan started for sizing held a read transaction open, which
pinned the WAL. There were 13.6 GB of WAL after 20,000 pages, and free space fell
from 31 GB to 8 GB.

- **No other process may hold the database open during a migration**, not even
  a read-only `sqlite3`. `ai-memory-web` reads per request and did not get in
  the way.
- **No reflink copy as the backup** of a migration that rewrites much.
- **Not `/srv/ai-memory/update.sh`.** Its backup would fit, given the
  compression, but it waits 120 s for health. A migration like V62 takes half an
  hour, so the script would declare failure in the middle of it.

## Checks, before and after

With the bearer: `GET /api/v1/workspaces`, `GET /api/v1/search?q=…` and
`POST /mcp` (`initialize`). Run them directly on `127.0.0.1:49374` and through
Apache with `curl --resolve mem.shvia.org:443:127.0.0.1 https://mem.shvia.org/…`.
Expected: 200, and 401 without the token. Then:

- `docker exec ai-memory ai-memory status` shows FTS and embedding coverage, the
  write queue and the ingest counters.
- `ai-memory-web` (`/srv/www/admin.shvia.org/ai-memory-web`) reads the file as
  `www-data` through the `aimemory-read` group. Its schema canary needs
  phpunit, which the production checkout does not have. The probe behind the
  canary runs with a plain bootstrap, though, and repeats every read the panel
  makes, read-only:

  ```sh
  cd /srv/www/admin.shvia.org/ai-memory-web
  sudo -u www-data env HOME=/tmp php -r 'require "vendor/autoload.php"; $app = require "bootstrap/app.php";
    $app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();
    require "tests/Support/AiMemorySchemaProbe.php";
    var_export(Tests\Support\AiMemorySchemaProbe::failures());'
  ```

  `array ()` is the pass.
- Apache keeps no log of its own for this vhost. Requests land in
  `/var/log/apache2/other_vhosts_access.log` under `mem.shvia.org:443`.

On 13/10/2026 every check matched before and after. The workspaces were default
125 projects / 1,392 pages, samirhv-shvia 21 / 41 and shvia 1 / 4. The
ai-memory-web probe found no failures against schema 76, in 17 s. In the first
38 minutes after the restart:

- Apache served 1,144 requests to the vhost, all 2xx apart from the checks' own
  no-token probes.
- The server accepted and stored 1,109 hook events, with none failed or
  unauthorized.

2.6.x logs one `WARN` at start about auth on a plain-HTTP bind. That is expected
in this layout, where TLS ends at Apache.
