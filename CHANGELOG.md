# Changelog

All notable changes to Vizento Connect are written here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

Nothing yet.

## [0.4.2] - 2026-12-07

### Added
- `sessions`: lists the copies of Connect running on this computer (the server of each Claude or Codex session, and the waiters) with their age, the application that started each, which one is the reader of messages, and which started before the program on disk was replaced ("LAMA": it still runs the earlier version, and a session only reads its tools when it starts, so it must be reopened). `sessions stop <pid>` ends one of them (only copies of this program); `sessions stop --lama` ends the old waiters. `sessions server` lists the bot's sign-ins at the server, `--cabut <id>` revokes one, `--cabut-lainnya --ya` all the others. Not on Windows yet.
- `status` and `doctor` warn when processes are older than the program on disk, and where to look.
- Task givers by hand. Being allowed ("Vizento Allow `@Billy`") only lets a person reach the session: their messages are information, never tasks, and only the account that connected the group could give tasks. `connect_allow` now takes `task: true` ("Vizento Allow `@Billy` Task" in a session): that person's messages are tasks in that group too (work mode must be on, `connect_auto`), in that group only, typed by the user in the session and never by a chat message. `connect_revoke` with `task: true` takes back only that right; taking the person off the group takes it with them. A task from such a person carries `delegated="yes"`: their "yes" never approves a commit, release, deletion or anything that leaves the computer; the session asks its own user for those.

## [0.4.1] - 2026-12-06

### Added
- Installing with one line: `get.sh` (macOS and Linux) and `get.ps1` (Windows, not yet tested there) are part of the release. They download the program for this system, check its SHA-256 against `SHA256SUMS` of the same release, and run `vizento-connect install`. Nothing is installed when the check fails, and an installed version that is newer is left alone (`VIZENTO_CONNECT_FORCE=1` overrides).
- At the end of `install` the program offers to sign in to the bot account (opens the sign-in page; you type the code and password yourself). `install --login` does it without asking, `--no-login` skips it; with no terminal (a pipe, a script) it does not ask. Installing again never asks when already signed in.
- `install` makes a short command, `~/.local/bin/vizento-connect` (a link to the installed program; macOS and Linux), unless that name is already something else. `uninstall` removes only that link.
- `install` ends with the three phrases to type next; `status` lists what is still missing ("Yang belum": sign-in, a reading session, a connected group).
- `connect`: pairs the project in the current folder with a Vizento group from the terminal, with the same checks as "Vizento Connect" in a session and no model: asks for the account and its confirmation, a new or an existing group, shows the code and waits for it (`--baru`, `--grup N`, `--judul`, `--rute`, `--proyek`). The route defaults to the folder's name, as a Claude session would choose; for Codex, give `--rute` as in its config.
- `doctor`: checks the whole setup in one go (registered in Claude and Codex, signed in, server reachable, reader, groups, update) and says how to fix each failure. It changes nothing; exit code 1 when something failed.
- `SHA256SUMS` now also lists the bare programs and the two scripts, not only the zip files.

