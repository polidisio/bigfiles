# Code Review Report: bigfiles
Generated: 2026-12-23T00:13:20.243935

# Code Review — `bigfiles`

Reviewed: `bigfiles/{cli,finder,filters,formatters,notifier,tui}.py`, `pyproject.toml`, `bin/bigfiles`. No tests exist in the repo.

---

_CRITICAL findings withheld from this public PR pending verification against the source code._

## 2. HIGH

### H1 — `async def scan()` never awaits → blocks the event loop; progress bar and TUI are frozen
**`bigfiles/finder.py:168-230`**

`scan()` is a coroutine but contains no `await`, so the whole `os.walk` runs synchronously inside the loop.

* `cli.py:100-113` creates the task and then loops `while not scan_task.done(): await asyncio.sleep(0.1)`. The first `sleep` hands control to the scan task, which then runs to completion without yielding. The progress display therefore updates at most **once**, at the end — the "Scanning…" HUD is decorative.
* `tui.py:232` `await finder.scan()` blocks the Textual event loop for the entire scan; the UI cannot repaint, no cancel is possible.

**Fix:** run the walk in a thread (`await asyncio.to_thread(self._scan_sync)`) or make `scan()` yield periodically (`await asyncio.sleep(0)` per N files). A thread also makes `finder.stop()` (`finder.py:232`) actually usable, since it is currently unreachable from the TUI.

### H2 — JSON output is corrupted by Rich line-wrapping
**`bigfiles/cli.py:148-153`**

`console.print(json_str)` renders through Rich, which hard-wraps at the console width (80 cols when not a TTY). Verified: a single long path is split across lines, producing **invalid JSON** for `bigfiles -o json > out.json` — i.e. the exact use case the flag exists for.

**Fix:** `console.print(json_str, markup=False, highlight=False, soft_wrap=True)` — or, better, write to stdout with `print(json_str)` / `sys.stdout.write`.

### H3 — Default exclusions are substring-matched against the whole path
**`bigfiles/finder.py:145-166`**

`should_exclude()` tests `if exclude in path_lower` against the **entire** path of every file. Consequences:
* `"Pods"` matches `~/Music/Podcasts` → the whole Podcasts tree is skipped.
* `".git"` matches `.github`, `.gitignore`.
* `"vendor"`, `"Caches"`, `".build"` match any similarly-named directory anywhere in the path — including inside the user's home folder, so the scan can silently return nothing.
* A home directory whose name contains a substring of an exclude entry (e.g. `/Users/digit/` contains `git`… and `.git` requires the dot, but `/Users/x/.git-work/` matches) disables the whole scan.

**Fix:** match exclude entries against **path components** (`Path(path).parts`), not raw substrings, and use exact component names.

### H4 — `--no-exclude-dirs` is a dead flag
**`bigfiles/cli.py:253-257`, `cli.py:316`, `bigfiles/finder.py:128,135,182-186`**

The CLI accepts `--no-exclude-dirs` and threads `no_exclude_dirs` into the signature, but never passes it to `BigFilesFinder`; and `BigFilesFinder.exclude_dirs` is never consulted inside `scan()` — the hardcoded `dirs[:] = [...]` filter always applies. The flag does nothing.

**Fix:** pass `exclude_dirs=not no_exclude_dirs` to the finder and guard the pruning block with `if self.exclude_dirs:`.

### H5 — TUI size bars render raw Rich markup
**`bigfiles/tui.py:265`** (`bar = create_size_bar(file.size, max_size, width=20)`)

`create_size_bar()` (`formatters.py:139-148`) returns a **markup string** (`"[blue]████[/blue]░░░"`), which is embedded in a `Static` as plain text. The TUI displays the literal `[blue]…[/blue]` instead of a bar. `create_size_bar_inline()` (returns a `Text`) is the correct function here and is already used by the Rich table.

**Fix:** use `create_size_bar_inline(...)` in `tui.py:265`.

### H6 — TUI actions operate on a stale selection
**`bigfiles/tui.py:285-288`, `tui.py:321-354`**

`self.selected_index` is only updated in `on_list_view_selected`, which fires on **Enter**, not on cursor movement. Pressing ↓ to highlight the 5th file and then `o` / `r` / `space` opens/reveals/previews the **first** file.

**Fix:** handle `ListView.Highlighted` (or read `list_view.index` directly inside each action).

---

## 3. MEDIUM

### M1 — CSV to stdout is not properly quoted
**`bigfiles/cli.py:173-175`** — rows are joined with `f"{a},{b},..."`. A path containing a comma silently corrupts the CSV, and the file-export path (`cli.py:158-170`) uses `csv.writer` correctly — inconsistent. **Fix:** build the stdout rows with `csv.writer` against `sys.stdout` too.

