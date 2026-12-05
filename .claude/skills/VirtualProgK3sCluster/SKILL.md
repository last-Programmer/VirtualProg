---
description: Create a k3s Kubernetes cluster in VirtualProg: one Ubuntu cloud-image server VM and the number of agent VMs the user picks, on their own custom network with static IPs, joined into a cluster, with a kubeconfig on the Mac so kubectl works from the host. Use when the user wants a local Kubernetes or k3s cluster in VMs.
argument-hint: "[cluster name]"
---

# VirtualProgK3sCluster

Create a multi-node [k3s](https://k3s.io) cluster from Ubuntu cloud-image VMs: one **server**
(the control plane) and one or more **agents** (workers), on a custom shared network of their
own with a static IP for every node. The skill's job ends with a working `kubectl get nodes` on
the Mac and a clear summary of what was made. Don't deploy the user's workloads or install
add-ons beyond what k3s ships with.

Uses the `virtualprog` MCP tools (`vm_list`, `vm_manage`, `vm_config_get`, `vm_config_device`,
`vm_power`, `vm_query`, `network_query`, `network_manage`, `ssh_keys`; load their schemas with ToolSearch
if they're deferred).
Background: [Cloud Images](https://makeprog.com/Products/VirtualProg/help/cloudimages.html#a-k3s-cluster).

**How it fits together.** The agents join the server by IP: k3s is a static Go binary and
can't resolve `.local` names, so a server IP that changes breaks every agent. Every node
therefore gets a static IP, which also keeps `ssh`, NodePort and LoadBalancer addresses stable.
The static IPs are DHCP reservations on the cluster's network, and VirtualProg can only change a
network's reservations while no VM on it is running, so **every node joins the network with its
IP before the first one starts**. That fixes the server's IP in advance, so the agents are
created before the server boots.

**Talking to the user.** Before each phase, say in one line what's happening and roughly how
long it takes (for example "Creating 3 VMs from the Ubuntu cloud image…"). Don't paste raw
tool output; summarise it. Show the token, private key or full User Data only if asked (never
the private key).

## 1. Check the Mac

Stop with a short, actionable message if any check fails:

- **MCP server:** if the `virtualprog` tools aren't available, tell the user to install
  VirtualProg's command-line tool and connect it, then restart Claude Code:
  `claude mcp add virtualprog -- /path/to/vpvm mcp --mode full`
  (see [MCP Server](https://makeprog.com/Products/VirtualProg/help/mcp_server.html)).
- **macOS 26 or later** (`sw_vers -productVersion`): custom networks need it.
- **Memory:** note the Mac's memory (`sysctl -n hw.memsize`, in bytes) for the size question.
- **kubectl:** `command -v kubectl`. If it's missing, the cluster still works (the skill then
  checks it over SSH), but suggest `brew install kubectl` to use the cluster from the Mac.
- **SSH keys:** `ssh_keys list` must work. If there's no `ssh_keys` tool, VirtualProg is older
  than 2.24: ask the user to update it. If the list has no `privateKeyPath`, VirtualProg runs
  on another Mac; this skill needs it on this one.
- **Kubeconfig folder** (`<kubedir>`, normally `~/.kube`): check it the same way:
  `mkdir -p ~/.kube && : > ~/.kube/.vp-write-test && rm ~/.kube/.vp-write-test`. If that
  fails, ask (AskUserQuestion) whether to **Allow `~/.kube`** (approve it or allow it with
  `/permissions`, then check again) or use **Another folder** the user names. Refuse a folder
  inside a git work tree (`git -C <folder> rev-parse --is-inside-work-tree` succeeds) or a
  synced one (iCloud Drive, Dropbox, OneDrive, Google Drive), since the kubeconfig holds the
  cluster's admin credentials; create it with `mkdir -p <folder> && chmod 700 <folder>`. Write `<kubedir>/<name>.yaml` wherever this skill shows `~/.kube/<name>.yaml`.

## 2. Ask

Ask with AskUserQuestion, in one call (offer the defaults first, "Other" lets them type):

- **Cluster name** (default `k3s`; use the skill argument if given). Lowercase letters,
  digits and `-` only, starting with a letter. The VMs are `<name>-server` and
  `<name>-agent1` … `<name>-agentN`, on the network `<name>-network`.
- **Agents** (worker VMs): **1**, **2** (default) or **3**; up to 10 via "Other".
- **Node size**:

  | Size | Server | Each agent | Disks |
  |---|---|---|---|
  | **Small** (default) | 2 CPU, 4 GB | 2 CPU, 2 GB | 20 GB |
  | **Medium** | 4 CPU, 8 GB | 4 CPU, 4 GB | 40 GB |
  | **Large** | 4 CPU, 8 GB | 4 CPU, 8 GB | 60 GB |

  Put each size's total memory for the chosen agent count in its option description (for
  example "8 GB in all"). Disks are dynamic: they only use the space actually written.
- **Ingress**: **Keep Traefik** (default; k3s's built-in ingress controller, answers on ports
  80 and 443) or **No Traefik** (to bring your own, such as ingress-nginx).

Then check:
- `vm_list` and `network_query list`: none of the names may exist. If one does, say which and
  ask for another cluster name.
- `~/.kube/<name>.yaml`: if it exists, ask before replacing it, or pick another name.
- If the cluster's memory is more than about 60% of the Mac's, warn that the Mac may slow
  down and offer a smaller size or fewer agents.

## 3. Confirm

Show a short plan and ask to go ahead (AskUserQuestion: **Create the cluster** / **Change
something** / **Cancel**):

- the VMs with role, CPU, memory and disk, and the total memory;
- the network `<name>-network` (shared: internet access, reachable from the Mac);
- the SSH key `k3s-<name>` in VirtualProg's SSH Keys (new, only for this cluster) and the
  kubeconfig `~/.kube/<name>.yaml`; `~/.kube/config` and `~/.ssh` aren't touched;
- the time: usually 5–10 minutes, most of it the first start installing packages and k3s.

## 4. SSH key

Sign-in is by SSH key only: the kubeconfig is copied from the server over SSH. The cluster gets
a key of its own, which VirtualProg makes and keeps in Tools ▸ SSH Keys (Claude Code never
writes or reads the private key):

1. If `ssh_keys list` has `k3s-<name>` (a re-run for the same name), reuse it. Otherwise
   `ssh_keys create` with `name: "k3s-<name>"` (not `make_default`).
2. Note its `privateKeyPath` as `<key>`.
3. Every `ssh` and `scp` command below takes
   `-i "<key>" -o IdentitiesOnly=yes -o StrictHostKeyChecking=accept-new`
   (written `<ssh opts>`), so ssh uses only this key and accepts each new VM's host key.

The VM account is `dev`.

## 5. Create the network

1. Pick the subnet: `192.168.<n>.0` with `<n>` random in 100–250, skipping any `<n>` already
   used by another network (`network_query list`, then `network_query info` for each) or by the
   Mac (`netstat -rn -f inet | grep '^192\.168\.'`). Don't let VirtualProg pick one: its
   random subnets can fall in `172.16–31.x` or `10.x`, which can overlap k3s's pod and service
   networks (`10.42.0.0/16`, `10.43.0.0/16`).
2. `network_manage add` with `network: <name>-network`, `type: "Shared"` and that `subnet`.
3. The addresses are fixed from here on (`<prefix>` is the subnet without its last `.0`, for
   example `192.168.105`): server `<prefix>.10`, agents `<prefix>.11` … `<prefix>.<10+N>`.
4. `network_query sources`: note the exact source value for `<name>-network`, for
   `vm_config_device`'s `type`.

## 6. Create the VMs (don't start any yet)

1. Make the join token on the Mac: `openssl rand -hex 32`. All nodes share it. It's stored in
   the VMs' User Data, like any cluster join secret.
2. Server User Data. Add ` --disable traefik` inside `INSTALL_K3S_EXEC` if the user chose No
   Traefik:

   ```yaml
   #cloud-config
   package_update: true
   packages:
     - curl
   runcmd:
     - curl -sfL https://get.k3s.io | K3S_TOKEN=<token> INSTALL_K3S_EXEC="server --write-kubeconfig-mode 644 --tls-san <prefix>.10 --tls-san <name>-server.local" sh -
   ```

3. Agent User Data:

   ```yaml
   #cloud-config
   package_update: true
   packages:
     - curl
   runcmd:
     - curl -sfL https://get.k3s.io | K3S_URL=https://<prefix>.10:6443 K3S_TOKEN=<token> sh -
   ```

   An agent that starts before the server is up keeps retrying until it can join.
4. `vm_manage create` for the server: `image: "ubuntu-cloud"`, `vm: <name>-server`,
   `user: "dev"`, `ssh_key_name: "k3s-<name>"`, the server's `user_data`, `cpu`, `memory` (MB) and `disk` (GB),
   and `headless: true`.
5. `vm_manage create` for the agents, with the same fields and the agents' `user_data` and
   size. For one agent: `vm: <name>-agent1`. For more: `vm: <name>-agent` and `count: <N>`,
   which makes `<name>-agent1` … `<name>-agentN` (use the names the reply lists).
6. Creation runs in the background (the first time, VirtualProg downloads the Ubuntu cloud
   image): poll `vm_query status` with all the names until every VM exists and is stopped.

## 7. Join the network

For each VM, before any of them starts:
1. `vm_config_get networks`: note the id of its adapter (a cloud-image VM has one, on the
   default NAT network).
2. `vm_config_device network_update` with that `net`, `type: <the source value for
   <name>-network>` and `ip_suffix`: `10` for the server, `10 + i` for `<name>-agent<i>`.
3. Check with `vm_config_get networks` that the adapter is on `<name>-network` with its
   suffix.

Then group the VMs so they sit together in VirtualProg's sidebar: `vm_manage group_set` with
`group: <name>` for each.

## 8. Start

1. Tell the user the first start takes 1–3 minutes per VM. `vm_power start` with
   `<name>-server`, then `vm_query ready` with `wait: 120`, repeated until `ready`; report the
   stage when it changes (network, ssh, finishing). Check that `vm_query ip` gives
   `<prefix>.10`; if it doesn't, the reservation didn't apply: stop and go to step 11.
2. `vm_power start` with all agent names, then `vm_query ready` with `wait: 120` for each,
   until all are `ready`.

On `error`, get `vm_query cloud_init_logs` for that VM, explain the cause in plain words
(for example "the VM couldn't download k3s: no internet access"), then go to step 11.

## 9. Kubeconfig on the Mac

1. Copy it and point it at the server:

   ```bash
   mkdir -p ~/.kube
   scp <ssh opts> dev@<prefix>.10:/etc/rancher/k3s/k3s.yaml ~/.kube/<name>.yaml
   sed -i '' 's#https://127.0.0.1:6443#https://<prefix>.10:6443#' ~/.kube/<name>.yaml
   chmod 600 ~/.kube/<name>.yaml
   ```

   Never merge it into `~/.kube/config` or change that file.
2. With kubectl installed, rename the context from `default` to the cluster name:
   `KUBECONFIG=~/.kube/<name>.yaml kubectl config rename-context default <name>`.
3. If ssh reports that the host key changed (an old VM had the same IP), ask before running
   `ssh-keygen -R <ip>`, and mention that it replaces `~/.ssh/known_hosts.old`.

## 10. Verify

1. `KUBECONFIG=~/.kube/<name>.yaml kubectl get nodes -o wide`, every 15 s for up to 2
   minutes, until the server and every agent are `Ready` with their static IPs. Without
   kubectl: `ssh <ssh opts> dev@<prefix>.10 k3s kubectl get nodes -o wide`.
2. `kubectl get pods -A` (same KUBECONFIG): the `kube-system` pods should be `Running` or
   `Completed`; a few may still be starting.
3. If an agent doesn't appear, read
   `ssh <ssh opts> dev@<agent ip> sudo journalctl -u k3s-agent -n 50`, explain the error, then
   go to step 11.

## 11. If something fails

Don't leave a half-made cluster without saying so. List what was created (network, VMs, key,
kubeconfig) and offer, with AskUserQuestion: **Keep it to investigate** (give the commands from
the troubleshooting table below) or **Remove it** (delete the VMs with `destructive_action`
after confirming the exact names, then the network, then `~/.kube/<name>.yaml`; keep the SSH
key unless the user asks, so a re-run can reuse it).

## 12. Hand over

Finish with a summary in this shape (fill in the real values; only mention Traefik if kept):

```markdown
**Cluster `<name>` is ready**: k3s <version from kubectl get nodes>, <1+N> nodes.

| Node | Role | IP | CPU / memory |
|---|---|---|---|
| <name>-server | control plane | <prefix>.10 | 2 / 4 GB |
| <name>-agent1 | worker | <prefix>.11 | 2 / 2 GB |

**Use it**
    export KUBECONFIG=~/.kube/<name>.yaml
    kubectl get nodes

**Sign in to a node**
    ssh -i "<key>" dev@<prefix>.10

**Files on your Mac**: kubeconfig `~/.kube/<name>.yaml`; the SSH key `k3s-<name>` is in
VirtualProg's Tools ▸ SSH Keys.
```

Then a short **Good to know** list:

- **Try it:**
  `kubectl create deployment hello --image=nginx --replicas=2`, then
  `kubectl expose deployment hello --type=LoadBalancer --port=8080 --target-port=80` and open
  `http://<prefix>.10:8080`. k3s's ServiceLB gives `LoadBalancer` services the node IPs, which
  the Mac reaches directly. With Traefik, ports 80 and 443 are taken by it: give other
  services another port, or publish them with an Ingress on `http://<prefix>.10`.
- **Storage:** the default `local-path` StorageClass keeps volumes on the node the pod runs on.
- **Stopping and starting:** shut the agents down first, then the server; start the server
  first next time. Every node keeps its IP. VirtualProg's startup settings can start the VMs
  when the app opens.
- **Rollbacks:** before risky changes, shut the cluster down and take a checkpoint of every
  VM, so it can be rolled back as a whole.
- **More agents later:** ask Claude to add agents to this cluster. Every VM of the cluster
  has to be shut down first, because the network's IP reservations can't change while one of
  its VMs runs.
- **Removing it:** delete the VMs in VirtualProg, then the network `<name>-network`, then
  `~/.kube/<name>.yaml`, and the key `k3s-<name>` in Tools ▸ SSH Keys.

## Adding agents later

When asked to add agents to a cluster this skill made:
1. Find the cluster: `<name>-server` and its agents in `vm_list`, the network's prefix in
   `network_query info`, the next free agent numbers and suffixes.
2. All of the cluster's VMs must be stopped; if any runs, ask before shutting them down
   (`vm_power shutdown`, agents first).
3. Read the token from the server's User Data (`vm_config_get section cloud_init` for
   `<name>-server`); if it isn't there, start the server and read
   `sudo cat /var/lib/rancher/k3s/server/token` over SSH, then shut it down again.
4. Repeat steps 6.3, 6.5 (with `vm: <name>-agent<i>` one at a time for numbers that don't
   follow `count`'s naming), 6.6, 7, 8 and 10 for the new agents, then start the rest of the
   cluster, server first.

## Troubleshooting

Use these when a step fails, and give the relevant ones to a user who keeps a failed cluster:

| Symptom | Check | Usual cause and fix |
|---|---|---|
| A VM stays in `starting` or `network` | `vm_query cloud_init_logs` | The network didn't come up: check `<name>-network` is enabled in VirtualProg's network settings |
| Setup `error` on `runcmd` | `vm_query cloud_init_logs` | k3s couldn't download: check the Mac's internet access and any VPN or proxy, then delete and re-run |
| Server IP isn't `<prefix>.10` | `vm_config_get networks` | Adapter not on the network or no suffix; or a VM on the network was running when the suffixes were set: shut all down and start again |
| Agent missing from `get nodes` | `journalctl -u k3s-agent` on the agent | Wrong `K3S_URL` or token, or the server wasn't reachable: fix `/etc/systemd/system/k3s-agent.service.env`, then `sudo systemctl restart k3s-agent` |
| `kubectl`: connection refused or timeout | `kubectl config view --minify` | Server stopped, or the kubeconfig still says `127.0.0.1` |
| `kubectl`: certificate error | the server address in the kubeconfig | Use `<prefix>.10` (it's in the certificate); other names aren't |
| `LoadBalancer` service stays `<pending>` | `kubectl get svc -A` | Its port is taken by another service on every node (often Traefik on 80/443): use another port |
| ssh: "REMOTE HOST IDENTIFICATION HAS CHANGED" | — | An old VM had the same IP: `ssh-keygen -R <ip>` |
