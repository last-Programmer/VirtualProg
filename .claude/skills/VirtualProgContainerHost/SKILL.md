---
description: Create a Docker or Podman host in VirtualProg: an Ubuntu cloud-image VM with Docker Engine (with Compose and Buildx) or rootless Podman, a static IP on its own network, optional Rosetta for linux/amd64 images, and a Docker context or Podman connection on the Mac so docker or podman commands on the Mac run in the VM. Use when the user wants Docker or Podman without Docker Desktop, or containers kept in a VM.
argument-hint: "[host name]"
---

# VirtualProgContainerHost

Create an Ubuntu VM that runs containers for the Mac: **Docker Engine** (with Compose and
Buildx) or **rootless Podman**. When it's done, `docker` or `podman` commands typed on the Mac
run in the VM over SSH: no Docker Desktop, no daemon on the Mac, and containers can't see the
Mac's files unless the user shares a folder. The skill's job ends with a container that ran
successfully from the Mac and a clear summary. Don't run the user's own containers or projects.

Uses the `virtualprog` MCP tools (`vm_list`, `vm_manage`, `vm_config_get`, `vm_config_set`,
`vm_config_device`, `vm_power`, `vm_query`, `network_query`, `network_manage`; load their
schemas with ToolSearch if they're deferred).
Background: [Cloud Images](https://makeprog.com/Products/VirtualProg/help/cloudimages.html#a-docker-or-podman-host).

**How it fits together.** The Mac's `docker` or `podman` client reaches the VM's engine over
SSH, using an SSH key made just for this VM. The VM gets a static IP on a network of its own
(`<name>-network`), so the context, connection and SSH settings never go stale. The static IP is
a DHCP reservation, which VirtualProg can only set while no VM on the network is running, so the
VM joins the network before its first start.

**Talking to the user.** Before each phase, say in one line what's happening and roughly how
long it takes. Don't paste raw tool output; summarise it. Show the full User Data only if
asked; never read or print the private key.

## 1. Check the Mac

Stop with a short, actionable message if a required check fails:

- **MCP server:** if the `virtualprog` tools aren't available, tell the user to connect
  VirtualProg's command-line tool, then restart Claude Code:
  `claude mcp add virtualprog -- /path/to/vpvm mcp --mode full`
  (see [MCP Server](https://makeprog.com/Products/VirtualProg/help/mcp_server.html)).
- **macOS 26 or later** (`sw_vers -productVersion`): custom networks need it.
- **Memory and cores** (`sysctl -n hw.memsize hw.ncpu`) for the size question.
- **Clients** (note which exist, for the questions and the plan): `command -v docker`,
  `docker compose version`, `docker buildx version`, `command -v podman`, `command -v brew`.
- **Rosetta** (only matters if the user wants it): `/usr/bin/arch -x86_64 /usr/bin/true`
  succeeds when Rosetta is installed on the Mac.
- **SSH key folder** (`<keydir>`, normally `~/.ssh`): the skill keeps a key there that's
  used only for this VM. Check that Claude Code can write it, before anything is created:
  `mkdir -p ~/.ssh && chmod 700 ~/.ssh && : > ~/.ssh/.vp-write-test && rm ~/.ssh/.vp-write-test`.
  If that fails (the user declined the permission prompt, or a sandbox or deny rule blocks
  `~/.ssh`), follow [SSH key folder](#ssh-key-folder) before going on. The `vp-<name>`
  entry also goes into `~/.ssh/config`, so the same check covers it.

## 2. Ask

Ask with AskUserQuestion, in one call (offer the defaults first, "Other" lets them type):

- **Engine**:
  - **Docker** (default): Docker Engine with Compose and Buildx, from Docker's official
    packages. Works with every tool that talks to Docker.
  - **Podman**: rootless Podman from Ubuntu's packages. No daemon running as root; containers
    run as the VM's user. Compose files run in the VM with `podman-compose`.
- **Name** (default `docker` or `podman`, matching the engine; use the skill argument if
  given). Lowercase letters, digits and `-` only, starting with a letter. It names the VM, its
  network `<name>-network`, the Docker context or Podman connection, and the SSH key.
- **Size**:

  | Size | CPU | Memory | Disk |
  |---|---|---|---|
  | **Small** | 2 | 4 GB | 40 GB |
  | **Medium** (default) | 4 | 8 GB | 80 GB |
  | **Large** | 8 | 16 GB | 160 GB |

  Leave out a size with more cores than the Mac has, or more than about 60% of its memory.
  The disk is dynamic: it only uses the space actually written, so a large size costs nothing
  up front. Images and build caches fill it over time.
- **Intel (amd64) images**: **Rosetta** (default; runs `linux/amd64` images at near-native
  speed through Apple's Rosetta) or **Arm only** (`linux/arm64` images only; most popular
  images have both). If Rosetta isn't installed on the Mac, say it needs
  `softwareupdate --install-rosetta --agree-to-license`, which the user runs themselves.

Then a second call:

- **Make it the default?** **Yes** (plain `docker …` / `podman …` commands use the VM:
  `docker context use <name>` or the Podman connection's `--default`) or **No** (use
  `--context <name>` / `--connection <name>`, or `DOCKER_CONTEXT=<name>`). If Docker Desktop
  or a Podman machine is installed, say that **Yes** switches away from it, and that
  `docker context use default` (or `podman system connection default <old>`) switches back.
- **Install missing Mac tools with Homebrew?** Only ask if a client for the chosen engine is
  missing: for Docker `brew install docker docker-compose docker-buildx`, for Podman
  `brew install podman`. **Yes** or **No, I'll install them** (the VM is still made; the check
  then runs over SSH). Without Homebrew, give the install links instead
  (<https://docs.docker.com/engine/install/binaries/>, <https://podman.io/docs/installation>).

Then check, and ask for another name if something exists:
- `vm_list` and `network_query list`: no VM `<name>` and no network `<name>-network`.
- Docker: `docker context ls` has no `<name>`. Podman: `podman system connection list` has no
  `<name>`.
- `~/.ssh/config` has no `Host vp-<name>`.

## 3. Confirm

Show a short plan and ask to go ahead (AskUserQuestion: **Create it** / **Change something** /
**Cancel**):

- the VM `<name>`: engine, CPU, memory, disk, Rosetta on or off;
- the network `<name>-network` (shared: internet access, reachable from the Mac) and the VM's
  static IP once known (`<prefix>.10`);
- the changes on the Mac:
  - a new SSH key `<keydir>/id_ed25519_<name>`, used only for this VM;
  - an entry `Host vp-<name>` in `~/.ssh/config` (marked, easy to remove; nothing else in the
    file changes), or, with another key folder, in `<keydir>/config` plus an `Include` line
    the user adds to `~/.ssh/config`;
  - Docker: a context `<name>`; Podman: a connection `<name>`; made the default if chosen;
  - Homebrew packages, if chosen;
- the time: usually 5–10 minutes, most of it the first start installing packages.

## 4. SSH key and SSH entry

1. If `<keydir>/id_ed25519_<name>` exists (a re-run for the same name), reuse it. Otherwise:

   ```bash
   mkdir -p <keydir> && chmod 700 <keydir>
   ssh-keygen -t ed25519 -N '' -C "vp-<name>" -f <keydir>/id_ed25519_<name>
   ```

2. Read `<keydir>/id_ed25519_<name>.pub` for `ssh_key`.

The `~/.ssh/config` entry is written in step 9, once the IP is known. The VM account is `dev`.

## 5. Create the network

1. Pick the subnet: `192.168.<n>.0` with `<n>` random in 100–250, skipping any `<n>` already
   used by another network (`network_query list`, then `network_query info` for each) or by the
   Mac (`netstat -rn -f inet | grep '^192\.168\.'`). Don't let VirtualProg pick one: its
   random subnets can fall in `172.16–31.x` or `10.x`, which overlap the networks Docker and
   Podman give containers (`172.17.0.0/16` and up, `10.88.0.0/16`).
2. `network_manage add` with `network: <name>-network`, `type: "Shared"` and that `subnet`.
3. The VM's IP is `<prefix>.10` (`<prefix>` is the subnet without its last `.0`, for example
   `192.168.196`).
4. `network_query sources`: note the exact source value for `<name>-network`.

## 6. Create the VM (don't start it yet)

1. Build the User Data for the engine. If Rosetta was chosen, merge in the Rosetta parts
   below: its `write_files` entries into the engine's `write_files` list, and its `runcmd`
   lines at the end of the engine's `runcmd`.

   **Docker:**

   ```yaml
   #cloud-config
   package_update: true
   packages:
     - curl
     - ca-certificates
   write_files:
     - path: /etc/docker/daemon.json
       content: |
         {
           "log-driver": "json-file",
           "log-opts": { "max-size": "10m", "max-file": "3" }
         }
   runcmd:
     - curl -fsSL https://get.docker.com | sh
     - usermod -aG docker dev
     - systemctl enable --now docker
   ```

   `get.docker.com` is Docker's official installer: Engine, containerd, Compose and Buildx.
   The log limits keep container logs from filling the disk.

   **Podman:**

   ```yaml
   #cloud-config
   package_update: true
   packages:
     - podman
     - podman-compose
     - uidmap
     - slirp4netns
   write_files:
     - path: /etc/sysctl.d/90-rootless-ports.conf
       content: |
         net.ipv4.ip_unprivileged_port_start=0
   runcmd:
     - sysctl --system
     - systemctl --global enable podman.socket
     - loginctl enable-linger dev
   ```

   The socket is what the Mac's `podman` connects to; lingering keeps it running without an
   SSH session. The sysctl lets rootless containers publish ports below 1024 (such as 80),
   which is fine in a VM used only for containers.

   **Rosetta (merge into either):**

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
     - mount /mnt/rosetta
     - systemctl enable --now rosetta-binfmt.service
   ```

   The fstab line is written in `runcmd` rather than with cloud-init's `mounts`, which may
   rewrite the share name `Rosetta` as a device path. The `F` flag makes the kernel open Rosetta once at registration, so containers use it
   without having it in their own file system.
2. `vm_manage create`: `image: "ubuntu-cloud"`, `vm: <name>`, `user: "dev"`, `ssh_key`,
   `user_data`, `cpu`, `memory` (MB), `disk` (GB) and `headless: true`.
3. Creation runs in the background (the first time, VirtualProg downloads the Ubuntu cloud
   image): poll `vm_query status` until the VM exists and is stopped.
4. If Rosetta was chosen: `vm_config_set` with `section: "rosetta"` and
   `settings: {"enabled": true, "mount_name": "Rosetta", "caching": true}`.

## 7. Join the network

1. `vm_config_get networks`: note the adapter's id.
2. `vm_config_device network_update` with that `net`, `type: <the source value for
   <name>-network>` and `ip_suffix: 10`.
3. Check with `vm_config_get networks` that the adapter is on `<name>-network` with suffix 10.

## 8. Start

Tell the user the first start takes 2–5 minutes. `vm_power start`, then `vm_query ready` with
`wait: 120`, repeated until `ready`; report the stage when it changes. Check that `vm_query ip`
gives `<prefix>.10`; if it doesn't, the reservation didn't apply: go to step 12.

On `error`, get `vm_query cloud_init_logs`, explain the cause in plain words (for example "the
VM couldn't reach download.docker.com"), then go to step 12.

## 9. Connect the Mac

1. **SSH entry.** If `<keydir>` isn't `~/.ssh`, follow
   [SSH key folder](#ssh-key-folder) for where this block goes. Otherwise create
   `~/.ssh/config` (mode 600) if it's missing. Insert this block before
   the file's first `Host` or `Match` line (so settings under `Host *` don't override it, and
   top-level lines such as `Include` stay global), or at the end if it has none:

   ```
   # >>> VirtualProg vp-<name> (added by VirtualProgContainerHost)
   Host vp-<name>
     HostName <prefix>.10
     User dev
     IdentityFile <keydir>/id_ed25519_<name>
     IdentitiesOnly yes
     StrictHostKeyChecking accept-new
     ControlMaster auto
     ControlPath ~/.ssh/vp-%C
     ControlPersist 10m
   # <<< VirtualProg vp-<name>
   ```

   Change nothing else in the file. The `Control*` lines reuse one SSH connection, which makes
   each `docker` command start faster. Then `ssh vp-<name> true` records the VM's host key.
   If ssh reports that the host key changed (an old VM had the same IP), ask before running
   `ssh-keygen -R <prefix>.10`.
2. **Homebrew**, if chosen: run the `brew install` from step 2. For Docker, Homebrew's
   Compose and Buildx are CLI plugins: if `docker compose version` still fails, add
   `"cliPluginsExtraDirs": ["/opt/homebrew/lib/docker/cli-plugins"]` to
   `~/.docker/config.json` (create it as `{}` if missing; keep every other key; show the
   change first).
3. **Docker:**

   ```bash
   docker context create <name> --description "VirtualProg VM <name>" --docker "host=ssh://vp-<name>"
   docker context use <name>      # only if chosen as the default
   ```

   **Podman:** find the socket path, then add the connection:

   ```bash
   ssh vp-<name> 'podman info --format "{{.Host.RemoteSocket.Path}}"'
   podman system connection add <name> --identity <keydir>/id_ed25519_<name> \
     ssh://dev@<prefix>.10<socket path>          # add --default if chosen
   ```

   The path is usually `/run/user/1000/podman/podman.sock`.

## 10. Verify

Run these from the Mac (with `--context <name>` / `--connection <name>` so they test the VM
whatever the default is). Without the Mac client, run the same commands in the VM over
`ssh vp-<name>` instead (`docker` or `podman`, no flag).

| Check | Docker | Podman |
|---|---|---|
| Engine answers | `docker --context <name> version` (shows a Server section) | `podman --connection <name> info --format '{{.Version.Version}}'` |
| A container runs | `docker --context <name> run --rm hello-world` | `podman --connection <name> run --rm quay.io/podman/hello` |
| Compose | `docker --context <name> compose version` | `ssh vp-<name> podman-compose --version` |
| amd64 (Rosetta only) | `docker --context <name> run --rm --platform linux/amd64 alpine uname -m` → `x86_64` | `podman --connection <name> run --rm --arch amd64 docker.io/library/alpine uname -m` → `x86_64` |

If the amd64 check fails, run `ssh vp-<name> 'ls /mnt/rosetta; systemctl status
rosetta-binfmt --no-pager; cat /proc/sys/fs/binfmt_misc/rosetta'` and explain what's missing
(see Troubleshooting). Report every check's result; a failed optional check (Compose, amd64)
doesn't undo the rest.

## 11. Hand over

Finish with a summary in this shape (fill in the real values; keep only the chosen engine's
lines):

```markdown
**`<name>` is ready**: Docker <server version> (or Podman <version>) in a VM at <prefix>.10,
<cpu> CPU, <memory> GB, <disk> GB disk, Rosetta for amd64 images <on/off>.

**Use it from the Mac**
    docker ps                                  # if it's the default context
    docker --context <name> ps                 # otherwise
    docker context use <name>                  # make it the default
    docker context use default                 # back to Docker Desktop or the previous one

    podman ps                                  # if it's the default connection
    podman --connection <name> ps              # otherwise
    podman system connection default <name>    # make it the default

**Sign in to the VM**
    ssh vp-<name>

**Files on your Mac**: SSH key `<keydir>/id_ed25519_<name>`, the `vp-<name>` entry in
`~/.ssh/config`, and the Docker context or Podman connection `<name>`.
```

Then a **Good to know** list (only the parts for the chosen engine):

- **Ports:** a published port is at the VM's IP, not `localhost`:
  `docker run -d -p 8080:80 nginx` → `http://<prefix>.10:8080`. To reach it on `localhost`,
  forward the port while the VM is shut down (ask Claude to add a port forward, or use
  VirtualProg's network settings), or tunnel it: `ssh -N -L 8080:localhost:8080 vp-<name>`.
- **Builds work as usual:** `docker build .` and `docker compose up --build` send the build
  context from the Mac to the VM.
- **Bind mounts are paths in the VM, not on the Mac:** `-v $PWD:/app` mounts the VM's folder of
  that name, which is usually empty. Use named volumes, `COPY` in the image, or share a Mac
  folder at the same path:
  1. Shut the VM down. In VirtualProg, add the Mac folder (for example `~/Projects`) under
     **Configuration → Shared Folders**, with the mount name `projects`, then start the VM.
  2. In the VM, mount it at the Mac's path, so the same paths work on both:

     ```bash
     sudo mkdir -p /Users/<mac user>/Projects
     echo 'projects /Users/<mac user>/Projects virtiofs rw,nofail 0 0' | sudo tee -a /etc/fstab
     sudo systemctl daemon-reload && sudo mount -a
     ```

  This gives containers access to that folder only. File ownership can look different inside
  the VM; files written by containers may need `chown` on the Mac.
- **Podman and Compose:** Compose files run in the VM: `ssh vp-<name>`, then
  `podman-compose up -d` in the project's folder (a shared folder as above, or a clone).
  `podman` on the Mac covers `run`, `build`, `pull`, `push`, `ps`, `logs` and `exec`.
- **amd64 images** (with Rosetta): add `--platform linux/amd64`, or `platform: linux/amd64` in
  a Compose file. Without Rosetta, only `arm64` images run.
- **Disk space:** `docker system df` shows usage; `docker system prune` (add `-a` for unused
  images too) frees it. Podman: `podman system df` and `podman system prune`.
- **Start with the app:** ask Claude to start the VM when VirtualProg opens (startup
  settings), so the engine is always there. Shut it down when you don't need it to free its
  memory.
- **More power later:** shut the VM down and ask Claude to change its CPU or memory.
- **Updates:** `ssh vp-<name> 'sudo apt update && sudo apt upgrade -y'` updates the engine and
  Ubuntu.
- **Removing it:** delete the VM in VirtualProg, then the network `<name>-network`; on the
  Mac, `docker context rm <name>` (switch away first if it's the current one) or
  `podman system connection rm <name>`, the `vp-<name>` block in `~/.ssh/config` (or
  `<keydir>/config` and its `Include` line), the key `<keydir>/id_ed25519_<name>` (and
  `.pub`), and `ssh-keygen -R <prefix>.10` (with `-f <keydir>/known_hosts` for another key
  folder).

## 12. If something fails

Don't leave a half-made setup without saying so. List what was created (network, VM, key, SSH
entry, context or connection) and offer, with AskUserQuestion: **Keep it to investigate**
(give the relevant rows of the table below) or **Remove it** (delete the VM with
`destructive_action` after confirming the exact name, then the network, the context or
connection and the SSH entry; keep the SSH key unless the user asks, so a re-run can reuse
it).

## SSH key folder

Used when step 1's check of `~/.ssh` fails. Say in one line why it matters: the skill makes a
private key just for this VM, and Claude Code can't write `~/.ssh`. Then ask with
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
  The `Host vp-<name>` block in step 9 must then also be added by the user: show it and
  ask them to insert it at the top of `~/.ssh/config`.
- **Cancel**.

Never put the key in the project folder (one `git add` away from being published) or in a VM's
bundle (clones, exports, templates and registry pushes copy the bundle, key included).

When `<keydir>` isn't `~/.ssh`, write its full path wherever this skill shows `<keydir>`. The
`Host vp-<name>` block of step 9 then goes into `<keydir>/config` (mode 600), with its
`ControlPath` moved and a `UserKnownHostsFile` line added:

```
  ControlPath <keydir>/vp-%C
  UserKnownHostsFile <keydir>/known_hosts
```

Docker and Podman only read `~/.ssh/config`, so in step 9 ask the user (AskUserQuestion:
**Done** / **Skip**) to add this line at the very top of `~/.ssh/config` themselves:
`Include <keydir>/config`. With **Skip**, don't create the Docker context or Podman
connection: run step 10's checks in the VM with `ssh -F <keydir>/config vp-<name>`, and say in
the summary that the `Include` line finishes the setup. `podman system connection add` also
records the VM's host key in `~/.ssh/known_hosts`; if that's blocked, give the user the
command to run.

## Troubleshooting

| Symptom | Check | Usual cause and fix |
|---|---|---|
| Setup `error` in `runcmd` | `vm_query cloud_init_logs` | A download failed (download.docker.com, the Ubuntu mirror): check the Mac's internet access and any VPN or proxy, then delete and re-run |
| VM IP isn't `<prefix>.10` | `vm_config_get networks` | Adapter not on the network or no suffix, or a VM on the network was running when the suffix was set: shut it down and start again |
| `docker`: "Cannot connect to the Docker daemon" or ssh errors | `ssh vp-<name> docker info` | VM stopped, the `Host vp-<name>` entry missing or below a conflicting `Host *` block, or `dev` not yet in the `docker` group (sign in again) |
| `docker`: "permission denied … docker.sock" | `ssh vp-<name> id` | `dev` isn't in the `docker` group: `sudo usermod -aG docker dev`, then `ssh -O exit vp-<name>` to drop the shared connection |
| `docker compose` / `docker buildx`: unknown command | `docker compose version` | Homebrew's plugins aren't found: add `cliPluginsExtraDirs` to `~/.docker/config.json` |
| `podman`: connection refused or no such file | `ssh vp-<name> systemctl --user status podman.socket` | Socket not running: `systemctl --user enable --now podman.socket` and `sudo loginctl enable-linger dev`; check the socket path in `podman system connection list` |
| `podman`: host key or handshake error | `ssh vp-<name> true` | Host key not recorded yet, or changed: `ssh-keygen -R <prefix>.10`, then `ssh vp-<name> true` |
| amd64 image: "exec format error" | `ssh vp-<name> cat /proc/sys/fs/binfmt_misc/rosetta` | Rosetta not on in the VM's settings, not installed on the Mac, or not registered: `ssh vp-<name> sudo systemctl restart rosetta-binfmt` |
| Port not reachable from the Mac | `docker ps` (PORTS column) | Published only on `127.0.0.1` in the VM, or a firewall in the image; use `-p 8080:80`, then `http://<prefix>.10:8080` |
| Bind mount is empty | — | It's a VM path: share the Mac folder at the same path (see Good to know) |
