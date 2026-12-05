---
description: Create a sandbox VM for coding agents: an isolated Ubuntu cloud-image VM in VirtualProg with the user's choice of Claude Code, OpenAI Codex CLI and GitHub Copilot CLI installed, then give the user the SSH command to connect; optionally pushes a git repository into it. Use when the user wants a VM sandbox to run a coding agent in.
argument-hint: "[sandbox name]"
---

# VirtualProgCodingSandbox

Create an Ubuntu VM that is ready for the coding agents the user picks, then hand it over. The
skill's job ends with the SSH command: the user connects, signs the agent in and works from
there. If the user asks, it also pushes a git repository in. Don't run the agents, give them
tasks, merge their work back or drive the VM's screen.

Uses the `virtualprog` MCP tools (`vm_list`, `vm_manage`, `vm_config_device`, `vm_power`,
`vm_query`, `ssh_keys`). If they aren't available, tell the user to add the MCP server
(`claude mcp add virtualprog -- /path/to/vpvm mcp --mode full`) and stop.
Background: [Coding Agents in a VM](https://makeprog.com/Products/VirtualProg/help/codingagents.html).

## 1. Ask

Ask the user with AskUserQuestion (at most 4 questions per call, so put extra packages and
the repository in a second call; offer the defaults as options, "Other" lets them type):

- **Sandbox name** (default `claude-sandbox`; use the skill argument if given). Check `vm_list`:
  it must not exist yet.
- **Username** (default `dev`).
- **Coding agents** (multiSelect; at least one): **Claude Code**, **OpenAI Codex CLI**,
  **GitHub Copilot CLI**.
- **Sign-in method**: **VirtualProg SSH key** (recommended: VirtualProg's default key, kept in
  Tools ▸ SSH Keys; nothing secret passes through the chat) or **Password**.
- Optionally, **extra packages** for their project (for example `golang`, `default-jdk`).
- **Push a repository into the sandbox?** **No**, **Current repo** (show its path; offer it
  only if the working directory is in a git repo) or **Other path**.

If a repository is chosen, check it with `git -C <repo> rev-parse --show-toplevel` and note
its branch (`git -C <repo> branch --show-current`; `main` if detached). Only commits are
pushed: if `git -C <repo> status --short` shows changes, tell the user they stay on the Mac
unless they commit first. Ignored files such as `.env` stay out, but committed ones go in: if
`git -C <repo> ls-files | grep -iE '(^|/)(\.env|.*\.pem|.*\.key|id_rsa|id_ed25519|credentials)'`
lists anything, show it and ask before pushing.

Then, depending on the sign-in method:

**VirtualProg SSH key**
1. `ssh_keys list`. If there's no `ssh_keys` tool, VirtualProg is older than 2.24: ask the
   user to update it, or to choose Password, and stop until then.
2. If no key is marked default, `ssh_keys create` (it becomes the default, named
   `VirtualProg`). VirtualProg makes and keeps the key; Claude Code never writes or reads it.
3. Note the default key's `privateKeyPath` as `<key>`. If it's missing, VirtualProg runs on
   another Mac: say this skill needs it on this Mac, and stop.

**Password**
1. VirtualProg takes the password only in the create call, and the MCP server offers
   `vm_manage`'s `password` parameter only with `--allow-secrets` (load the schema with
   ToolSearch if deferred). If it's missing, check `claude mcp get virtualprog`: when its
   arguments already include `--allow-secrets`, the session's schema is just stale (it
   doesn't refresh after `/mcp`), so pass `password` anyway. Otherwise tell the user to re-add
   the server with `--allow-secrets` (keeping their other options) and reconnect it with
   `/mcp`, or to choose SSH key instead, and stop until then. If the create call then refuses
   the password, ask the user to restart Claude Code.
2. Ask for the password (AskUserQuestion, typed via "Other"). Tell them to pick one used only
   for this sandbox, since it passes through this chat. Always ask, even if a password
   appeared earlier in the conversation; never reuse one.

## 2. Create the VM

1. Build the User Data (replace `<extra packages>`, or drop that line):

   ```yaml
   #cloud-config
   package_update: true
   packages:
     - git
     - curl
     - build-essential
     - tmux
     - ripgrep
     - nodejs
     - npm
     - python3-pip
     - python3-venv
     - <extra packages>
   runcmd:
     - <one line per chosen agent, from the table below>
     - <repository lines, if a repository is pushed>
   ```

   | Agent | runcmd line | Command |
   |---|---|---|
   | Claude Code | `npm install -g @anthropic-ai/claude-code` | `claude` |
   | OpenAI Codex CLI | `npm install -g @openai/codex` | `codex` |
   | GitHub Copilot CLI | `npm install -g @github/copilot` | `copilot` |

   All three need Node.js 22 or later; the Ubuntu cloud image's `nodejs` package is new
   enough.

   If a repository is pushed, add these lines, replacing `<username>`, `<name>` (spaces
   removed) and `<branch>`.
   They create an empty repository the Mac can push into, and give the agents a git identity
   for their commits:

   ```yaml
     - sudo -u <username> git config --global user.name "<username> (<name>)"
     - sudo -u <username> git config --global user.email "<username>@<name>.invalid"
     - sudo -u <username> git init -q -b <branch> /home/<username>/project
     - sudo -u <username> git -C /home/<username>/project config receive.denyCurrentBranch updateInstead
   ```

