# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.0] - 2026-12-29

### Added

- `db:info [host] [env]` prints the remote database connection as JSON
  (`ssh_host`, `host`, `port`, `database`, `user`, `password`, `ssl`), so other
  tools, e.g. a database app connecting through an SSH tunnel, don't have to
  read `.app.env.provision` themselves. The output contains the password in
  plain text.

### Fixed

- Reading `.docker/hosts.yaml` without a local `yq` no longer starts a
  container on a remote daemon when the selected docker context points to one.
  It stops with an error instead.
- Output of the remote shell at login no longer ends up in a dump or in the
  credentials, and paths with quotes or special characters are safe in remote
  commands.

## [2.0.0] - 2026-11-20

Upgrading from 1.x:

- `mariadb_version` must be 10.6 or newer.
- `db:import` stops at the first failing statement instead of skipping it,
  and refuses dumps without the `-- Dump completed` footer (e.g. written with
  `--skip-comments`) as well as dumps made by ddep before 2.0 - export those
  again.
- A view that is in the dump (not in `exclude_tables`) is now imported, so a
  `db.migration` recreating it should use `CREATE OR REPLACE VIEW`.

### Added

- `db:export --full`: no `exclude_rows`/`exclude_tables`, plus stored routines
  and events, for moving a database to another server.
- `db:import` runs one import per environment at a time. An interrupted import
  keeps running on the remote host and finishes on its own.

### Changed

- yq image updated to 4.54.3 (pinned by its multi-arch digest).

### Removed

- The warning for `app`/`hosts`/`compose_projects_root` in `.docker/ddep.json`
  (the format before `.docker/hosts.yaml`). They are still ignored there.

### Fixed

- `db:export` fails when `mariadb-dump` fails. A dump aborting halfway (e.g.
  `Error 2013: Lost connection to server during query`) used to end the stream
  early with exit 0, so `db:pull` imported a truncated database and reported
  success.
- `db:pull` downloads the complete export before importing it. Streaming it
  straight into `ddev import-db` throttled the remote `mariadb-dump` until the
  server dropped the connection on large tables.
- `db:export` dumps structure and data in one `mariadb-dump` run, so both come
  from the same snapshot. `exclude_rows` uses `--ignore-table-data`, which
  needs a `mariadb_version` of 10.6 or newer.
- Triggers are dumped once, after their table's data. They used to be dumped
  with the structure as well, so they fired for every imported row (e.g. an
  audit trigger added rows) and the second copy failed silently.
- `db:export` writes binary columns as hex (`--hex-blob`).
- `db:export` writes the dump to stdout only once it is complete and verified.
  It dumps to a file inside the remote container, checks the `mariadb-dump` exit
  code, gzip integrity and the `-- Dump completed` footer, only then sends
  the file, and checks it again after the transfer. A slow network or reader
  no longer stalls `mariadb-dump` into the server's `net_write_timeout`.
- `db:import` verifies the dump before changing anything, so a truncated or
  damaged dump is refused, and copies it completely to the remote host
  (`docker cp`) before the import starts, so a connection dropping during the
  transfer no longer leaves a half-imported database. Every dump must end with
  the `-- Dump completed` footer.
- `db:import` no longer ignores failing statements (`mariadb --force`). A row
  larger than `max_allowed_packet`, for example, used to empty the whole table
  with exit 0. Now the import stops at the first failing statement and exits
  non-zero.
- `db:import` rewrites the `DEFINER` of views, triggers, events and routines to
  `CURRENT_USER`. Objects dumped under another database user were silently
  missing after the import.
- `db:import` refuses dumps from ddep before 2.0 before anything is dropped:
  they define every trigger twice, so the import could stop halfway, and the
  first copy fired for every imported row.
- `db:push` keeps the triggers of `exclude_rows` tables and only drops their
  rows, also for dumps with one row per line (MariaDB 11+).
- `db:push` no longer drops the end of the dump (restored session settings,
  `-- Dump completed` footer) when its last view or table is in
  `exclude_tables`; `db:import` refuses a dump without that footer.

## [1.3.1] - 2026-11-09

### Fixed

- `-V`/`--version` prints the released version; 1.3.0 still said `1.2.1`.

## [1.3.0] - 2026-11-09

### Added

- `db:pull` runs `db.migration` in ddev after the import, like `db:import` does
  in the remote container. Views from `exclude_tables` that `db.migration`
  recreates, pending migrations of the local branch and other migration steps
  (e.g. a test user) now exist locally after a pull.
- `--no-migration` skips that step, for a custom `db.migration` that only works
  in the remote container.

## [1.2.1] - 2026-10-28

### Fixed

- `-V`/`--version` prints the released version; it always said `1.0.0`.

