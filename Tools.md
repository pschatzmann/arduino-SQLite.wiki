# Tools

The `tools/` folder of the repository contains four Python scripts. They use only the Python standard library, and the release and sync tools also need `git`.

| Tool | Purpose |
|------|---------|
| [`migrate_upstream.py`](#migrate_upstreampy) | Rebuild `src/` from an upstream SQLite release |
| [`sync_main.py`](#sync_mainpy) | Update `main`, migrate, and optionally commit and push |
| [`release.py`](#releasepy) | Migrate, verify all builds, and publish a GitHub release |
| [`make_prebuilt_db.py`](#make_prebuilt_dbpy) | Build a database file on the desktop for flash |

## migrate_upstream.py

Brings the library up to date with an upstream SQLite release. The upstream source is the clone of [sqlite/sqlite](https://github.com/sqlite/sqlite) in `original/sqlite`.

```bash
python3 tools/migrate_upstream.py --tag version-3.54.1   # check out a release, then migrate
python3 tools/migrate_upstream.py --regenerate           # rebuild from the current checkout
python3 tools/migrate_upstream.py --check                # verify only, change nothing
```

| Option | Meaning |
|--------|---------|
| `--tag TAG` | Check out this upstream tag (detached HEAD) before migrating. |
| `--regenerate` | Run `./configure` and `make` in upstream to regenerate the amalgamation, even if it exists. |
| `--check` | Only verify `src/`; change nothing. |
| `--upstream PATH` | Path to the upstream checkout (default: `original/sqlite`). |

What it does:

1. Optionally checks out the upstream tag.
2. Generates `sqlite3.c`, `sqlite3.h` and `sqlite3ext.h` if they are missing or `--regenerate` is given.
3. Writes `src/sqlite3.c` as the Arduino config header (`src/sqlite3_config.h`) followed by the upstream amalgamation. It also removes the upstream `#include <assert.h>`, because the config header makes `assert()` a no-op.
4. Copies `sqlite3.h` and `sqlite3ext.h` into `src/`.
5. Sets `version=` in `library.properties` to the upstream version.
6. Verifies that the versions agree and the config header comes first.

Migration does not touch git branches. Use [`sync_main.py`](#sync_mainpy) or [`release.py`](#releasepy) to combine it with git.

## sync_main.py

Brings `main` up to date with origin, migrates the library, and shows the result. Commits and pushes only when asked.

```bash
python3 tools/sync_main.py 3.54.1                  # sync and show the changes
python3 tools/sync_main.py 3.54.1 --commit         # also commit the migrated files on main
python3 tools/sync_main.py 3.54.1 --commit --push  # also push main to origin
python3 tools/sync_main.py main                    # migrate upstream's development branch
```

The version is an upstream release (for example `3.54.1`), or `main` for the upstream development branch (`origin/master`). With `main` the SQLite version is read from the upstream `sqlite3.h`.

Steps:

1. Switch to `main` and fast-forward it from `origin/main`.
2. Fetch the upstream tags and check out `version-<VERSION>`, or the upstream development branch.
3. Run `migrate_upstream.py --regenerate`.
4. Show the changes. With `--commit`, stage only `src/` and `library.properties` and commit them on `main`. With `--push`, push `main`.

Safety: the tool refuses to run if tracked files outside the migrated set have uncommitted changes, so unrelated edits never end up in the migration commit.

## release.py

Runs the whole release for one upstream version: update, migrate, verify every build, and optionally publish.

```bash
python3 tools/release.py 3.54.1              # steps 1-3 only (dry run)
python3 tools/release.py 3.54.1 --publish    # steps 1-5, including the GitHub release
```

Steps:

1. Switch to `main` and pull it (fast-forward only), then fetch the upstream tags.
2. Check out the upstream tag `version-<VERSION>`.
3. Run the migration, then verify the build:
   - host tests with CMake and CTest;
   - `arduino-cli compile` of `BasicUsage` for ESP32-S3, RP2040, RP2350 with PSRAM and STM32, and of `PrebuiltDatabase` for ESP32-S3.
   Any failure stops the release.
4. With `--publish` only: commit the migrated sources on `main`, create the annotated tag `v<VERSION>`, push `main` and the tag, and create the GitHub release with generated notes (`gh release create`).
5. With `--publish` only: set `main` to track `origin/main` and pull the latest changes.

Requirements: `git`, `cmake`, `arduino-cli` with the cores listed above, and `gh` (authenticated) for `--publish`.

Safety: the script refuses to continue if tracked files have uncommitted changes, and `--publish` refuses to run unless the current branch is `main`. It also stops if the tag `v<VERSION>` already exists.

## make_prebuilt_db.py

Builds a database file on the desktop that you can ship on a board's flash. See [Prebuilt Databases](Prebuilt-Databases) for the full workflow.

```bash
python3 tools/make_prebuilt_db.py                       # example schema, writes examples/PrebuiltDatabase/data/app.db
python3 tools/make_prebuilt_db.py schema.sql out/app.db  # your own schema and output path
```

The script deletes any existing output, creates the file with `page_size = 4096` and `journal_mode = DELETE`, runs the schema, then `VACUUM`s it, runs `PRAGMA optimize` and an integrity check. It prints row counts per table and fails if the integrity check does not return `ok`.
