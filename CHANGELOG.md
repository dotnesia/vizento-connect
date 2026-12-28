# Changelog

All notable changes to Vizento Connect are written here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

Nothing yet.

## [0.5.14] - 2026-12-28

### Fixed

- macOS Remote Assistance: while the caller has control, Esc pressed by the computer's owner always ends the session; the caller can no longer mute it by sending Escape again and again.
- Linux Remote Assistance: the consent boxes now have Cancel as the default button, so pressing Enter no longer approves (as on Windows).
- `login --token` typed at a terminal no longer shows the token on screen.
- A token the server refuses (revoked or expired) is no longer kept, so the warning that the sign-in is about to end shows again.
- A group task held for review no longer blocks `codex stop`, `start`, `detach`, Setup of another group or a worker update. It stays held and is not run again; `detach` moves it to the queue's `held` folder so that no MCP session receives it.
- Standby: stopping no longer hangs when a helper leaves a process behind that holds its output open.

## [0.5.13] - 2026-12-27

### Changed

- `relay queue add` on a profile that is signed in as a bot or account now asks for `--ganti-mode-bot` the first time, because the queue stops the Relay from forwarding webhooks through that sign-in. `relay queue remove` of a webhook that is not in the profile no longer creates an empty queue list, which had the same effect.

### Fixed

- Siaga started while another session was reading messages now renews the sign-in itself once that session is gone, instead of silently no longer answering calls.
- Group Q&A answers are prepared beside the reading of messages, so a slow answer or a member who keeps asking no longer delays other chats and tasks. At most eight questions wait at a time.

## [0.5.12] - 2026-12-27

### Fixed

- A text status ("Diterima", "Diproses…") can no longer be edited once the server's edit window has passed. The outcome ("Selesai" or "Perlu ditinjau") is then sent as a new reply, so a long task no longer looks unfinished. Reaction statuses are not affected.
- Group Q&A no longer treats a file as safe when its secret has a longer name, such as `JWT_SECRET = "..."` or an unquoted `DB_PASSWORD=...` line.
- Windows Remote Assistance: the consent boxes now have "No" as the default button, so pressing Enter no longer approves.

## [0.5.11] - 2026-12-21

### Added

- Group Q&A can opt in to public Bayarans runtime capabilities for production, development, or both. The connector uses fixed read-only HTTPS GET endpoints, caches public flags, options and limits separately per environment for up to 60 seconds, and identifies the environment and retrieval time.
- Optional per-group Bayarans business settings snapshots use a dedicated environment-bound read scope and credentials entered locally. Only explicitly selected sections are passed to isolated Q&A; credentials and service tokens stay local.

- Siaga (standby, macOS, off by default): `vizento-connect siaga enable --allow <account-id>` lets a computer running Connect with a bot sign-in answer video calls from trusted accounts by itself and show its screen. Other callers, group calls, voice calls and a second call are neither answered nor declined. The settings live in a local file only; a separate capture helper does the screen capture and H.264 encoding, so Connect stays a single pure-Go binary.
- Siaga remote control (macOS, off until set up): after the caller sends a 6-digit code from an authenticator app, a trusted caller can move the mouse and type over the call's data channel for up to 20 minutes. `vizento-connect siaga control setup` (typed in a terminal on this computer) creates the authenticator secret and prints an `otpauth://` link; `siaga control off` removes it and control is impossible without it. Five wrong codes end control for that session and lock all sessions for 60 seconds, and a code works only once. While the screen is viewed or controlled, a small always-on-top window shows who is connected with a Stop button (Esc also stops control); the indicator must be visible before the call is answered. Locking the computer or losing the indicator ends both sharing and control, with no automatic resume. Answers, control requests, codes (right or wrong) and the end of control are recorded in `siaga-audit.log` in the data folder, without secrets.
- Siaga hardening: left click and screen-edge coordinates now reach the computer, and button releases and Stop are never dropped by rate limits. Wrong codes are counted across sessions and restarts with an increasing wait; after 15 without a success, control stays off until `siaga control unlock` (or a new `control setup`) is typed on the computer. A rejoin or a second device needs a new code. After Stop on the computer the caller is not answered for 15 minutes (`siaga allow add <id>` lifts this), and nothing is answered for 30 seconds after a session. A session ends if anyone else joins. The indicator cannot be moved. The audit log also records rejected callers, setting changes and why each session ended.

