# Spec: Claude Config Explorer

Date: 2026-12-28

## Status

Draft, waiting for review. This is the Specify phase only. No code is written
until the spec is approved and the [open questions](#open-questions) are
answered.

## Summary

A panel inside the Claude desktop app that shows the real Claude files on
whichever computer you open it on: the global `~/.claude` folder and the `.claude/` folder of every
project. Each item has a plain-English explanation and a link to its official
docs page. The panel updates by itself, shows which file each setting comes
from, flags anything that differs from the docs, and lets you edit files safely.

One download works on every computer. Install the same file on as many computers
as you like, and each one finds and shows its own files with nothing to
configure. Your files are never uploaded.

## Objective

**User:** someone non-technical who uses Claude Code and Claude Desktop and
cannot currently see where their configuration lives or what it does.

**Problem:** `~/.claude` is a hidden folder. The live commands (`/context`,
`/memory`, `/status`, `/doctor`) show real state without explaining it. The
[directory explorer page](https://code.claude.com/docs/en/claude-directory)
explains every file but cannot see the computer.

| Request | What the explorer must do |
| --- | --- |
| a) One live place with docs attached | Show global and project files in one tree. Every item has an explanation and a docs link. |
| b) Live and auto-resolving | Find the real folders itself. New, changed and deleted files appear without a refresh. |
| c) This machine, not a diagram | Every path shown exists on disk, or is marked "not created yet". |
| d) Connected to the filesystem | Read and edit the real files. |
| f) Resolved settings with their source | Show each setting's final value, the file it came from, and any file it overrode. |
| g) List both folders and open any file | Browse global and project folders and open a file to read or edit it. |
| Install on any computer | One file, from one download link, installs on every computer the user has. Nothing about any computer is built into it. |
| Flag differences from the docs | Show a flag with the reason, the docs link and the suggested fix. |

The request has no item e).

## Assumptions

1. Each computer has Claude Desktop installed and signed in. The Claude Code
   command line is optional.
