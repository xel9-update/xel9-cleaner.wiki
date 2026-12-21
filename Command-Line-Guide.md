# Command-Line Guide

How to use `x9c`, the XEL9-C command-line tool. Everything the desktop app does can be done with `x9c`, even on a server without a screen. Add `--json` to get results as JSON. Run `x9c <command> --help` for every option of a command.

## Using x9c from an installed app

The installers include `x9c`. You can also download the command-line tool on its own; see [Installation and Updates](Installation-and-Updates). In the app, Settings → **Advanced** lists each `x9c` command with usage and examples.

## Commands at a glance

| Command | What it does |
|---|---|
| `rules` | Show the cleanup rules and risk levels for this OS (`--all`: all three systems) |
| `scan` | Find what can be cleaned. Deletes nothing |
| `clean` | Preview, confirm, then clean |
| `space` | Space map: folder sizes and big files. Deletes nothing |
| `large` | Find large, old files (Trash only with `--trash`) |
| `dupes` | Find duplicate files (keeps one, Trash only with `--trash`) |
| `empty` | Find empty folders (Trash only with `--trash`) |
| `autorun` | Startup items: list, turn off, restore, boot time |
| `archive` | Recovery archive: list, restore, empty (needs XEL9-Z 0.6.0 or later) |
| `programs` | Installed programs: list, remove with leftovers (to the Trash), leftovers of deleted apps |
| `smart` | Smart Scan summary of everything. Deletes nothing |
| `memory` | Free memory, biggest memory users, `--free` to release memory |
| `drive` | External drives: list, eject, scan and clean junk files |
| `packages` | Software updates: list, upgrade what you pick |
| `privacy` | Windows privacy settings: list, apply, restore |
| `services` | Windows services: set to manual, restore |
| `registry` | Windows: find and fix broken App Paths entries |
| `wifi` | Saved Wi-Fi: list, remove |
| `history` | Activity record |
| `diag` | Diagnostic text to attach to a problem report. Sent nowhere |
| `config` | View and change settings |

## Scanning and cleaning

```bash
x9c scan                              # what could be cleaned (nothing is deleted)
x9c scan --rule browser_chrome        # only this rule (repeatable)
x9c clean                             # preview, then asks before cleaning
x9c clean --rule mac_user_logs --yes  # no question, for scripts
x9c smart                             # everything, recommended settings
```

- Without `--rule`, only the default rules (risk level "recommended") are used. Run `x9c rules` for the list.
- `clean` shows a preview first. In a terminal you press `y` to continue. In a script, nothing is removed unless `--yes` is given.
- `scan` also finds things you excluded (setting `exclude`) and shows them as excluded. `clean` never removes them.
- If some places are blocked by permissions, `scan` and `clean` list how many per rule. `--json` has the first 50 paths per rule. Privacy rules show only counts.
- Press **Ctrl-C** to stop. The file being processed is finished, and a second press ends it at once (exit code 9).
- `smart` summarizes recommended cleanup, privacy traces, risky startup items, large files, duplicates, empty folders and memory, and prints the command that handles each line. Large files, duplicates and empty folders are searched only in your own folders; use `large` and `dupes` for the whole home folder.

### Rules that need administrator rights

Rules such as `win_system_temp` need an administrator.

- Windows: run `x9c clean --rule win_system_temp` in an administrator PowerShell.
- macOS and Linux: `sudo x9c clean --rule …`

Without the rights, only that rule is skipped, and you are told why.

### XEL9 Office

Cleaning never deletes the website data of browsers, where XEL9 Office keeps documents. Cookie cleanup keeps the office.xel9.com sign-in; add `--office-cookies` to `clean` to remove it this one time. The end of `scan` and `clean` output lists what was protected.

## Large files, duplicates, empty folders and space

```bash
x9c space ~ --depth 2
x9c large ~ --min 1g --older 1y
x9c large ~/Downloads --min 500m --trash       # asks, then moves to the Trash
x9c dupes ~/Pictures --trash keep-oldest       # one file of each group is always kept
x9c empty ~/Projects --trash
```

- `large` and `dupes` only search unless you give `--trash`. Files go to the Trash and can be restored. `--yes` skips the question.
- `large --min` takes sizes like `500m` or `2g` (default `500m`); `--older` takes periods like `180d` or `12w`.
- `dupes --min` defaults to `1m`; `--trash keep-newest|keep-oldest` chooses which file stays. `--no-cache` ignores the hash cache.
- `space` also prints the number of Time Machine local snapshots on macOS.

## Startup items

```bash
x9c autorun list
x9c autorun disable ID      # turns it off, deletes nothing
x9c autorun restore ID      # turns it back on
x9c autorun quarantined     # items XEL9-C turned off
x9c autorun boot            # boot time and slow programs (Windows, Linux; Windows needs administrator)
```

`list` also shows who signed each program (on macOS only for Apple-issued certificates). Programs that only an administrator can read are shown as unknown. On Windows, run as administrator to turn off all-accounts items and tasks of other accounts. On Linux, your own systemd units and crontab lines can be turned off.

## Programs

