# sudoine

Like a sardine in a tin: lets an AI run `sudo` commands without ever seeing your password.

```bash
sudoine token                    # create the auth token (only you can read it)
sudoine enable [--timeout TIME]  # type your password once
sudoine apt install -y fastfetch # the AI runs this
sudoine status
sudoine disable                  # broker dies, password forgotten
sudoine config expire 2h         # auto-disable after 2h (or: off)
sudoine config boot on           # start at boot; password stored encrypted with the token
sudoine config legacy on         # old way: commands need no token (default: off, token required)
```

The password lives only in a background broker's memory. Each command runs `sudo` in its own
pty, so many can run in parallel. The socket is `0600` in `$XDG_RUNTIME_DIR`, checks the
caller's uid, and every request must carry the token (unless `config legacy on`) (`~/.config/sudoine/token`, `0600`).
Commands get no stdin, so use non-interactive flags.

With `config boot on` the password is stored encrypted (`openssl enc -aes-256-cbc -pbkdf2`)
with the token as the key, and a systemd user unit starts the broker at boot. Boot start needs
lingering (`loginctl enable-linger $USER`). Requires `openssl` for that option.

**Caveat:** while enabled, any process running as you can run root commands. Anyone who can
read the token and the stored password can start the broker. Use `--timeout`, `config expire`
or `disable` when done.

## Install (also a Claude Code skill)

```bash
git clone https://github.com/Ezmanw/sudoine ~/.claude/skills/sudoine
~/.claude/skills/sudoine/install.sh
```

Requires Linux, Python 3 and sudo. Boot start also needs `openssl` and systemd (user units).