### M2 — `-o json`/`-o csv` produce no output at all when nothing matches
**`bigfiles/cli.py:127-129`** — the "No files found" early `return` happens *before* the format handling (`cli.py:135`). Machine consumers get an empty stdout instead of `[]`/a header row. **Fix:** move the empty check after the output-format branch (or emit `[]`).

### M3 — Exports silently truncate to `--limit`
**`bigfiles/cli.py:132`, `cli.py:136-176`** — `results = finder.get_results(sort_by, limit)` is used for the JSON/CSV export, so `--output json --export results.json` contains only the top 50 matches (default) while the console reports "Found N files". **Fix:** export `finder.files` (all matches) and apply `limit` only to the on-screen table.

### M4 — AppleScript injection surface in the notifier
**`bigfiles/notifier.py:32-42`**

The AppleScript is built by string interpolation: `f'display notification "{message}" with title "{title}"'`. Any `"` or `\` in the message breaks out of the string literal. Current callers only pass counts and a formatted size, but `send_notification()` is a public helper and `send_error_notification(error_message)` (notifier.py:105) would happily forward user/file-derived text.

**Fix:** escape `\` and `"` in the interpolated values, or pass the message via `argv` (`osascript -e 'on run argv ...' ...`).

### M5 — Filter semantics differ between `--simple` and the Rich mode
**`bigfiles/cli.py:419-424` vs `cli.py:118-120`** — in simple mode, `get_results(sort, limit)` (limit applied) runs *before* `apply_filters`, so you may get 0–5 lines instead of `limit` matches. In the Rich mode filters are applied first. **Fix:** apply filters before `get_results` in simple mode too.

### M6 — Duplicated, inconsistent type↔extension maps; `.sql` is misclassified
**`bigfiles/cli.py:60-68`** vs **`bigfiles/finder.py:26-53`**

Two separate extension→category mappings exist and disagree:
* `type:code` maps to only `.py .js .ts .swift .java`, while `FileCategory.CODE` also covers `json, xml, yaml, go, rs, c, cpp, sh, sql, …` → `-F type:code` silently hides most code files.
* `type:database` has **no** entry in the CLI map, and in `finder.py` `"sql"` is in `code_exts` (line 34) and checked *before* `db_exts` (lines 50-51) → `.sql` files are always `CODE`, so `type:database` can never match them, despite `formatters.py:206` giving `.sql` the database icon.
* `-e pdf` combined with `-F type:video` intersects the two filters (extension AND category) → almost always empty.

**Fix:** single source of truth — derive the extension sets from `FileCategory` (e.g. a `FileCategory.EXTENSIONS` mapping) and use it in both places; treat `type:` as an OR-union with `-e`, not an intersection.

### M7 — No validation of numeric options
**`bigfiles/cli.py:369-376`, `bigfiles/finder.py:131-132`**

* `--min -5` → `min_size_bytes` is negative → every file (even 0-byte) matches.
* `--max 10 --min 100` → no results, no error message.
* `--limit -1` → `self.files[:-1]` silently drops the last element.
* `--max 0` → `max_size_bytes = None` (`finder.py:132`, `if max_size_mb else None`) → "no maximum" instead of "0 MB max"; same falsy-zero bug in `cli.py:77` and `formatters.py:409`.

**Fix:** validate in the CLI (`click.IntRange(min=0)` for `--min`/`--limit`, a range check for `--min` ≤ `--max`) and use `is not None` instead of truthiness for `max_size`.

### M8 — Export I/O has no error handling or encoding
**`bigfiles/cli.py:150`, `cli.py:157-158`**

`Path(export_file).write_text(json_str)` / `open(export_file, "w")` use the locale's default encoding (a `UnicodeEncodeError` on non-UTF-8 locales) and let `PermissionError`/`FileNotFoundError` propagate as a raw traceback. Parent directories are not created.

**Fix:** `write_text(json_str, encoding="utf-8")`, `open(..., encoding="utf-8", newline="")`, wrap in `try/except OSError` and report via `console.print(f"[red]✗[/red] {e}")` + `sys.exit(1)`.

### M9 — Rich markup injection from file names
**`bigfiles/formatters.py:249`**, **`bigfiles/cli.py:153,175`**

`f"[link={file.path}]{parent}/{name}[/link]"` and `console.print(json_str)` treat `[...]` in **file names** as Rich markup. Verified: a file named `weird[1].pdf` renders as `weird.pdf` — the text is silently dropped. In the JSON path it corrupts machine-readable output.

**Fix:** use `Text` objects with `escape()` for user-supplied strings, and `markup=False` for JSON/CSV output.

### M10 — Exclude check runs after `stat()` and is O(files × patterns)
**`bigfiles/finder.py:202-206`**

Every file is `stat()`ed, then `should_exclude(str(filepath))` builds a full path string and runs 16 substring scans plus `fnmatch` per user pattern. On a large tree this is the dominant cost, and the exclude check happens too late to save the `stat`.

**Fix:** check the exclude patterns on the *directory* during the walk (prune early) and only apply the pattern to the file name; skip the `stat()` for excluded paths.

