# Primary and replicas

SVMM keeps its state (clusters, hosts, VM definitions, users, API tokens, audit) in **EKV**, a replicated key-value store on SQLite files. You run one **primary** and, optionally, any number of **replicas**:

| | Primary | Replica |
|---|---|---|
| Runs | web UI, REST API, gRPC for agents, the database as its writer | **only** the database, as a read-only copy |
| Listens on | `4000` (UI/API), `50051` (agents), Erlang distribution | Erlang distribution only. **No web UI, no gRPC** |
| Writes | yes | no: it receives every write from the primary |
| Count | exactly one | as many as you want |

There is **no automatic failover**. If the primary dies, a person decides to promote a replica (section 5). This is deliberate: SVMM cannot tell a dead primary from one that is alive but unreachable, and two primaries would corrupt the data.

## 1. How the database is shared

* Every node keeps its own database in its **`EKV_DATA_DIR`**: a few `shard_N.db` files (`EKV_SHARDS`, default 2) with their `-wal`/`-shm` companions.
* The primary is the only writer. A replica connects to it over **Erlang distribution** (same cookie, `epmd` on 4369 plus the distribution ports) and receives every change, which it stores in its own directory.
* A replica therefore always holds a complete, recent copy. Promotion needs **no data movement**: you stop the primary and start the replica's own directory as a primary.
* Only the stored state is copied. Live information (which agents are online, VM power state, usage, listed volumes) lives in memory on the primary and is rebuilt when the agents reconnect to the new primary, which takes a few seconds.
* The copy can lag. A write the primary accepted just before it died may not have reached the replica. Treat promotion after a crash as "the last moments may be missing".

### The one folder rule

In production every node uses **the same `EKV_DATA_DIR` path** (for example `/var/lib/svmm/ekv`) on its own machine, and the role is just `NODE_ROLE`. The directory a replica filled is the one the same machine uses when it becomes the primary. Nothing is copied or renamed.

