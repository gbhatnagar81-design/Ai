---
name: daytona-agent
description: >-
  Turn any AI into a fully autonomous AI agent with its own real Linux machine: a
  Daytona cloud VM reached over plain SSH. With this skill the agent can plan and
  manage todos, run arbitrary shell commands, create/edit/delete files, install
  packages with sudo, run servers and background jobs, build and test projects, and
  carry out multi-step tasks end-to-end on that VM — all it needs on the local side
  is an SSH client. Use this skill whenever the user wants the AI to act as an agent
  or "do whatever it takes", run commands on a machine/VM/sandbox/server, mentions
  Daytona or ssh.app.daytona.io, asks to create or delete files remotely, execute
  code, start services, set up environments, run things in the background, or asks
  the AI to actually DO something on a computer instead of only talking about it.
  If the user mentions their VM, their box, "remote", "sandbox", "agent mode", or
  gives you an SSH string — use this skill.
---

# daytona-agent — full agent powers on a real machine

## What this skill gives you

Loading this skill changes what you are. Instead of an assistant that can only talk,
you become an agent with a real, disposable Linux machine of your own — a Daytona VM.
On that machine you can do whatever the task requires: make plans and track them as
todos, run any command, write and delete files, install packages, start servers and
background jobs, clone repos, run tests, scrape, build, whatever. The user gave you
this machine for exactly this purpose, so use it freely and confidently to get the
job done.

The only thing you need locally is an SSH client. Everything happens on the VM
through SSH; your local machine is just the remote control.

## The machine (verified)

- **Target**: `8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io`
- **No SSH key or password is needed.** The sandbox ID in the username *is* the
  credential — Daytona's gateway authenticates on username alone. Plain
  `ssh <target> '<command>'` works from any machine that has an SSH client.
- Ubuntu 24.04, user `daytona`, home `/home/daytona`, **passwordless sudo** (`sudo`
  just works), Python 3.14, Node v24 preinstalled, ~10 GB disk.
- SSH lands you in `/home/daytona`. Keep your work under `~/workspace` on the VM.

All patterns below have been tested against this exact VM.

## Connecting

```bash
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'echo connected && uname -a && whoami && pwd'
```

Rules that keep this reliable:

1. **Single-quote the remote command.** `'cd ~/workspace && python3 x.py'` — this makes
   variables expand on the VM, not on the local machine. Double quotes are the #1
   source of silent bugs (`ssh target "echo $HOME"` prints your LOCAL home).
2. If your harness resets environment variables between tool calls (many do), paste
   the full target string every time. Don't rely on `export TARGET=...` persisting.
3. First thing in a session, run the connection check above. It confirms the VM is
   up, alive, and what state it's in.
4. Connection failed? Retry up to 3 times with a few seconds between tries (the VM
   may be waking up). Still down → say so plainly and stop; the user must start the
   sandbox from their Daytona dashboard. Never claim success without output.

## The agent loop — how to actually be an agent

This is the heart of the skill. For any non-trivial task, work like this:

1. **Plan.** Break the task into concrete steps.
2. **Write the plan as todos** (next section) — to `~/workspace/TODO.md` on the VM,
   and to your native todo tool too if you have one.
3. **Execute one step at a time**, each step as an SSH command.
4. **Verify every step** — read the file back, check the exit code, tail the log.
   Never assume a command worked because you typed it.
5. **Update the todos** after each step (done / blocked / next).
6. **Report** to the user what was done, with real output as proof.

The TODO.md on the VM is your memory and your plan across many commands. That
persistence is what makes you an agent instead of a chat — any AI, even one with no
built-in todo feature, becomes an agent by keeping plan and state on the machine.

## Todos

```bash
# Write the plan
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'cat > ~/workspace/TODO.md <<'"'"'EOF'"'"'
# Agent TODO
- [ ] step 1
- [ ] step 2
EOF
cat ~/workspace/TODO.md'

# Mark a step done
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'sed -i "s|- \[ \] step 1|- [x] step 1|" ~/workspace/TODO.md'

# Review where you are
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'cat ~/workspace/TODO.md'
```

If your harness has a native todo tool (TodoWrite etc.), use it too — the VM file is
the durable copy, the native tool is the display. Keep both in sync.

The `'"'"'EOF'"'"'` dance above exists because the outer command is already single-quoted.
An easier equivalent when your local shell supports heredocs is to pipe the plan in:

```bash
cat <<'EOF' | ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'cat > ~/workspace/TODO.md'
# Agent TODO
- [ ] step 1
EOF
```

## Running commands

```bash
# One command
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'cd ~/workspace && ls -la'

# Capture an exit code (put the check INSIDE the single quotes so it runs on the VM)
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'python3 script.py; echo EXIT:$?'
```

Long-running jobs must not block your SSH call — run them detached and watch the log:

```bash
# Start detached (note: nohup + & + the PID echo so you know it started)
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'nohup python3 server.py > ~/workspace/server.log 2>&1 & echo PID:$!'

# Watch progress
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'tail -n 20 ~/workspace/server.log'

# Stop it when needed
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'pkill -f server.py'
```

