# Developer guide

## Repositories

Clone them **side by side**: the server and the agent both reference `../svmm-proto`.

| Repo | Language | What |
|---|---|---|
| `SVMM/` | Elixir umbrella | Control plane: web UI, REST API, gRPC, scheduler, topology |
| `svmm-agent/` | Go (CGO, libvirt) | Runs on compute nodes |
| `svmm-proto/` | protobuf; Go + Elixir packages | The wire contract. Generated code is committed |
| `docs/` | | `rest_api.yaml` (OpenAPI), `agent-spec.md`, `inventory-views.md`, `Authentication.md`, legacy AMQP schemas |
| `SVMM.wiki/` | | This wiki |

Key documents: `SVMM/SVMM_ARCHITECTURE.md` (the design; §21 is agent communication, UI, volumes, REST API), `SVMM/TODO.md` (what is done and planned), `SVMM/AGENTS.md`, each repo's `AGENTS.md`.

## The server umbrella (`SVMM/apps`)

| App | Role |
|---|---|
| `svmm_topology` | Persistent topology in **EKV**: clusters, hosts, connections, VM definitions. No runtime data. Depends on nothing else |
| `svmm` | Core: agent registry and liveness, VM power state (ETS), ingress, `Svmm.Inventory` (topology + runtime read model), auth, tokens, policy, audit, `Svmm.VmActions`, console sessions. No transport dependencies |
| `svmm_grpc` | gRPC adapter on `:50051`: turns CloudEvents into `%Svmm.Agents.Event{}` and sends commands on the agent's stream |
| `svmm_scheduler` | Decides which agent runs an action. **Every action goes through `SvmmScheduler.submit/2`**; nothing else calls `Svmm.Agents.command/3` |
| `svmm_web` | Phoenix LiveView UI and the REST API (`SvmmWeb.API.*`) |

Rules of thumb: persistent facts go in the topology (EKV); anything that changes constantly (liveness, power state, usage, pool volumes) is runtime data in ETS (`Svmm.Agents.RuntimeTables`). Dependencies point inward: web/grpc → scheduler/core → topology.

## Setup

Elixir 1.20+, Go 1.26+, libvirt headers (see the [Installation guide](Installation-guide) for SLES instructions).

```
cd SVMM
mix setup
SVMM_ADMIN_PASSWORD=dev mix phx.server          # http://localhost:4000, gRPC :50051
```

Without libvirt, drive it with the fake agent:

```
cd svmm-agent && make build
bin/svmm-fake-agent -server localhost:50051 -insecure -host-uuid host-1 -hostname kvm1 -vms 5
```

With libvirt: `bin/svmm-agent -server localhost:50051 -insecure`.

Primary/replica experiments: `SVMM/scripts/PRIMARY.sh`, `REPLICA.sh`, `REPLICA_AS_PRIMARY.sh`, described in `SVMM/scripts/MANUAL_TESTING.md`. `SVMM/scripts/CLEAN_STORAGE.sh` resets local data.

## Checks before you finish

| Where | Command | Notes |
|---|---|---|
| `SVMM/` | `mix precommit` | compile with warnings as errors, deps.unlock --unused, format, all tests. Must exit 0 |
| `svmm-agent/` | `go test -race -cover ./...`, `make lint` | keep coverage at 80% or more; **mock libvirt and the gRPC stream** (`Conn`/`Domain` interfaces in `internal/libvirt`, `internal/fake`) |
| `svmm-proto/` | `make check` | fails if the generated code is stale (also while changes are uncommitted: commit first) |

Conventions: Phoenix LiveView guidelines (wrap in `<Layouts.app>`, `to_form` and `<.input>`, unique DOM ids, test with `has_element?`, never `Process.sleep` in tests); `@spec` on public functions; keep `SVMM_ARCHITECTURE.md` and `TODO.md` current with the change.

## How a command travels