2. `vm_manage create` with `image: "ubuntu-cloud"`, `vm: <name>`, `user: <username>`,
   `user_data`, `cpu: 4`, `memory: 8192`, `disk: 40`, `headless: true`. VirtualProg adds its
   default SSH key by itself. With Password, also pass `password` and `no_default_key: true`;
   the password is encrypted before it's sent and turns on SSH password sign-in. Never put the
   password in the User Data.
3. The VM is created stopped. Isolate it before the first start (no clipboard, file copy,
   shared folders or USB; the network stays NAT so the agents can reach their models):
   `vm_config_device isolate` with `vm: <name>`.
4. `vm_power start`, then `vm_query ready` with `wait: 120`, repeated until `ready` (the
   first start downloads and installs packages, usually 1–3 minutes). On `error`, show
   `vm_query cloud_init_logs` and stop.

## 3. Push the repository (only if chosen)

1. Add a remote named `sandbox` (or `sandbox-<name>` if `sandbox` exists, see
   `git -C <repo> remote`):
   `git -C <repo> remote add <remote> ssh://<username>@<ip>/home/<username>/project`
2. Push:
   - **VirtualProg SSH key:** push it yourself, and set the key for this remote only, so later
     fetches and pushes use it too:

     ```bash
     git -C <repo> config remote.<remote>.sshCommand 'ssh -i "<key>" -o IdentitiesOnly=yes'
     GIT_SSH_COMMAND='ssh -i "<key>" -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new' \
       git -C <repo> push <remote> HEAD:<branch>
     ```
   - **Password:** ssh reads it from the terminal, so pass it through a throwaway askpass
     script in a private temporary folder (the session's scratchpad if there is one, else
     `mktemp -d`; never in the repo), and delete the script right after:

     ```bash
     A=<temp folder>/askpass.sh
     printf '#!/bin/sh\nprintf "%%s\\n" "$SANDBOX_PW"\n' > "$A"; chmod 700 "$A"
     SANDBOX_PW='<password>' SSH_ASKPASS="$A" SSH_ASKPASS_REQUIRE=force \
       GIT_SSH_COMMAND="ssh -o StrictHostKeyChecking=accept-new -o PubkeyAuthentication=no" \
       git -C <repo> push <remote> HEAD:<branch>
     rm -f "$A"
     ```

     The script holds no password; it prints `$SANDBOX_PW`. In `'<password>'`, write each `'`
     as `'\''`.

     If that fails, give the user `git -C <repo> push <remote> HEAD:<branch>` to run in a
     terminal, where they type the password themselves.
3. If ssh reports that the host key changed (a new VM got an IP an old one had), ask before
   running `ssh-keygen -R <ip>`, and mention that it replaces `~/.ssh/known_hosts.old`.

## 4. Hand over

Get the IP from the `ready` result (or `vm_query ip`) and tell the user:

```bash
ssh -i "<key>" <username>@<ip>
```

(with Password, just `ssh <username>@<ip>`), then the command of each agent they chose
(`claude`, `codex`, `copilot`). `vpvm ssh <name>` and the SSH terminal in VirtualProg's VM
window sign in with the key too, with no `-i`.

Add in a few lines:
- Sign each agent in inside the VM, on first run: Claude Code with an Anthropic account or
  API key, Codex with a ChatGPT account or OpenAI API key, Copilot with a GitHub account that
  has Copilot (`/login`). A separate API key with a spending limit is safest.
- With a pushed repository: `cd ~/project` before starting the agent, and ask the agent to
  commit its work on a branch (for example `agent/<task>`). To bring it back, on the Mac:
  `git -C <repo> fetch <remote>`, then `git -C <repo> log --stat <branch>..<remote>/agent/<task>`.
  Fetching runs nothing; before building or merging, review changes to build scripts, CI,
  dependencies and agent settings (`.claude/`, `CLAUDE.md`, `AGENTS.md`, `.mcp.json`), since
  those run on the Mac. If the VM's IP changes, `git -C <repo> remote set-url <remote> …`.
- Without one: to get code in, clone it in the VM or push from the Mac with git (as above);
  don't copy `.env` files or personal SSH keys in.
- Running without approval prompts is reasonable here, since the VM is the sandbox:
  `claude --dangerously-skip-permissions`, `codex --dangerously-bypass-approvals-and-sandbox`,
  `copilot --allow-all-tools`. Only mention the agents they chose.
- Before risky runs, shut the VM down and take a checkpoint so it can be rolled back.
