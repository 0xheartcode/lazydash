# lazydash

![CI](https://github.com/0xheartcode/lazydash/actions/workflows/ci.yml/badge.svg)

Humble keyboard-driven terminal UI for your issues: GitHub Projects **and** local git-native issues.
##### A browser (and editor) for your projects, in your terminal.

![demo](https://github.com/user-attachments/assets/0a1698ac-8a09-4426-a1f9-47f877aeffd2)


## Why

Are you too lazy to SWITCH from CLI to the browser like me ?
Use lazydash.

Your code travels with `git clone`; your GitHub issues don't. lazydash speaks to
both worlds from one keyboard-driven UI: your **GitHub Projects** boards, and
**local git-native issues** that live in the repo itself and work with no network
at all. Same board, same table, same keys, online or offline.

Also thinking of renaming it lazyview, since with alias lazydash = ld, which may already be taken by lazydocker.

Open an issue if you have a better name.

I will be working on this on and off.

## Backends

lazydash reads and writes through pluggable backends and shows them side by side
in one project list (tagged `gh` / `local` when you have both):

| Backend | Where issues live | Needs network | Manage (create/comment/close/move) |
|---|---|---|---|
| **GitHub Projects** | github.com | yes | comment, close/reopen, move card (needs `gh` CLI) |
| **Local** ([git-native-issue](https://github.com/remenoscodes/git-native-issue)) | this repo, under `refs/issues/` | no | full: create, comment, close/reopen, move, label, assign, undo |

Backends are auto-detected: GitHub when `gh` is authenticated, local when the
current repository has any `refs/issues/*`. Restrict them with the `sources`
config key.

## Install

For GitHub, [gh CLI](https://cli.github.com/) authenticated (`gh auth login`),
also used to write (comment / close / move). For local issues you only need
`git` to view them; install the `git-local-issue` tool (`gli`) for correct
reading and for all writes (create, comment, close, label, assign).

The easiest path is a prebuilt release binary. Install it with the one-line
script:

```bash
curl -fsSL https://raw.githubusercontent.com/0xheartcode/lazydash/main/scripts/install.sh | sh
```

Or download a prebuilt archive from the
[releases page](https://github.com/0xheartcode/lazydash/releases) and put the
`lazydash` binary on your PATH.

Or install with `go`:

```bash
go install github.com/0xheartcode/lazydash@latest
```

Make sure `$HOME/go/bin` is in your PATH:

```bash
echo 'export PATH="$PATH:$HOME/go/bin"' >> ~/.bashrc  # or ~/.zshrc
```

Or build from source:

```bash
git clone https://github.com/0xheartcode/lazydash
cd lazydash
go build -o lazydash .
```

## Usage

```bash
lazydash                                    # browse GitHub Projects + this repo's local issues
lazydash --config ~/.config/lazydash/config.yml
lazydash version                            # print the version
lazydash add-repo [path]                    # also show another repo's local issues (default: .)
lazydash rm-repo [path]                     # stop showing a repo (default: .)
lazydash repos                              # list the repos you have registered
```

Run it **inside a repository** to work with that repo's local issues offline. The
local backend uses the [git-local-issue](https://github.com/remenoscodes/git-native-issue)
command-line tool (`gli`) for correct reading and for all writes (create, comment,
close, label, assign), with issues stored as git commits under `refs/issues/`. When
`gli` is not installed, lazydash falls back to reading issues directly from git, so
you can still view them without it.

### Multiple repos

The GitHub side is already account-wide; the local side can span several repos
too. Register them once and each shows up as its own board in the project list,
alongside the current directory:

```bash
cd ~/code/project-a && lazydash add-repo    # register the current repo
lazydash add-repo ~/code/project-b          # or register one by path
```

`add-repo` writes to its own `~/.config/lazydash/repos.json`, so it never rewrites
your hand-edited `config.yml`. You can also list repos declaratively with the
`repos` config key below. The effective set is the current directory plus the
config list plus the registered list, deduplicated, with the current repo first.
Only issues are shown across repos, never code history or push state.

## Keybindings

| Key | Action |
|---|---|
| `j` / `k` | Move down / up |
| `h` / `l` | Move left / right (board columns) |
| `tab` / `shift+tab` | Next / previous pane |
| `enter` | Load project · open card details |
| `esc` | Close details / cancel a modal |
| `[` / `]` | Cycle project views (Board, By Priority, Table, Activity, Calendar, Roadmap) |
| `o` | Open in browser |
| `d` | Open in gh-dash |
| `p` | Open the full issue in a pager (bat, else $PAGER, else less) |
| `r` | Refresh |
| `?` | Help |
| `q` | Quit |

In the Calendar view, `h` / `j` / `k` / `l` move the selected day; in the
Activity and Roadmap views, `j` / `k` move between entries.

Write actions (shown only for writable sources, gated per backend capability):

| Key | Action |
|---|---|
| `c` | New issue |
| `m` | Comment on the selected card |
| `x` | Close / reopen (with confirmation) |
| `M` | Move to another column (single-select field) |
| `L` / `a` | Set labels / assignee (local) |
| `u` | Undo last change (local issues) |

## Features

- **Two backends, one UI.** Browse and edit GitHub Projects and local git-native
  issues from the same board and table views, switchable with `[` / `]`.
- **Multi-repo local view.** Register several repositories with `lazydash add-repo`
  (or the `repos` config key) and each appears as its own board in the project
  list, so you can browse the issues of all your projects without leaving the
  terminal. Issues only, never code history or push state.
- **Styled Markdown detail panel.** Issue descriptions and bodies render as
  styled Markdown in the detail panel, and `p` opens the full issue in an
  external pager (bat, else `$PAGER`, else less). The detail panel also shows
  the selected issue's event history.
- **Activity view.** A reverse-chronological feed of issue events (created,
  commented, closed, labeled, assigned) across all local issues.
- **Calendar view.** A month grid showing per-day issue activity.
- **Fully offline for local issues.** Create, comment, close, move, label, assign
  and undo, all authored as git commits under `refs/issues/` via the
  `git-local-issue` tool (`gli`), with no network required. Without `gli`,
  issues remain viewable by reading directly from git.
- **Manage GitHub too.** Comment, close/reopen and move cards between columns via
  the authenticated `gh` CLI.
- **Offline cache.** The last synced GitHub board is cached, so it stays
  browsable (read-only) when you're offline.
- **Live GitHub views.** GitHub boards and tables are fetched live from the
  Projects API, so the TUI matches the browser.
- **Roadmap view.** A GitHub project's roadmap view renders as a horizontal
  timeline, placing items on a time axis by their date fields (a bar from start
  to target date, or a marker for a single date).

## Config

Config is loaded from the first location found:

1. `--config` flag
2. `$LAZYDASH_CONFIG` env var
3. `.lazydash.yml` in current directory
4. `$XDG_CONFIG_HOME/lazydash/config.yml` (default: `~/.config/lazydash/config.yml`)

```yaml
defaults:
  sources: []                    # backends to enable: ["github", "local"]. empty = auto-detect both
  orgs: []                       # additional GitHub orgs to show projects from
  pinned: []                     # show matching titles first with ★, e.g. ["Sprint", "Team Roadmap"] (case-insensitive)
  ignoreProjects: []             # projects to hide e.g. ["owner/name", "name"]
  ignoreOrgs: []                 # orgs to hide e.g. ["myorg"]
  onlyProjects: []               # if set, show only these projects
  onlyOrgs: []                   # if set, use only these orgs
  repos: []                      # extra local repo paths to show beyond the current dir; ~ is expanded
  refreshIntervalMinutes: 5

keybindings:
  openInBrowser: o
  openInGhDash: d
  refresh: r
  help: "?"
  quit: q
  prevView: "["
  nextView: "]"
  # write actions
  create: c
  comment: m
  toggleState: x
  move: M
  labels: L
  assign: a
  undo: u
```

## Contribute

Open to contributions and PRs!

## License

MIT