### Fixed

- Standby screen video is no longer blocked by waiting for the call data channel. Control status uses a single bounded sender during a session.

## [0.5.10] - 2026-12-18

### Added

- The optional Remote Assistance component is included in Connect installation packages for macOS, Windows x64, and Linux X11. It is off by default and requires approval in both the call and the local component before remote input is enabled.

### Fixed

- Claude MCP group Q&A automatically searches relevant tracked code and documentation in the Git repositories under the group's paired project folder, including workspaces containing multiple repositories. It stays isolated from the coding session and does not require work mode.
- Automatic Q&A references are restricted to the paired route, skip private and credential-related sources, and respect explicit reference selections. A named route with conflicting live project folders does not provide automatic references.
- Relay drains a backed-up webhook queue much faster while preserving event order.

## [0.5.9] - 2026-12-14

### Fixed

- Codex App Server and Claude group Q&A accept PNG, JPEG, WebP, and GIF images sent with a question or available in a quoted message. Photos compressed by Messenger to WebP are accepted.
- Q&A using the OpenAI API sends images when the selected model supports visual input. Animated WebP and GIF are represented by their first frame. The connector removes image metadata before sending the visual preview.
- Authorized Codex App Server tasks can read the same image formats and keep the original attachment available in the task folder.

## [0.5.8] - 2026-12-10

### Fixed

- Codex App Server and Claude can answer group questions that accompany a PNG or JPEG screenshot or reply to a message with one. Image context stays outside the coding session. If the connector cannot read a supported attachment, it tells the group how to retry.

## [0.5.7] - 2026-12-10

### Added

- Codex App Server Q&A can use relevant excerpts from tracked source in the repositories selected during Setup. The connector reads those repositories locally and group questions stay outside coding history.

### Fixed

- Codex Q&A uses recognized Indonesian project guides and prioritizes documented previews and backend validation when relevant. Answers distinguish a preview before activation from actual results after a transaction, and cite the source for product-specific settings.

## [0.5.6] - 2026-12-10

### Fixed

- Group Q&A follows the configured integration. Managed Codex App Server groups use the service's Codex model with an isolated Q&A thread; Claude MCP groups retain their Claude provider. Explicit provider settings stay in effect. An inconsistent Codex reservation stops Q&A rather than changing provider. Codex can use supported project documentation from repositories selected in Setup when no explicit reference files are provided.
- Group Q&A answers direct greetings and casual questions. During the group cooldown, the first message addressed by mention or `/tanya` receives a notice without making an extra model call.

## [0.5.5] - 2026-12-10

### Added

- Choose how each paired group asks questions: ordinary chat, a bot mention, the `/tanya` command, or both a mention and the command.
- CLI, App Server, and MCP status show the group's Q&A setting, trigger, provider, and reference count. CLI, Setup, and MCP help share the command reference. Run `vizento-connect access qa --help` for just the Q&A commands.

### Changed

- Q&A is enabled by default for paired groups with a recorded owner. On macOS it uses the existing Claude Code sign-in by default. Other platforms require a configured model provider.
- Reference files are optional. The model prioritizes relevant references when supplied and otherwise answers from general knowledge. Q&A has no repository or terminal access.
- With Q&A enabled, coding tasks require an Allow User Task grant, including for the pairing account, and the `VZ-APP-SERVER-TASK` prefix. Approve that account again if it previously relied on implicit permission. One model call per group every 20 seconds remains the limit.

## [0.5.4] - 2026-12-10

### Added

- `update status`, `sessions`, and `codex status` show installed and running versions separately for MCP sessions, waiters, and managed Codex App Server workers. A running version is shown as unknown when the process has no version record.
- Install standalone Relay from Setup or the CLI on macOS, Linux with systemd, and Windows. Relay supports starting at sign-in or at system boot when the platform requirements are met.
- Use `relay queue status [<webhook>]` to inspect pending deliveries, the oldest event, the next attempt, active leases, and the latest failure without claiming events.
- Queued webhooks use per-webhook delivery keys and can be restricted to an exact private destination URL. After a lease expires, a standby Relay can continue with the same signed event ID and remaining retry budget. Receivers can deduplicate retries by event ID.
- Queued group webhooks include available quote text and sender information. An optional media key lets receivers download attachments from the current message or its quote. Rotating keys invalidates the previous keys. Removing the webhook revokes access.

