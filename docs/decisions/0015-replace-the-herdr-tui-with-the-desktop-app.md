# 0015. Replace the Herdr TUI with the desktop app

## Status

Accepted. Supersedes [0013](0013-apply-the-herdr-config-by-hand.md), and the Herdr delivery setting
in [0008](0008-keep-one-agent-notification-channel-across-hosts.md).

## Context

Coding agents ran in the Herdr TUI, a terminal multiplexer installed from the `herdr` formula. It
read each agent's state off the screen, so making it useful took four more things from this
repository: a hook in every agent's configuration, the herdr-radar sidebar plugin pinned to a
commit, `terminal-notifier` for notifications with the right icon, and a tracked `config.toml` that
two other programs also wrote and a person therefore merged by hand
([0013](0013-apply-the-herdr-config-by-hand.md)). Renovate ran only to bump the plugin.

Herdr now also ships a desktop app, a separate program with its own server and configuration. It
is what is in daily use on every machine this repository serves. Agents started in one do not
appear in the other. The app takes an agent's state from the agent itself, through the OSC 7501
escape sequence, and has the sidebar, sounds and toasts built in. Homebrew packages it as the
`herdr-app` cask; the vendor documents only a disk image and a curl script.

## Decision

We install the Herdr desktop app from the `herdr-app` cask, leave its configuration unmanaged, and
drop the TUI along with everything that existed only to serve it.

## Consequences

- `setup.sh` writes nothing into any agent's configuration. The exception
  [0005](0005-install-agent-tooling-without-managing-its-config.md) made for Herdr's integrations
  is gone, and 0005 now covers Herdr as well.
- The `herdr/` directory, the plugin pin, `terminal-notifier` and Renovate leave the repository.
  Dependabot still keeps the GitHub Actions current.
- Herdr settings do not follow from one Mac to the next.
- An agent that does not report its state through OSC 7501 runs in the app without a status, where
  the TUI could still have guessed one from the screen.
- The app cask has a `binary` stanza and updates itself, so it falls under
  [0007](0007-leave-pre-existing-apps-unadopted-by-default.md) and
  [0004](0004-let-auto-updating-casks-manage-their-own-versions.md): a copy installed by hand is
  left alone until `--adopt`, and Homebrew does not upgrade it.
- The app links its own commands into `~/.local/bin`. Nothing in this repository creates them, so
  [0001](0001-deliver-configs-as-include-stubs-not-symlinks.md) stands.
- `iterm2_with_bell` stays the one agent-side setting, as 0008 decided; only its
  `delivery = "system"` half no longer applies.
- An existing TUI installation is left in place. Its owner decides whether to remove it.

## Alternatives Considered

- Installing both — two programs with one name and separate servers, and an agent visible in only
  one of them.
- Dropping the TUI and installing no Herdr — a new Mac would lack the app agents run in every day.
- The vendor's disk image or curl script — bypasses the channel of
  [0003](0003-install-daily-tools-through-homebrew.md).
- Tracking `~/.config/herdr-app` — the app writes there while it runs, the problem 0013 could only
  answer with a manual merge.
- Keeping `herdr/` for anyone still on the TUI — configuration for a tool this repository no longer
  installs, which nobody here would notice breaking.
