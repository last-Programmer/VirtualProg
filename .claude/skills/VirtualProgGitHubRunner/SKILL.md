---
description: Set up self-hosted GitHub Actions runners in VirtualProg that run every job in a fresh, throwaway Linux VM: an Ubuntu base VM with the runner, Docker and build tools (optional Rosetta for linux/amd64), a checkpoint, and a launchd agent on the Mac that keeps a linked clone ready per runner slot, registers it with a single-use GitHub token, and deletes it after its one job. Use when the user wants GitHub Actions on their Mac, self-hosted or ephemeral runners, or CI jobs in VMs.
argument-hint: "[runner name]"
---

# VirtualProgGitHubRunner

Set up **self-hosted GitHub Actions runners** for a repository or organization where **every
job runs in a brand-new Linux VM** on the Mac, which is deleted as soon as the job ends. Jobs
never see each other's files, Docker images, caches or secrets, the same as GitHub's own hosted
runners, but on the user's hardware and with no per-minute charge. The skill's job ends with
the runners online in GitHub and a clear summary. Don't change the user's workflows or push to
their repositories; give them the line to add.

Uses the `virtualprog` MCP tools (`vm_list`, `vm_manage`, `vm_config_set`, `vm_power`,
`vm_query`, `checkpoint_manage`, `checkpoint_query`; load their schemas with ToolSearch if
they're deferred), the GitHub CLI `gh`, and the script `vp-github-runner` in this skill's
folder (its base directory).
Background: [Cloud Images](https://makeprog.com/Products/VirtualProg/help/cloudimages.html#a-github-actions-runner).

**How it fits together.**

1. **Base VM** `<name>-base`: Ubuntu with the GitHub Actions runner, Docker and common build
   tools, installed once by cloud-init. It's never registered with GitHub and stays shut down.
2. **Checkpoint** `ready` of the base VM: the state every job starts from.
3. **Job VMs** `<name>-job-1` … `<name>-job-N`, one per runner slot: linked clones of
   `ready`. A clone shares the base's disk and is ready in about 20 seconds.
4. **The runner service** on the Mac (a launchd agent running `vp-github-runner`) keeps each
   slot filled. For each slot it:
   - asks GitHub for a single-use **just-in-time** runner registration, using the Mac's `gh`
     sign-in;
   - makes a linked clone and starts it;
   - hands the registration to the VM over SSH;
   - waits while the runner takes one job (the runner then exits and the VM powers off);
   - deletes the VM and starts over.

   No long-lived GitHub token is ever stored in a VM.

Linked clones and checkpoints need **macOS 27**. Job VMs use VirtualProg's default shared
network (NAT): they reach the internet and the Mac. Each slot gives its VMs the same MAC
address, so they reuse one DHCP lease instead of using up the Mac's address pool.

**Talking to the user.** Before each phase, say in one line what's happening and roughly how
long it takes. Don't paste raw tool output; summarise it. Never print the private key or a
runner registration (`encoded_jit_config`).

## 1. Check the Mac

Stop with a short, actionable message if a required check fails:

- **MCP server:** if the `virtualprog` tools aren't available, tell the user to connect
  VirtualProg's command-line tool, then restart Claude Code:
  `claude mcp add virtualprog -- /path/to/vpvm mcp --mode full`
  (see [MCP Server](https://makeprog.com/Products/VirtualProg/help/mcp_server.html)).
- **vpvm path:** the runner service calls `vpvm` directly. Take the path from the `Command:`
  line of `claude mcp get virtualprog`. If its arguments include `--server` or `--profile`
  (VirtualProg on another Mac), stop: the runner service only drives VirtualProg on this Mac.
- **CLI server:** `"<vpvm>" list --format json | jq -e .vms >/dev/null` must succeed. If it
  says to enable the CLI server, tell the user: **VirtualProg → Settings → CLI → Enable CLI
  Server**.
- **macOS 27 or later** (`sw_vers -productVersion`): linked clones and checkpoints need it.
- **GitHub CLI:** `command -v gh` (else `brew install gh`) and `gh auth status` (signed in;
  note the account and the token scopes).
- **jq:** `command -v jq` (part of macOS 15 and later; else `brew install jq`).
- **Memory and cores** (`sysctl -n hw.memsize hw.ncpu`) for the size and slot questions.
- **Rosetta** (only matters if the user wants it): `/usr/bin/arch -x86_64 /usr/bin/true`.
- **SSH key folder** (`<keydir>`, normally `~/.ssh`): the skill keeps a key there that's
  used only for these VMs. Check that Claude Code can write it, before anything is created:
  `mkdir -p ~/.ssh && chmod 700 ~/.ssh && : > ~/.ssh/.vp-write-test && rm ~/.ssh/.vp-write-test`.
  If that fails (the user declined the permission prompt, or a sandbox or deny rule blocks
  `~/.ssh`), follow [SSH key folder](#ssh-key-folder) before going on.

## 2. Ask

Ask with AskUserQuestion, in one call (offer the defaults first; "Other" lets them type):

- **Where the runners serve**:
  - **A repository** (default): `owner/repo`. Offer the current folder's GitHub repository
    (`gh repo view --json nameWithOwner -q .nameWithOwner`) if there is one.
  - **An organization**: every repository in it that the runner group allows.
- **Name** (default `gh-runner`; use the skill argument if given). Lowercase letters, digits
  and `-` only, starting with a letter. It names the VMs, the SSH key, the settings folder and
  the runners in GitHub (`<name>-<slot>-<time>`). It also becomes a runner label, so a
  workflow can pick this runner set by name.
- **Size of each job VM**:

  | Size | CPU | Memory | Disk |
  |---|---|---|---|
  | **Small** | 2 | 4 GB | 40 GB |
  | **Medium** (default) | 4 | 8 GB | 80 GB |
  | **Large** | 8 | 16 GB | 160 GB |

  The disk is dynamic and job VMs share the base's disk, so each job only adds what it writes.
- **Runner slots** (how many jobs run at the same time): **1**, **2** (default) or **3**.
  Every slot keeps one VM running, also while it waits for a job, so the slots together use
  slots × memory. Leave out choices where that's more than about 60% of the Mac's memory, or
  where slots × CPU is more than the Mac's cores.

Then a second call:

- **Intel (amd64) containers**: **Rosetta** (default; `docker run --platform linux/amd64`
  works at near-native speed) or **Arm only**. If Rosetta isn't installed on the Mac, say it
  needs `softwareupdate --install-rosetta --agree-to-license`, which the user runs
  themselves. The runner itself and plain workflow steps are always arm64.

Then check, and stop or ask again if something doesn't fit:

- **Repository:**
  `gh api repos/<owner>/<repo> --jq '{visibility, admin: .permissions.admin}'`.
  - `admin` must be `true`: registering runners needs admin rights on the repository.
  - If `visibility` is `public`, **don't set it up**. Explain that anyone can open a pull
    request from a fork, and GitHub then runs its workflow on these runners, which means
    running a stranger's code on this Mac and its network. GitHub advises never to use
    self-hosted runners with public repositories. Offer a private repository or an
    organization instead.
- **Organization:**
  - The token needs the `admin:org` scope (see the scopes in `gh auth status`). If it's
    missing, the user runs `gh auth refresh -h github.com -s admin:org` in their own Terminal
    (it asks for a browser sign-in, so it doesn't work from Claude's shell).
  - Then check
    `gh api orgs/<org>/actions/runner-groups --jq '.runner_groups[] | select(.default) | {id, allows_public_repositories}'`.
    Use that `id` as the runner group.
  - If `allows_public_repositories` is `true`, warn as above and ask whether to go on.
- **Names:** `vm_list` has no `<name>-base` and no `<name>-job-…`, and
  `~/Library/Application Support/VirtualProgGitHubRunner/<name>` doesn't exist.

## 3. Confirm

Show a short plan and ask to go ahead (AskUserQuestion: **Set it up** / **Change something** /
**Cancel**):

- where the runners serve, with their labels:
  `self-hosted, linux, arm64, virtualprog, <name>`;
- the base VM `<name>-base`: CPU, memory, disk; Rosetta on or off; what it holds: the Actions
  runner, Docker with Compose and Buildx, git, build-essential, Python 3, curl, jq, zip;
- the job VMs: `<slots>` slots, each a fresh linked clone per job, using up to
  `<slots × memory>` of memory while the runner service runs;
- the changes on the Mac:
  - a new SSH key `<keydir>/id_ed25519_<name>`, used only for these VMs;
  - the runner service: the script and settings in
    `~/Library/Application Support/VirtualProgGitHubRunner/`, the launchd agent
    `~/Library/LaunchAgents/com.makeprog.virtualprog.github-runner.<name>.plist` (starts at
    login, runs while VirtualProg is open), and the log in
    `~/Library/Logs/VirtualProgGitHubRunner/<name>.log`;
- the time: usually 5–10 minutes, most of it the base VM installing packages.

## 4. SSH key

If `<keydir>/id_ed25519_<name>` exists (a re-run for the same name), reuse it. Otherwise:

```bash
mkdir -p <keydir> && chmod 700 <keydir>
ssh-keygen -t ed25519 -N '' -C "vp-<name>" -f <keydir>/id_ed25519_<name>
```

Read `<keydir>/id_ed25519_<name>.pub` for `ssh_key`. The VM account is `runner`.

## 5. Create the base VM

1. Build the User Data. If Rosetta was chosen, merge in the Rosetta parts below: its
   `write_files` entries into the `write_files` list, and its `runcmd` lines at the end of
   `runcmd`.

   ```yaml
   #cloud-config
   write_files:
     - path: /usr/local/sbin/vp-runner-install
       permissions: "0755"
       content: |
         #!/bin/bash
         # Installs the GitHub Actions runner and the build tools once. Linked clones run
         # cloud-init again (new instance-id), so this skips everything when it has run.
         set -euo pipefail
         [ -f /var/lib/vp-runner/installed ] && exit 0
         export DEBIAN_FRONTEND=noninteractive
         apt-get update
         apt-get install -y curl ca-certificates git jq unzip zip build-essential \
           python3 python3-pip python3-venv
         curl -fsSL https://get.docker.com | sh
         usermod -aG docker runner
         systemctl enable --now docker
         ver=$(curl -fsSL https://api.github.com/repos/actions/runner/releases/latest | jq -r .tag_name)
         ver=${ver#v}
         dir=/home/runner/actions-runner
         mkdir -p "$dir"
         curl -fsSL "https://github.com/actions/runner/releases/download/v$ver/actions-runner-linux-arm64-$ver.tar.gz" \
           | tar xz -C "$dir"
         "$dir/bin/installdependencies.sh"
         chown -R runner:runner "$dir"
         mkdir -p /var/lib/vp-runner
         echo "$ver" > /var/lib/vp-runner/installed
     - path: /usr/local/sbin/vp-runner-job
       permissions: "0755"
       content: |
         #!/bin/bash
         # Runs one GitHub Actions job with the single-use configuration the Mac wrote.
         set -u
         cfg=/home/runner/.vp-runner-jit
         [ -s "$cfg" ] || { echo "No runner configuration in $cfg"; exit 1; }
         jit=$(cat "$cfg")
         rm -f "$cfg"
         cd /home/runner/actions-runner
         exec ./run.sh --jitconfig "$jit"
     - path: /etc/systemd/system/vp-runner-job.service
       content: |
         [Unit]
         Description=One GitHub Actions job (VirtualProg)
         Wants=network-online.target
         After=network-online.target docker.service
         [Service]
         Type=simple
         User=runner
         ExecStart=/usr/local/sbin/vp-runner-job
         # The VM is thrown away after one job: power off when the runner exits.
         ExecStopPost=+/bin/systemctl --no-block poweroff
     - path: /etc/docker/daemon.json
       content: |
         {
           "log-driver": "json-file",
           "log-opts": { "max-size": "10m", "max-file": "3" }
         }
   runcmd:
     - /usr/local/sbin/vp-runner-install
     - systemctl daemon-reload
   ```

   **Rosetta (merge in):**

   ```yaml
   write_files:
     - path: /usr/local/sbin/rosetta-binfmt
       permissions: "0755"
       content: |
         #!/bin/sh
         # Run linux/amd64 binaries, also inside containers, with Rosetta.
         [ -e /proc/sys/fs/binfmt_misc/rosetta ] && exit 0
         [ -x /mnt/rosetta/rosetta ] || { echo "Rosetta isn't mounted at /mnt/rosetta"; exit 1; }
         printf '%s' ':rosetta:M::\x7fELF\x02\x01\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x02\x00\x3e\x00:\xff\xff\xff\xff\xff\xfe\xfe\x00\xff\xff\xff\xff\xff\xff\xff\xff\xfe\xff\xff\xff:/mnt/rosetta/rosetta:CF' > /proc/sys/fs/binfmt_misc/register
     - path: /etc/systemd/system/rosetta-binfmt.service
       content: |
         [Unit]
         Description=Run linux/amd64 binaries with Rosetta
         RequiresMountsFor=/mnt/rosetta
         After=proc-sys-fs-binfmt_misc.mount
         [Service]
         Type=oneshot
         RemainAfterExit=yes
         ExecStart=/usr/local/sbin/rosetta-binfmt
         [Install]
         WantedBy=multi-user.target
   runcmd:
     - mkdir -p /mnt/rosetta
     - grep -q ' /mnt/rosetta ' /etc/fstab || echo 'Rosetta /mnt/rosetta virtiofs ro,nofail 0 0' >> /etc/fstab
     - systemctl daemon-reload
     - mount /mnt/rosetta || true
     - systemctl enable --now rosetta-binfmt.service
   ```

   Every linked clone runs cloud-init again (it gets a new instance-id, hostname and SSH host
   keys), so every `runcmd` line must be safe to repeat: the install script returns at once,
   and `mount … || true` allows an already mounted share.
2. `vm_manage create`: `image: "ubuntu-cloud"`, `vm: <name>-base`, `user: "runner"`,
   `ssh_key`, `user_data`, `cpu`, `memory` (MB), `disk` (GB) and `headless: true`.
3. Creation runs in the background (the first time, VirtualProg downloads the Ubuntu cloud
   image): poll `vm_query status` until the VM exists and is stopped.
4. If Rosetta was chosen: `vm_config_set` with `section: "rosetta"` and
   `settings: {"enabled": true, "mount_name": "Rosetta", "caching": true}`.
5. `vm_config_set` with `section: "startup"` and `settings: {"shutdown_behavior": "Stop"}`.
   Job VMs copy the base VM's settings. With the default (**Do Nothing**), VirtualProg refuses
   to quit while a job VM runs; **Stop** powers job VMs off instead, which is right for VMs
   that are thrown away anyway.
6. Put it in a group: `vm_manage group_set` with `group: "GitHub Runners"`.

## 6. Install and check the base VM

Tell the user this takes 3–6 minutes. `vm_power start`, then `vm_query ready` with
`wait: 120`, repeated until `ready`; report the stage when it changes. On `error`, get
`vm_query cloud_init_logs`, explain the cause in plain words (for example "the VM couldn't
reach github.com"), then go to step 10.

Then check over SSH. Use `ssh -i <keydir>/id_ed25519_<name> -o IdentitiesOnly=yes
-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR runner@<ip>`,
which doesn't record host keys, since every job VM gets new ones:

| Check | Command | Expect |
|---|---|---|
| Runner installed | `cat /var/lib/vp-runner/installed` | a version, such as `2.338.2` |
| Docker | `docker run --rm hello-world` | "Hello from Docker!" |
| Passwordless sudo | `sudo -n true && echo ok` | `ok` (workflows often use `sudo apt-get`) |
| amd64 (Rosetta only) | `docker run --rm --platform linux/amd64 alpine uname -m` | `x86_64` |

Then make it small and shut it down:

```bash
docker system prune -af >/dev/null; sudo apt-get clean; sudo fstrim -a; sudo poweroff
```

Poll `vm_query status` until it's `stopped`.

## 7. Checkpoint

`checkpoint_manage create` with `vm: <name>-base`, `checkpoint: "ready"` and notes such as
"Runner <version>, Docker; job VMs are linked clones of this". Check with
`checkpoint_query list`.

## 8. Install the runner service

1. Copy the script from this skill's folder and make it executable:

   ```bash
   A="$HOME/Library/Application Support/VirtualProgGitHubRunner"
   mkdir -p "$A/<name>"
   cp "<skill folder>/vp-github-runner" "$A/vp-github-runner.new"
   chmod 755 "$A/vp-github-runner.new"
   mv -f "$A/vp-github-runner.new" "$A/vp-github-runner"
   ```

   All runner sets share this one copy. Always replace it with `mv` as above, never by
   writing over it: a running service reads the script as it goes, and changing the file
   under it can break it.

2. Write `"$A/<name>/runner.conf"` (mode 600), with the real values:

   ```bash
   # VirtualProg GitHub runner set "<name>" (written by the VirtualProgGitHubRunner skill).
   # After a change: vp-github-runner restart <name>
   SCOPE=repo                      # repo, or org
   TARGET=<owner>/<repo>           # or the organization's name
   BASE_VM=<name>-base
   CHECKPOINT=ready
   SLOTS=<slots>                   # jobs at the same time; each slot keeps one VM running
   LABELS=self-hosted,linux,arm64,virtualprog,<name>
   RUNNER_GROUP_ID=1               # the runner group's id (organizations)
   MAX_JOB_MINUTES=360             # a job running longer has its VM stopped and replaced
   SSH_USER=runner
   SSH_KEY="<keydir>/id_ed25519_<name>"   # full path: "$HOME/…" or "/Users/…", never "~/…"
   VPVM="<vpvm path>"
   GH="<output of command -v gh>"
   ```

3. Install and start the launchd agent:
   `"$A/vp-github-runner" install <name>`.
4. Watch the log until every slot reports `ready in <name>-job-<n>` (about 30 seconds per
   slot): `tail -n 20 ~/Library/Logs/VirtualProgGitHubRunner/<name>.log`. A line with
   `retrying` means a step failed: read the line before it and see Troubleshooting.

## 9. Verify

- `"$A/vp-github-runner" status <name>`: the agent is running, one job VM per slot is
  `running`, and every slot has a runner that's `online` on GitHub.
- The same runners appear in GitHub: **Settings → Actions → Runners** of the repository (or
  the organization), with the labels from step 3.

A real job is the final check, but the skill doesn't push workflows to the user's
repositories. Offer the test workflow from the hand-over instead.

## 10. If something fails

Don't leave a half-made setup without saying so. List what was created (base VM, checkpoint,
key, runner service, job VMs, runners in GitHub) and offer, with AskUserQuestion:
**Keep it to investigate** (give the relevant rows of Troubleshooting) or **Remove it**
(`vp-github-runner uninstall <name>` if the service was installed; delete
`~/Library/Application Support/VirtualProgGitHubRunner/<name>`; delete the base VM with
`destructive_action` after confirming its exact name; keep the SSH key unless the user asks,
so a re-run can reuse it).

## 11. Hand over

Finish with a summary in this shape (fill in the real values):

````markdown
**GitHub runners `<name>` are ready**: <slots> runner(s) for <owner/repo or org>, each job in
a fresh VM (<cpu> CPU, <memory> GB, Ubuntu <version>, runner <version>, Docker, Rosetta
<on/off>).

**Use them in a workflow**
```yaml
jobs:
  build:
    runs-on: [self-hosted, virtualprog]      # or [self-hosted, <name>] for this set only
    steps:
      - uses: actions/checkout@v4
      - run: make test
```

**Manage them** (the runner service, `vp-github-runner`)
    R="$HOME/Library/Application Support/VirtualProgGitHubRunner/vp-github-runner"
    "$R" status <name>        # service, job VMs, runners in GitHub
    "$R" logs <name>          # follow the log
    "$R" stop <name>          # stop taking jobs; removes the job VMs and runners
    "$R" start <name>         # start again (also happens at login)

**Files on your Mac**: SSH key `<keydir>/id_ed25519_<name>`; script and settings in
`~/Library/Application Support/VirtualProgGitHubRunner/`; launchd agent
`~/Library/LaunchAgents/com.makeprog.virtualprog.github-runner.<name>.plist`; log
`~/Library/Logs/VirtualProgGitHubRunner/<name>.log`.
````

Then a **Good to know** list:

- **A first test:** add this workflow as `.github/workflows/virtualprog-runner-test.yml` and
  run it from the **Actions** tab (**Run workflow**):

  ```yaml
  name: VirtualProg runner test
  on: workflow_dispatch
  jobs:
    test:
      runs-on: [self-hosted, virtualprog]
      steps:
        - uses: actions/checkout@v4
        - run: echo "$(hostname) $(uname -m) $(nproc) CPUs"; docker run --rm hello-world
        - run: docker run --rm --platform linux/amd64 alpine uname -m   # Rosetta only
  ```

- **Every job starts clean.** Nothing carries over between jobs: not files, not Docker
  images, not tools installed with `apt`. Use `actions/cache` for dependencies; it stores
  them in GitHub. Tools that every job needs belong in the base VM (see "Updating the base
  VM").
- **Like GitHub's hosted runners:** jobs run as the user `runner` with passwordless `sudo`,
  Docker works (also `services:` and `container:` jobs), and the `actions/setup-*` actions
  download their tools.
- **Differences from hosted runners:**
  - Linux on arm64. amd64 container images run through Rosetta if it's on; amd64 Linux
    binaries outside containers need Rosetta too.
  - No preinstalled language toolchains beyond Python 3 and build-essential.
  - Jobs reach the Mac and the local network.
- **Only while VirtualProg is open.** The runner service waits while VirtualProg is closed
  and never opens it. Quitting VirtualProg ends running jobs; GitHub reports them as failed
  ("lost communication with the server"). To keep runners available, set VirtualProg to open
  at login.
- **Memory:** every slot keeps one VM running even with no job, so the runners use
  `<slots × memory>` while the service runs. `"$R" stop <name>` frees it.
- **Timeouts:** a job that runs longer than `MAX_JOB_MINUTES` (360, counted from the job's
  start) has its VM stopped and replaced; GitHub then fails the job after a few minutes with
  "lost communication". Set `timeout-minutes` in the workflow for tighter, cleaner limits.
- **Job VM size:** job VMs copy the base VM's CPU and memory. To change them, change the base
  VM's (`vm_config_set` section `cpu`) and run `"$R" restart <name>`.
- **Security:**
  - Use the runners only with repositories whose collaborators you trust.
  - Never use them with public repositories.
  - Secrets that a workflow uses are only in the job VM while the job runs, and that VM is
    deleted afterwards.
- **Updating the base VM** (monthly, or for new tools): ask Claude to update the base VM of
  runner set `<name>` (see "Updating the base VM" below). The runner also updates itself when
  GitHub requires a newer version, at the cost of a slower start for each job until the base
  is updated.
- **Removing it:**
  1. `"$R" uninstall <name>`: stops the service, deletes the job VMs and the runners in
     GitHub, and removes the launchd agent.
  2. Delete the base VM `<name>-base` in VirtualProg.
  3. Delete the folder `~/Library/Application Support/VirtualProgGitHubRunner/<name>` and the
     key `<keydir>/id_ed25519_<name>` (and `.pub`).

## Updating the base VM

When asked to update the base VM, or to add tools to it, for a runner set this skill made:

1. Read `~/Library/Application Support/VirtualProgGitHubRunner/<name>/runner.conf` for
   `BASE_VM` and `CHECKPOINT`.
2. Stop the service: `"$R" stop <name>`. Stopping ends jobs that are running, so first check
   `"$R" status <name>`; if a runner shows `running a job`, ask whether to wait.
3. Start the base VM (`vm_power start`, `vm_query ready`) and, over SSH:
   - **System packages:** `sudo apt-get update && sudo DEBIAN_FRONTEND=noninteractive
     apt-get -y upgrade`.
   - **Runner:** compare `cat /var/lib/vp-runner/installed` with the latest release
     (`curl -fsSL https://api.github.com/repos/actions/runner/releases/latest | jq -r
     .tag_name`). If newer, extract the new release over `~/actions-runner` (same `curl … |
     tar xz -C ~/actions-runner` as the install script) and write the version to
     `/var/lib/vp-runner/installed` with `sudo tee`.
   - **Tools the user asked for:** install them, for example with `apt-get` (`nodejs`,
     `golang`, `default-jdk`) or the tool's own installer.
4. Clean up and shut down as in step 6. Then `checkpoint_manage create` with a new name,
   `ready-<yyyymmdd>`.
5. Set `CHECKPOINT=ready-<yyyymmdd>` in `runner.conf`, then `"$R" start <name>`, and check the
   log for `ready in` lines.
6. Older checkpoints can stay. Each one only holds the changes made after the previous one.

## SSH key folder

Used when step 1's check of `~/.ssh` fails. Say in one line why it matters: the skill makes a
private key just for these VMs, and Claude Code can't write `~/.ssh`. Then ask with
AskUserQuestion:

- **Allow `~/.ssh`** (recommended): approve the write when Claude Code asks, or allow it with
  `/permissions`, then run the check again.
- **Another folder**: the user names a folder Claude Code may write, such as `~/vp-keys`.
  Refuse a folder inside a git work tree (`git -C <folder> rev-parse --is-inside-work-tree`
  succeeds) or a synced one (iCloud Drive, Dropbox, OneDrive, Google Drive): it would hold a
  private key. Create it with `mkdir -p <folder> && chmod 700 <folder>`, run the same check
  there, and use it as `<keydir>`.
- **I'll create the key myself**: the user runs
  `ssh-keygen -t ed25519 -N '' -C "vp-<name>" -f ~/.ssh/id_ed25519_<name>` in their own
  Terminal and pastes the output of `cat ~/.ssh/id_ed25519_<name>.pub` (a public key is safe
  to share). `<keydir>` stays `~/.ssh`. If Claude Code can't read the private key either, the
  SSH steps fail: then give the user each SSH command to run and ask for its output.
- **Cancel**.

Never put the key in the project folder (one `git add` away from being published) or in a VM's
bundle (clones, exports, templates and registry pushes copy the bundle, key included).

When `<keydir>` isn't `~/.ssh`, write its full path wherever this skill shows `<keydir>`.
Nothing else is written to `~/.ssh`: the SSH commands here and in the runner service don't
record host keys, and the service reads the key from the path in `runner.conf`.

## Troubleshooting

All lines are in the log (`"$R" logs <name>`); each failed step is retried with a growing
delay of up to 5 minutes.

| Symptom (log or GitHub) | Check | Usual cause and fix |
|---|---|---|
| `waiting for VirtualProg to be opened` | — | VirtualProg is closed; the runners start when it opens |
| `waiting for VirtualProg's CLI server` | VirtualProg → Settings → CLI | Turn on **Enable CLI Server** |
| `GitHub refused the runner registration` | `gh auth status`; `gh api repos/<owner>/<repo> --jq .permissions.admin` | Signed out of `gh`, no admin rights, or (organizations) no `admin:org` scope |
| `couldn't make the linked clone` | `checkpoint_query list` for the base VM | The checkpoint in `runner.conf` doesn't exist, or the base VM is running a checkpoint operation |
| `didn't become ready within 5 minutes` | `vm_query cloud_init_logs` for the job VM | A `runcmd` line that fails when it runs again; or the Mac is short of memory |
| `couldn't start the runner` | `ssh` into the job VM (IP from `vm_query ip`) and `systemctl status vp-runner-job` | The base VM wasn't set up by this skill, or the SSH key in `runner.conf` doesn't match |
| Jobs stay queued: "Waiting for a runner" | `"$R" status <name>` | The workflow's `runs-on` labels don't all match the runners' labels, or every slot is busy |
| amd64 container: "exec format error" | `cat /proc/sys/fs/binfmt_misc/rosetta` in a job VM | Rosetta not on for the base VM, or not installed on the Mac |
| Job failed: "lost communication with the server" | the log around that time | VirtualProg quit, the Mac slept for a long time, or the VM passed `MAX_JOB_MINUTES` |
| Offline runners left in GitHub | `"$R" status <name>` | A VM stopped during a job leaves its runner behind until GitHub gives up on the job (about 10 minutes); the service removes such runners every 5 minutes and when it starts |
| VirtualProg won't quit: "Please stop and close all virtual machines" | `vm_config_get section startup` for the base VM | The base VM's shutdown behaviour isn't **Stop**: set it (step 5.5), then `"$R" restart <name>` |