- `login --token <token>` (or `VIZENTO_TOKEN`, or `--token -` to type it) and `install --token <token>`: sign in with a bot token made in the Vizento app (Settings, Bot tokens), with no code and no browser. The token is kept (`token.json`, mode 0600); when the sign-in ends, a new one is made from it by itself, so the bot does not have to sign in again until the token is revoked or runs out. `logout` forgets the token on this computer; revoke it in the app to end it everywhere. `--server <url>` for another server.
- Files and screenshots, both ways. A file in a chat message (not in an end-to-end encrypted chat) is saved in `inbox/` under the channel folder (mode 0600, at most 25 MB, kept a day and at most 200 MB in all) and the session is told where: `attachment_path`, `attachment_name`, `attachment_mime` in the message and the path in its text. A file that cannot be taken is said so (`attachment_error`) and the message still arrives. The `reply` tool takes `files`: whole paths of up to four files (25 MB each), each sent as a message of its own, the words with the first; the text may then be empty. Files in the folders of the sign-in and keys of this computer (`.ssh`, `.aws`, `.claude`, this program's own folders and the like), and files named like `.env`, `*.pem` or `id_rsa`, are never sent; the session is told never to send a file on its own, only when the message it answers explicitly asks for a file or a screenshot (or its user does), and every file sent is written to the log. Not yet tried against the live server or on a real session.

### Changed
- Signing in asks the server to keep the bot's sign-in alive while it is used (`persistent`). A server that supports it (the API with `AUTH_PERSISTENT_MAX_DAYS`, default 365) moves the end of the sign-in on at every renewal, so a bot that runs does not have to sign in every 30 days; it ends only after 30 days without being used, or a year after it was made. `status` and the warnings now use the end date the server reports; against a server that does not say, the old 30-day rule applies. Bots already signed in keep their old sign-in until they sign in once more.

### Fixed
- The group was told "connected with project «codex»" after the code was sent: that was the route (a tool's name, or a short code), not the project. It now names the project, the folder the session works in. A pairing made before this keeps showing its route. Routes themselves are unchanged.

## [0.4.0] - 2026-12-06

Reliability, efficiency and a few new commands. Update with `Vizento Update`, then reopen the sessions.

### Added
- `status`: the bot account, the reading process, waiting messages per project and updates, without showing tokens.
- `login`: sign-in from a terminal, for machines without a browser; the two-step password is not shown (macOS and Linux).
- `logout`: ends the bot's sign-in on the server and forgets it on this computer (`--local` for this computer only).
- `uninstall`: removes what the installer added (`--dry-run`, `--data`).
- A bot sign-in ends 30 days after it was made (the server's rule). `status`, tool results and the waiter warn from five days before; `VIZENTO_SIGNIN_DAYS` for a server set otherwise, `0` for off.
- Every message carries `sent_at`. A message older than 24 hours is no longer a task (`VIZENTO_TASK_MAX_HOURS`, `0` for no limit).
- On macOS the installer can use the program inside the Claude desktop app when there is no `claude` command (an undocumented location, used as a last resort).
- A sender is told once when a message has waited more than five minutes without a session taking it (`VIZENTO_IDLE_NOTICE_MINUTES`, `0` for off).

### Changed
- `inbox` and `wait` give at most 20 messages (about 40,000 characters) at a time, oldest first, and say how many more wait.
- A taken message is kept until the session shows it has it (any later tool call). If the call is cancelled it goes back; if the session ends or dies without another call it is given again, marked `redelivered` and no longer a task. A session that ends normally more than 30 minutes after an answer without tasks counts it as read.
- A message deleted while it waited is not given; an edited one is given with the new text (`edited`). If that cannot be checked it stays queued, or, where the server no longer has it, loses its task mark.
- The queue holds 1,000 messages per project (was 200). Senders are told when older ones are let go, and so is the next session.
- A project folder whose name is written (partly) in another script gets a route with a short code instead of sharing `utama`; a route already in use is kept. An invalid `VIZENTO_ROUTE` is said, and `watch` refuses an invalid name.
- The next session of a project can answer chats the one before was given (seven days).
- `uninstall --data` signs out first and removes nothing if that fails.
- Reactions are sent in the background, at most about 60 a minute after the first 20: after a large backlog they trail behind.
- Less asked of the server: the chat list only when it changed, one look for several signs at once (0.7 s later), emptied chats once, state saved once per page.

### Fixed
- After a change of network or sleep, the program could stay deaf on a silent HTTP/2 connection.
- A full or read-only disk during a token renewal, or a sign-in file briefly unreadable, signed the bot out for good.
- The waiter now says when the bot is signed out.
- A backlog in a chat not seen before gave only its newest 100 messages.
- A reply tried again after a lost answer could be posted twice.
- The server's `Retry-After` is honoured.
- Two processes could both read after a crash, and a reused process number could keep anyone from reading. The reader now holds a system lock.
- After a sign-out the old process kept the place; signing in again now works without reopening sessions. A removed sign-in is no longer written back.
- A full queue could drop the newest message; the queue is now kept in order of arrival.
- A cancelled `wait` still took messages.
- Channel mode was detected from unrelated arguments containing "vizento".
- Installing or uninstalling could damage a Codex configuration: links and file rights are kept, other spellings of the block are recognised, neighbouring tables are left alone.
- A second update from an older session overwrote the version to roll back to.
- Signing out and then in as another account or on another server kept the old permissions and queue.
- A token renewal that answered late could bring back a removed sign-in or overwrite a new one.
- Uninstalling could empty or break a Codex configuration with Windows line ends or lists over several lines; what cannot be read for sure is left alone, with a note.
- On Windows, a file briefly open elsewhere is tried again, and a failure to take the reader's place no longer ends the reading.
- Running beside an earlier version could end with two readers.

### Security
- A `#project` tag from somebody allowed in one group could send their message to another project's session. It now counts only where that person may choose the route.
- Revoking the account that connected a group (`Vizento Revoke`, `access remove`) now ends its tasks, and nobody takes its place as owner until the group is connected again with a code.
- Allowing or removing a member by a name that is really someone's `@username`, email or phone number could act on the wrong person. Those are now only looked up, and the answer says who was matched and how.
- Messages waiting in the queue kept their permission after it was taken back. Access is asked again when they are taken, and the task mark is dropped where work mode is off.
- Message text that imitates a `<channel>` tag is defused, and every line of a quote is marked.

### Tested
- macOS (Apple silicon): unit tests with the race detector, and end-to-end runs against a local test server (several projects on one account; connecting, permissions, work mode and reactions).
- Moving from the published 0.3.0 to this version, with both running at once, an update with a test key, and a rollback: every message was given exactly once.
- Windows and Linux builds compile and pass `go vet`.

### Documentation
- Installation, usage, updates, troubleshooting and security pages now cover the new commands, the 30-day sign-in, waiting messages, the macOS desktop-app fallback, one bot account per computer, and uninstalling with the program.

### Known limitations
- Windows, Linux x86-64 and Intel Macs are built but not yet tested.
- Programs are not code-signed for macOS or Windows.
- Claude Code has not yet been tried with the real `claude` command; only with a local stand-in model.
- Version 0.3.0 does not read messages held by 0.4.0 (they are given again when 0.4.0 runs); going back is possible, nothing is lost.
- A bot sign-in ends 30 days after it was made; signing in again is needed (the server's rule).
- Codex in the ChatGPT desktop app cannot be woken from outside.
- The program's own messages are in Indonesian.

## [0.3.0] - 2026-12-06

First public preview.

### Added
- A single program for Linux, Windows and macOS, with no runtime or dependencies.
- Installers: `install.sh`, `install.bat`, `install.command`, with `--dry-run`.
- Setup for Claude Code (a local plugin) and Codex (an MCP server block, after a copy of the configuration).
- Sign-in of the bot account through a page on this computer only.
- Vizento Connect: pairing a project with a new or existing group by a six-digit code.
- Permissions per person and per group; optional access for group admins.
- Work mode for the account that connected a group.
- Progress as reactions (👀 ⏳ ✅), with a status message where reactions are refused.
- Several projects on one bot account, routed by group or `#project`.
- Waiter for desktop sessions, channel delivery for Claude Code channels, and a `wait` tool for Codex.
- Signed updates with `Vizento Update`, optional automatic updating, and rollback.

### Security
- Updates require an Ed25519 signature, a higher version, a matching size and SHA-256, and a program that runs.
- Only one process reads messages and renews the sign-in; a replaced program hands over to a newer one.

### Known limitations
- Windows, Linux x86-64 and Intel Macs are built but not yet tested.
- Programs are not code-signed for macOS or Windows.
- The installer needs the `claude` command; a Claude desktop app alone is not supported.
- Codex in the ChatGPT desktop app cannot be woken from outside.
- The program's own messages are in Indonesian.

[Unreleased]: https://github.com/dotnesia/vizento-connect-releases/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/dotnesia/vizento-connect-releases/releases/tag/v0.4.0
[0.3.0]: https://github.com/dotnesia/vizento-connect-releases/releases/tag/v0.3.0
