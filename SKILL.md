---
name: sudoine
description: Run sudo/root commands (apt install, systemctl, editing /etc, etc.) through the sudoine broker without ever seeing the user's password. Use whenever a task needs root and `sudo` would prompt for a password.
---

# sudoine

`sudoine` lets you run commands as root. The user types their password once into a
background broker (`sudoine enable`); you never see it. Every request to the broker
carries a token from `~/.config/sudoine/token`, which the client reads by itself. Without the
token the broker refuses commands, unless the user has turned on legacy mode.

## Use

Prefix the command with `sudoine` instead of `sudo`:

```bash
sudoine apt install -y fastfetch
sudoine systemctl restart nginx
sudoine sh -c 'echo hi > /etc/motd'
```

- Each call gets its own background terminal, so you can run several in parallel.
- Exit code and working directory are preserved. Output is merged stdout+stderr.
- There is no stdin: always use non-interactive flags (`-y`, `--noconfirm`, ...).
- If it prints `sudoine: not enabled`, **ask the user to run `sudoine enable`** and wait.
  Never try to get or type the password yourself.
- If it prints `no token yet`, ask the user to run `sudoine token`.
- Check with `sudoine status`. Do not run `sudoine disable` unless the user asks;
  tell them they can run it when done.
- If `sudoine` is not on PATH, run `~/.claude/skills/sudoine/sudoine`, or ask the user
  to run `~/.claude/skills/sudoine/install.sh`.
- Prefer the least privilege needed; avoid destructive root commands without confirming.

## Settings (the user runs these, not you)

```bash
sudoine config                    # show expire, boot start, token, broker state
sudoine config expire 2h          # auto-disable the broker after 2h (30m, 1h30m, or off)
sudoine config boot on            # start the broker at boot (asks the password once)
sudoine config boot off           # remove the boot start and the stored password
sudoine config legacy on|off      # old sudoine way: commands without the token (default off)
sudoine enable --timeout 45m      # one-off expiry for this start
sudoine token new                 # replace the token (broker must be disabled; turns boot off)
```

- Do not run `sudoine config boot on`, `sudoine config legacy on`, `sudoine start`, or `sudoine token new` yourself.
  They change what starts at boot or how the broker is unlocked. Ask the user.
- The token is a secret. Never print, paste or copy the contents of the token file.