## [1.2.0] - 2026-10-28

### Changed

- The default `db.migration` for `typo3` is core's `extension:setup` instead of
  `database:updateschema`, so projects no longer need `helhum/typo3-console`.
  Like before, it only creates and changes tables and fields. It no longer
  passes `--quiet`, so the command's own error messages are shown. Projects
  that set their own `db.migration` in `ddep.json` are unaffected.

### Fixed

- An environment given explicitly on the command line is accepted when its
  `.app.env.provision` exists on the host, even without an app container. So
  `db:push`/`db:import` can seed the database of an environment whose first
  deploy failed and was rolled back (e.g. on an empty database). Without a
  running container, the skipped migration is now a plain warning instead of
  an error message.
## [1.1.1]

### Added

- `host [host] [env]` opens an interactive shell on the remote docker host,
  in the environment's docker compose project directory
  (`<compose_projects_root>/<project>_<env>`), e.g. to inspect `.env` or run
  `docker compose` there directly.
- `ssh` and `exec` fall back to `sh` in containers without `bash`.

### Fixed

- `db:export`/`db:import` (and therefore `db:pull`/`db:push`) now resolve
  `MARIADB_HOST=host.docker.internal`, which a project uses when MariaDB runs
  on the docker host itself. The temporary `mariadb` container now gets the
  same `host.docker.internal:host-gateway` mapping as the app container;
  before, it failed with "Unknown server host 'host.docker.internal'".
## Earlier releases

### Fixed

- `db:import` (and therefore `db:push`) now drops every table/view in the
  target database before importing, so the target actually matches the dump.
  A dump only replaces the tables it contains, so tables that existed only in
  the target - e.g. created by a newer branch's code - survived the import
  while the dump's migration history didn't know about them, and the
  post-import migration failed with "Table ... already exists". Note: a
  partial dump (e.g. a single table) now leaves only what it contains, and
  tables/views in `exclude_tables` must be recreated by `db.migration`.
