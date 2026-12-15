---
description: Create a k3s Kubernetes cluster from VirtualProg containers (no VMs): one k3s server container and the number of agent containers the user picks, each in its own lightweight VM, on a network of their own with static IPs, joined into a cluster, with a kubeconfig on the Mac so kubectl works from the host. Use when the user wants a light, fast local Kubernetes or k3s cluster in containers, like k3d or kind.
argument-hint: "[cluster name]"
---

# VirtualProgK3sContainers

Create a multi-node [k3s](https://k3s.io) cluster from VirtualProg **containers**, as k3d
does with Docker: one **server** container (the control plane) and one or more **agent**
containers (workers), all from the official `rancher/k3s` image, on a custom network of their
own with a static IP for every node. Every VirtualProg container runs in its own lightweight
VM with its own kernel, so each node is isolated like a real machine. The skill's job ends with
a working `kubectl get nodes` on the Mac and a clear summary of what was made. Don't deploy the
user's workloads or install add-ons beyond what k3s ships with.

For a cluster of full Ubuntu VMs (SSH into nodes, any kernel module, apt packages), use the
`VirtualProgK3sCluster` skill instead. Containers start in about a minute, need no cloud
image or SSH key, and use less memory, but the nodes have no SSH and share VirtualProg's
container kernel.

Uses the `virtualprog` MCP tools (`container_manage`, `container_query`, `network_query`,
`network_manage`, `destructive_action`; load their schemas with ToolSearch if they're
deferred). Every action on the cluster goes through them.

**How it fits together.** Three things make k3s run in a VirtualProg container, and every
node needs all three (they are in the `run` calls below; don't drop any):

- **Kernel settings**: `/proc/sys` is read-only inside a container, and k3s (kubelet,
  kube-proxy, the CNI portmap plugin behind ServiceLB) writes there. The entrypoint remounts it
  read-write first; the values k3s needs at startup are also set on the container's VM
  (`sysctls`), and kube-proxy is told not to touch conntrack settings.
- **cgroups**: the entrypoint is a short shell script that moves the container's processes
  into a child cgroup and enables every controller, then runs k3s; otherwise the kubelet
  can't create its `kubepods` cgroup (k3d does the same).
- **Privileges**: every capability (`cap_add: ["ALL"]`) and memory folders on `/run` and
  `/var/run`.

The agents join the server by IP, so every node gets a fixed address on the cluster's network,
chosen before anything starts. Each node keeps its state on two volumes (`/var/lib/rancher/k3s`
and `/etc/rancher`) rather than in the container's own file system.

**Talking to the user.** Before each phase, say in one line what's happening and roughly how
long it takes. Don't paste raw tool output; summarise it. Show the token only if asked.

## 1. Check the Mac

Stop with a short, actionable message if any check fails:

- **MCP server:** if the `virtualprog` tools aren't available, tell the user to install
  VirtualProg's command-line tool and connect it, then restart Claude Code:
  `claude mcp add virtualprog -- /path/to/vpvm mcp --mode full`
  (see [MCP Server](https://makeprog.com/Products/VirtualProg/help/mcp_server.html)).
- **Containers ready:** `container_query status`. If `supported` is false, containers need
  macOS 26 or later. If `ready` is false, offer to set them up (`container_manage setup`,
  about 60 MB once), then poll `container_query status` until `ready`.
- **Memory:** note the Mac's memory (`sysctl -n hw.memsize`, in bytes) for the size question.
- **kubectl and openssl:** `command -v kubectl openssl`. kubectl is needed for the kubeconfig
  step: if it's missing, suggest `brew install kubectl`. (openssl comes with macOS.)
- **Kubeconfig folder** (`<kubedir>`, normally `~/.kube`): check that it can be written:
  `mkdir -p ~/.kube && : > ~/.kube/.vp-write-test && rm ~/.kube/.vp-write-test`. If that
  fails, ask (AskUserQuestion) whether to **Allow `~/.kube`** (approve it or allow it with
  `/permissions`, then check again) or use **Another folder** the user names. Refuse a folder
  inside a git work tree (`git -C <folder> rev-parse --is-inside-work-tree` succeeds) or a
  synced one (iCloud Drive, Dropbox, OneDrive, Google Drive), since it will hold the
  cluster's admin key; create it with `mkdir -p <folder> && chmod 700 <folder>`. Write
  `<kubedir>/<name>…` wherever this skill shows `~/.kube/<name>…`.

## 2. Ask

Ask with AskUserQuestion, in one call (offer the defaults first, "Other" lets them type):

- **Cluster name** (default `k3s`; use the skill argument if given). Lowercase letters,
  digits and `-` only, starting with a letter, at most 20 characters. The containers are
  `<name>-server` and `<name>-agent1` … `<name>-agentN`, on the network `<name>-network`.
- **Agents** (worker containers): **1**, **2** (default) or **3**; up to 10 via "Other".
- **Node size**:

  | Size | Server | Each agent | Data volume per node |
  |---|---|---|---|
  | **Small** (default) | 2 CPU, 2 GB | 2 CPU, 2 GB | 20 GB |
  | **Medium** | 4 CPU, 4 GB | 4 CPU, 4 GB | 40 GB |
  | **Large** | 4 CPU, 8 GB | 4 CPU, 8 GB | 60 GB |

  Put each size's total memory for the chosen agent count in its option description (for
  example "6 GB in all"). Volumes only use the space actually written.
- **Ingress**: **Keep Traefik** (default; k3s's built-in ingress controller, answers on ports
  80 and 443) or **No Traefik** (to bring your own, such as ingress-nginx).

Then check:
- `container_query list`, `container_query volumes` and `network_query list`: none of the
  names (containers, volumes `<node>-data` and `<node>-etc` for every node, network) may
  exist. If one does, say which and ask for another cluster name.
- `~/.kube/<name>.yaml` and `~/.kube/<name>-admin.key`: if either exists, ask before
  replacing it, or pick another name.
- If the cluster's memory is more than about 60% of the Mac's, warn that the Mac may slow
  down and offer a smaller size or fewer agents.

## 3. Confirm

Show a short plan and ask to go ahead (AskUserQuestion: **Create the cluster** / **Change
something** / **Cancel**):

- the containers with role, CPU and memory, and the total memory;
- the k3s version (step 5; say "the current stable k3s" if not resolved yet);
- the network `<name>-network` (shared: internet access, reachable from the Mac);
- two volumes per node (`<node>-data`, `<node>-etc`) holding the cluster's state;
- the kubeconfig `~/.kube/<name>.yaml` and its key `~/.kube/<name>-admin.key`;
  `~/.kube/config` isn't touched;
- the time: usually 3–5 minutes, most of it downloading the k3s image (about 80 MB) once.

## 4. Create the network

1. Pick the subnet: `192.168.<n>.0` with `<n>` random in 100–250, skipping any `<n>` already
   used by another network (`network_query list`, then `network_query info` for each) or by the
   Mac (`netstat -rn -f inet | grep '^192\.168\.'`). Don't let VirtualProg pick one: its
   random subnets can fall in `172.16–31.x` or `10.x`, which can overlap k3s's pod and service
   networks (`10.42.0.0/16`, `10.43.0.0/16`).
2. `network_manage add` with `network: <name>-network`, `type: "Shared"` and that `subnet`.
3. The addresses are fixed from here on (`<prefix>` is the subnet without its last `.0`, for
   example `192.168.105`): server `<prefix>.10`, agents `<prefix>.11` … `<prefix>.<10+N>`.

## 5. Image, token and volumes

1. Resolve the current stable k3s version on the Mac:

   ```bash
   curl -s -o /dev/null -w '%{redirect_url}' https://update.k3s.io/v1-release/channels/stable
   ```

   The URL ends in the version, such as `v1.37.3+k3s1`. The image tag replaces `+` with
   `-`: `<image>` is `rancher/k3s:v1.37.3-k3s1`. Don't use `rancher/k3s:latest`: it lags
   behind stable. If the lookup fails, ask the user for a version.
2. `container_manage pull` with `reference: <image>` and `platform: "linux/arm64"`; poll
   `container_query images` until it's listed (or the pull failed: explain and stop). Every
   node uses this one image, so they all run the same k3s.
3. Make the join token on the Mac: `openssl rand -hex 32` (`<token>`). All nodes share it.
   It's stored in the containers' environment, like any cluster join secret.
4. For every node (`<node>` = `<name>-server`, `<name>-agent1` …), `container_manage
   create_volume` twice: `volume: <node>-data` with `size_gb` from the size table, and
   `volume: <node>-etc` with `size_gb: 1`.

## 6. Start the server

The shared settings, written `<node settings>` below, go into every node's `run` call
exactly as shown:

```json
"image": "<image>",
"platform": "linux/arm64",
"entrypoint": "/bin/sh",
"cap_add": ["ALL"],
"tmpfs": ["/run", "/var/run"],
"sysctls": ["vm.overcommit_memory=1", "kernel.panic=10", "kernel.panic_on_oops=1",
            "net.ipv4.ip_forward=1", "net.bridge.bridge-nf-call-iptables=1",
            "net.bridge.bridge-nf-call-ip6tables=1", "net.ipv4.conf.all.route_localnet=1"],
"restart": "on-failure",
"notes": "k3s cluster <name> (VirtualProgK3sContainers)"
```

The command always starts with the setup script, written `<cgroup prelude>` (it makes
`/proc/sys` writable, then sets up cgroups):

```
-c "mount -o remount,rw /proc/sys; mkdir -p /sys/fs/cgroup/init; for p in $(cat /sys/fs/cgroup/cgroup.procs); do echo $p > /sys/fs/cgroup/init/cgroup.procs 2>/dev/null; done; sed -e 's/ / +/g' -e 's/^/+/' /sys/fs/cgroup/cgroup.controllers > /sys/fs/cgroup/cgroup.subtree_control; exec /bin/k3s
```

and ends with the kube-proxy arguments, written `<proxy args>`:

```
--kube-proxy-arg=conntrack-max-per-core=0 --kube-proxy-arg=conntrack-tcp-timeout-established=0 --kube-proxy-arg=conntrack-tcp-timeout-close-wait=0"
```

(the closing `"` ends the `-c` string). The command is one line: join the pieces with spaces.

1. `container_manage run` with `<node settings>` and:
   - `name: <name>-server`, `hostname: <name>-server`;
   - `networks: ["<name>-network:<prefix>.10"]`;
   - `volumes: ["<name>-server-data:/var/lib/rancher/k3s", "<name>-server-etc:/etc/rancher"]`;
   - `env: ["K3S_TOKEN=<token>"]`;
   - `cpus` and `memory_mib` from the size table;
   - `command`: `<cgroup prelude> server --tls-san <prefix>.10 --write-kubeconfig-mode 644`,
     then ` --disable=traefik` if the user chose No Traefik, then ` <proxy args>`.
2. Poll `container_query info` for `<name>-server` until `status` is `running` (or it
   exited: go to step 10).
3. The server takes 1–2 minutes to finish starting. Every 15 s, `container_manage exec` with
   `container: <name>-server`, `command: "kubectl get nodes"` until `<name>-server` is
   `Ready` with the `control-plane` role (up to 4 minutes). If the container exits, read
   `container_query logs` (`max_kb: 8`) and go to step 10.

## 7. Start the agents

For each agent `<name>-agent<i>` (i = 1 … N), `container_manage run` with `<node settings>` and:
- `name` and `hostname`: `<name>-agent<i>`;
- `networks: ["<name>-network:<prefix>.<10+i>"]`;
- `volumes: ["<name>-agent<i>-data:/var/lib/rancher/k3s", "<name>-agent<i>-etc:/etc/rancher"]`;
- `env: ["K3S_TOKEN=<token>", "K3S_URL=https://<prefix>.10:6443"]`;
- `cpus` and `memory_mib` from the size table;
- `command`: `<cgroup prelude> agent <proxy args>`.

The agents can all start at once. Then exec `kubectl get nodes` in the server every 15 s, up to
3 minutes, until every agent is `Ready`. If one doesn't appear, read its `container_query logs`
(`max_kb: 8`), explain the error, and go to step 10.

## 8. Kubeconfig on the Mac

The kubeconfig authenticates with a client certificate whose private key is made on the Mac and
never leaves it: only the certificate request goes into the cluster, and the signed certificate
comes back. Claude Code never reads the key.

1. Make the key and request on the Mac:

   ```bash
   cd ~/.kube
   (umask 077; openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out <name>-admin.key)
   openssl req -new -key <name>-admin.key -subj "/CN=<name>-admin" | base64 | tr -d '\n'
   ```

   The output (`<csr>`) is the request; it holds no secret.
2. Have the cluster sign it and give the user `cluster-admin`. `container_manage exec` in
   `<name>-server` with:

   ```
   sh -c 'printf "%s\n" "apiVersion: certificates.k8s.io/v1" "kind: CertificateSigningRequest" "metadata:" "  name: <name>-admin" "spec:" "  request: <csr>" "  signerName: kubernetes.io/kube-apiserver-client" "  expirationSeconds: 315360000" "  usages: [\"client auth\"]" | kubectl apply -f - && kubectl certificate approve <name>-admin && kubectl create clusterrolebinding <name>-admin --clusterrole=cluster-admin --user=<name>-admin'
   ```

   (`expirationSeconds` asks for 10 years; k3s caps it at its own client certificate
   lifetime, one year. Note the expiry for the hand-over: step 9 shows it.)
3. Fetch the signed certificate and the cluster's CA (both public) with exec in the server:
   `kubectl get csr <name>-admin -o jsonpath={.status.certificate}` (`<cert>`, base64; if
   empty, wait 5 s and ask again) and `base64 -w0 /var/lib/rancher/k3s/server/tls/server-ca.crt`
   (`<ca>`).
4. Build the kubeconfig on the Mac:

   ```bash
   cd ~/.kube
   echo '<cert>' | base64 -d > <name>-admin.crt
   echo '<ca>' | base64 -d > <name>-ca.crt
   export KUBECONFIG=~/.kube/<name>.yaml
   kubectl config set-cluster <name> --server=https://<prefix>.10:6443 --certificate-authority=<name>-ca.crt --embed-certs
   kubectl config set-credentials <name>-admin --client-certificate=<name>-admin.crt --client-key=<name>-admin.key --embed-certs
   kubectl config set-context <name> --cluster=<name> --user=<name>-admin
   kubectl config use-context <name>
   chmod 600 <name>.yaml; rm <name>-admin.crt <name>-ca.crt
   ```

   Keep `<name>-admin.key`: it's embedded in the kubeconfig, but a new certificate (step 8.2
   again, after `kubectl delete csr <name>-admin`) needs it. Never merge into
   `~/.kube/config` or change that file.
5. Clean up the request in the cluster: exec `kubectl delete csr <name>-admin` in the server.

## 9. Verify

1. `KUBECONFIG=~/.kube/<name>.yaml kubectl get nodes -o wide` on the Mac: the server and every
   agent `Ready` with their static IPs.
2. `kubectl get pods -A` (same KUBECONFIG): the `kube-system` pods should be `Running` or
   `Completed`; give it up to 2 minutes, since some are still starting.
3. Note the certificate's expiry:
   `openssl x509 -noout -enddate -in <(kubectl config view --raw -o jsonpath='{.users[0].user.client-certificate-data}' | base64 -d)`.

## 10. If something fails

Don't leave a half-made cluster without saying so. List what was created (network, volumes,
containers, kubeconfig and key) and offer, with AskUserQuestion: **Keep it to investigate**
(give the commands from the troubleshooting table below) or **Remove it**. To remove, after
confirming the exact names with the user: `container_manage kill` then `delete` for each
container, `delete_volume` for each volume, `destructive_action network_delete` for the
network, then `rm ~/.kube/<name>.yaml ~/.kube/<name>-admin.key`.

## 11. Hand over

Finish with a summary in this shape (fill in the real values; only mention Traefik if kept):

```markdown
**Cluster `<name>` is ready**: k3s <version>, <1+N> nodes, each in its own container.

| Node | Role | IP | CPU / memory |
|---|---|---|---|
| <name>-server | control plane | <prefix>.10 | 2 / 2 GB |
| <name>-agent1 | worker | <prefix>.11 | 2 / 2 GB |

**Use it**
    export KUBECONFIG=~/.kube/<name>.yaml
    kubectl get nodes

**Files on your Mac**: kubeconfig `~/.kube/<name>.yaml` and its key
`~/.kube/<name>-admin.key` (certificate valid until <expiry>).
```

Then a short **Good to know** list:

- **Try it:**
  `kubectl create deployment hello --image=nginx --replicas=2`, then
  `kubectl expose deployment hello --type=LoadBalancer --port=8080 --target-port=80` and open
  `http://<prefix>.10:8080`. k3s's ServiceLB gives `LoadBalancer` services the node IPs, which
  the Mac reaches directly. With Traefik, ports 80 and 443 are taken by it: give other
  services another port, or publish them with an Ingress on `http://<prefix>.10`.
- **Storage:** the default `local-path` StorageClass keeps volumes on the node the pod runs
  on, inside that node's `-data` volume.
- **Stopping and starting:** stop the agents, then the server, in VirtualProg's Containers
  list; start the server first next time. Every node keeps its IP and its data.
- **Inside a node:** VirtualProg's container Terminal (or asking Claude) runs commands in a
  node; `kubectl` works in the server container.
- **Removing it:** delete the containers, then the volumes `<node>-data` and `<node>-etc`,
  then the network `<name>-network`, then `~/.kube/<name>.yaml` and
  `~/.kube/<name>-admin.key`.

## Adding agents later

When asked to add agents to a cluster this skill made:
1. Find the cluster: `<name>-server` and its agents in `container_query list`, the network's
   prefix and the next free agent numbers.
2. Read the token and image from the server: `container_query info` for `<name>-server`
   (`env` has `K3S_TOKEN`, `image` the tag).
3. Repeat steps 5.4 (volumes for the new agents only) and 7 for them. The server can keep
   running.

## Troubleshooting

Use these when a step fails, and give the relevant ones to a user who keeps a failed cluster:

| Symptom | Check | Usual cause and fix |
|---|---|---|
| `read-only file system` on `/proc/sys/…` (in the log, or a pod stuck in `ContainerCreating`) | `container_query logs`, `kubectl describe pod` | The command doesn't start with the full `<cgroup prelude>`: fix it with `container_manage update`, then restart the node |
| Exits with `cannot enter cgroupv2 … invalid state` | `container_query logs` | The cgroup prelude is missing from the command: fix it with `update` |
| Node `Failed` with `configureDns` or another I/O error; boot log shows `EXT4-fs error` | `container_query logs` with `boot: true` | Its root file system was damaged when VirtualProg quit unexpectedly: `container_manage kill`, then `reset` (the volumes keep the node's data), then `start` |
| `structure needs cleaning` in a node's log | `container_query logs` | Its data volume was damaged the same way. An agent: `kill` it, take the volumes off it (`update` with `volumes: []`), `delete_volume` and `create_volume` both, put them back, delete its `<agent>.node-password.k3s` secret in the server, then `start`. The server holds the cluster's state: recreating its volumes means a new cluster |
| Server not `Ready` after 4 minutes | `container_query logs` | Usually low memory: give the server at least 2 GB |
| Agent missing from `get nodes` | the agent's `container_query logs` | Wrong `K3S_URL` or token, or the server isn't running |
| `Node password rejected` in an agent's log | — | The agent's `-etc` volume was replaced: in the server, `kubectl delete secret -n kube-system <agent>.node-password.k3s`, then restart the agent |
| `kubectl`: connection refused or timeout | `kubectl config view --minify` | Server stopped, or the network `<name>-network` is disabled |
| `kubectl`: certificate error | the server address in the kubeconfig | Use `<prefix>.10` (it's in the certificate); other names aren't |
| `kubectl`: `Unauthorized` | the certificate's expiry (step 9.3) | It expired: repeat step 8 |
| `LoadBalancer` service stays `<pending>` | `kubectl get svc -A` | Its port is taken by another service on every node (often Traefik on 80/443): use another port |