2. The user has several computers and may add or replace them at any time. Mac and
   Windows are both required. Linux is a target, subject to the
   [install test](#installing-on-any-computer).
3. It covers Claude Code files plus Claude Desktop's own MCP settings file.
   Skills, plugins and connectors that Desktop syncs from the claude.ai account
   [do not come from `~/.claude`](https://code.claude.com/docs/en/desktop), so
   the explorer says so instead of showing them as missing.
4. Claude Duet has no local configuration folder that the docs describe. The
   explorer does not cover it.
5. The first version never deletes files.
6. Each installation shows the computer it runs on. Viewing one computer from
   another, or copying settings between computers, is not part of this version.
7. On Windows, a Linux environment (WSL) has its own separate `~/.claude`. The
   first version does not read it and says so when WSL is present.

## Build Decision

Source: the documentation server at `https://claude.com/docs/mcp`.

**Decision:** a local MCP server with an MCP App (interactive panel), packaged as
a desktop extension (`.mcpb` file).

| Option | Verdict | Reason from the docs |
| --- | --- | --- |
| Local server + MCP App in a `.mcpb` | **Chosen** | Runs on the user's machine and [can reach local files](https://claude.com/docs/connectors/building/mcpb), works offline, installs with one click, and Node.js is included with Claude Desktop. |
| Remote server + MCP App | Rejected | Claude connects from Anthropic's infrastructure, so it [cannot reach the computer](https://claude.com/docs/connectors/building/testing#test-a-local-server) without a public tunnel to private files. |
| Plugin with a local server | Not chosen | It would follow the claude.ai account to each computer, but [chat ignores a plugin's local server](https://claude.com/docs/plugins/build#check-what-each-app-loads), and Claude Code [does not render the panel](https://claude.com/docs/connectors/building/mcp-apps/quickstart#see-the-ui-render-in-claude). |
| Claude Code mod (pane) | Not chosen | [Mods](https://code.claude.com/docs/en/plugins/mods/overview) can draw panes, but only inside a Claude Code session and with unrestricted access to the machine. |

### Limits that shape the design

| Documented limit | Design response |
| --- | --- |
| [Resource subscriptions are not supported](https://claude.com/docs/connectors/building/index#decide-what-the-server-exposes), so the server cannot push updates. | The panel asks the server for changes every 2 seconds while visible. |
| A panel's own tool calls [do not show an approval prompt](https://claude.com/docs/connectors/building/mcp-apps/app-tools#approval-before-an-app-tool-runs). | Claude will not ask before a save. The explorer must show its own before/after screen, and the server must refuse any save that skipped it. |
| [Entry points and app tools need a remote server](https://claude.com/docs/connectors/building/mcp-apps/getting-started#check-what-a-capability-requires). | It cannot be pinned to the sidebar, and Claude cannot operate it. The user opens it by asking Claude to "open my Claude config explorer". |
| The [side panel is not available in every organization](https://claude.com/docs/connectors/building/mcp-apps/display-modes#check-whether-your-organization-has-the-side-panel). | Support inline and full screen. Provide an Expand button. |
| Results over about [150,000 characters](https://claude.com/docs/connectors/building/index#design-within-the-size-and-timeout-limits) do not reach the panel. | Load folders one at a time and large files in parts. |
| Claude can [unload and restart a panel](https://claude.com/docs/connectors/building/mcp-apps/app-tools#views-that-claude-can-reach). | Keep unsaved drafts and backups on the server side. |
| [Each user installs separately on their own system](https://claude.com/docs/connectors/building/mcpb#understand-how-users-install-your-mcpb). | One portable file and one download link. Installing on another computer repeats the same steps. |
| The docs describe automatic updates only for extensions installed from the directory, not for a file installed by hand. | Show the installed version in the panel. Updating means downloading and installing the newer file. |
| Desktop [can run several copies of a server](https://code.claude.com/docs/en/desktop#shared-configuration). | Check the file is unchanged immediately before every save. No fixed port or lock file. |

## Behavior

### Installing on any computer

1. Open the download page and get `claude-config-explorer.mcpb`. The link always
   points to the newest version.
2. Double-click the file, or drag it onto the
   [Extensions page](https://claude.com/docs/connectors/custom/add-unlisted#install-a-local-connector-in-the-desktop-app)
   in Claude Desktop, and select **Install**.
3. Ask Claude to "open my Claude config explorer".

- **Same file everywhere:** one file covers every supported system and processor
  type. It contains no compiled, system-specific parts.
- **Nothing built in:** no username, path, project name or computer name is in the
  code or the file. Everything is found when the explorer opens.
- **Adding project folders is optional.** The user can pick extra folders during
  installation and change them later in the extension's settings.
- **Which computer is this:** the panel shows the computer's name, its operating
  system and the explorer version at the top.
- **A computer with little or nothing set up still works.** A missing `~/.claude`
  or command line shows as "not created yet" or "not installed", not as an error.
- **Preferences and backups stay on the computer they belong to.**
- **Linux:** Claude Desktop for
  [Ubuntu and Debian](https://code.claude.com/docs/en/desktop-linux) is in beta,
  and its page does not mention extensions. Linux is listed as supported only
  after the same file passes a real install there.

### Finding the folders

- **Global folder:** use the `configDirectory` value from
  [`claude auth status`](https://code.claude.com/docs/en/cli-reference), then
  `CLAUDE_CONFIG_DIR`, then the default (`~/.claude`, or `%USERPROFILE%\.claude`
  on Windows). Show which one was used. Read only that field from the output.
- **Related files outside it:** `~/.claude.json`, the
  [managed settings](https://code.claude.com/docs/en/managed-settings) folder,
  and `claude_desktop_config.json`.
- **Projects:** combine the project paths in `~/.claude.json`, any folders the
  user added, and the working folders reported by
  `claude agents --json`. No single source is complete.
- **Session folders:** names under `~/.claude/projects/` are
  [converted paths](https://code.claude.com/docs/en/sessions#where-transcripts-are-stored)
  and cannot be reversed reliably. Match them against known projects. List the
  rest as "Unmatched sessions" and never guess a path.
- **Worktrees:** list each project's `.claude/worktrees/`.

### Explaining each item

- The explorer ships a catalog that maps each path pattern to a plain-English
  description, its scope, when it loads, and its docs link.
- The catalog comes from the
  [`.claude` directory reference](https://code.claude.com/docs/en/claude-directory).
  It records the date it was checked.
- A real file that is not in the catalog is still shown, marked "Not described in
  the docs". It is never hidden.

### Showing what is in effect

Three separate labels, because they mean different things:

| Label | Meaning | Source |
| --- | --- | --- |
| On disk | The file exists. | Filesystem |
| In effect | This value wins once all settings files are combined. | Calculated from the [precedence rules](https://code.claude.com/docs/en/settings#settings-precedence) |
| Confirmed loaded | A Claude Code session reported loading this file. | Optional [`InstructionsLoaded`](https://code.claude.com/docs/en/hooks#instructionsloaded) hook |

- Settings order, highest first: managed, command line, project local, shared
  project, user. Command-line values belong to one session and cannot be seen
  from files, so the view says they are not included.
- Lists [merge across files](https://code.claude.com/docs/en/settings#lists-merge-instead-of-overriding).
  `fallbackModel`, `modelPicker`, `availableModels` and `modelSettings` follow
  their own documented rules.
- "Confirmed loaded" covers `CLAUDE.md`, rules and `AGENTS.md` only, and stays off
  until the user turns it on. For everything else, the explorer names the command
  to run, such as `/context` or `/status`. The docs reviewed describe no
  machine-readable version of those two commands.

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

Each flag shows the file, the reason, the docs link and the suggested fix. The
explorer never fixes anything on its own.

### Editing safely

1. The user edits a file and selects **Review change**.
2. The explorer shows before and after, the file's full path, who it affects, and
   any JSON error. Invalid JSON cannot be saved.
3. The user selects **Save**. The server checks that this exact change was
   reviewed and that the file has not changed since.
4. The server keeps a backup, writes the file, and offers **Undo**.

| Files | Access |
| --- | --- |
| `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, settings files, rules, skills, commands, agents, output styles, workflows, keybindings, themes, memory, `.mcp.json`, `.worktreeinclude` | View and edit |
| `~/.claude.json`, `claude_desktop_config.json`, managed settings, plugins, hook scripts | View only, secrets hidden |
| Session transcripts, history, caches, backups | Name, size and date only |
| `.credentials.json` | Shown as present; contents never read |

Values that look like secrets (tokens, keys, `env` values, MCP headers) are hidden
by the server before they reach the panel. Files with hidden values are edited
without revealing or changing those values.

The tool that opens the panel returns only counts, because its result becomes part
of the conversation. The panel loads the details itself.

## Differences Found So Far

None of the user's own computers have been checked. This session had no access to
them. Once installed, the explorer runs these checks on each computer itself.

### The supplied docs configuration

| Item | Supplied | Docs or live server | Effect |
| --- | --- | --- | --- |
| JSON from `https://claude.com/docs/mcp` | A description of the server | Not a Claude configuration file | Do not paste it into `.mcp.json` or settings. Add the server by URL instead. |
| `resources.listChanged` | `false` | `true` when connected | None for this build |
| Tool safety labels | Missing | Present when connected | Rely on the connected server |
| Coverage | Used as the only source | Covers connectors, MCP Apps and extensions, not the reference for `.claude` files | Also use `https://code.claude.com/docs/mcp` |
| Server name `claude-docs` | — | Claude Code 2.1.358 rejects it as reserved | Use `claude-ai-docs` |

Working commands to connect both documentation servers to Claude Code:

```bash
claude mcp add --transport http --scope user claude-ai-docs https://claude.com/docs/mcp
claude mcp add --transport http --scope user claude-code-docs https://code.claude.com/docs/mcp
```

### Paths in the request

| Request | Docs |
| --- | --- |
| `%USERPROFILE%.claude` | `%USERPROFILE%\.claude` |
| `/sessions` holds sessions | Conversations are in `~/.claude/projects/<project>/`. `~/.claude/sessions/` only holds small files for sessions that are running. |
| `/worktrees` in the home folder | Worktrees are in `<project>/.claude/worktrees/` |
| `/config` as a path | It is a command. It changes values stored in settings files and `~/.claude.json`. |

### The docs themselves

| Item | Difference | Response |
| --- | --- | --- |
| Local servers in chat | [One page](https://claude.com/docs/connectors/building/what-to-build) says a plugin's local server does not run in chat. [Another](https://claude.com/docs/connectors/building/mcp-apps/getting-started#try-an-example-mcp-app-in-claude-desktop) shows a local server rendering a panel in a Desktop conversation. | Ship a `.mcpb`, not a plugin. Prove it renders before building features. |
| Linux | [Extension docs](https://claude.com/docs/connectors/building/mcpb#platform-support) list macOS and Windows only. Claude Desktop also has a [Linux beta](https://code.claude.com/docs/en/desktop-linux). | Test the same file on Linux before claiming support. |
| MCP Apps SDK | Docs were verified with 1.7.5. The newest release is 2.2.0 and needs different packages. | Use the documented 1.x line. |

### The cloud test machine

Checked as sample data only. It is not one of the user's computers.

- 9 of 19 items in its `~/.claude` are not named in the directory reference. This
  is why unknown files must be shown.
- `~/.claude.json` listed no projects while a project session was running. This is
  why project discovery needs several sources.

## Tech Stack

| Part | Choice |
| --- | --- |
| Language | TypeScript, strict mode |
| Runtime | Node.js 20 or later, supplied by Claude Desktop |
| Server | `@modelcontextprotocol/sdk` 1.x over stdio |
| Panel | `@modelcontextprotocol/ext-apps` 1.7.x, plain HTML and CSS, no UI framework |
| Validation | `zod` 4.x |
| Build | `esbuild`, with all code bundled so the panel works offline |
| Package | `@anthropic-ai/mcpb` 2.x, manifest version 0.3 |
| Tests | Node's built-in test runner; Playwright for the panel |

## Commands

These become real when the project is created.

```bash
npm ci                     # install exact dependencies
npm run build              # bundle the server and panel into dist/
npm run typecheck          # tsc --noEmit
npm test                   # unit and integration tests
npm run test:panel         # Playwright tests of the panel
npx mcpb validate dist     # check the extension manifest
npx mcpb pack dist claude-config-explorer.mcpb
```

## Project Structure

```text
src/server/       MCP server: tools, file access, save and undo
src/core/         Pure logic: discovery, settings resolution, flags, secret hiding
src/panel/        The panel: tree, details, settings view, editor
src/catalog/      Path descriptions and docs links
manifest.json     Desktop extension manifest
tests/unit/       Tests for src/core
tests/server/     Tests that call the real server on temporary folders
tests/panel/      Playwright tests
tests/fixtures/   Sample home and project folders with no real data
```

## Code Style

Small pure functions, named exports, no abbreviations, and a docs link beside any
rule that comes from the docs.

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
| Server | Discovery, live changes, save, conflict, undo and refused saves, on temporary folders. |
| Panel | Browse, open, edit, review, save and undo with a simulated Claude host. |
| Portability | The unit, server and panel tests run on macOS, Windows and Linux for every change. A scan fails the build if the package contains a personal path or a system-specific binary. |
| Manual | Before each release, install the downloaded file in the real Claude Desktop app on a Mac and a Windows computer that have never had the source code. Automated tests cannot prove this step. |

- Tests never touch the real `~/.claude`.
- Sample folders cover spaces and accents in names, Windows and Mac style paths, a
  moved global folder, and a computer with no Claude files.
- Every row in the access table has a test, including one that proves
  `.credentials.json` is never opened.
- A link check confirms every docs link in the catalog still works.

## Boundaries

**Always**

- Find every location when the explorer runs. Build paths with the system's own
  rules.
- Release one file for all computers.
- Show the full real path before any edit.
- Review, back up, then save.
- Hide secrets on the server.
- Limit access to the global folder, known projects and the named related files.
  Resolve links first so a shortcut cannot lead outside them.
- Mark tools that change files as `destructiveHint` and the others as
  `readOnlyHint`.

**Ask first**

- Adding the "Confirmed loaded" hook to global settings.
- Adding dependencies.
- Making more files editable.
- Switching to a page in the web browser if the panel cannot render.

**Never**

- Put anything specific to one computer or person in the code or the package.
- Send file contents, paths or usage data over the network.
- Read `.credentials.json` or show transcript contents.
- Delete files, or change a file without a reviewed save.
- Expose the server through a public tunnel.

## Success Criteria

1. The same downloaded file, confirmed by checksum, installs on a Mac and on a
   Windows computer that have never had the source code. On each, asking Claude to
   open the explorer shows the panel, with no terminal use and no settings to fill
   in.
2. The tree shows the real global folder and every known project. A file created
   in either appears within 5 seconds. A deleted file disappears within 5 seconds.
3. Every item shows an explanation and a working docs link, or "Not described in
   the docs".
4. For a setting present in three files, the panel shows the winning value, its
   file, and the two files it overrode. Merged lists name every contributing file.
5. Each flag in the table appears for a sample file with that problem and does not
   appear for a correct one.
6. A valid edit is saved and can be undone to the exact original. An unreviewed
   save, invalid JSON, or a file changed elsewhere is refused with a clear reason.
7. No secret from the sample files appears in any tool result.
8. The explorer itself makes no network requests.
9. Two computers with different usernames, folder locations and projects each show
   only their own files. Installing on a third needs no change to the code.
10. On a computer with no `~/.claude` folder or no Claude Code command line, the
    panel opens and explains what is missing.
11. Installing a newer version over an older one keeps the added project folders
    and backups on that computer.
12. The user can find their global folder, name where a setting comes from, and
    edit one file without help.

## Risks And Recovery

| Risk | Response |
| --- | --- |
| The panel does not render from a local extension in the user's Claude Desktop | Build a minimal panel first and test the same file on a real Mac and a real Windows computer. If it fails, stop and ask before using the web browser fallback. |
| Computers run different Claude Desktop versions | State the oldest version tested in the manifest, so an older app says it needs an update instead of failing silently. |
| A bad edit breaks Claude Code | JSON check, backup and Undo. Backups are ordinary files that can be restored by hand. |
| The docs or file layout change | Unknown files still appear, the catalog shows its checked date, and the link check fails visibly. |
| Many projects or sessions slow it down | Load only open folders. Never scan transcript contents. |

## Open Questions

1. **Should the download page be public or private?** Either way, the code moves to
   its own new repository, because this one holds an unrelated tool. Public: one
   link works on any computer without signing in. Private: each computer must sign
   in to GitHub to download. Recommended: public, because the file contains nothing
   personal and the goal is to install it anywhere.
2. **Include "Confirmed loaded"?** Recommended: yes, switched off until the user
   turns it on, because it adds one entry to global settings.

## Progress

- [x] Specify: draft written
- [x] Specify: revised on 2026-12-28 to work on any number of computers, after the
      first draft wrongly assumed one
- [ ] Specify: reviewed and approved
- [ ] Plan
- [ ] Tasks
- [ ] Implement