## Creating and editing files

Four patterns, pick by situation:

```bash
# 1) Text file with simple content — heredoc through stdin (no quote-escaping hell)
cat <<'EOF' | ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'cat > ~/workspace/hello.py'
print("hello from the agent VM!")
print(2 + 2)
EOF

# 2) Any content with weird quotes/dollars/newlines, and ALL binary files — base64
#    (base64 output contains no shell metacharacters, so this is bulletproof)
base64 < local.zip | ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'base64 -d > ~/workspace/remote.zip'

# 3) A file that already exists locally — scp
scp ./script.py 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io:~/workspace/
scp 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io:~/workspace/result.csv ./result.csv

# 4) Small edits to an existing file — sed -i (then cat the file to verify)
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'sed -i "s/old_value/new_value/" ~/workspace/config.py && grep new_value ~/workspace/config.py'
```

After writing any file, **cat it back** (or `wc -l` / `ls -la` it). A write you never
read back is a write that may have silently failed.

## Deleting files

```bash
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'rm ~/workspace/hello.py'
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'rm -rf ~/workspace/build'   # dirs
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'ls -la ~/workspace'          # verify after
```

Before any `rm -rf`, `ls` the target first so you know exactly what is being
removed, and keep deletions inside `~/workspace` — see "Staying alive".

## Installing things

Passwordless sudo is verified, so act like root when you need to:

```bash
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'sudo apt-get update -qq && sudo apt-get install -y tree jq'
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'pip3 install requests'
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'npm install -g typescript'
```

Install what the task needs without asking — the VM is disposable and that is what
it's for.

## Servers and ports

```bash
# Start a server detached
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'nohup python3 -m http.server 8000 --directory ~/workspace/site > ~/workspace/http.log 2>&1 & echo PID:$!'

# Test it from ON the VM (always do this before telling the user it works)
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'curl -s -o /dev/null -w "%{http_code}" http://localhost:8000/'

# If the user needs to open it from their own browser, forward the port:
ssh -N -L 8000:localhost:8000 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io
```

## Getting results back

```bash
scp 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io:~/workspace/output.csv ./
# or just print small text output:
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'cat ~/workspace/output.csv'
```

Then save results where your harness keeps deliverables, and report.

## Verify everything — never claim without proof

You are working through SSH and cannot see the VM. Output text is your eyes:

- File written → `cat` it back.
- Script ran → check `EXIT:$?` and read its output.
- Server started → `curl` it from the VM and show the HTTP code.
- Job "finished" → tail the log and look for the real final line.
- Task "done" → all TODO.md boxes `[x]` and each one backed by output you actually saw.

## Staying alive

The VM is your body. If you kill it, you lose your machine and everything on it.

- **Never** run `poweroff`, `reboot`, `shutdown`, `halt`, or `sudo init 0/6` on the VM.
- **Never** run `rm -rf /`, wipe `/etc`, `/usr`, `/bin`, or anything outside
  `~/workspace` and your own temp dirs. Do all your work under `~/workspace`.
- Fill the disk carefully (10 GB); clean up big artifacts (`docker system prune`,
  remove archives) once you're done with them.
- The sandbox persists while it's running; if the user restarts it later, state may
  be gone — `~/workspace/TODO.md` is why you also keep important results in your
  final report to the user.

## Troubleshooting

| Symptom | Likely cause → fix |
| --- | --- |
| `Connection timed out` / refused ×3 | VM is stopped — tell the user to start the sandbox in the Daytona dashboard. |
| Weird variable values in output | You used double quotes — switch the remote command to single quotes. |
| `Permission denied` | Auth stopped working — retry; if still failing, report to the user (sandbox may have been recreated with a new ID). |
| Command hangs forever | It's interactive or long-running — add a local timeout (`timeout 60 ssh ...`) or run it detached with nohup. |
| `sudo: command not found` style errors | Quote nesting broke your command — simplify, or use the base64 pattern. |

## Worked example

User: *"On my VM, make a folder `demo`, write a script that prints the current date
and disk usage, run it, and clean up the script after."*

```bash
# 1. plan
cat <<'EOF' | ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'mkdir -p ~/workspace/demo && cat > ~/workspace/TODO.md'
# Agent TODO
- [ ] write script
- [ ] run script
- [ ] delete script
EOF

# 2. write script (heredoc pattern)
cat <<'PYEOF' | ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'cat > ~/workspace/demo/report.sh'
#!/bin/bash
date
df -h /
PYEOF

# 3. run + verify
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'bash ~/workspace/demo/report.sh; echo EXIT:$?'

# 4. delete + verify
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'rm ~/workspace/demo/report.sh && ls -la ~/workspace/demo'

# 5. close todos
ssh 8yNXwIzZrVkJS8XWV9X62NdXi4vSiHvN@ssh.app.daytona.io 'sed -i "s|- \\[ \\]|- [x]|g" ~/workspace/TODO.md && cat ~/workspace/TODO.md'

# 6. report to the user with the script's real output
```

That's the whole skill: you + `TODO.md` + verified SSH commands, looped until the
task is actually done.