```bash
x9c programs list
x9c programs remove "Some App"             # shows the plan and asks
x9c programs remove ID --leftover PATH     # also pick a leftover by hand
x9c programs leftovers                     # macOS: leftovers of deleted apps (only looks)
x9c programs leftovers --trash PATH
```

- `remove` shows the leftovers with the reasons and scores first and asks. Without `--leftover`, only sure ones (score 90 or more) are moved to the Trash.
- macOS moves the app to the Trash. Windows runs the program's own uninstaller. The registry is left to the uninstaller. A running program is not removed; close it first.
- Removing a browser lists its profile as a leftover. It is only removed if you give it with `--leftover`.
- On Windows as administrator, uninstallers of programs installed for one user are run only if signed by a publisher Windows trusts.

## Recovery archive

```bash
x9c config set archive true      # archive before cleaning
x9c clean --rule mac_user_logs --yes
x9c archive list
x9c archive files ID
x9c archive restore ID --path app/sub
x9c archive empty ID             # or: x9c archive empty --all
```

- `clean --archive` puts logs and developer-tool files in the archive first, then deletes them. If XEL9-Z is not installed, nothing is deleted. `--no-archive` deletes straight away. With neither, the setting `archive` decides.
- `archive restore` puts files back in their original place and leaves a file with the same name alone. `--path` restores only a file or folder. An archive past its days is emptied when you run a command.

## Memory, drives, updates

```bash
x9c memory                  # free memory, pressure, swap, biggest users
sudo x9c memory --free      # macOS: purge. Windows: trims your apps' working memory
x9c drive                   # list external drives
x9c drive eject ID          # or a place such as /Volumes/USB or E:\
x9c drive eject --all
x9c drive scan ID
x9c drive clean ID          # asks first; --yes in scripts; skips the Trash
x9c packages                # new versions found by winget, Homebrew, APT, DNF, Flatpak
x9c packages upgrade ID...  # or --all
```

- `memory` tells you when memory is plentiful and freeing is not needed. It only frees when you give `--free`.
- A drive that is in use is not ejected, and the program holding it is named. If any drive cannot be ejected, the exit code is 2.
- `drive clean` removes only `.DS_Store`, `Thumbs.db` and `._` files with no original. System folders, read-only drives and backup drives are left alone.
- `packages upgrade` only runs for IDs in the current list, one at a time. APT and DNF ask for administrator rights. Updates cannot be undone.

## Windows settings, Wi-Fi and registry

```bash
x9c privacy list
x9c privacy apply ID...      # turn off the ones you pick
x9c privacy restore ID...    # back to the old value
x9c services list
x9c services manual ID...    # needs administrator
x9c services restore ID...
x9c registry scan
x9c registry fix ID...
x9c registry fixed
x9c registry restore ID...
x9c wifi list
x9c wifi remove ID...        # password is removed too and cannot be restored
```

`privacy`, `services` and `registry` change only what you pick and save the earlier state so `restore` can bring it back. `services` and machine-wide `registry` entries need administrator rights. `wifi remove` asks in a terminal; in a script it needs `--yes`.

## Activity, diagnostics and settings

```bash
x9c history --last 20
x9c diag --out diag.txt
x9c config list
x9c config set check_updates true
x9c config set exclude +/Volumes/Data/Projects     # list settings: +value, -value, "" to clear
x9c config reset
```

`diag` prints your computer type, settings (folders and sites as counts only), the number of activity entries per kind and the end of the error log. Home paths and user names are hidden, and nothing is sent anywhere.

If the settings file is damaged, cleanup commands stop (`archive`, `history`, `autorun` and `config` still work). `x9c config reset` moves it aside and returns to defaults without deleting it.

### Settings keys

| Key | Value |
|---|---|
| `exclude` | Places and files that are never cleaned: `+path`, `-path`, `""` |
| `ignored` | Hidden from large, duplicate and empty-folder results: `+path`, `-path`, `""` |
| `threads` | `1`–`64` or `auto` (about the number of physical cores; 1 on a Windows hard disk) |
| `background` | `true`/`false`: lower priority |
| `check_updates` | `true`/`false` (default `false`) |
| `keep_sites` | Sites to stay signed in to (`+example.com`) |
| `language` | `ko`, `en` or `system` |
| `tray` | `true`/`false`: menu bar icon (desktop app) |
| `autostart` | `true`/`false`: start at sign-in (desktop app) |
| `admin_prompt` | `true`/`false` (default `true`): ask for administrator rights at startup on Windows |
| `disk_prompt` | `true`/`false` (default `true`): Full Disk Access guide on macOS |
| `remind_clean` | `true`/`false` (default `true`): reminder after a week without cleaning (desktop app) |
| `archive` | `true`/`false` (default `false`): recovery archive (XEL9-Z 0.6.0 or later) |
| `archive_days` | `1`, `7` or `30` (default `7`) |
| `archive_browser` | `true`/`false` (default `false`): also archive browser caches |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Wrong usage (for example an unknown rule) |
| 2 | Input/output error (things to clean were found but all failed, a drive could not be ejected) |
| 7 | Protected path |
| 9 | Cancelled (including saying no to the question) |
| 10 | Not supported yet (only rules that are not supported were picked) |
