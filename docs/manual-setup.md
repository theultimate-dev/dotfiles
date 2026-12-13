# Manual setup

Everything this repository asks you to do by hand, in order, each with a way to check that it
worked and a way to put it back.

**This is the only file here that contains commands you run yourself.** The other pages in `docs/`
explain *why* something is configured the way it is; this one is the *how*. If you have just cloned
the repo, start at step 1.

`<repo>` throughout means the absolute path of your clone. Substitute it yourself — nothing here
expands it for you.

## Before you start

macOS only. Git push defaults additionally need **git 2.37 or newer** — check with `git --version`,
because on older git the settings `install.sh` activates are silently inert.

**What gets written.** Two files outside this repo by hand, and nothing else. No step creates a
symlink, and no step overwrites a file holding settings of yours:

| Path | Step | Action | Present today? |
|---|---|---|---|
| `~/.claude/settings.json` | 3 | one key added | present if Claude Code is installed |
| `~/.docker/config.json` | 5 | one key added; Colima then sets the current context, defined in `~/.docker/contexts/` | absent until Docker or Colima first runs |

`install.sh` in step 1 additionally writes three managed blocks — the include stubs
`~/.config/git/config` and `~/.config/ghostty/config.ghostty`, and an `export` of `YAZI_CONFIG_HOME`
in `~/.zshenv` — and one whole file, `~/.config/hunk/config.toml`, which it owns outright because
hunk has no include mechanism to hook into. It takes its own backups before touching any of them.
Steps 1 and 2 also install software and write credentials, but only into each tool's own
configuration directory. The Herdr app keeps its own files in `~/.config/herdr-app` and links its
commands into `~/.local/bin` when it starts. Step 5 creates Colima's VM in Colima's own `~/.colima`
and caches its image in `~/Library/Caches/colima`. Step 2 and part of step 3 are interactive — a
browser login, a settings pane — and have no terminal equivalent.

**Snapshot.** Do this once, before step 1. It is the difference between "I changed something" and
"I can put it back":

```sh
mkdir -p ~/.dotfiles-backup

for f in ~/.claude/settings.json ~/.config/ghostty/config.ghostty ~/.zshenv \
         ~/.config/hunk/config.toml ~/.docker/config.json; do
  if [ -e "$f" ]; then
    cp -p "$f" ~/.dotfiles-backup/"$(printf '%s' "${f#$HOME/.}" | tr / -)"
    echo "saved:  $f"
  else
    echo "absent: $f   (roll back by deleting it)"
  fi
done

git config --list --show-scope --show-origin > ~/.dotfiles-backup/git-config-before.txt
```

Keep `~/.dotfiles-backup` outside this repo and out of version control: the git snapshot contains
your identity, and possibly your signing key.

**Act, then diff.** After a step, take the git snapshot again — from the same directory, or the
scopes will not line up — and compare:

```sh
git config --list --show-scope --show-origin > ~/.dotfiles-backup/git-config-after.txt
diff ~/.dotfiles-backup/git-config-{before,after}.txt
```

The diff is the acceptance test, and the rule is strict: **only added lines are acceptable. A line
that changes rather than appears is a defect** — roll the step back rather than reason about it.
Something you already depend on is being shadowed, and working out which is far cheaper from a
known-good state than from a half-applied one.

**Roll back.** The shape is the same everywhere: restore the copy in `~/.dotfiles-backup`, or delete
the file outright if the loop above reported it absent. Each step below names its own.

**Order.** Steps 1 and 2 run in sequence — you cannot log in to a tool that is not installed yet.
Steps 3 to 5 are independent of each other and of the first two: run them in any order, or skip
the ones you do not want. (They configure tools that steps 1 and 2 install; if you skipped those
there is simply nothing there to configure.)

---

## 1. Install the tools and place configs