The scripts in `SVMM/scripts/` use two different folders only because they let **one machine be both** primary and replica for testing (`data/ekv_store` for the primary, `data/replica_ekv_store` for the replica, and `REPLICA_AS_PRIMARY.sh` starts a primary on the replica's folder). Do not copy that into production.

## 2. What you need

| | |
|---|---|
| Software | the same SVMM version on every node ([Installation guide](Installation-guide)) |
| Erlang cookie | the same secret on every node (`ERLANG_COOKIE`) |
| Network between nodes | `4369/tcp` (epmd) and a fixed range for distribution, e.g. `9100-9155/tcp` |
| Names | the primary's node name must be `primary@<its IP>`; replicas look for exactly that |
| Time | clocks kept in sync (NTP) |

Fix the distribution port range on every node, or the firewall cannot be configured:

```
ELIXIR_ERL_OPTIONS="-kernel inet_dist_listen_min 9100 inet_dist_listen_max 9155"
```

```
sudo firewall-cmd --permanent --add-port=4369/tcp --add-port=9100-9155/tcp
sudo firewall-cmd --reload
```

Keep these ports to the server network: Erlang distribution gives full control of a node to anyone with the cookie.

## 3. Create the primary

`/etc/svmm.conf` on the primary (machine A, `10.0.0.1`). The same file works as a systemd `EnvironmentFile`:

```
NODE_ROLE=primary
NODE_NAME=primary@10.0.0.1
DNS_CLUSTER_QUERY=10.0.0.1
ERLANG_COOKIE=change-me-a-long-random-secret
EKV_DATA_DIR=/var/lib/svmm/ekv

LISTEN_IP=::
PORT=4000
SECRET_KEY_BASE=<mix phx.gen.secret>
SVMM_ADMIN_PASSWORD=<first start only>
GRPC_PORT=50051
```

| Setting | Meaning on a primary |
|---|---|
| `NODE_ROLE` | `primary` |
| `NODE_NAME` | `primary@<this machine's IP>`: the exact name replicas connect to |
| `DNS_CLUSTER_QUERY` | this machine's own IP, the same as in `NODE_NAME`. It is what replicas are told to connect to (see section 4) | 
| `ERLANG_COOKIE` | shared secret between the SVMM nodes |
| `EKV_DATA_DIR` | where the database lives. Back it up |

Start it (the working directory is the `SVMM` checkout):

```
set -a; . /etc/svmm.conf; set +a
ELIXIR_ERL_OPTIONS="-kernel inet_dist_listen_min 9100 inet_dist_listen_max 9155" \
  MIX_ENV=prod elixir --name "$NODE_NAME" -S mix phx.server
```

The gRPC server also needs its certificates (`GRPC_TLS_*`, see [Installation guide](Installation-guide) section 3).

For a first try on one machine, `SVMM/scripts/PRIMARY.sh` does the same in development: node `primary@127.0.0.1`, cookie `svmm_dev`, data in `data/ekv_store`, UI on port 4000, plain gRPC.

## 4. Connect a replica

`/etc/svmm.conf` on the replica (machine B, `10.0.0.2`):

```
NODE_ROLE=replica
NODE_NAME=replica@10.0.0.2
DNS_CLUSTER_QUERY=10.0.0.1          # the PRIMARY's address
ERLANG_COOKIE=change-me-a-long-random-secret      # identical to the primary
EKV_DATA_DIR=/var/lib/svmm/ekv      # the same path as on the primary
```

```
set -a; . /etc/svmm.conf; set +a
ELIXIR_ERL_OPTIONS="-kernel inet_dist_listen_min 9100 inet_dist_listen_max 9155" \
  MIX_ENV=prod elixir --name "$NODE_NAME" -S mix phx.server
```

`mix phx.server` is the same command; the role decides what starts. On the replica nothing listens on 4000 or 50051.

On first start the replica copies everything from the primary. Then check from the replica (`iex --name ... -S mix`, or the running node's shell):

```elixir
Node.list()
# => [:"primary@10.0.0.1"]
EKV.scan(:svmm_cluster, "") |> Enum.count()
# => a number close to the same count on the primary
```

On the primary's log you will see the replica connect. For a first try on one machine use `SVMM/scripts/REPLICA.sh`: node `replica@127.0.0.1`, data in `data/replica_ekv_store`, `DNS_CLUSTER_QUERY=127.0.0.1`.

### Prepare the replica for the day it is needed

A replica that becomes primary must be able to serve agents and users immediately, so on the replica keep ready:

* the same SVMM version and `/etc/svmm.conf` for the primary role (keep it as `/etc/svmm.primary.conf`);
* the **server TLS certificate and key** (`/etc/svmm/pki/`). The certificate must be valid for the name the agents use for the server (see "Agents" below);
* the same `SECRET_KEY_BASE` and `ERLANG_COOKIE`, so existing browser sessions survive and the other replicas can join;
* the firewall open for `4000` and `50051`.

## 5. Move the primary to a replica (promotion)

Use this for planned maintenance and for a failed primary. Steps, in order:

1. **Make sure the old primary is really stopped.** `systemctl stop svmm` (planned), or power it off or cut it from the network (failure). Two primaries at once would diverge and lose data. SVMM has only a weak guard: at boot a primary pings `primary@<DNS_CLUSTER_QUERY>` and refuses to start if that node answers, and it skips the ping when that name is its own, which is the case with the settings above. So **the check will not save you here: you are the safeguard**, and a node that is alive but only unreachable cannot be seen at all.
2. **Stop the replica** that will become the primary (it must not run as a replica and a primary at once).
3. **Start it as a primary on the same folder.** Change only the role, the names and the port; keep `EKV_DATA_DIR` as it is:

   ```
   NODE_ROLE=primary
   NODE_NAME=primary@10.0.0.2
   DNS_CLUSTER_QUERY=10.0.0.2          # its own address now
   ERLANG_COOKIE=... (unchanged)
   EKV_DATA_DIR=/var/lib/svmm/ekv      # unchanged: the replica's copy
   LISTEN_IP=::
   PORT=4000
   ```

   ```
   set -a; . /etc/svmm.primary.conf; set +a
   MIX_ENV=prod elixir --name "$NODE_NAME" -S mix phx.server
   ```

   In development this is `SVMM/scripts/REPLICA_AS_PRIMARY.sh`: it starts `primary@127.0.0.1` on `data/replica_ekv_store`, with the UI on port 4002. Make sure the old primary is gone before you start it.
4. **Check** that the data is there: log in, see your clusters and VMs, and `curl -s localhost:4000` answers. Hosts show offline for a moment until the agents reconnect.
5. **Point agents and users at the new primary** (next section).
6. **Reconfigure the other replicas**: their `DNS_CLUSTER_QUERY` must become the new primary's IP, and they need a restart.

If the replica was off for more than 7 days, EKV considers its data stale. A replica wipes itself and resyncs; a primary with `CLUSTER_SIZE=1` (the normal case) trusts its data and starts. See `SVMM_ARCHITECTURE.md` §10.3.

### Agents, users and addresses

Agents connect to one address (`-server host:50051`) and the browser to the UI. The simplest setup is to give them a **name** that you move: a DNS record, or a floating IP, that points to the current primary. Then nothing on the agents changes at failover; they reconnect on their own within the retry backoff (up to 30 s). If you use plain addresses, every agent's `-server` and every user's bookmark must change.

With mutual TLS the server certificate must contain that shared name, and the new primary needs the same certificate, key and CA as the old one, since the agents trust only that CA. Agent certificates stay valid.

There is no floating-IP support or agent "redirect" in SVMM yet.

### Bring the old primary back as a replica

Never start the old primary as a primary again. After repairing it:

1. **Keep a copy** of its `EKV_DATA_DIR` (`cp -a`): writes it accepted but never replicated exist only there.
2. Set it up as a replica of the *new* primary (section 4): `NODE_ROLE=replica`, `NODE_NAME=replica@<its IP>`, `DNS_CLUSTER_QUERY=<new primary IP>`, same cookie, same `EKV_DATA_DIR`.
3. Start it. It resyncs from the new primary (a stale one wipes its files first).

To move the role back later, repeat section 5 in the other direction.

## 6. Scripts reference (`SVMM/scripts/`)

All three start `iex --name <node> -S mix phx.server` in the development environment on one machine, with `ERLANG_COOKIE` defaulting to `svmm_dev` and `DNS_CLUSTER_QUERY` to `127.0.0.1`. Environment variables you set beforehand win.

| Script | Node | Role | `EKV_DATA_DIR` | Web | Use |
|---|---|---|---|---|---|
| `PRIMARY.sh` | `primary@127.0.0.1` | primary | `data/ekv_store` | `4000` | the writer |
| `REPLICA.sh` | `replica@127.0.0.1` | replica | `data/replica_ekv_store` | none (`PORT=4001` is set but nothing listens) | the copy |
| `REPLICA_AS_PRIMARY.sh` | `primary@127.0.0.1` | primary | `data/replica_ekv_store` | `4002` | promotion test: the replica's data as a primary |
| `CLEAN_STORAGE.sh` | | | deletes both data folders | | reset between tests |

Try the whole flow on one machine, in three terminals: `PRIMARY.sh`, then `REPLICA.sh` (watch `Node.list()` show the primary), stop the primary with Ctrl-C twice, wait a moment, run `REPLICA_AS_PRIMARY.sh` and check the data is there. `SVMM/scripts/MANUAL_TESTING.md` has the checks, and a two-machine variant.

Settings can come from `svmm.conf` instead of the environment (`./svmm.conf` or `/etc/svmm.conf`; the environment wins). Keys: `NODE_NAME`, `NODE_ROLE`, `ERLANG_COOKIE`, `EKV_DATA_DIR`, `DNS_CLUSTER_QUERY`, `CLUSTER_SIZE` (1), `EKV_SHARDS` (2).

## Troubleshooting

| Symptom | Cause |
|---|---|
| Replica: `Node.list()` is empty | wrong `DNS_CLUSTER_QUERY`, different cookie, `4369` or the distribution ports blocked, or the primary's node name is not `primary@<that IP>` |
| New primary refuses to start: "Another primary is already running at ..." | the node it pings (`primary@<DNS_CLUSTER_QUERY>`) is up. If that is the old primary, stop it; if you copied the replica's config, check `DNS_CLUSTER_QUERY` |
| Replica starts and "wipes" files | its copy was older than 7 days (stale). Expected: it resyncs from the primary |
| New primary: everything offline | agents have not reconnected yet, or they still point at the old address |
| Agents cannot connect after promotion | server certificate does not cover the name they use, or the new primary has another CA |
| Primary refuses to start with `CLUSTER_SIZE>1` | multi-member clusters are not designed yet; keep `CLUSTER_SIZE=1` |