### M11 — The documented filter syntax with commas does not work
**`bigfiles/filters.py:176-208`**, help text at `cli.py:305` (`type:video, larger:1GB`)

The tokenizer splits on spaces only; the comma stays attached to the value. Verified: `"type:video, larger:1GB"` parses to a `TYPE` filter with value `"video,"`, which matches nothing → the scan silently returns 0 files.

Also, quoted values containing spaces break: `name:"my file"` becomes two tokens (`name:my` and `file`).

**Fix:** strip trailing commas from values (or split on `,` as well) and keep quoted segments intact when splitting.

### M12 — `larger:` uses a strict comparison while `--min` is inclusive
**`bigfiles/filters.py:81`** (`file.size > size_bytes`) vs **`bigfiles/finder.py:209`** (`stat.st_size < min_size_bytes` → skip, i.e. `>=`).

`-m 100` includes exactly 100 MB; `-F larger:100MB` excludes it. **Fix:** use `>=` in `_match_larger`.

### M13 — Blocking `subprocess.run` inside the TUI event loop
**`bigfiles/tui.py:328, 340, 352`**

`qlmanage -p` blocks until the preview window is closed, freezing the whole Textual app. `open`/`open -R` are near-instant but still block.

**Fix:** `await asyncio.create_subprocess_exec(...)` (or `asyncio.to_thread(subprocess.run, ...)`) from the async action handlers.

---

## 4. MINOR

| # | Location | Issue |
|---|---|---|
| m1 | `cli.py:76-78` | `ext_desc`, `max_desc`, `exclude_desc` are computed and never used (the header panel builds its own) — dead code. |
| m2 | `cli.py:307-326` | Parameters `dir`, `min`, `max` shadow builtins. |
| m3 | `cli.py:4` | `import os` is unused. |
| m4 | `finder.py:11, 170` | `import asyncio` unused at module level; `import time` is done inside `scan()`. |
| m5 | `finder.py:227` | `except (OSError, PermissionError)` — `PermissionError` is a subclass of `OSError`; redundant. |
| m6 | `finder.py:145-150` | `default_excludes` is rebuilt per instance; make it a module constant. |
| m7 | `cli.py:98, 115` | `asyncio.get_event_loop()` is deprecated (3.12+); use `asyncio.get_running_loop()`. |
| m8 | `filters.py:47-64` | `type_map` is rebuilt for **every file** evaluated — hoist to a module-level constant. |
| m9 | `formatters.py:49-82` | `detect_dark_mode()` shells out to `defaults read` each time it runs; cache the result. |
| m10 | `formatters.py:115-126` | Global mutable `_theme`; `get_theme(None)` never re-detects the mode, so the theme can silently stay stale. |
| m11 | `tui.py:375` | `self.theme = self.theme  # Force refresh` is a no-op; `action_toggle_theme` never actually re-applies the theme. |
| m12 | `tui.py:15,17-20,24,27` | Unused imports: `PalettePage`, `Key`, `Keys`, `DockLayout`, `reactive`, `ProgressBar`, `TextLog`, `CategoryGroup`, `FileCategory`. |
| m13 | `cli.py:389-407` | Only `ImportError` is caught; a textual API mismatch surfaces as a raw traceback instead of a friendly message. |
| m14 | `cli.py:409-427` | `--simple` silently ignores `--output`/`--export`/`--group`. |
| m15 | `finder.py:132`, `cli.py:77`, `formatters.py:409` | Falsy-zero handling of `max_size` (see M7). |
| m16 | `notifier.py:39, 42` | Brittle `cmd[-1][:-1]` string surgery to append `subtitle`/`sound`; build the script in one pass. |
| m17 | `notifier.py:56` | `print(f"[dim]…[/dim]")` emits literal Rich markup to stderr. |
| m18 | `formatters.py:139-163` | `create_size_bar` (string+markup) and `create_size_bar_inline` (`Text`) duplicate logic; keep only the `Text` version. |
| m19 | `pyproject.toml` | `requires-python = ">=3.9"` vs `CLAUDE.md`'s "Python 3.10+"; the code uses `list[FileInfo]` annotations that are fine on 3.9 but the declared floor should match the documented one. |

---

## Summary

- **1 critical**: the TUI (`--interactive`) is currently unusable — it raises `AttributeError` on startup (C1).
- **6 high**: the async scan blocks the event loop so the progress HUD never animates and the TUI freezes (H1); JSON output is line-wrapped into invalid JSON (H2); default exclusions are matched as raw path substrings, silently skipping legitimate trees such as `~/Music/Podcasts` (H3); `--no-exclude-dirs` does nothing (H4); TUI size bars show raw markup (H5); TUI actions act on a stale selection (H6).
- The most impactful non-UI items for the CLI's core use case are H2, H3 and M3/M8 (machine-readable output is currently unreliable).

Nothing was modified — this is a review only.