- `db:pull`/`db:push` no longer inherit `DOCKER_HOST` from the surrounding
  ddep process. Every command exports `DOCKER_HOST=ssh://<remote host>`
  before dispatch (for the remote side); `db:pull`/`db:push`'s `ddev
  import-db`/`ddev exec -s db` calls ran in that same process/pipeline and
  inherited it, so ddev's own internal docker calls queried the *remote*
  daemon instead of the local one its db container actually runs on -
  confirmed against a real run: `ddev-hostname` tried to map the local
  project's hostname to the remote host's IP. Fixed the same way `run_yq`'s
  Docker fallback already guards against this: `DOCKER_HOST=''` on each call.
- `db:export`/`db:import` now pin `--default-character-set=utf8mb4` on every
  `mariadb-dump`/`mariadb` invocation - without it, the client library's own
  default (`latin1`) silently mangled multi-byte UTF-8 content on the way
  through. Confirmed against a real dump containing German typographic
  quotes: the corruption wasn't just mojibake, it produced stray bytes that
  broke SQL statement quoting on re-import (a value's content could get
  misread as a new statement, or even as one of the `mariadb` CLI's own
  backslash meta-commands).
- `db:import` imports with `mariadb --force` - a dump from anywhere other than
  this same app's own `db:export` (a plain mariadb-dump, `ddev export-db`, ...) can
  carry a statement this connection's user can't run as-is, e.g. a view's
  `CREATE` with a `DEFINER` from wherever it was dumped, which fails with
  "Access denied; you need ... SET USER ... privilege" for any other user.
  Without `--force`, that error aborted the whole import before the
  post-import migration (which is what actually re-creates such a view
  correctly) ever ran.
- `db:export`'s table exclusion is now split into two independent settings:
  `exclude_rows` (schema kept, only rows skipped - the old `exclude_tables`
  behavior, for live per-environment state like `sessions` that the app's own
  migration doesn't necessarily recreate) and `exclude_tables` (dropped
  entirely, structure and data both - for a table/view that shouldn't exist
  outside its origin environment at all, e.g. one whose `CREATE VIEW` carries
  a `DEFINER` tied to that server). The built-in defaults for both apps moved
  from `exclude_tables` to `exclude_rows`, since none of them need full
  removal by default.
- **Breaking:** flags must now come before the command (e.g. `ddep --force
  db:import dev x`, not `ddep db:import dev x --force`) - previously `ssh` silently
  swallowed any flags placed after it into the remote command instead of
  parsing them (`ddep ssh --env x` ran `--env x` inside the container rather
  than setting the environment, found via real use), and other commands
  quietly accepted trailing flags in a way the docs never actually promised
  consistently. Flags-first removes the ambiguity entirely instead of just
  patching around it for `ssh`, and matches how docker-compose-deploy's own
  `ci/reset.yml` already invokes `ddep` everywhere.

### Changed

- **Breaking:** `--host`/`--env` are gone; host and environment are now
  positional, after the command (`ddep db:import dev feature_xyz`, not `ddep
  --host dev --env feature_xyz db:import`). Both stay optional everywhere they
  were before (host defaults to `dev`, environment falls back to the
  interactive picker), except `exec` (see below) and `config` (takes neither).
  Migration: replace `--host X --env Y <command>` with `<command> X Y`
  throughout - CI pipelines, wrapper scripts, and any documentation.
- **Breaking:** `ssh` no longer takes a trailing remote command at all -
  it now only ever opens an interactive shell (`ddep ssh [host]
  [environment]`). Running a specific command remotely is a new, separate
  `exec` command instead: `ddep exec <host> <environment> <command>` (all
  three required - quote `<command>` as one argument if it contains spaces).
  Splitting them out removes an unavoidable ambiguity that optional positional
  host/environment would otherwise create for `ssh` alone (e.g. is `ddep ssh
  bash` `host=bash`, or the remote command `bash` with default host/
  environment?) - `exec`'s three required positions have no such ambiguity.
  Migration: `ddep --host dev ssh "some command"` becomes `ddep exec dev
  <environment> "some command"` - environment must now be given explicitly,
  where it previously could fall back to the interactive picker.
- **Breaking:** `db:pull`/`db:push` renamed to `db:export`/`db:import`
  respectively, to free up the `db:pull`/`db:push` names for two new local-dev
  convenience commands (see Added).
- **Breaking:** database credentials are now read from a single fixed set of
  env var names in the remote `.app.env.provision` file - `MARIADB_HOST`,
  `MARIADB_PORT`, `MARIADB_DBNAME`, `MARIADB_USER`, `MARIADB_PASSWORD` -
  instead of per-application names (`TYPO3_CONF_VARS__DB__Connections__
  Default__*` for typo3, `SYMFONY_DATABASE_*` for symfony). The per-app
  `settings.<app>.db.env` override key is gone along with it - it was the
  only reason the two apps' `db` defaults differed at all beyond
  `migration`/`exclude_tables`. Migration: before upgrading, make sure every
  environment's `.app.env.provision` is regenerated to also set the
  `MARIADB_*` names (e.g. as aliases alongside whatever app-specific names
  your provisioning already writes) - `db:export`/`db:import`/`ssh` fail against
  any environment whose `.app.env.provision` doesn't have them yet.
- **Breaking:** `app`, host connection info, and `compose_projects_root`
  (`ddep.json`'s former `environments_path` - renamed for consistency with
  docker-compose-deploy's own field name for the same directory) now come
  exclusively from `.docker/hosts.yaml` (the Ansible inventory the
  "docker-compose-deploy" GitLab CI template already requires) - `.docker/
  ddep.json`'s own `app`/`hosts`/`compose_projects_root` keys are no longer
  read at all, not even as a fallback (a warning is printed if a project's
  `ddep.json` still sets any of them, and all are ignored).
  `compose_projects_root` specifically: required in `all.vars`, no built-in
  default, never a `ddep.json` value. `.docker/hosts.yaml` is now required;
  `ddep.json` becomes fully optional, scoped only to per-application setting
  overrides (`settings.<app>.*`, `mariadb_version`). Migration: move `app`/
  `hosts`/`compose_projects_root` out of `ddep.json` into `.docker/
  hosts.yaml`'s `all.vars.app_name`/`all.vars.compose_projects_root` and
  `all.children.<dev|test|live>.hosts.<key>.ansible_user`/`ansible_host` -
  see the README's Setup section for the full format.
- Every individual host in a multi-host group (e.g. several SaaS customers
  under `live`) is now addressable by its own hosts.yaml key (`ddep ssh
  customer_a`), not just collapsed into one entry per `dev`/`test`/`live`
  slug - `ddep.json`'s old schema had no way to express more than one host
  per slug at all.

### Added

- Colored output when stderr is a terminal (same codes as
  docker-compose-deploy's own `deploy.sh`: red for errors, yellow for
  warnings, cyan for the "Using host/environment" line) - plain otherwise
  (piped output, a CI log file, bats' test capture, etc.), verified against a
  real pty.
- An unrecognized host or environment now falls back to an interactive "not
  found, did you mean?" picker (same mechanism as the existing "none given"
  picker) instead of failing outright - `select_host` for the host argument
  (checked against `.docker/hosts.yaml`), reusing `select_env` with the
  invalid value for the environment argument (checked against what's actually
  deployed on the host). Still fails immediately, same as before, when no
  terminal is available (CI/pipe).
- Every command that resolves a host/environment now prints "Using host
  '<host>', environment '<environment>'." to stderr before running - visible
  feedback for when the host silently defaulted to `dev` or the environment
  was resolved via a picker, without polluting stdout (`db:export`, `db:pull`
  piping into `ddev import-db`, etc. all still get a clean stream). If the
  remote environment's `.env` has `ENVIRONMENT_HOSTNAME_PRIMARY` set, its
  `https://` URL is appended to the same line. Best-effort - a not-yet-deployed
  environment (no `.env` yet) just omits it, never fails the command.