All traffic is [CloudEvents](https://cloudevents.io) in protobuf on **one** bidirectional gRPC stream, `svmm.agent.v1.AgentService/Connect` (plus `ConsoleTunnel` for console bytes). The message kind is the CloudEvent `type`, e.g. `io.svmm.command.change_media.v1`. Delivery is at-most-once; state is reconciled from the agent after every reconnect.

```
UI/API → SvmmScheduler.submit(action, params)      choose the agent (Placement)
       → Svmm.Agents.Command.build/3               validate and normalize params
       → Svmm.Grpc.CommandEncoder                  to a CloudEvent
       → stream → agent  commands.Handler          run, with a 60 s timeout
       → hypervisor.Hypervisor (libvirt / fake)
       ← command.result (+ vm / pool_volumes / ... events) → Svmm.Agents.Ingress
       → Registry, VmStates, PubSub "agents" → LiveViews reload
```

Inbound events pass `Svmm.Agents.Ingress.handle/1`, which updates the runtime stores and broadcasts on `Svmm.PubSub`. LiveViews use the `LiveRefresh` on_mount hook, which coalesces those events into one `:reload`.

### Adding an agent command (checklist)

1. **svmm-proto**: add the `.proto`, helpers in `events/events.go` and `elixir/lib/svmm_proto/events.ex`, tests, `make generate`, a row in the README, commit, tag. See `svmm-proto/docs/adding-a-message.md`. Never edit `gen/` or `elixir/lib/generated/`.
2. **Server**: `Svmm.Agents.Command` (`@actions`, `normalize`), `Svmm.Grpc.CommandEncoder`, a `Placement` entry (`@vm_actions` resolves the owner from `vm_uuid`; `@agent_actions` needs a pinned `agent_id`), and `Payload`/ingress for any new reply event.
3. **Agent**: the hypervisor interface (`hypervisor.go`, the `Unsupported` stub, the libvirt implementation, the fake), `commands/handler.go`, `agent.go` for extra reports, tests.
4. **Callers**: UI and/or REST API through `SvmmScheduler.submit/2`.
5. Docs: architecture, TODO, `rest_api.yaml`, this wiki.

Pin the server and the agent to the **same release tag** of svmm-proto in the end; the `path:`/`replace` references to `../svmm-proto` are for local work.

## Authentication and authorization

* Browser: session cookie, `SvmmWeb.UserAuth`. Roles are **not** enforced in the UI yet.
* REST API: bearer tokens (`Svmm.Auth.Tokens`, plug `SvmmWeb.API.Auth`). `Svmm.Auth.Policy` turns a user (+ token) into a *principal* `%{role, clusters, ...}` and answers `allowed?/2` and `sees_cluster?/2`. Roles: `viewer` (VMs and console), `power_user` (everything on assigned clusters), `admin` (all clusters, users, infrastructure). A token can only lower its user's role.
* Agent channel: `Svmm.Grpc.TLS` builds the listener credential (mTLS, TLS 1.3, client certificate required) and reads the peer certificate; `Svmm.Grpc.AgentServer` closes a stream whose event `source` differs from the certificate's common name. The agent side is `internal/transport`. The dev and test environments set `config :svmm, grpc_tls_default: false`; tests of TLS generate certificates with `:public_key.pkix_test_data` (see `tls_test.exs`).
* Replacing tokens with JWT/OIDC means replacing `SvmmWeb.API.Auth`; controllers only see the principal.
* Users: `Svmm.Auth.EKVBackend` (EKV `auth/users/<name>`, includes `roles` and `clusters`). Tokens: `auth/tokens/<id>`. Audit: `audit/<time>-<n>`.

### Adding a REST endpoint

1. A route in `router.ex` under `/api/v1`, an action in `SvmmWeb.API.*Controller` (`use SvmmWeb.API.Controller`).
2. Authorize first (`authorize(conn, :view | :read | :operate | :manage | :admin)`), then scope with `fetch_vm/3`, `fetch_host/2`, `fetch_connection/2` or `visible/3` so other clusters give 404.
3. Name the request for the audit trail with `audit(conn, "thing.action", target, safe_detail)` **before** anything can fail. Never put secrets or whole XML documents in `detail`.
4. Writes answer `accepted(conn, sent)` (202) after `SvmmScheduler.submit/2`.
5. Update `docs/rest_api.yaml`, add a test to `apps/svmm_web/test/svmm_web/api/api_test.exs` (it has a stub transport, two clusters, and one user per role) covering the allowed role, a denied role, and the other-cluster 404.

## Where things are

* UI pages: `apps/svmm_web/lib/svmm_web/live/` (`host_live`, `vm_live`, `cluster_live`, `account_live`). Shared components in `components/`.
* VNC console: the noVNC library is vendored in `apps/svmm_web/assets/vendor/novnc`; the shared client code is `assets/js/vnc_console.js`; the toolbar is `SvmmWeb.VmLive.ConsoleToolbar`. Nothing is fetched at runtime and no new JS dependency should be added without discussion.
* Create-VM form: `vm_live/new.ex`, with the XML template in `vm_live/xml_template.ex`. VM specs are validated by `Svmm.Agents.VmSpec`.
* Device parsing of domain XML: `Svmm.VmDevices`. Shared VM rules: `Svmm.VmActions`.
* Agent: `cmd/svmm-agent` (wiring only), `internal/config`, `internal/agent` (stream, heartbeats, reconnect), `internal/commands`, `internal/hypervisor`, `internal/libvirt`, `internal/fake`.

## Known gaps (see `TODO.md` for the full list)

* Mutual TLS exists with hand-made certificates (`SVMM/scripts/dev-pki.sh`); missing: `svmm pki`, `svmm-agent enroll`, renewal and revocation, and binding the console tunnel to the certificate identity. No release packaging for server or agent.
* Roles/cluster scope not enforced in the UI; no admin page for users and cluster access; UI actions are not audited.
* Libvirt-backed commands (delete, volumes, CD-ROM, XML edit) are covered by mocks, not by tests against a real libvirt.
* Create volume, cluster-level networks and storage, scheduler policies (SAP, GPU) are design only.
