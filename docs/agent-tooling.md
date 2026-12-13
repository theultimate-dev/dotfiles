# Agent tooling and installation on macOS

How developer tools, terminal emulators, and coding agent CLIs are installed and wired together
under this dotfiles repository.

This covers the rationale behind package management choices in `Brewfile`, the mechanics of
`setup.sh`, and how [Herdr](https://herdr.dev) fits in.

## The delivery model: Homebrew as the single installer

Every daily tool in this repository is delivered via Homebrew:

- **Terminal emulator:** [Ghostty](https://ghostty.org).
- **Editor:** [micro](https://micro-editor.github.io) in the terminal, for quick edits next to a
  running agent.
- **Desktop app for running agents:** [Herdr](https://herdr.dev), from the `herdr-app` cask.
- **Coding agent CLIs:** [OpenAI Codex](https://github.com/openai/codex),
  [Google Antigravity CLI](https://antigravity.google/product/antigravity-cli), and
  [xAI Grok Build](https://x.ai/build).

This covers tool *installation* only. Configuration placement belongs to `install.sh` and is kept
strictly separated per `AGENTS.md`. Shell add-ons (Oh My Zsh, plugins) and versioned runtimes
(asdf, pnpm) will arrive alongside their respective config ports.

### Three intentional deviations from vendor install channels

Most of these vendors document Homebrew as a supported or primary installation channel. Three do
not:

1. **`antigravity-cli` (Google Antigravity CLI):** Vendor documentation promotes an interactive
   curl-to-sh script.
2. **`grok-build` (xAI Grok Build):** Vendor documentation provides a curl download command for a
   tarball or standalone binary.
3. **`herdr-app` (Herdr):** The download page offers a disk image and a curl-to-sh script.

We deliberately install all three via their Homebrew casks (`cask "antigravity-cli"`,
`cask "grok-build"` and `cask "herdr-app"`). The casks download the vendors' own signed
artifacts directly from official vendor releases, pinned by cryptographic SHA-256 digests in
`homebrew-cask`.

### Why vendor curl installers were rejected

Vendors increasingly distribute interactive curl scripts that assume ownership of the user's
machine. In a principled dotfiles environment, those scripts introduce severe failure modes:

- **Rewriting `~/.zshrc`:** Vendor installers append export blocks and shell hooks directly to
  `~/.zshrc`, dropping timestamped artefacts like `~/.zshrc.bak.<epoch>`. This repository delivers
  configuration through stubs and named blocks that `install.sh --check` can verify; lines a vendor
  script appends sit outside every block, invisible to that check, and the two end up fighting over
  one file.
- **Symlinking into `$HOME`:** Scripts commonly symlink binaries into `~/.local/bin` using `ln -sf`,
  violating **Rule #1** (*No symlinks in `$HOME`*) by proxy.
- **Aggressive or broken uninstallation logic:**
  - **OpenAI Codex:** The standalone script interactively prompts to execute `brew uninstall`
    against any existing cask version.
  - **Google Antigravity:** The installer inspects `~/.local/bin/agy` and unconditionally exits 0
    without upgrading if a file is already present.

Homebrew casks avoid these pathologies by isolating downloads, staging applications cleanly into
`/Applications` or `/opt/homebrew`, and managing `$PATH` binaries without mutating user dotfiles.

### Specific tools deliberately handled differently

- **No Claude Code in `Brewfile`:** Anthropic distributes [Claude Code](https://claude.ai/code) via
  its native installer into `~/.local/bin/claude`. The Homebrew cask `claude-code` installs an
  older binary to `/opt/homebrew/bin/claude`. On a machine where `~/.local/bin` precedes Homebrew
  on `$PATH` — the usual arrangement once the native installer has run — a Homebrew cask would
  introduce a second binary that is silently shadowed and indefinitely stale. Claude Code is
  therefore kept out of `Brewfile` entirely, and
  [step 2 of the manual setup](manual-setup.md#2-install-and-authenticate-the-coding-agents)
  installs it the vendor's way.

---

## Rule #1 is intact: casks and symlinks

Rule #1 states: **Nothing in this repo ever creates a symlink in `$HOME`.**

While the app and CLI casks internally make extensive use of symbolic links, **none of
those links reside in `$HOME`**:

- The applications reside in `/Applications/Ghostty.app` and `/Applications/Herdr.app`.
- CLI binaries link into `/opt/homebrew/bin/` (e.g., `codex`, `agy`, `grok`, `herdr-app`).
- Manual pages link into `/opt/homebrew/share/man/`.
- Shell completions link into Homebrew's shared site-functions (within `/opt/homebrew/share/zsh`).
- Caskroom versions link under `/opt/homebrew/Caskroom/`.

Homebrew's internal hierarchy remains strictly contained outside `$HOME`.

**Herdr makes links of its own.** On launch the app creates or repairs `~/.local/bin/herdr-app`,
and its engine, herdr-core, is linked there as `hc` and `herdr-core`. Those are the app's doing
wherever you installed it from; nothing in this repository creates, checks or removes them.

---

## `auto_updates` casks: installer-of-record, not version manager

Two casks in the `Brewfile`, `ghostty` and `herdr-app`, are declared with `auto_updates true` in
Homebrew Cask. `antigravity-cli` is not: its cask disables the CLI's own self-updating, so Homebrew
upgrades it like any other cask.

For such a cask, **Homebrew serves as the installer-of-record, not the ongoing version
manager**.

By design, `brew upgrade --cask` and `brew outdated` permanently skip `auto_updates` casks. The
application or binary manages its own updates via Sparkle or background self-updating routines.
This divergence is visible on a healthy system: the Caskroom directory records the version Homebrew
installed, while Ghostty's *About* box reports whatever the app has since
updated itself to, often many releases ahead. The Caskroom number is not the truth.
[ADR 0004](decisions/0004-let-auto-updating-casks-manage-their-own-versions.md) records the gap
observed when the decision was made.

### Why we do not use `--greedy`

Homebrew provides `--greedy`, `HOMEBREW_UPGRADE_GREEDY`, and `HOMEBREW_UPGRADE_GREEDY_CASKS` to
force upgrades on `auto_updates` casks.

**We deliberately do not set or recommend `--greedy`.**

Explicitly forcing a cask upgrade bypasses Homebrew's downgrade protection. If Homebrew Cask's
upstream metadata lags behind a vendor's rapidly shipping in-app update channel, a greedy upgrade
will overwrite a newer, working app bundle with an older release from Homebrew's repository,
damaging local application state.

### `setup.sh` is convergent, not inert

`brew bundle install` upgrades outdated formulae (`brew` entries) and non-`auto_updates` casks by
default (unless `--no-upgrade` or `HOMEBREW_BUNDLE_NO_UPGRADE` is set).

Therefore, running `setup.sh` again on an existing installation is **convergent, not inert**. It
ensures new tools added to `Brewfile` are pulled down, and reports any application it finds
installed outside Homebrew — see
[Apps you installed before Homebrew did](#apps-you-installed-before-homebrew-did).

---

## Herdr: the desktop app, not the TUI

Two programs share the name. This repository installs the **desktop app**, `cask "herdr-app"`. The
`herdr` formula is the **TUI**, the older terminal multiplexer. They are separate programs with
separate servers and separate configuration, and an agent started in one does not appear in the
other.

| | Desktop app | TUI |
|---|---|---|
| Homebrew name | `herdr-app` (cask) | `herdr` (formula) |
| Commands | `herdr-app`, `hc` | `herdr` |
| Configuration | `~/.config/herdr-app/` | `~/.config/herdr/` |
| How it learns an agent's state | the agent reports it, through OSC 7501 | it reads the agent's screen |

**Nothing is installed on Herdr's behalf.** The TUI needed a hook in each agent's configuration, a
sidebar plugin and `terminal-notifier` to be useful. The desktop app has the sidebar, sounds and
toasts built in and takes an agent's state from the agent itself, so `setup.sh` registers no hooks
and installs no plugins.

**Its configuration is not managed here.** The app writes into `~/.config/herdr-app` while it runs:
it rewrites its own reference files on every start, and its settings window saves to
`settings.json`. That is the case
[ADR 0005](decisions/0005-install-agent-tooling-without-managing-its-config.md) leaves alone. The
decision, and what was dropped with the TUI, is in
[ADR 0015](decisions/0015-replace-the-herdr-tui-with-the-desktop-app.md).

---

## Machine-state collisions to expect

`setup.sh` detects machine-state collisions and warns without removing user files:

- **`~/.local/bin/agy` shadows Homebrew:** If Google's standalone installer was previously run, it
  placed a binary in `~/.local/bin/agy`. On a `$PATH` where `~/.local/bin` precedes Homebrew's
  `bin`, the standalone binary shadows `/opt/homebrew/bin/agy`. `setup.sh` warns of this
  condition but will never delete the file.
- **Existing application bundles:** an app already in `/Applications` that Homebrew did not
  install is reported and skipped, never adopted on its own. The prompts, the `sudo`, and the
  rollback that deletes the app are covered in
  [Apps you installed before Homebrew did](#apps-you-installed-before-homebrew-did).

---

## Apps you installed before Homebrew did

`setup.sh` looks at every cask in the `Brewfile` that installs an application bundle — today
Ghostty and Herdr — and treats the app as **pre-existing and unmanaged** when the bundle is already
in `/Applications` but Homebrew has no Caskroom entry for it. Those apps are skipped, through
`HOMEBREW_BUNDLE_CASK_SKIP`, and listed. Nothing is adopted unless `setup.sh` is run with
`--adopt`. The reason is what adoption actually does:

- `brew bundle` passes `--adopt` to every cask install, and adoption is not the no-op it looks
  like. When adopting writes inside the bundle — the case that surfaced this was a `binary` stanza
  pointing into the app, onto which Homebrew wrote a Spotlight alternate-name attribute — macOS
  13 and later require the **App Management** privacy permission for a terminal modifying an app
  bundle it did not install, so macOS shows a dialog asking to let the terminal update or delete
  other applications. Herdr's cask has such a stanza, for `herdr-app`. Ghostty's has none; it
  links its man pages and shell completions *out of* the bundle. The skip is the default all the
  same, for every app cask this list holds now or later.
- The attempt that triggers the dialog fails with `Operation not permitted` whatever you answer;
  Homebrew's own advice is to approve and run the command again. `brew install`, however, treats
  the failure as an install error and rolls back: it copies the app into the Caskroom as a backup,
  removes it from `/Applications`, then purges that Caskroom version — backup included. In the
  transcript this reads `Backing up App`, `Removing App`, `Purging files for version …`, and the
  app you installed by hand is gone. Your data usually is not: an app such as Ghostty keeps it
  under `~/.config` and `~/Library`, outside the bundle, so a reinstall picks everything up.
- A `Password:` prompt can appear too. It is Homebrew's `sudo`, not this script's — used to copy
  and re-own bundle files that belong to another user, and for the `chmod` before that attribute
  write. It also shows up far earlier in the transcript than the step that caused it: `brew
  bundle` buffers the output of the `brew install` it runs and replays it only when the batch
  fails, while `sudo` writes its prompt straight to the terminal.

`--adopt` prints that explanation, then probes the permission the way Homebrew does — creating
and removing an empty file at the root of each pre-existing bundle — *before* `brew bundle` runs.
A refused permission stops the script there, with nothing changed; the destructive rollback is
never reached. An app owned by another user stops it as well: `sudo` does not bypass the
permission, and the ownership is not this script's to change.

The trade-off is recorded in
[ADR 0007](decisions/0007-leave-pre-existing-apps-unadopted-by-default.md). Until you opt in, a
skipped app is not on Homebrew's books: `brew bundle check` lists it as missing, and the links
Homebrew would have created for it — Ghostty's man pages and shell completions under
`/opt/homebrew` — do not exist.
