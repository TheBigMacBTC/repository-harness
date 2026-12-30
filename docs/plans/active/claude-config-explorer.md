# Spec: Claude Config Explorer

Date: 2026-12-28

## Status

Active. The spec was approved on 2026-12-29. The [build plan](#build-plan) is ready
for review, and its first phase, a clickable demo, is waiting for the user's verdict.
The real widget is not started until the demo is approved.

## Summary

A standalone desktop widget that shows the real Claude files on whichever computer
it runs on: the global `~/.claude` folder and the `.claude/` folder of every
project. It has its own icon and its own window. It does not run inside Claude,
and it works when Claude is closed.

Each item has a plain-English explanation and a link to its official docs page. The
widget updates by itself, shows which file each setting comes from, flags anything
that differs from the docs, and lets you edit files safely.

One download page serves every computer, with a version for Mac, Windows and Linux.
Each computer finds and shows its own files with nothing to configure. Your files
are never uploaded.

## Objective

**User:** someone non-technical who uses Claude Code and Claude Desktop on several
computers and cannot currently see where their configuration lives or what it does.

**Problem:** `~/.claude` is a hidden folder. The live commands (`/context`,
`/memory`, `/status`, `/doctor`) show real state without explaining it. The
[directory explorer page](https://code.claude.com/docs/en/claude-directory)
explains every file but cannot see the computer.

| Request | What the widget must do |
| --- | --- |
| Standalone | Open from its own icon in its own window. Never need Claude to be open, installed or signed in. |
| Install on any computer | Install from one download page on every computer the user has. Nothing about any computer is built in. |
| a) One live place with docs attached | Show global and project files in one tree. Every item has an explanation and a docs link. |
| b) Live and auto-resolving | Find the real folders itself. New, changed and deleted files appear without a refresh. |
| c) This machine, not a diagram | Every path shown exists on disk, or is marked "not created yet". |
| d) Connected to the filesystem | Read and edit the real files. |
| f) Resolved settings with their source | Show each setting's final value, the file it came from, and any file it overrode. |
| g) List both folders and open any file | Browse global and project folders and open a file to read or edit it. |
| Flag differences from the docs | Show a flag with the reason, the docs link and the suggested fix. |

The request has no item e).

## Decided By The User

- It is a standalone widget, not a panel inside Claude or the Claude desktop app.
- It installs on any number of computers and is not tied to one.
- It is a small window that can be resized, kept on top of other windows, and opened
  from an icon in the menu bar (Mac) or system tray (Windows).
- Each computer shows its own files. Viewing one computer from another, or copying
  settings between computers, is not part of this version.
- The first version edits files but never deletes them.
- The code lives in a new private repository. Nothing becomes public without approval.
- Test versions are unsigned. Signing is decided before the first release.
- A demo of the interface comes first, and must be approved before the real build.

## Remaining Assumptions

The user has not commented on these. Correct any that are wrong.

