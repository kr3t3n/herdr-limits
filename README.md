# herdr-limits

Shows how much of your **Claude**, **Codex** and **Grok** subscription limits you've used, at the right end of [herdr](https://herdr.dev)'s tab row:

```
Claude 5h 28% 7d 27% · Codex 7% · Grok 2%
```

or, with `--icons`, the agents' icons in place of their names. A provider that reports only one window shows just its percentage.

One small Python script (standard library only), one systemd user service, and two lines of herdr config. No herdr plugin, no Claude Code statusLine hook, no sidebar changes.

## How it works

- `herdr-limits --watch` runs as a systemd user service. Every 2 minutes it asks each provider for your usage with the login the CLI already has, and saves the result to `~/.cache/herdr-limits.json`.
- herdr's `tab_bar_right` runs `herdr-limits --status` every 30 seconds. That only reads the cache, so it's instant and makes no network calls.

| Provider | Where the numbers come from | Login it reads |
|---|---|---|
| Claude | `https://api.anthropic.com/api/oauth/usage` (5h and 7d windows) | `~/.claude/.credentials.json` |
| Codex | `codex app-server`, `account/rateLimits/read` (ChatGPT subscription) | Codex's own login in `~/.codex` |
| Grok | `https://cli-chat-proxy.grok.com/v1/billing` (weekly or monthly credits) | `~/.grok/auth.json` |

Percentages are **used**, not remaining. Codex and Grok usually report a single weekly window (Grok's can be monthly), so they show one number. A provider you aren't logged in to is skipped. Tokens are only sent to that provider's own endpoint and are never written anywhere. If a check fails, the last good numbers stay up for 30 minutes.

`CLAUDE_CONFIG_DIR`, `CODEX_HOME` and `GROK_HOME` are respected. On [Omarchy](https://omarchy.org), the account picked with `omarchy agent account` is used.

Linux only for now, since the service uses systemd. The script itself runs anywhere with Python 3.9+.

## Install

```sh
git clone https://github.com/kr3t3n/herdr-limits.git
cd herdr-limits
install -Dm755 herdr-limits ~/.local/bin/herdr-limits
install -Dm644 herdr-limits.service ~/.config/systemd/user/herdr-limits.service
systemctl --user daemon-reload
systemctl --user enable --now herdr-limits
herdr-limits   # one manual check: prints each provider's numbers or the error
```

If `codex` isn't in `/usr/bin`, `/usr/local/bin` or `~/.local/bin`, add its directory to the `PATH=` line in the service file.

Then add the status entry to `~/.config/herdr/config.toml` under `[ui]`. Keep any entries you already have:

```toml
[ui]
tab_bar_right = [
  { type = "hostname" },
  { type = "command", command = "~/.local/bin/herdr-limits --status", interval_seconds = 30, timeout_seconds = 3 },
]
tab_bar_right_separator = " · "
```

and run `herdr server reload-config`.

### Icons instead of names

`herdr-limits --status --icons` shows the same agent glyphs that [herdr-titles](https://github.com/kr3t3n/herdr-titles) puts in tab names: two-cell icons from its locally built "Herdr App Icons" font. If herdr-titles is installed, the glyphs are read from its `~/.local/lib/herdr-titles/icons.json`, so the two always match. Without that font you'll see empty boxes, so stick with the names.

Put `tab_bar_position = "bottom"` under `[ui]` if you'd rather have the tab row, and the percentages, at the bottom.

## Uninstall

```sh
systemctl --user disable --now herdr-limits
rm ~/.config/systemd/user/herdr-limits.service ~/.local/bin/herdr-limits ~/.cache/herdr-limits.json
```

and remove the `command` entry from `tab_bar_right`.

## Notes

- The Claude usage endpoint and the Grok billing endpoint aren't documented public APIs. They're what the official CLIs use, and they may change.
- Why not the collapsed sidebar rail? herdr draws only a number and status dot there, and has no setting to add text to it.

## License

MIT
