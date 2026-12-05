# Installation guide

SVMM has two parts:

| Part | Where it runs | What it is |
|---|---|---|
| **Server** (`SVMM/`) | one machine (a *primary*, optionally *replicas*) | Elixir/Phoenix: web UI on port 4000, REST API on `/api/v1`, gRPC for agents on port 50051 |
| **Agent** (`svmm-agent/`) | every compute node with libvirt | Go program that reports the host and its VMs and carries out commands |

There are no packages or releases yet: both parts are built from source. The agent needs **no inbound ports**; it connects out to the server.

> **Security.** The agent channel uses **mutual TLS**: the server and every agent have a certificate from your own private CA, and the server knows an agent by the common name of its certificate. In production both sides require it. For a quick try-out on a trusted machine, development mode (`mix phx.server` in dev) and `-insecure` use plain gRPC; never do that on a network you do not control. Section 3 makes the certificates.

## 1. Server

### Requirements

* Elixir 1.20 or newer and a matching Erlang/OTP, `git`, a C compiler.
* Ports `4000/tcp` (UI and API) and `50051/tcp` (agents) reachable.

SLES 16 ships Elixir 1.18, which is too old. Install it with `mise`:

```
sudo zypper addrepo https://mise.jdx.dev/rpm/mise.repo
sudo zypper refresh
sudo zypper install mise
echo 'eval "$(mise activate bash)"' >> ~/.bashrc    # then open a new shell
sudo zypper install -y gcc-c++ ncurses-devel libopenssl-devel inotify-tools git
mise use -g erlang@latest elixir@latest
elixir -v        # must say 1.20 or newer
```

### Get and build it

The three repositories must be **side by side** in one folder: the server and the agent both use `../svmm-proto` until a proto release is published.

```
mkdir svmm-workspace && cd svmm-workspace
git clone https://github.com/virtmm/svmm-proto.git
git clone https://github.com/virtmm/SVMM.git
git clone https://github.com/virtmm/svmm-agent.git      # on the compute nodes
cd SVMM
mix setup            # dependencies and web assets
```

### First start

The first time, give the administrator a password. Without it nobody can log in:

```
SVMM_ADMIN_PASSWORD='choose-a-password' LISTEN_IP=:: mix phx.server
```