- `info` includes `ENVIRONMENT_HOSTNAME_PRIMARY` in its JSON output alongside
  `container_id`, when the remote environment's `.env` has it set.
- `MARIADB_SSL` (`true`/`false`, optional in `.app.env.provision`, defaults to
  `false`): controls whether `--skip-ssl` is passed to every `mariadb`/
  `mariadb-dump` call (`db:import`/`db:export`, and the `exclude_rows`/
  `exclude_tables` table-name lookup). `false` disables SSL outright,
  suppressing the "option --ssl-verify-server-cert is disabled, because of an
  insecure passwordless login" warning these connections otherwise print by
  default (no CA config to verify a certificate against); `true` leaves the
  client's own default opportunistic-SSL behavior alone rather than forcing
  anything further - genuine certificate verification would additionally need
  `--ssl-ca`, not supported yet.
- `db:pull [host] [environment]` - a thin wrapper around `db:export`, piped
  straight into `ddev import-db` for the ddev project in the current working
  directory. Requires `ddev` on `PATH`.
- `db:push [host] [environment]` - the reverse of `db:pull`: dumps the local
  ddev project's database via `ddev export-db`, then applies this project's
  own `exclude_rows`/`exclude_tables` (same semantics as `db:export`) by
  filtering the dump *text* - matching mariadb-dump's own comment markers to
  find each table/view's structure and data sections, since `ddev export-db`
  has no table-exclusion option of its own - then pipes the result into
  `db:import` against the remote. Requires `ddev` on `PATH`. Verified end to
  end against a real dump: filtered output re-imports cleanly, a
  rows-excluded table exists but empty, a tables-excluded view is entirely
  absent. (An earlier version bypassed `ddev export-db` and ran
  `mariadb-dump` directly inside ddev's db container via `ddev exec` instead
  - abandoned after a real run showed `ddev exec`'s trailing arguments don't
  reach the inner script's `"$@"` the way `docker exec`'s do, so the database
  name never reached mariadb-dump.)
- `exec <host> <environment> <command>` - run a command in the remote
  container, split out from `ssh` (see Changed).
- Reads `.docker/hosts.yaml` via a pinned `mikefarah/yq` Docker image
  rather than requiring a host-installed `yq` binary - avoids depending on a
  tool name ("yq") that resolves to two different, incompatible programs
  depending on the platform's package manager (Debian/Ubuntu's `apt install
  yq` is an unrelated tool from macOS Homebrew's).
- Distribution as a composer package (`xima/ddep`), exposing `vendor/bin/ddep`.
- `logs` command to follow the remote application container's log output.
- `-h`/`--help` and `-V`/`--version` flags.
- `--force` flag plus confirmation prompts before destructive remote writes
  (`db:import`, `media:push`); non-`dev` hosts require typing the host slug.
- Preflight check for the required commands and bash >= 4.3.
- Configurable container media path via `rsync.remote_path`.
- EditorConfig, shellcheck configuration, and a bats test suite.
- `db:export` compresses the dump inside the remote container before transfer, and
  `db:import` transfers gzip input unchanged (compressing plain SQL locally) before
  decompressing it in the remote container. This makes large transfers faster
  while preserving support for plain SQL on stdin.

### Fixed

- Neither the database password nor the other secrets held in the remote
  `.app.env.provision` file are echoed to stderr under `--debug`.
- Environment selection and `ssh` work without a controlling terminal (CI-safe).
- `db:import` rejects empty stdin instead of silently importing nothing.
- Clear error when run outside a git working copy or without an `origin` remote.
- `mariadb` image pull failures are surfaced instead of swallowed.
- Successful runs return exit status 0 (the cleanup trap no longer clobbers it).
- Validation of `--host` and `--env` option arguments.
- `db:export` now dumps structure for every table (including ones in
  `exclude_tables`) and only omits data for excluded ones, so a table like
  `sessions` still exists after `db:import` on a brand-new environment that
  never had it before.
- Accurate documentation of `ssh` argument handling.

[Unreleased]: https://github.com/xima-media/ddep/commits/main