1. It covers Claude Code files, plus the MCP settings file of the Claude desktop app
   if that app is installed. Skills, plugins and connectors that the desktop app
   syncs from the claude.ai account
   [do not come from `~/.claude`](https://code.claude.com/docs/en/desktop), so the
   widget says so instead of showing them as missing.
2. Claude Duet has no local configuration folder that the docs describe, so the
   widget does not cover it.
3. On Windows, a Linux environment (WSL) has its own separate `~/.claude`. The first
   version does not read it and says so when WSL is present.

## Build Decision

**Sources.** The Claude documentation decides what the widget shows: file locations,
meanings, precedence rules and flags. It does not cover how to build a standalone
app. `https://claude.com/docs/mcp` covers extending Claude from the inside. The app
itself is grounded in the documentation of the tools below.

**Decision:** a desktop app built with [Electron](https://www.electronjs.org/).

| Option | Verdict | Reason |
| --- | --- | --- |
| Electron app | **Chosen** | Runs on Mac, Windows and Linux, and carries its own display engine, so it looks and behaves the same on each. Supports a [tray icon](https://www.electronjs.org/docs/latest/tutorial/tray) and keep-on-top windows. |
| Tauri app | Not chosen | A much smaller download, but it [relies on each system's own web engine](https://v2.tauri.app/reference/webview-versions/), so it can behave differently from one computer to the next. |
| Web page in a browser | Rejected | A page must [ask the user to pick files and grant access](https://developer.chrome.com/docs/capabilities/web-apis/file-system-access). It cannot find the folders itself. |
| Panel inside the Claude desktop app | Rejected | Not standalone. |
| Claude artifact [installed as an app](https://claude.com/docs/cowork/changelog) | Rejected | It is created in and installed from Claude, so it is not standalone. |

**Costs of this choice**

- The download is large for a small tool, because it includes the display engine.
- Each operating system needs its own file. One identical file cannot run on Mac,
  Windows and Linux.

## Behavior

### The widget

- Opens in a compact window: a tree on one side and details on the other. In a narrow
  window, details replace the tree and a Back button returns to it.
- The top shows the computer's name, its operating system and the widget version, so
  the user always knows which computer they are editing.
- **Keep on top** is a switch. Linux systems that use Wayland
  [do not support it](https://www.electronjs.org/docs/latest/api/browser-window), so
  the switch is hidden there.
- Closing the window leaves the icon in the menu bar or tray. **Quit** closes it
  fully.
- **Start when I log in** is a switch, off at first.
- Follows the system's light or dark mode, and works with a keyboard and a screen
  reader.
- Every item has **Open docs** (opens the web browser) and **Show in folder** (opens
  Finder or File Explorer).

### Installing on any computer

1. Open the download page. It always offers the newest version.
2. Choose Mac, Windows or Linux.
3. Install it like any other app, and open it from its icon.

| Computer | File | Works on |
| --- | --- | --- |
| Mac | `.dmg` | Apple and Intel processors, [in one file](https://www.electron.build/docs/mac) |
| Windows | `.exe` installer | Intel/AMD and ARM processors, in one file |
| Linux | `.AppImage` | Intel/AMD, with ARM as a separate file |

- **Nothing built in:** no username, path, project name or computer name is in the
  code or the download.
- **A computer with little or nothing set up still works.** A missing `~/.claude` or
  command line shows as "not created yet" or "not installed", not as an error.
- **Preferences and backups stay on the computer they belong to.**
- **Updating:** a **Check for updates** button opens the download page. The widget
  does not contact the internet by itself.

### Security warnings when installing

Mac and Windows distrust downloaded apps that are not signed by a registered
developer.

| System | Without signing |
| --- | --- |
| Mac | The user must go to **Privacy & Security** and choose [**Open Anyway**](https://support.apple.com/en-us/102445). |
| Windows | [SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) can warn, and [Smart App Control](https://learn.microsoft.com/en-us/windows/apps/develop/smart-app-control/overview), where it is on, blocks unknown unsigned apps. |

Test versions are unsigned. Whether the finished version is signed is the
[open question](#open-question).

### The folder tree

The tree mirrors the disk. It is the main view, and its layout follows the
[docs explorer](https://code.claude.com/docs/en/claude-directory).

- Every item appears once, inside its real parent folder, at its real depth, under its
  real name. The widget never regroups, renames or flattens files.
- **Global** starts at the home folder. It holds `.claude/` with everything inside it,
  and `.claude.json` beside it.
- **Projects** lists each project folder. Each holds its own `.claude/`, and beside it
  the project's other Claude files, such as `CLAUDE.md` and `.mcp.json`. Other project
  files are not shown.
- Conversations and memory appear where they are stored, in
  `~/.claude/projects/<project>/`. The project's page links to them.
- Folders open and close at every level, with **Expand all** and **Collapse all**.
- Only what exists is shown. **Show not created yet** adds the documented files and
  folders that are missing, in gray.
- The plain-English name and explanation appear beside the tree when an item is
  selected. They never replace the real name.
- Search keeps the parent folders of every match visible.

### Finding the folders

- **Global folder:** use the `configDirectory` value from
  [`claude auth status`](https://code.claude.com/docs/en/cli-reference) when the
  command line is installed, then `CLAUDE_CONFIG_DIR`, then the default (`~/.claude`,
  or `%USERPROFILE%\.claude` on Windows). Show which one was used. Read only that
  field from the output.
- **Related files outside it:** `~/.claude.json`, the
  [managed settings](https://code.claude.com/docs/en/managed-settings) folder, and
  `claude_desktop_config.json`.
- **Projects:** combine the project paths in `~/.claude.json`, the working folders
  reported by `claude agents --json`, and any folders the user adds with **Add
  project**. No single source is complete.
- **Session folders:** names under `~/.claude/projects/` are
  [converted paths](https://code.claude.com/docs/en/sessions#where-transcripts-are-stored)
  and cannot be reversed reliably. Match them against known projects. List the rest
  as "Unmatched sessions" and never guess a path.
- **Worktrees:** list each project's `.claude/worktrees/`.

### Staying current

The operating system tells the widget when a watched file or folder changes. A full
recheck of open folders also runs when the window is opened or brought to the front,
in case a notice was missed.

### Explaining each item

- The widget ships a catalog that maps each path pattern to a plain-English
  description, its scope, when it loads, and its docs link.
- The catalog comes from the
  [`.claude` directory reference](https://code.claude.com/docs/en/claude-directory).
  It records the date it was checked.
- A real file that is not in the catalog is still shown, marked "Not described in the
  docs". It is never hidden.

### Showing what is in effect

Three separate labels, because they mean different things:

| Label | Meaning | Source |
| --- | --- | --- |
| On disk | The file exists. | Filesystem |
| In effect | This value wins once all settings files are combined. | Calculated from the [precedence rules](https://code.claude.com/docs/en/settings#settings-precedence) |
| Confirmed loaded | A Claude Code session reported loading this file. | Optional [`InstructionsLoaded`](https://code.claude.com/docs/en/hooks#instructionsloaded) hook |

- Settings order, highest first: managed, command line, project local, shared
  project, user. Command-line values belong to one session and cannot be seen from
  files, so the view says they are not included.
- Lists
  [merge across files](https://code.claude.com/docs/en/settings#lists-merge-instead-of-overriding).
  `fallbackModel`, `modelPicker`, `availableModels` and `modelSettings` follow their
  own documented rules.
- "Confirmed loaded" covers `CLAUDE.md`, rules and `AGENTS.md` only. It is off until
  the user turns it on, because it adds one entry to global settings. For everything
  else, the widget names the command to run, such as `/context` or `/status`. The
  docs reviewed describe no machine-readable version of those two commands.

### Flagging differences from the docs

First set of checks, from the documented
[common causes](https://code.claude.com/docs/en/debug-your-config#check-common-causes):

| Flag | Docs say |
| --- | --- |
| A settings file is not valid JSON | Must parse; `claude doctor` reports it |
| `permissions`, `hooks` or `env` in `~/.claude.json` | Belong in `~/.claude/settings.json` |
| `mcpServers` in a `settings.json` | Belongs in `.mcp.json` or user-scope MCP settings |
| `.mcp.json` inside `.claude/`, or using a `servers` key | Belongs at the project root under `mcpServers` |
| A skill saved as `skills/name.md` | Must be `skills/name/SKILL.md` |
| A hook `matcher` that is a list | Must be a single string |
| The same setting in several files | Higher scope wins; show both |
| Legacy folders `todos/`, `statsig/`, `logs/` | No longer written |

Each flag shows the file, the reason, the docs link and the suggested fix. The widget
never fixes anything on its own.

### Editing safely

1. The user edits a file and selects **Review change**.
2. The widget shows before and after, the file's full path, who it affects, and any
   JSON error. Invalid JSON cannot be saved.
3. The user selects **Save**. The widget checks that the file has not changed since it
   was opened.
4. It keeps a backup, writes the file, and offers **Undo**.

An editable file that does not exist yet can be created through the same steps.

| Files | Access |
| --- | --- |
| `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, settings files, rules, skills, commands, agents, output styles, workflows, keybindings, themes, memory, `.mcp.json`, `.worktreeinclude` | View and edit |
| `~/.claude.json`, `claude_desktop_config.json`, managed settings, plugins, hook scripts | View only, secrets hidden |
| Session transcripts, history, caches, backups | Name, size and date only |
| `.credentials.json` | Shown as present; contents never read |

Values that look like secrets (tokens, keys, `env` values, MCP headers) are hidden
until the user selects **Reveal** for that one value. A file with hidden values can be
edited without revealing or changing them. Revealed values are hidden again when the
user leaves the file.

## Differences Found So Far

None of the user's computers have been checked. This session had no access to them.
Once installed, the widget runs these checks on each computer itself.

### The supplied docs configuration

| Item | Difference | Effect |
| --- | --- | --- |
| JSON from `https://claude.com/docs/mcp` | It describes a documentation search service. It is not a Claude configuration file. | Do not paste it into `.mcp.json` or settings. |
| Coverage of that service | It covers extending Claude. It has neither the `.claude` file reference nor guidance for standalone apps. | File facts come from `https://code.claude.com/docs`. |
| Server name `claude-docs` | Claude Code 2.1.358 rejects it as reserved. | Use another name, such as `claude-ai-docs`, to connect the service to Claude Code. |

### Paths in the request

| Request | Docs |
| --- | --- |
| `%USERPROFILE%.claude` | `%USERPROFILE%\.claude` |
| `/sessions` holds sessions | Conversations are in `~/.claude/projects/<project>/`. `~/.claude/sessions/` only holds small files for sessions that are running. |
| `/worktrees` in the home folder | Worktrees are in `<project>/.claude/worktrees/` |
| `/config` as a path | It is a command. It changes values stored in settings files and `~/.claude.json`. |

### The cloud test machine

Checked as sample data only. It is not one of the user's computers.

- 9 of 19 items in its `~/.claude` are not named in the directory reference. This is
  why unknown files must be shown.
- `~/.claude.json` listed no projects while a project session was running. This is why
  project discovery needs several sources.

## Tech Stack

| Part | Choice |
| --- | --- |
| Language | TypeScript, strict mode |
| App | Electron 45.x |
| Interface | Plain HTML and CSS, no UI framework |
| File watching | `chokidar` 6.x |
| Checking data from files | `zod` 4.x |
| Build | `esbuild` |
| Installers | `electron-builder` 26.x |
| Tests | Node's built-in test runner; [Playwright](https://playwright.dev/docs/api/class-electron) to operate the real app |

## Commands

These become real when the project is created.

```bash
npm ci                     # install exact dependencies
npm run dev                # open the widget from source
npm run build              # bundle the app into dist/
npm run typecheck          # tsc --noEmit
npm test                   # unit and file tests
npm run test:app           # Playwright tests of the running app
npx electron-builder --mac dmg --universal
npx electron-builder --win nsis --x64 --arm64
npx electron-builder --linux AppImage --x64 --arm64
```

## Project Structure

```text
src/main/         App start, window, tray, file access, watching, save and undo
src/preload/      The short list of actions the window may request
src/core/         Pure logic: discovery, settings resolution, flags, secret hiding
src/window/       What the user sees: tree, details, settings view, editor
src/catalog/      Path descriptions and docs links
tests/unit/       Tests for src/core
tests/files/      File access tests on temporary folders
tests/app/        Playwright tests
tests/fixtures/   Sample home and project folders with no real data
```

## Code Style

Small pure functions, named exports, no abbreviations, and a docs link beside any rule
that comes from the docs.

```ts
export type Scope = "managed" | "local" | "project" | "user";

/** Highest first. https://code.claude.com/docs/en/settings#settings-precedence */
const HIGHEST_FIRST: readonly Scope[] = ["managed", "local", "project", "user"];

export interface SettingsFile { scope: Scope; path: string; values: Record<string, unknown> }
export interface Resolved { value: unknown; from: string[]; overridden: string[] }

export function resolveKey(key: string, files: readonly SettingsFile[]): Resolved | undefined {
  const found = HIGHEST_FIRST.flatMap((scope) =>
    files.filter((file) => file.scope === scope && key in file.values));
  const [winner, ...rest] = found;
  if (!winner) return undefined;

  if (found.every((file) => Array.isArray(file.values[key]))) {
    const merged = found.flatMap((file) => file.values[key] as unknown[]);
    return { value: [...new Set(merged)], from: found.map((file) => file.path), overridden: [] };
  }
  return { value: winner.values[key], from: [winner.path], overridden: rest.map((file) => file.path) };
}
```

This shows the style. Nested keys and the four special list keys need their own
handling.

## Testing Strategy

| Level | Covers |
| --- | --- |
| Unit | Settings resolution, path matching, every flag, secret hiding. Each documented rule has a passing and a failing case. |
| Files | Discovery, live changes, save, conflict, undo and refused saves, on temporary folders. |
| App | Open, browse, edit, review, save, undo, tray and keep-on-top in the real app. |
| Portability | All of the above run on Mac, Windows and Linux for every change. A scan fails the build if a download contains a personal path. |
| Manual | Before each release, install from the download page on a Mac and a Windows computer that have never had the source code. |

- Tests never touch the real `~/.claude`.
- Sample folders cover spaces and accents in names, Mac and Windows paths, a moved
  global folder, and a computer with no Claude files.
- Every row in the access table has a test, including one that proves
  `.credentials.json` is never opened.
- A link check confirms every docs link in the catalog still works.

## Boundaries

**Always**

- Work with Claude closed, signed out or not installed.
- Find every location when the widget runs.
- Show the full real path before any edit. Review, back up, then save.
- Limit access to the global folder, known projects and the named related files.
  Resolve links first so a shortcut cannot lead outside them.
- Follow [Electron's security checklist](https://www.electronjs.org/docs/latest/tutorial/security).
  The window cannot reach files directly; it can only request a short list of actions.
- Show file contents as text and never run them.
- State in the app and on the download page that it is not made by Anthropic.

**Ask first**

- Publishing the download page or any release.
- Paying for signing.
- Adding the "Confirmed loaded" hook to global settings.
- Adding dependencies.
- Making more files editable.

**Never**

- Require Claude, or run inside it.
- Put anything specific to one computer or person in the code or the download.
- Send file contents, paths or usage data over the network.
- Read `.credentials.json` or show transcript contents.
- Delete files, or change a file without a reviewed save.

## Success Criteria

1. On a Mac and on a Windows computer that have never had the source code, the user
   installs from the download page and opens the widget from its icon, with no
   terminal use and no settings to fill in.
2. The widget opens and works fully with Claude Desktop closed, and on a computer where
   Claude Desktop is not installed.
3. Two computers with different usernames, folder locations and projects each show only
   their own files. Installing on a third needs no change to the code.
4. On a computer with no `~/.claude` folder or no Claude Code command line, the widget
   opens and explains what is missing.
5. The tree shows the real global folder and every known project. An automatic check
   confirms that the folders above each item match its path on disk, with nothing
   missing, repeated or moved. Created, changed and deleted files are reflected within
   2 seconds.
6. Every item shows an explanation and a working docs link, or "Not described in the
   docs".
7. For a setting present in three files, the widget shows the winning value, its file,
   and the two files it overrode. Merged lists name every contributing file.
8. Each flag in the table appears for a sample file with that problem and does not
   appear for a correct one.
9. A valid edit is saved and can be undone to the exact original. An unreviewed save,
   invalid JSON, or a file changed elsewhere is refused with a clear reason.
10. Secrets in the sample files stay hidden until revealed one at a time.
11. The widget makes no network requests of its own.
12. Installing a newer version keeps added projects, preferences and backups.
13. The user can find their global folder, name where a setting comes from, and edit
    one file without help.

## Risks And Recovery

| Risk | Response |
| --- | --- |
| Mac or Windows blocks the unsigned app | Show the exact steps on the download page. Sign the release if approved. |
| A bad edit breaks Claude Code | JSON check, backup and Undo. Backups are ordinary files that can be restored by hand. |
| The docs or file layout change | Unknown files still appear, the catalog shows its checked date, and the link check fails visibly. |
| Many projects or sessions slow it down | Watch only open folders and settings locations. Never read transcript contents. |
| A security fix is needed in Electron | Update Electron and release a new version. The widget loads no web pages, which limits exposure. |

## Build Plan

Each phase ends with something the user can see or try. The next phase starts only
after the user says yes.

| Phase | What the user gets | Done when |
| --- | --- | --- |
| 1. Interface demo | A clickable demo with sample files, on a page that opens in any browser. | The user confirms they like it and it has what they need. |
| 2. Installable shell | The real widget, installed on the user's computers. It finds and lists the real global folder. It cannot change anything. | It installs and opens on a Mac and a Windows computer, with Claude closed. |
| 3. Live explorer | Every project, explanations, docs links, search, and automatic updates. Still cannot change anything. | Success criteria 3 to 6 and 11 pass on real files. |
| 4. Settings and flags | Which file each setting comes from, and what does not match the docs. | Success criteria 7, 8 and 10 pass. |
| 5. Safe editing | Edit, create, review, save, backup and undo. | Success criterion 9 passes, including refused saves. |
| 6. Finishing | Confirmed loaded, start at login, accessibility, and moving to a newer version. | Criteria 2, 4 and 12 pass, and the user completes criterion 13. |
| 7. Release | The download page. | The user decides on signing and on making the page public. Criterion 1 passes from that page. |

**Why this order**

- The demo is first because changing a picture is quick and changing a finished app is
  not.
- Installing is second because it is the largest technical risk. If a computer refuses
  the app, that is known before the main work starts.
- Editing comes after viewing is trusted, because it is the only part that can cause
  harm.

**What can run side by side:** in phases 3 and 4, the descriptions and docs links, the
settings rules, and the flags do not depend on each other.

### Phase 1: Interface demo

The demo shows every screen with invented files. It cannot see the user's computer.
Its layout and wording become the starting point for the real window.

It lets the user:

- [x] browse `~/.claude` and each project's `.claude/` as real nested folders
- [x] read what a file does and open its docs page
- [x] see conversations and worktrees
- [x] see which file each setting comes from
- [x] see what does not match the docs
- [x] edit a file, review the change, save it and undo it
- [x] watch a new project appear by itself
- [x] switch between a Mac, a Windows computer and a new computer with nothing set up
- [x] mark each item Good or Change and copy the feedback
- [ ] **User's verdict:** approved, or a list of changes

| Version | Result |
| --- | --- |
| Demo 1 | Rejected. It grouped files under invented headings instead of showing the real nested folders. |
| Demo 2 | Tree rebuilt from real paths. Waiting for the user. |

If changes are needed, the demo is revised and shown again before phase 2.

### Phase 2: Installable shell

- [ ] Create the private repository and its automatic checks on Mac, Windows and Linux.
  - Acceptance: all three run the tests on every change.
- [ ] Build the window, menu bar or tray icon, keep on top, and light and dark modes.
  - Acceptance: matches the approved demo.
- [ ] Find the global folder and list its real contents, view only.
  - Acceptance: correct on Mac, Windows, a moved folder, and a computer with none.
- [ ] Produce unsigned test installers.
  - Acceptance: the user installs one on a Mac and one on a Windows computer.

Tasks for phases 3 to 7 are written when the phase before them is approved, so that
they reflect what was learned.

## Defaults Chosen

This applies unless the user says otherwise.

- "Confirmed loaded" is included and switched off.

## Open Question

**Should the finished version be signed?** This is decided in phase 7. Signing removes the Mac block and helps on
Windows. It needs a paid
[Apple Developer membership](https://developer.apple.com/programs/) for Mac and a
separate paid certificate for Windows. Without it, each installation needs the extra
steps above, and Windows computers with Smart App Control on may refuse it. This does
not block building or testing.

## Progress

- [x] Specify: draft written
- [x] Specify: revised for any number of computers
- [x] Specify: redesigned as a standalone widget, replacing a panel inside Claude that
      the user had not asked for
- [x] Specify: approved on 2026-12-29
- [x] Plan: phased plan written, with the interface demo first
- [x] Phase 1: demo 1 built, and rejected for not showing the real folder nesting
- [x] Phase 1: demo 2 built and checked in a browser
- [ ] Phase 1: demo approved by the user
- [ ] Phases 2 to 7