### Changed

- Relay defaults to delivering events up to 48 hours old. Use `relay --max-age` to set a window from one hour to seven days. Events outside that window are reported as delivery failures.
- Relay persists a six-attempt automatic retry budget. Use `relay failures` to inspect retained failures and `relay replay <event-id>` to send the original signed event once to its still-authorized webhook.

### Fixed

- The updater defers a shared binary upgrade while Relay is delivering. It verifies the restarted service version and restores the previous binary after a failed or interrupted update. On macOS, it reloads the launchd job so the system checks the replacement binary's signing identity.

## [0.5.3] - 2026-12-09

### Added

- Enable question answering per paired group, using only the source files selected by the operator. Members can ask questions in ordinary chat without a mention or command. On macOS, the existing Claude Code sign-in can answer without an additional model API key. Tasks still require a separate Allow User Task grant.

### Fixed

- Text replies in paired groups with device storage retain quote context across a Connector restart when the original text was recently received by the Connector. The cache is scoped to the group, limited to 500 text entries for up to 24 hours, and respects message deletions and group retention.
- Codex App Server can also recover quotes of its own recent text replies from the sending group’s receipt after the device API stops listing the reply.
- Claude MCP and Codex MCP can recover quotes of their own confirmed text replies from a local cache shared across sessions. The cache applies to paired groups with device storage and checks the same retention and deletion rules as incoming quotes.

## [0.5.2] - 2026-12-09

### Added

- `vizento-connect route prune` previews unused route entries. `--apply` checks again and backs up routing metadata before removing entries. Default, mapped, paired, reserved and active routes, plus any route with queued or held data, are kept.
- Setup can add more than two groups to one managed Codex App Server. Each group keeps its own route, workspace, and queue.

### Fixed

- `route list` shows paired groups before their first accepted message, with the same row numbers used by `route chat`.
- Codex App Server passes available quoted messages as context alongside the current request. If the quoted text is unavailable, Codex is told to ask for it when needed.

## [0.5.1] - 2026-12-09

### Added

- Setup can add a second group to an existing macOS Codex App Server or pair a separate project through Codex MCP. An existing App Server can now be reused without skipping the integration choices.

### Changed

- Browser sign-in for Vizento bot accounts uses a responsive Vizento Connect layout with light and dark modes. Custom API addresses remain available under server settings.

### Fixed

- Adding an App Server group waits until existing work has finished, preserves the configured repositories and modes of existing groups, and leaves the new route paused until activation. Repeating Setup for the same group does not duplicate the route.

## [0.5.0] - 2026-12-09

### Added

- On macOS, one Vizento group can send Codex App Server a task that spans several Git repositories, such as an API change and its web client update. In Setup, choose a parent folder, the repositories Codex may work in, and the primary repository where it starts. Codex can move among the selected repositories as the task requires. Newly added repositories require explicit selection.
- A packaging command stages marketplace files for Claude and Codex and a Codex desktop submission ZIP. Both packages include the Vizento Connect Plugin License and use the official Vizento Connect installation.
- `vizento-connect route move <old-route> <new-route>` moves every chat from one route to another. When a project folder was moved, its session says which old route its groups still go to and gives this command. `route chat` and `route reset` also accept a chat ID, which does not shift when the numbered list changes.

### Changed