**What you get.** Homebrew plus every tool the rest of this guide configures — Ghostty, the Herdr
desktop app, Yazi with Leaf and the tools its previews run through, Colima with the Docker CLI and
its Compose and Buildx plugins, and the coding agent CLIs — installed, Yazi's two plugins restored
from the tracked lockfile, and the git and Ghostty include stubs plus the `YAZI_CONFIG_HOME` export
in `~/.zshenv` placed atomically via `./install.sh`. Open a new shell
afterwards, or run `source ~/.zshenv; rehash` in this one: `~/.zshenv` is read at shell start, so
a Yazi started from the shell that ran the installer does not see the export, and inside this repo
that same shell's stale command hash plus zsh's `auto_cd` turn a bare `yazi` into `cd yazi/` — see
[the trap](yazi.md#trap-the-shell-you-installed-from).

**Do this.**

```sh
cd <repo>
./setup.sh
./install.sh
```

Re-running is safe and convergent: `setup.sh` upgrades what Homebrew manages and leaves
applications you had installed by hand alone. `install.sh` verifies and maintains native include
stubs without touching existing user configurations.

**Already have Ghostty or Herdr in `/Applications`?** `setup.sh` lists an app it did not install,
leaves it alone, and installs everything else. To hand such apps over to Homebrew:

```sh
./setup.sh --adopt
```

It names the two prompts that can follow — a macOS dialog asking to let your terminal manage
other apps, which you must allow, and possibly your password — and checks the permission before
Homebrew touches anything. If the dialog appears, allow it and run the command once more: macOS
refuses the very attempt that makes it ask. Why the default is to skip, and what a refused dialog
would otherwise have cost you, is in
[Apps you installed before Homebrew did](agent-tooling.md#apps-you-installed-before-homebrew-did).

**Verify.**

```sh
brew bundle check --file=<repo>/Brewfile
./install.sh --check
zsh -c 'print $YAZI_CONFIG_HOME'
zsh -c 'ya pkg list'
```

```
The Brewfile's dependencies are satisfied.
Check passed: all managed stubs are current.
<repo>/yazi
Plugins:
	yazi-rs/plugins:git (…)
	yazi-rs/plugins:piper (…)
Flavors:
```

The last two run in a fresh `zsh` on purpose, so they see the `~/.zshenv` the installer just
wrote. Then, in any git repository with an uncommitted change, `yazi` shows a mark next to the
changed file, hovering a `.md` file renders it in the preview pane, and Enter on it opens Leaf.

An app `setup.sh` skipped shows up in the first check as missing until you adopt it. That is the
expected state, not drift. After `--adopt`, `brew list --cask` names it.

**Undo.** Not `brew bundle cleanup` — that removes what is *not* in the `Brewfile`. Uninstall per
entry instead, and remove Homebrew itself only with its own uninstaller:

```sh
brew bundle list --all --file=<repo>/Brewfile   # everything setup.sh installed
brew uninstall --cask ghostty                   # ...one entry at a time
brew uninstall yazi leaf-markdown-viewer         # ...Yazi and its reader likewise
cp -p ~/.dotfiles-backup/zshenv ~/.zshenv       # the ~/.zshenv from before the export block
```

If `~/.zshenv` did not exist before, delete it instead of restoring it; the snapshot loop above
reported which. Yazi's plugin code is inside the repo under `yazi/plugins/`, untracked, and goes
away with the clone.

Adoption has no undo that keeps the app: `brew uninstall --cask ghostty` removes the bundle
Homebrew took over. To have it outside Homebrew again, reinstall it from the vendor's download.

**Why it works this way.** Homebrew is the single installer of record because the vendors' curl
scripts rewrite `~/.zshrc` and symlink into `$HOME` — see
[Agent tooling and installation](agent-tooling.md#why-vendor-curl-installers-were-rejected).
Configuration placement is kept strictly offline in `install.sh` to adhere to the two-script split.

### Switch an existing installation from Glow to Leaf

**Do this.** Install the Markdown viewer formula, then quit and restart Yazi:

```sh
brew install leaf-markdown-viewer
```

The executable is `leaf`; the formula named `leaf` is an unrelated program. Existing installations
already pointing `YAZI_CONFIG_HOME` at this repo need no `install.sh` re-run. Leave Glow installed
until you finish comparing the readers. Full setup also installs Leaf through the Brewfile.

**Verify.**

```sh
leaf --version
leaf --theme ocean --inline ansi:80 -- README.md
./install.sh --check
```

In a fresh Yazi session, hover a Markdown file with a table and a Mermaid flowchart. Check the
preview, scroll it with `J` and `K`, and resize the terminal. Enter opens Leaf in Ocean; `q` returns
to Yazi. `Ctrl+E` inside Leaf opens micro, and `O` in Yazi still offers micro as the second entry.
Compare the same file in Glow before removing it. See [rendering limits](yazi.md#leaf-and-glow)
for why a narrow preview or an unsupported diagram can look different from a browser.

**Optional cleanup after verification.**

```sh
brew uninstall glow
```

This does not remove personal Glow settings. Do not use `brew bundle cleanup` for this migration:
it can remove unrelated tools absent from this repository's Brewfile.

**Undo.** Restore the previous `Brewfile` and `yazi/yazi.toml` together from your pre-migration
revision, preserving any unrelated edits, then restart Yazi. If you removed Glow, reinstall it:

```sh
brew install glow
```

Leaf can remain installed while you verify the rollback. To remove it afterwards, use the
per-entry uninstall procedure above with the `leaf-markdown-viewer` formula.

### Remove Zed and Copilot CLI from an existing installation

Zed, GitHub Copilot CLI and the `font-symbols-only-nerd-font` cask are no longer in the `Brewfile`,
and `setup.sh` no longer registers the Herdr TUI's Copilot integration. `setup.sh` never uninstalls
anything, so an installation made before that change keeps all three, and the integration, until
you remove them here. This is optional: skip it, or any part of it, for a tool you still use.
Nothing else in this guide depends on them being gone.

**Do this.** First, see which of the three casks Homebrew manages on this Mac. A tool you
installed by hand and never adopted is not on the list, and Homebrew cannot remove it:

```sh
brew list --cask | grep -x -E 'zed|copilot-cli|font-symbols-only-nerd-font'
```

If you want Copilot CLI's login gone from this Mac, sign out before uninstalling: start `copilot`,
type `/logout`, then quit. macOS keeps that credential in the Keychain, under the service
`copilot-cli`, and no uninstall below touches it. Signing out removes only the local token; to end
the authorization itself, revoke it at GitHub as well.

Then the Copilot integration of the Herdr TUI, if you still have that program: do it while
`~/.copilot` still exists, because the hook it removes lives in that directory. The Herdr desktop
app has no such integration, so skip every `herdr` line here if it is the only Herdr you run:

```sh
herdr integration uninstall copilot
```

Then the casks. Name only the ones the first command printed, and leave out any you want to keep:

```sh
brew uninstall --cask zed copilot-cli font-symbols-only-nerd-font
```

That removes the apps, the `zed` and `copilot` commands and the symbols font, and keeps your
settings and data. To delete those files as well, run the same command with `--zap` instead,
naming the same casks:

```sh
brew uninstall --zap --cask zed copilot-cli font-symbols-only-nerd-font
```

`--zap` moves to the Trash Zed's `~/.config/zed` and `~/Library/Application Support/Zed` with its
caches, logs and preferences, and Copilot CLI's `~/.copilot` and `~/Library/Caches/copilot`. It
leaves the Keychain credential alone; only `/logout` above removes that. Keep the font cask out of
either command if another terminal of yours falls back to Symbols Nerd Font Mono for its icons.

**Zed you installed yourself.** If `zed` was not printed but `/Applications/Zed.app` exists,
`setup.sh` left your own copy alone. Do not adopt it just to remove it: quit Zed and drag
`Zed.app` from `/Applications` to the Trash. Its settings stay in `~/.config/zed` and
`~/Library/Application Support/Zed` until you trash those folders too.

**Verify.** Each line reports on a tool only if you chose to remove it:

```sh
herdr integration status | grep '^copilot:'
brew list --cask | grep -x -E 'zed|copilot-cli|font-symbols-only-nerd-font'
brew bundle check --file=<repo>/Brewfile
```

```
copilot: not installed (…)
The Brewfile's dependencies are satisfied.
```

The second command prints only the casks you kept, or nothing. For each tool you removed,
`command -v zed` or `command -v copilot` prints nothing, and a removed Zed leaves no
`/Applications/Zed.app`.

**Undo.** Reinstall the casks you removed. After `--zap`, start `copilot` once and quit it, so
that `~/.copilot` exists again; then put the integration back:

```sh
brew install --cask zed copilot-cli font-symbols-only-nerd-font
herdr integration install copilot
```

Copilot CLI asks you to sign in only if you ran `/logout` or revoked its authorization at GitHub;
`--zap` alone does not sign you out. A Zed you trashed by hand comes back from the Trash or the
vendor's download. A later `setup.sh` run neither reinstalls the casks nor re-registers the
integration, so these steps are the whole undo. Settings removed with `--zap` come back only from
the Trash, or from a backup of your own.

### Remove Grok Build from an existing installation

The `grok-build` cask is no longer in the `Brewfile`. `setup.sh` never uninstalls anything, so a Mac
set up before that change keeps Grok Build until you remove it here. This is optional, and nothing
else in this guide depends on it.

**Do this.** First, check that Homebrew manages it on this Mac:

```sh
brew list --cask | grep -x grok-build
```

If that prints nothing, there is no cask to remove: skip the rest. A `grok` you installed another
way is not this repository's to remove.

If you want Grok's login gone as well, look for a sign-out in `grok` itself before uninstalling.
Where that login is stored has not been checked here, so do not count on the uninstall to clear it.
If you still have the Herdr TUI, run `herdr integration uninstall grok` too: an earlier `setup.sh`
may have registered its hook in `~/.grok`. The Herdr desktop app has no such hook.

Then quit any running `grok` and remove the cask:

```sh
brew uninstall --cask grok-build
```

That removes the `grok`, `agent` and `agent-host` commands and Grok's shell completions. It leaves
`~/.grok` alone, and `--zap` would too: for this cask it deletes that folder only when it is already
empty. If the folder is still there, look through it before you move it to the Trash.

**Verify.** In a new shell, both commands print nothing:

```sh
brew list --cask | grep -x grok-build
command -v grok
```

If the second still prints a path, that `grok` did not come from this cask.

**Undo.** Reinstall the cask, then start `grok` and sign in again if it asks:

```sh
brew install --cask grok-build
```

If you removed the Herdr TUI's hook, `herdr integration install grok` puts it back. A later
`setup.sh` run restores neither. A `~/.grok` you moved to the Trash comes back only from there, or
from a backup of your own.

---

## 2. Install and authenticate the coding agents

**What you get.** `claude`, `codex` and `agy` start straight into their own prompt instead of
opening a browser or printing a device code.

**Do this.** Claude Code first, because it is the one agent the `Brewfile` does not install: its
native installer puts the self-updating binary in `~/.local/bin`, and the Homebrew cask would only
add a stale second copy — see
[Agent tooling](agent-tooling.md#specific-tools-deliberately-handled-differently).

```sh
curl -fsSL https://claude.ai/install.sh | bash
```

Then the logins, one at a time. Each opens a browser and waits for you to finish there:

```sh
claude           # Anthropic, browser login
codex            # OpenAI, browser login
agy auth login   # Google, browser login
```

Credentials land in each agent's own configuration directory — `~/.claude`, `~/.codex`,
`~/.gemini`. Nothing in this repo reads, ships, or backs them up.

**Verify.** Start each one again:

```sh
codex
```

An authenticated CLI drops you at its prompt. If it opens a browser, prints a device code, or says
it is not signed in, that agent still needs this step. There is no scriptable check here; the answer
is what the program does on screen.

**Undo.** Use the agent's own sign-out subcommand where it has one — `claude auth logout`,
`agy auth --help`, and the equivalent for Codex, will say. Failing that, quit the agent and
delete the credential file its login created in the directory listed above, then revoke the session
at the provider. Claude Code itself is removed by deleting `~/.local/bin/claude` and
`~/.local/share/claude`.

**Why it works this way.** Every agent owns its own credential store, and this repo ships no tokens
and no identity at all — see [Public-repo hygiene](../AGENTS.md#public-repo-hygiene).

---

## 3. Turn on agent notifications

**What you get.** Claude Code tells you when it finishes or needs input, wherever it runs. In
Ghostty that is a macOS notification that stays on screen until you dismiss it instead of leaving
after a few seconds. The Herdr app plays its own sounds and shows its own toasts, and needs no
setup here; its switches are in Herdr's Settings → Alerts.

**Do this.** First, Claude Code's notification channel. `iterm2_with_bell` emits the OSC 9 sequence
Ghostty turns into a notification *and* a terminal bell, for terminals that never parse OSC 9:

```sh
mkdir -p ~/.claude
[ -f ~/.claude/settings.json ] || printf '{\n  "preferredNotifChannel": "iterm2_with_bell"\n}\n' > ~/.claude/settings.json
```

If `~/.claude/settings.json` already exists, add `"preferredNotifChannel": "iterm2_with_bell"` to
its top-level object by hand and leave everything else alone.

Then the macOS permission. An app is listed only once it has tried to notify, so run this in a
Ghostty window and switch to another app straight away:

```sh
sleep 3; printf '\e]9;dotfiles\a'
```

Open the settings pane, find **Ghostty** in the application list, turn **Allow Notifications** on,
and set **Alert style** to **Persistent** (older macOS versions call it **Alerts**):

```sh
open "x-apple.systempreferences:com.apple.Notifications-Settings.extension"
```

**Verify.**

```sh
grep -o '"preferredNotifChannel": *"[^"]*"' ~/.claude/settings.json
```

```
"preferredNotifChannel": "iterm2_with_bell"
```

Then run the `sleep 3` line from above again and switch away. A notification reading
`dotfiles` appears and stays until you dismiss it. None at all means the permission is still off;
one that leaves on its own means the style is still Temporary.

**Undo.** Remove the `"preferredNotifChannel"` key from `~/.claude/settings.json`, or restore
`~/.dotfiles-backup/claude-settings.json`. Set **Alert style** back to **Temporary**, or turn
**Allow Notifications** off, in the same pane.

**Why it works this way.** One agent setting serves every host, and macOS keeps the alert style in
a private preference file no installer should write — see
[Agent notifications](agent-notifications.md).

---

## 4. Known collision to check

Conditional. Do this only if its check fires. `setup.sh` detects it and warns; the file is not one
this repo manages, which is why it is not fixed for you.

**What you get.** `agy` runs the Homebrew-managed binary rather than a stale standalone copy.

**Do this.** `~/.local/bin` precedes Homebrew on `$PATH`, so a binary left there by Google's
standalone installer wins:

```sh
command -v agy                                 # a path under ~/.local/bin means the shadow is live
mv ~/.local/bin/agy ~/.dotfiles-backup/agy     # move rather than delete: it is not ours to replace
```

**Verify.**

```sh
command -v agy
```

```
/opt/homebrew/bin/agy
```

**Undo.**

```sh
mv ~/.dotfiles-backup/agy ~/.local/bin/agy   # put the standalone binary back
```

**Why it works this way.** It is a collision with software this repo does not own, so it is
reported instead of acted on — see
[Machine-state collisions to expect](agent-tooling.md#machine-state-collisions-to-expect).

---

## 5. Run containers with Colima

**What you get.** `docker`, `docker compose` and `docker buildx` working against Colima's Linux VM,
sized for several Compose stacks at once, with file watchers inside containers seeing the edits
you make on the Mac. The VM runs only while you have started it.

**Do this.** First, tell Docker where Homebrew put the Compose and Buildx plugins. This adds one
key to `~/.docker/config.json`, creating the file if it is absent and keeping everything else in
it. Re-running it changes nothing:

```sh
mkdir -p ~/.docker
cfg=~/.docker/config.json
{ cat "$cfg" 2>/dev/null || echo '{}'; } |
  jq --arg dir "$(brew --prefix)/lib/docker/cli-plugins" \
    '.cliPluginsExtraDirs = ((.cliPluginsExtraDirs // []) - [$dir] + [$dir])' > "$cfg.tmp" &&
  chmod 600 "$cfg.tmp" && mv "$cfg.tmp" "$cfg"
```

Then create and start the VM. These numbers fit an Apple silicon Mac with 10 cores and 32 GiB
running three or four web stacks at once. Work out your own from
[Sizing the VM](colima.md#sizing-the-vm-for-several-stacks-at-once) **before the first start**: the
disk can only grow, and the VM type is fixed once the VM exists.

```sh
colima start --vm-type vz --mount-type virtiofs --mount-inotify \
  --cpus 8 --memory 12 --disk 150 --ssh-config=false
```

The first start downloads the VM image. Colima saves these flags, so from then on a bare
`colima start` and `colima stop` are all you type. To change the CPUs or the memory, stop the VM
and start it again with only the new value:

```sh
colima stop
colima start --memory 16
```

**Verify.**

```sh
docker context ls
docker compose version
docker buildx version
docker run --rm hello-world
```

`colima` is the context marked current with `*`, both plugins print a version, and `hello-world`
prints `Hello from Docker!`. Then, in any project whose containers run a file watcher over a bind
mount, save a real change to a watched file on the Mac and watch `docker compose logs -f` show the
reload. A bare `touch` is not enough: it does not trigger the watcher, even with the flag on.

**Undo.** Delete the VM. This deletes every image, container and volume inside it, along with the
`colima` Docker context, and asks first. Then remove what it leaves behind: Colima's shared state
and the cached VM image. Skip the second line if you keep other Colima profiles.

```sh
colima delete
rm -rf ~/.colima ~/Library/Caches/colima
```

Then restore `~/.dotfiles-backup/docker-config.json`, or delete `~/.docker/config.json` if the
snapshot loop reported it absent. The packages themselves go with step 1's undo.

**Why it works this way.** Colima rewrites its own config on every start that passes flags, so it
stays unmanaged, as [ADR 0005](decisions/0005-install-agent-tooling-without-managing-its-config.md)
leaves other self-rewriting configs. The plugin directory is listed rather than symlinked. See
[Colima](colima.md) for every flag, the sizing, and the traps.

---

## What the installer has taken over

`install.sh` has landed. It automates Git push defaults by writing the `[include]` into
`${XDG_CONFIG_HOME:-~/.config}/git/config`, the Ghostty configuration by writing a
`config-file` block into `${XDG_CONFIG_HOME:-~/.config}/ghostty/config.ghostty`, and the Yazi
configuration by appending an `export YAZI_CONFIG_HOME` block to `~/.zshenv` — all with
pre-modification backups, delimited blocks, and `--check` drift detection. Machine-local Ghostty
settings go in `~/.config/ghostty/local.ghostty`, which that block includes last so that it wins.
Yazi has no such file: it reads one directory, and that directory is the repo's `yazi/`.

The hunk configuration is the one destination it copies rather than includes, at
`${XDG_CONFIG_HOME:-~/.config}/hunk/config.toml`. An edit made directly to that file does not
survive the next run: change `hunk/config.toml` in the repo and re-run `./install.sh`, and use
`./install.sh --check` to find out when the two have drifted apart. See
[hunk](hunk.md#how-the-config-reaches-hunk).

The rest stays, and stays here:

| Step | Why no installer takes it over |
|---|---|
| [1. Install the tools and place configs](#1-install-the-tools-and-place-configs) | the two-script split: `setup.sh` needs the network, `install.sh` may not |
| [2. Install and authenticate the coding agents](#2-install-and-authenticate-the-coding-agents) | interactive OAuth; nothing types a password into a browser for you |
| [3. Turn on agent notifications](#3-turn-on-agent-notifications) | `~/.claude/settings.json` is Claude Code's own file, and the rest is two GUI toggles only you can flip |
| [4. Known collision to check](#4-known-collision-to-check) | detection is automatable; the remedy moves a file this repo does not manage |
| [5. Run containers with Colima](#5-run-containers-with-colima) | the VM's size is a choice per machine; Colima's config is unmanaged per ADR 0005, and `config.json` is Docker's own |

One rule outlives the prune: **a command that writes to `$HOME` appears exactly once in this
repository.** If a procedure ever comes back out of `install.sh`, it comes back to this file — not
to the deep dives it left.
