# Agent notifications on macOS

How "your agent finished" reaches you when a coding agent runs in
[Ghostty](https://ghostty.org) or in the [Herdr](https://herdr.dev) desktop app, and the one
setting this repository asks you to make for it.

Checked against **Ghostty 1.3.1** on macOS 26 and the documentation **Herdr 0.1.21** writes into
`~/.config/herdr-app/AGENTS.md`.

## One agent setting, every host

Claude Code's `"preferredNotifChannel": "iterm2_with_bell"` emits two things at once: an OSC 9
escape sequence, which a terminal can turn into a macOS notification, and a terminal bell. Who
turns them into something you see depends on where the agent runs:

| Host | What tells you | Where it is configured |
| --- | --- | --- |
| Ghostty | Ghostty raises a macOS notification from the OSC 9; the bell bounces the Dock icon | `desktop-notifications` in [`ghostty/config.ghostty`](../ghostty/config.ghostty), and Ghostty's entry in System Settings → Notifications |
| Herdr | Herdr plays a sound and shows a toast when an agent needs you, or finishes while you are not looking at it; clicking the toast goes to that agent | Herdr's own Settings → Alerts |
| A terminal that never parses OSC 9 | The bell alone | That terminal's own settings |

[Step 3 of the manual setup guide](manual-setup.md#3-turn-on-agent-notifications) makes the
setting and the macOS permission. The channels that were rejected, and why, are in
[ADR 0008](decisions/0008-keep-one-agent-notification-channel-across-hosts.md).

**Do not add Stop or Notification hooks that shell out to a notifier.** They fire a second time
beside whatever the host already does, and a synchronous notifier in a Stop hook can block the
agent for the length of the hook timeout.

## Herdr needs nothing from this repository

The Herdr desktop app does not read agent state off the screen. Each agent reports its own status —
working, blocked, done — through the OSC 7501 escape sequence, and Herdr builds the sidebar, the
sounds and the toasts from that. No hook, plugin or helper such as `terminal-notifier` is involved,
and this repository installs none.

The trap is the reverse case: **an agent that does not report a status still runs, but Herdr has
nothing to show or announce for it.** If one agent never appears as working or done, update that
agent before looking for a Herdr setting.

The Herdr TUI, the separate terminal program this repository installed up to 0.5.0, worked the
other way round and needed all three. Why it was replaced is in
[ADR 0015](decisions/0015-replace-the-herdr-tui-with-the-desktop-app.md).

## Making a Ghostty notification stay on screen

macOS, not Ghostty, decides how long a notification stays. Every sender app has an **Alert style**
in System Settings → Notifications: *Temporary*, a banner that leaves after a few seconds and is
the default, or *Persistent*, which stays until you dismiss it (older macOS versions call it
*Alerts*). Until you flip it, everything is configured correctly and the banner is simply gone
before you look up — the symptom is "nothing happened", not an error.

Why this is a hand step and not part of `install.sh`: the setting lives in `com.apple.ncprefs`, a
private property list whose per-app flags are an undocumented bitfield that only takes effect once
the notification daemon restarts. A script writing it would be guessing, and nothing could tell a
scripted flag from your own choice afterwards.

Two things Persistent does not change. Ghostty shows no notification at all for the pane you are
focused on, and while its window is focused it dismisses one from another pane after three seconds,
whatever the alert style.

## The number on the Dock icon

The badge is not a notification. `iterm2_with_bell` rings the terminal bell next to the OSC 9, and
Ghostty's default `bell-features` (`attention,title`) bounces the Dock icon and counts bells while
the window is unfocused. When the alert style is Temporary, that count is the only trace that
survives, which is why it looks as if the badge is all you get.

If the badge is noise once alerts are Persistent, `bell-features = no-attention` in your Ghostty
configuration keeps the notification and drops the bounce and the badge, and `no-title` also drops
the 🔔 in the tab title. The repo's [`ghostty/config.ghostty`](../ghostty/config.ghostty) carries
`bell-features = no-attention,no-title` commented out, ready to switch on.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Nothing fires in Ghostty | Notification permission not granted for Ghostty in System Settings |
| A Ghostty banner appears, then vanishes after a few seconds | Alert style is Temporary — see [above](#making-a-ghostty-notification-stay-on-screen) |
| Only a badge on the Ghostty Dock icon | That is the bell. The banner was Temporary and already gone — see [above](#the-number-on-the-dock-icon) |
| Two notifications per event | A leftover agent-side notify hook running alongside the host — remove the hook |
| An agent shows no status in Herdr | The agent does not report one — see [above](#herdr-needs-nothing-from-this-repository) |

## Reference

- [Ghostty configuration reference](https://ghostty.org/docs/config/reference)
- [Herdr](https://herdr.dev)
- [ADR 0008](decisions/0008-keep-one-agent-notification-channel-across-hosts.md) — the decision and
  the alternatives that lost
- [Manual setup, step 3](manual-setup.md#3-turn-on-agent-notifications) — the setting, the
  permission and the alert style, with a check for each