- 0.5.0 is installed fresh. Earlier installations are not carried forward: earlier plugin names and their migration, the old Codex plugin folder under Application Support, the per-session auto-update preference, and the old Codex thread pointer files are no longer recognized. Older Connect versions must not run alongside this one; reopen sessions after installing it.
- The GitHub release and marketplace repository is now `dotnesia/vizento-connect`. Installer and updater URLs use the new repository name.
- The plugin has one identity, `vizento@vizento-connect`, in Claude and Codex and from every source: Setup's local copy or the public marketplace. A profile therefore holds one copy. Setup keeps a `vizento-connect` marketplace added from GitHub and fills in the executable path in Claude, Windows included.
- The Claude plugin includes Vizento publisher metadata in its local marketplace, official documentation and support links, an illustrated quick start, and clearer command descriptions.
- The executable has its own Vizento Connect Binary License, separate from the plugin license. Release ZIPs, plugin folders written by Setup, and the release repository carry the plugin license, the binary license, and the third-party notices for the Go runtime and libraries built into the executable, including Go's vendored packages. The installers point to the binary license, `vizento-connect licenses` prints it with the notices from a bare download, and the Claude plugin manifest names its license. The Codex plugin in each release ZIP carries the release version.
- Only the user's own accounts can connect a group, and so be the account whose messages are tasks there. Before any account is trusted, the first account that connects a group is trusted on its own only while nobody can reach a session yet. Otherwise an account is added with `vizento-connect access trust <id>` and taken off with `access untrust`. Connecting from a terminal (`vizento-connect connect`) trusts the chosen account, and accounts recorded as connectors of groups count as trusted. A session can no longer hand a group to somebody else by pairing it again with their account: the code connects nothing, and the bot says so in the group. A forwarded or encrypted message with a pairing code connects nothing. Work mode for a group without a recorded connector goes only to a trusted account.
- `vizento-connect access trust` runs only when typed in a terminal; from a session or a script it refuses. A program that fakes a terminal can still get past this check.
- A session can no longer turn on more rights by itself. Work mode (`Vizento Auto On`), task givers (`Vizento Allow @name Task`), an admin role, and letting admins in (`Vizento Admin On`) now only ask: the bot posts a six-digit code in the group, naming the person with their `@username` and user id, and the right takes effect when the account that connected the group answers `ya <code>` there within 10 minutes. A forwarded answer, another member's answer, or an answer after that account was removed changes nothing. Turning rights off still applies at once.
- Files are sent without asking only in answer to a task of the account that connected the group, in the chat of that task. A task given back to the queue, because the session ended or the client gave up, no longer allows files in answer to it, in this or a later session. Other files, including files received in another chat and files answering a delegated task giver, are no longer sent on the session's word (`user_approved` is gone). The bot asks in the connected group, naming the files, their sizes and where they go, and sends them itself when the connecting account answers `ya <code>` within 10 minutes, from any device. A file changed after the request is not sent. Only one request waits per group, and a new one says that it replaced the earlier. The session's instructions say the same.
- Files are sent only from the session's project folder, or from received files. A session without a project folder sends from its route's outbox folder. A file is checked again after it is opened, so a link swapped in during the check is refused, and a path typed in another letter case is accepted on disks that ignore case.
- More secret files are never sent, also when the path is typed in another case: shell and database histories, `.envrc`, `.pgpass`, `.vault-token`, kubeconfig, Terraform state and `*.tfvars`, service-account keys, credentials and secrets files, Gradle and Android signing properties, Firebase config files, `.dev.vars`, password databases, SQLite databases, `known_hosts`, `.htpasswd`, VPN profiles, Apple keys and provisioning profiles, and more secret folders such as `.codex`, `.ssh`, keychains, browser profiles, keyring, Cargo, Terraform and 1Password folders, and Git credential files.
- On macOS, files received from a chat carry the quarantine mark of downloaded files, so opening them in Finder checks them like any file from the internet.
- `access allow <n>` lets a person in only where they wrote: a person who wrote in a group is allowed in that group, not in direct chats, and cannot choose a route with `#route` from a direct chat. A person who wrote in a direct chat is allowed in direct chats as before.
- A message that names another project with `#route` reaches that project as information, not as a task. Work still has to be given in the group connected to that project. A task that waited while its chat was given to another project, or reset to the default route of another project, also reaches the old project as information.
- A forwarded message, or one whose deletion or edit could not be checked, is never explicit work for the Codex App Server, and neither is an expired one.
- On macOS and Windows, a project folder gets the same route however the case of its path is typed.
- The reader of messages is one process per sign-in, chosen only by the system lock on `reader.lock`, which also holds its process number. The extra number file kept for the earlier JavaScript and Go 0.3.0 readers is gone, so a stale number can no longer keep the place from a new reader, and a reader whose lock file was removed gives way.
- The webhook relay no longer delivers to this computer itself (loopback, unspecified and this computer's own network addresses), private networks (10/8, 172.16/12, 192.168/16, fc00::/7), carrier-grade NAT, 198.18.0.0/15, 192.0.0.0/24, 0.0.0.0/8, site-local IPv6, IPv6 addresses that carry a refused IPv4 one (NAT64, 6to4, IPv4-compatible), an IPv6 address with a zone, any address it cannot read, or the Alibaba Cloud metadata address, in addition to link-local and AWS metadata addresses. `VIZENTO_RELAY_PRIVATE=1` allows private networks for a hook on the office LAN. A relay that cannot deliver reports only the HTTP status or that the receiver could not be reached; addresses, ports, and network errors stay in the local log, which shows only the receiver's host, not the query.
- The MCP `update` tool with `apply` updates every copy the installation manages, as `vizento-connect update apply` does. `rollback` and `auto_off` of the tool only give the terminal command: a session can no longer move to an older version or stop updates. A rollback refuses a kept version that does not run or is not older, names the version it restored, and says that the other copies keep theirs.
- An installer does not replace a newer program with an older version (an old ZIP opened by mistake) unless `VIZENTO_ALLOW_DOWNGRADE=1` is set, and it waits for no update of the same program. The Codex plugin copy also refuses to replace a newer program with an older one.
- `setup --client both` sets up Claude even when the Codex part fails, and says which client still needs attention.
- Setup leaves its own Claude marketplace registered and only installs the plugin again, so a failed step no longer leaves Claude without the marketplace. Every Claude plugin command has a time limit and uses only the user's settings, and a failure shows Claude's message and the command to repeat.
- `doctor` checks the Claude plugin by its exact id and warns when the Codex MCP block runs a program other than this installation's.
- Uninstall takes its installation out of automatic updates and removes the update scheduler when no other installation uses it; if auto-update cannot be switched off, uninstall stops before the program and plugin are removed. It also takes off a Codex App Server that `codex detach` let go of (its state only with `--data`), the plugin `vizento@vizento-connect` installed from a `vizento-connect` marketplace added from GitHub (that marketplace stays), update leftovers next to the program, and the program copies Windows moved aside during updates. It removes the Claude marketplace and plugin files only when Setup wrote them for this program; a folder of the same name that is somebody else's stays. It says when a Codex Desktop plugin folder is left in place. On Windows it first moves the program aside, so a program still in use stops the uninstall before anything has changed.
- `uninstall --data` removes the whole default data folder, including inbox, outgoing and lock files that earlier uninstalls left. Every data folder now gets Connect's mark file; from a folder chosen with `VIZENTO_CHANNEL_DIR` it removes only what Connect wrote, and only when the folder carries that mark. It names the files it leaves, and a folder without the mark is left whole, with a note that nothing was removed.
- The README explains that the first download is checked against the release's `SHA256SUMS` only and that later updates check the release signature, and how to open the unnotarized program on macOS.

### Fixed

- `inbox` and `wait` return when the client cancels them, even while the server is slow to answer.
- A queued or held message that cannot be read is moved to the queue's `unreadable` folder instead of being deleted or keeping a finished session's messages held, and is removed after 30 days. A message a stopped reader had begun to take returns to the queue, and messages returned to the queue are written to disk durably.
- Edits and deletions in chats kept on devices are kept even when they arrive before their message is queued. Who made them is checked when the message is handed over, so another member's deletion neither counts nor hides the writer's later edit. Kept changes are removed after 30 days.
- A message put in the queue, given back, queued again or confirmed at the same moment as another process handles it is no longer lost, delivered twice, or made a task again. A message a session took meanwhile is not put back as a second copy, and a confirmed message is kept in mind for three days, so a reader that stopped before saving its place does not deliver it again.
- A message that waited a long time is no longer put back in the queue while a session is taking it, so a deleted or dropped message is not delivered after all.
- A message handed to a session once keeps that mark when the reader queues it again, so a task is not carried out twice after a crash. Messages answered just as the client cancelled the call come again marked as already handed over, never as a task to do twice.
- Two processes no longer return the same held messages twice after a holder's lock file went missing. Lock files of processes that stopped without ending, as after a crash or a Windows shutdown, are removed, and a holder's lock file can no longer be swept away just as it is made.
- A process that handed the reader's place over stops reading at once, also in a check an `inbox` or `wait` call started, no longer asks the server for messages one last time, and no longer writes its older view of what was seen over the new reader's.
- An ending process takes no more messages, so none are left held after it stops, and it no longer leaves a second copy of a message it was still updating.
- A reply that failed five times is tried again after 30 minutes, with the same message id, instead of being refused for seven days.
- A large reply upload no longer blocks replies to other chats. A second try of the same reply waits for the first instead of failing.
- Delivering a message to a Codex MCP session no longer holds the route's mode lock while it is written to the session.
- People allowed in one group are kept when the queue checks access again.
- Writes to the list of people waiting for access and to the chat list are locked against `access allow` in another process.
- Taking the last trusted account off with `access untrust` or `access remove` no longer lets the next account that connects become trusted on its own.
- An approval for a member listed without a name is no longer used up without effect.
- A task answered while status marks are off no longer gets a done reaction.
- A group member's display name in a quoted message cannot end the quote and add text to the request.
- Names, titles and server text shown in the terminal no longer carry control characters or text-direction marks. Names of people and chats in `access`, `route`, `connect_find`, and allow and revoke results are shown on one line without markup.
- When the relay and the MCP server find the sign-in expired at the same moment, only one renews it. The second no longer sends a used refresh token, which the server could treat as theft and end the sign-in.
- One very long line from the message stream no longer fills memory: the connection is dropped and opened again.
- Managed updates are staged in the installation folder next to the program they replace, never in the system's temporary folder (which may not allow programs to run) or inside the Codex plugin folder, and the staging is gone before Claude copies the plugin. An update no longer creates an empty installation folder.
- A replaced program is written to disk before it takes the place of the old one, so a power cut does not leave an empty program. On Windows a program moved aside by an update that stopped half way is put back, and an update that cannot replace a running copy keeps it separate instead of failing.
- `update apply` from a session is not killed when the call is cancelled. An update started from a session and stopped after 15 minutes also stops the programs it started (on macOS and Linux), and a program left holding its output no longer keeps the call waiting.
- Automatic updates read the release notice again on each retry, so a newer release replaces one that kept failing. A busy or failing update server (429 or 5xx) no longer makes the kept notice be dropped; it is used only when the server cannot be reached, and a release the server no longer offers (404 or 410) is no longer retried. A release refused after a rollback stays refused until a newer one is published, even when an older release notice is served in between.
- A rollback that cannot take place leaves automatic updating as it was. It takes the program's lock before anything else.
- The scheduled update check finds Claude and Codex installed with npm or Homebrew.
- Uninstall on Linux without a working `systemctl` (SSH, WSL, containers) still removes the update timer files instead of stopping half way. It holds the program's lock so an update cannot put the program back, keeps the copy it moved aside on Windows until everything else succeeded, and says how to skip Claude when Claude cannot be checked. On Windows, `uninstall --data` that fails while removing data no longer puts the program back after everything else was taken off. Update locks are released without removing another process's lock, and update stages left in the installation folder are removed.
- Setup changes nothing in Claude when Claude's list of marketplaces cannot be read, and shows the commands to run by hand, so a marketplace added from GitHub is never removed on a guess.
- The Claude marketplace plugin finds the installed executable on macOS and Linux without configuration. On Windows its setting names the installed path. Codex MCP and Claude use one installed executable, including on Windows.
- The Claude and Codex marketplace guides give the install commands each client accepts, and the setup guides look for the installed executable when the short command is not on PATH. Claude shortcuts say when the Vizento MCP server is not connected instead of guessing.
- A Codex configuration path with unusual characters is written so that Codex can still read the file.
- Setup hints show Windows paths with single backslashes.
- `get.sh` gives `wget` a time limit.
- `release.sh` and `package-plugins.sh` accept only versions of the form `x.y.z`, the only form updates recognize, and `release.sh` refuses uncommitted changes. `publish.sh` reports a draft release as a draft. Release verification checks the three license and notice files in every platform ZIP against the source documents.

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

[Unreleased]: https://github.com/dotnesia/vizento-connect/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/dotnesia/vizento-connect/releases/tag/v0.4.0
[0.3.0]: https://github.com/dotnesia/vizento-connect/releases/tag/v0.3.0
