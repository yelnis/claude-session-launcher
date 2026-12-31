English | [日本語](reference.ja.md) · [Back to README](../README.md)

# Reference

Details of each command. For the purpose and a quick start, see the [README](../README.md); for every setting, see the commented samples in [`examples/`](../examples).

## open

```bash
launch_claude open review                  # register "review" in the current directory and start it
launch_claude open review ~/work/repo      # ... in another directory
launch_claude open --resume review         # resume the last conversation of "review"
launch_claude open -c review               # continue the latest conversation in the directory, rename it to "review"
launch_claude open --with-ttyd review      # also serve it in the browser; a free port is chosen and saved
launch_claude open --port 7710 review      # the same, on this port
launch_claude open --without-ttyd --port 7710 review   # tmux only, but keep port 7710 for later
launch_claude open --once                  # throwaway session
launch_claude open --once --with-ttyd tmp  # throwaway session with ttyd and an ID
```

| Option | Meaning |
|---|---|
| `--resume` | Resume the last conversation of this agent. Applies to this launch only |
| `--continue`, `-c` | Continue the latest conversation in the work directory and rename it to `<id>`. Refused if another agent is running in the same directory |
| `--once` | Always a new conversation, never registered. Without `<id>` the ID is `once-HHMMSS`. tmux and ttyd are cleaned up when claude exits. Cannot be combined with `--resume`, `--continue` or `--autostart` |
| `--with-ttyd` / `--without-ttyd` (`--no-ttyd`) | Serve with ttyd on every start, or tmux only. Default for a new agent, also with `add`: tmux only. `--without-ttyd` keeps a saved or given port, so the same URL is available later; if there is none, no port is saved and a later `ttyd <id>` takes the first free one |
| `--port <n>` | ttyd port. Implies ttyd unless `--without-ttyd` is given. Default: the first free port in `port_min`–`port_max` |
| `--dir <path>` | Work directory (same as the second positional argument). Default: the current directory |
| `--claude-config-dir <path>` | `CLAUDE_CONFIG_DIR` for this agent, for example a second account. `default` removes it. See [`examples/agents/second-account.conf`](../examples/agents/second-account.conf) |
| `--autostart` | Set `autostart=1` |
| `--remote-control` / `--no-remote-control` | Start this agent with Remote Control every time, or never; the choice is saved. Not given: the settings decide (see [add / set](#add--set)). With `--once` it applies to this session only |

- A new ID is registered with the directory and, if ttyd is asked for, the port. The port is saved so that the URL stays the same.
- When ttyd is started without a password of its own on an interface other than loopback, `open` and `start` show the same warning as the `ttyd` command, once per run (see [ttyd](#ttyd)).
- `--mode` is not an option of `open`; using it gives an error that names `--resume`, `--continue` and `set <id> --mode`.
- A registered ID uses its saved settings. If you pass `--dir`, `--port`, `--with-ttyd`/`--without-ttyd`, `--claude-config-dir`, `--autostart` or `--remote-control`/`--no-remote-control`, the new value is saved and reported.
- `open` starts a **new conversation** unless you pass `--resume` or `--continue`. These two flags affect this launch only; what `start` does is set with `--mode` (see below).
- If the agent is already running, `open` reports it and does nothing.

## add / set

```bash
launch_claude add coder --dir ~/work/repo --port 7683 --mode continue --autostart
launch_claude set coder --no-autostart
launch_claude set coder --mode resume
```

Options: `--dir <path>`, `--port <n>`, `--with-ttyd` / `--without-ttyd`, `--claude-config-dir <path>`, `--mode new|resume|continue`, `--autostart` / `--no-autostart`, `--remote-control` / `--no-remote-control` / `--default-remote-control`.

`--remote-control` and `--no-remote-control` save, for this agent, whether it is started with Remote Control; `--default-remote-control` removes the saved choice, so that the global settings decide again. For an account that cannot use Remote Control at all, name its Claude config directory once in the global settings instead (`remote_control_disabled = ~/.claude-work`): every agent that uses this directory is then started without Remote Control, with no option needed. The first of these that is set decides: the environment variable `REMOTE_CONTROL`, the agent's own setting, `remote_control_disabled` (if it lists the agent's Claude config directory: no; several directories are separated by `:`, and the default account is named `~/.claude`), the global `remote_control`.

## start

- You must name the targets: IDs or `--autostart`. `start` alone is an error.
- Agents that are already running are skipped.
- If the saved directory no longer exists, the agent is skipped with a warning (there is no fallback to `$HOME`).
- The saved ttyd port must be free; ports held by other programs are never killed. On a machine shared with other users, give each user a different `port_min`–`port_max` range ([`examples/config.shared-machine`](../examples/config.shared-machine)).

## ttyd

Opens a ttyd for an agent that is already running, without restarting claude, and closes it again.

```bash
launch_claude ttyd review              # open; prints the URL
launch_claude ttyd review --port 7720  # open on this port
launch_claude ttyd review --off        # close; the agent keeps running
```

- The port is `--port`, else the port saved for the agent, else the first free port in the range.
- This is temporary: the saved setting is not changed, so the next `start` follows `ttyd = 0/1` as before. To always serve an agent, use `set <id> --with-ttyd`.
- It stays open until you close it or stop the agent. If ttyd is started without a password of its own (`TTYD_CREDENTIAL` / `ttyd_credential`) on a non-loopback interface, a warning is shown. The tool cannot see a proxy, VPN or firewall in front of the port; if you have one, turn the warning off with `ttyd_warning = 0`.
- Works for `--once` sessions too.

A ttyd is only reported as open when this tool's own ttyd is listening on the port. If the port is taken by another program or user, you get an error instead of a URL.

## attach

- `attach <id>` puts your terminal into the tmux session of a running agent. Leave it with `Ctrl-b d`; the agent keeps running.
- Without an ID it goes to the only running session. With several running, it lists them and stops.
- Run inside tmux, it switches the tmux client to that session instead of starting one tmux inside another.
- It does not start anything: for a stopped agent it names the `start` command.
- It needs a terminal. A program without one, such as an AI assistant running commands, gets an error.

## completion

`completion bash` prints a completion script for bash. Load it from `~/.bashrc` with `eval "$(launch_claude completion bash)"`. Or, if the `bash-completion` package is installed, save it as `~/.local/share/bash-completion/completions/launch_claude` and run that again after every update of the tool (see [Install](../README.md#install)). It completes commands, options, the values of `--mode`, directories after `--dir`, and IDs. For the IDs it calls `launch_claude completion ids running|stopped|registered`, which prints one ID per line. Only bash is supported.

## stop / restart / forget

- `stop <id>...` stops tmux and ttyd for those agents. `stop --all` stops everything this tool started, including `--once` sessions. Registrations are kept. `stop` alone stops nothing: it lists what is running and asks for IDs or `--all`. `down` is a short name for `stop`.
- Only sessions that this tool started are stopped. It marks them with the tmux option `@launch_claude`. Your other tmux sessions are not touched, also not one that happens to have the name of a registered ID: naming it gives a warning.
- The session that `stop` is run in is not stopped, so that a command typed in a session (by you or by Claude Code) does not end that session by accident. `stop --all` stops the others and says which one it kept; `stop <id>` with the ID of that session is an error and stops nothing. To stop it as well, run the command from another terminal or add `--stop-own-session`. The session is recognised by the `TMUX` and `TMUX_PANE` variables that tmux sets.
- `restart <id>...` stops each of those agents and starts it again with its saved settings and mode: a `continue` agent returns to its conversation, a `new` agent gets a new one. An agent that was not running is just started. Only registered agents can be restarted, and never the session the command is run in: do that from another terminal. Everything is checked first, and nothing is stopped when one of the agents could not be started again: an unknown ID, a work directory that is gone, a missing `ttyd` for an agent that uses it, or a `continue` agent whose directory another running agent uses. If a start still fails after the stop, the exit status is 1 and a warning names the agent that stayed stopped; the other agents are restarted all the same.
- `forget <id>` deletes the registration and its state. Stop the agent first.

## list

```
ID       STATUS   ACCESS                   DIR      MODE      AUTO  LAST
coder    stopped  -                        ~/repo   continue  *     11/16 18:30
review   stopped  -                        ~/repo   new       -     11/15 10:12
writer   running  http://192.0.2.10:7682   ~/docs   continue  *     11/17 09:00
once-1   running  tmux only (once)         ~/tmp    -         -     11/17 14:00
```

Registered agents and running `--once` sessions appear in one table. `--running` shows only running sessions, `--autostart` only agents with `autostart=1`. A directory that no longer exists is marked `(!)`.

`list --login` shows the Claude Code accounts instead, one row for each Claude config directory that a registered agent uses:

```
ACCOUNT          LOGIN         EXPIRES                     AGENTS
~/.claude        ok            2027-02-14 09:30 (41 days)  coder, writer
~/.claude-work   expires soon  2027-01-07 17:15 (3 days)   review
~/.claude-old    logged out    -                           archive
```

- The values come from `claude auth status`, run once for each account. `LOGIN` is `ok`, `expires soon` (within `login_warning_days`), `expired`, `logged out`, or `unknown` when Claude Code gives no answer (no `claude` on `PATH`, or a Claude Code without that command). `EXPIRES` is `-` when Claude Code names no time, as for a login with an API key.
- The exit status is 1 when an account is logged out or its login has expired, so the command can be used in a script. `--running` and `--autostart` narrow the agents that are looked at.
- The same check runs before every start: `open`, `start` and `restart` print a warning, once for each account, when the login expires within `login_warning_days` (default 7) or the account is logged out. The session is started all the same. Under cron the warning goes wherever cron sends output, so look at `list --login` from time to time.
- Whether Claude Code moves the expiry time forward while a login is in use has not been checked. To renew a login, run `claude auth login`, with `CLAUDE_CONFIG_DIR=<dir>` in front for an account other than the default one.

## Conversation modes

| Mode | What is started |
|---|---|
| `new` (default) | A new conversation named after the ID (`claude --session-id <uuid> --name <id>`). The UUID is remembered |
| `resume` | The remembered conversation (`claude --resume <uuid>`), if its transcript still exists. Otherwise a new conversation is started and this is reported |
| `continue` | The latest conversation in the work directory (`claude --continue`), named `<id>`. A new one if there is none |

`resume` refers to the conversation this tool last started in `new` mode for that ID. Conversations are never resumed by name.

## Autostart

There are no profiles and no `all`. "Start this after a reboot" is expressed by one flag per agent:

```bash
launch_claude set writer --autostart      # include
launch_claude set writer --no-autostart   # exclude
launch_claude list --autostart            # what will start
launch_claude start --autostart           # start them now (this is what cron runs)
```

For an ad-hoc combination, list the IDs: `launch_claude start writer coder`. An agent registered by `open` has `autostart=0` unless you pass `--autostart`.

ttyd and autostart are independent settings. An agent without ttyd (tmux only, the default) is autostarted like any other.

```bash
launch_claude open --autostart myproj   # a new agent
launch_claude set myproj --autostart    # a registered agent
```

After a reboot only the tmux session is started and no port is used. Remote Control is still turned on, since it does not depend on ttyd. To see the terminal, use `tmux attach -t myproj`, or open a ttyd for a while with `launch_claude ttyd myproj`. A saved port is kept while ttyd is off, so switching back with `--with-ttyd` gives the same URL.


## Notes

- A login lasted about 3–4 weeks in the author's environment. When it expires, Remote Control disconnects with `OAuth token unavailable`.
  - Run `claude auth login` again with the same `CLAUDE_CONFIG_DIR`.
  - If a running session does not pick up the new credentials, `stop` and `start` it.
- If copying from the screen is difficult, use tmux copy mode or `tmux capture-pane -p -J`.
- The name and Remote Control are given on the command line (`claude --name <id> --remote-control <id>`); nothing is typed into the session after it has started. A Claude Code without the `--remote-control` option (see `claude --help`) does not start this way: update it, or turn Remote Control off for the agent.
- A session counts as ready when `? for shortcuts` or `shift+tab to cycle` appears on the screen (up to 60 seconds). If the wait fails, the warning includes the last 10 lines of the screen; check whether these texts still match your Claude Code version.
- The command is typed into the default shell of tmux and uses `VAR=value command` and `||`, so a POSIX-like shell (bash, zsh, sh, ...) is expected.
- Started from cron, tmux takes its default shell from cron's `SHELL`, normally `/bin/sh`, and runs it as a login shell: it reads `~/.profile`, not `~/.bashrc`. `claude` must be found on the `PATH` that results: cron's `PATH`, which the shell inherits, plus what `~/.profile` adds. On a system without a `~/.profile` that adds the directory of `claude` (RHEL keeps `PATH` in `~/.bashrc`), put that directory into a `PATH=...` line in the crontab. `tmux` and `ttyd` are started by the tool itself and must be on cron's own `PATH`; if one is missing, the error says so.