Open `http://<server>:4000` and log in as `admin`. `LISTEN_IP` defaults to `127.0.0.1` in development, so set it (`::` = every interface, or the server's address) to reach the UI from another machine.

`SVMM_ADMIN_PASSWORD` creates `admin` when it does not exist, and **resets its password to that value on every start** while the variable is set. Remove the variable after the first start to keep a password you change later.

Open the firewall if the agents or your browser are on other machines:

```
sudo firewall-cmd --permanent --add-port=4000/tcp --add-port=50051/tcp
sudo firewall-cmd --reload
```

### Configuration file

Settings come from, in increasing priority: defaults, `/etc/svmm.conf`, `./svmm.conf`, environment variables. The file is plain `KEY=value` (no quotes, no `export`), so the same file works as a systemd `EnvironmentFile`:

```
# /etc/svmm.conf
LISTEN_IP=::
PORT=4000
#GRPC_PORT=50051
#EKV_DATA_DIR=/var/lib/svmm/ekv
#NODE_ROLE=primary
```

| Option | Default | Purpose |
|---|---|---|
| `LISTEN_IP` | `127.0.0.1` (dev), all interfaces (prod) | Address of the web UI. `::` = all, IPv4 and IPv6 |
| `PORT` | `4000` | Web UI and REST API |
| `SECRET_KEY_BASE` | none | **Required in production.** Signs cookies. Generate with `mix phx.gen.secret` |
| `PHX_HOST` | `DNS_CLUSTER_QUERY` or `localhost` | Name browsers use for the UI |
| `SVMM_ADMIN_PASSWORD` | none | Creates/resets the `admin` user (see above) |
| `GRPC_ENABLED` | `true` | `false`, `0` or `no` turns the agent listener off |
| `GRPC_PORT` | `50051` | gRPC port for agents |
| `GRPC_TLS` | on (off in the dev environment) | `false`, `0` or `no` turns TLS off for the agent channel. **Development only**: anyone who can reach the port could claim any agent identity |
| `GRPC_TLS_CERT` | `/etc/svmm/pki/server.crt` | Server certificate |
| `GRPC_TLS_KEY` | `/etc/svmm/pki/server.key` | Its private key |
| `GRPC_TLS_CA` | `/etc/svmm/pki/ca.crt` | CA that signs the agents' certificates; agents without a certificate from it are refused |
| `NODE_ROLE` | `primary` | `primary` or `replica` |
| `NODE_NAME` | none | Long Erlang node name; needed with more than one node |
| `ERLANG_COOKIE` | none | Shared secret between server nodes |
| `DNS_CLUSTER_QUERY` | none | Address of the primary (replicas find it with this) |
| `EKV_DATA_DIR` | `data/ekv_store` | Where the database lives. **Back this up** |
| `CLUSTER_SIZE` | `1` | Number of EKV members |
| `EKV_SHARDS` | `2` | Number of EKV shards |
| `EKV_STALE_STARTUP` | none | `trust` or `wipe`: what a multi-member primary does with stale data at startup (one start only) |

### Production notes

* Want a standby copy of the server? See [Primary and replicas](Primary-and-replicas).

* Run with `MIX_ENV=prod` after `mix assets.deploy`, and set `SECRET_KEY_BASE`.
* In production the gRPC listener **refuses to start** unless the three `GRPC_TLS_*` files exist (or you set `GRPC_TLS=false`). See section 3.
* In production the UI forces HTTPS (HSTS): put it behind a reverse proxy that terminates TLS and sets `X-Forwarded-Proto`, or you will be redirected in a loop over plain HTTP.
* Run it under systemd with `EnvironmentFile=/etc/svmm.conf`.
* Failover to a replica is manual: stop the old primary first, then promote. See [Primary and replicas](Primary-and-replicas).

## 2. Agent

Run one agent per libvirt connection on every compute node.

### Requirements

* Go 1.26 or newer, `gcc`, and the libvirt development headers (the agent uses libvirt through CGO):

  ```
  sudo zypper install libvirt-devel         # SLES / openSUSE
  # Debian/Ubuntu: sudo apt install libvirt-dev     Fedora/RHEL: sudo dnf install libvirt-devel
  ```
* libvirt installed and running (`systemctl enable --now libvirtd`), and the user running the agent allowed to use it (root, or in the `libvirt` group for `qemu:///system`).
* Optional helper programs, reported to the server as capabilities when found: `qemu-img`, `swtpm`, `virtiofsd`, `genisoimage` or `xorriso`.

### Build

```
git clone https://github.com/virtmm/svmm-agent.git
git clone https://github.com/virtmm/svmm-proto.git      # next to it
cd svmm-agent
make build            # bin/svmm-agent and bin/svmm-fake-agent
```

The agent builds against `../svmm-proto` (a `replace` in `go.mod`), so clone `svmm-proto` next to `svmm-agent` on the build machine. You can also build once and copy `bin/svmm-agent` to the nodes.

### Connect it

After making the certificates (section 3):

```
sudo bin/svmm-agent -server <server>:50051 \
  -tls-cert /etc/svmm-agent/pki/agent.crt -tls-key /etc/svmm-agent/pki/agent.key -tls-ca /etc/svmm-agent/pki/ca.crt
```

With those files in `/etc/svmm-agent/pki/` (`agent.crt`, `agent.key`, `ca.crt`, the defaults) the flags are not needed. The agent refuses to start if the certificate was not issued for its agent id, and trusts **only** the given CA. Always include the port. For a try-out without certificates, add `-insecure` (and start the server with `GRPC_TLS=false`). Within a few seconds the host appears in the UI under **Hosts** (Unassigned). Settings can also be given as environment variables (priority: flags, then environment, then defaults):

| Flag | Environment | Default | |
|---|---|---|---|
| `-server` | `SVMM_SERVER_ADDR` | `localhost:50051` | Server gRPC address |
| `-tls-cert` | `SVMM_TLS_CERT` | `/etc/svmm-agent/pki/agent.crt` | Agent certificate. Its common name must equal the agent id |
| `-tls-key` | `SVMM_TLS_KEY` | `/etc/svmm-agent/pki/agent.key` | Its private key |
| `-tls-ca` | `SVMM_TLS_CA` | `/etc/svmm-agent/pki/ca.crt` | CA that signed the server certificate. The only CA trusted |
| `-insecure` | `SVMM_INSECURE` | `false` | No TLS. Development only; logged at every connection attempt |
| `-agent-id` | `AGENT_ID` | `svma-<hostname>` | Name of this connection |
| `-libvirt-uri` | `LIBVIRT_URI` | `qemu:///system` | `qemu:///session` for a user session |
| `-heartbeat-interval` | `HEARTBEAT_INTERVAL` | `30s` | |
| `-usage-interval` | `USAGE_INTERVAL` | `10s` | VM CPU/memory reports; `0` disables |

A machine can run two agents, one for `qemu:///system` and one for a user's `qemu:///session` (give each its own `-agent-id`); they appear as two connections of one host. **Consoles need a system connection.**

### Run it as a service

```
# /etc/systemd/system/svmm-agent.service
[Unit]
Description=SVMM agent
After=libvirtd.service network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/svmm-agent
Environment=SVMM_SERVER_ADDR=server.example.com:50051
# certificate files are read from /etc/svmm-agent/pki/ (see section 3)
Restart=always

[Install]
WantedBy=multi-user.target
```

`sudo install bin/svmm-agent /usr/local/bin/ && sudo systemctl enable --now svmm-agent`. The unit sets no `-agent-id`, so the id is `svma-<hostname>` and the certificate must be issued for exactly that.

### Try it without libvirt

`bin/svmm-fake-agent` reports a made-up machine so you can explore the UI:

```
bin/svmm-fake-agent -server <server>:50051 -insecure -host-uuid host-1 -hostname kvm1 -vms 5
```

It takes the same `-tls-cert`, `-tls-key` and `-tls-ca` flags as the agent.

## 3. Certificates for the agent channel (mutual TLS)

Until the `svmm pki` and `svmm-agent enroll` commands exist (planned), you make the certificates yourself. `SVMM/scripts/dev-pki.sh` does it with `openssl` only:

```
# on the server (or any trusted machine): CA, server certificate, one certificate per agent
scripts/dev-pki.sh /etc/svmm/pki server.example.com svma-kvm1 svma-kvm2
```

* The server name must be the name agents use in `-server` (it goes into the certificate).
* The agent names must be the agent ids (`svma-<hostname>` unless you set `-agent-id`): **the common name of the certificate is the agent's identity**, and the server closes the stream of an agent that sends events under any other name.
* Server: keep `server.crt`, `server.key` and `ca.crt` in `/etc/svmm/pki/` (or point `GRPC_TLS_*` at them). **Keep `ca.key` off the agents and the server if you can**; whoever has it can create agents.
* Each agent: copy `<id>.crt` as `agent.crt`, `<id>.key` as `agent.key` (mode 600) and `ca.crt` to `/etc/svmm-agent/pki/`.
* Certificates last 825 days. There is no renewal or revocation yet: to remove an agent, stop trusting it by replacing the CA, or block its address.

## 4. First steps after connecting

1. Log in as `admin`, open **Clusters**, create a cluster.
2. Open **Hosts**, open the new host, and assign it to the cluster.
3. Open **VMs**: the VMs libvirt already has appear within seconds. **Create VM** makes a new one.
4. (Optional) create an API token at **API tokens** and read [REST API](REST-API).

If a host does not appear: check `-server` includes the port, the firewall allows `50051`, the agent log shows it connected, and libvirt is running (the host shows a libvirt error otherwise).

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Cannot log in | `SVMM_ADMIN_PASSWORD` was never set; start once with it |
| UI unreachable from another machine | `LISTEN_IP` still `127.0.0.1`, or firewall |
| Redirect loop on login in production | TLS is not terminated in front of the UI (see Production notes) |
| Agent: `connection refused` / TLS error | wrong `-server`, port closed, certificate not from the server's CA, or the server name not in the server certificate; a plain (`-insecure`) agent cannot talk to a TLS server |
| Agent: `certificate is issued to X but the agent id is Y` | issue the certificate for the agent id, or set `-agent-id X` |
| Server does not start: `the agent channel needs TLS but these files cannot be read` | create the certificates (section 3), set `GRPC_TLS_*`, or `GRPC_TLS=false` for development |
| Server log: `the certificate says "X" but the event claims to be "Y"` | the agent runs with another `-agent-id` than its certificate's name |
| Host shows a libvirt error | `libvirtd` not running, or the agent user may not use the socket |
| Console says VNC listens on `0.0.0.0` | set the VM's VNC `listen` to `127.0.0.1` (Edit XML); the console only relays loopback or unix sockets |
