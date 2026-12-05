# REST API

Everything the UI does with clusters, hosts, VMs, volumes and CD-ROM media is available as JSON under `/api/v1`, except consoles. The contract is `docs/rest_api.yaml` (OpenAPI) in the repository.

## Authentication: API tokens

Send `Authorization: Bearer svmm_<id>_<secret>`.

1. Log in to the web UI and open **API tokens**.
2. Give it a name, a role and an expiry (default 90 days, empty = never). **Copy the secret now**: it is shown once and only a hash is stored.

```
export SVMM=http://server:4000
export TOKEN=svmm_0123456789abcdef_...
curl -s -H "Authorization: Bearer $TOKEN" $SVMM/api/v1/me
```

Rules:

* A token has a role (viewer, power_user, admin) that can only **lower** what its user may do. You cannot create a token above your own role.
* The user is checked on every request: deleting the user or changing their role or clusters affects their tokens immediately. Revoke a token on the same page or with `DELETE /api/v1/tokens/:id`.
* Tokens are an interim scheme; JWT/OIDC is planned and will replace them without changing the endpoints.

## Roles and clusters

| Role | Endpoints |
|---|---|
| viewer | `GET /vms`, `GET /vms/:agent/:uuid`, `GET /me`, own tokens |
| power_user | everything about hosts, volumes, commands, and every VM action (create, delete, XML, power, CD-ROM) on their clusters |
| admin | all clusters; clusters, host assignment, users, other people's tokens, audit |

What is outside a user's clusters answers **404**, not 403, so nothing leaks. A power user creating a VM must name a host or cluster of theirs (or have exactly one cluster); the scheduler never places outside their clusters.

## Asynchronous actions

Actions that reach an agent answer `202`:

```
{"command": {"id": "cmd-...", "agent_id": "svma-kvm1", "url": "/api/v1/commands/cmd-..."}}
```

Poll `GET /api/v1/commands/:id` until `status` is `ok`, `error` or `timeout`. Delivery is at-most-once; a `timeout` means no answer arrived, not that nothing happened.

## Examples

```
# Look around
curl -s -H "Authorization: Bearer $TOKEN" $SVMM/api/v1/clusters
curl -s -H "Authorization: Bearer $TOKEN" $SVMM/api/v1/hosts
curl -s -H "Authorization: Bearer $TOKEN" "$SVMM/api/v1/vms?cluster_id=<id>&state=running"
curl -s -H "Authorization: Bearer $TOKEN" $SVMM/api/v1/vms/<agent_id>/<vm_uuid>     # XML, devices

# Power: start, stop, force_stop, reboot, pause, resume
curl -s -X POST -H "Authorization: Bearer $TOKEN" $SVMM/api/v1/vms/<agent_id>/<uuid>/actions/reboot

# Create a VM
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"vm":{"name":"web-1","memory_mib":2048,"vcpus":2,"disk_kind":"new_qcow2","disk_size_gib":20,
       "source_kind":"iso","source_path":"/isos/install.iso"},"host_uuid":"<host>","start":true}' \
  $SVMM/api/v1/vms

# Replace the XML, change the CD-ROM, delete with storage
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"xml":"<domain>...</domain>"}' $SVMM/api/v1/vms/<agent_id>/<uuid>/xml
curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"path":"/isos/other.iso"}' $SVMM/api/v1/vms/<agent_id>/<uuid>/cdroms/sda     # null or "" ejects
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"remove_storage":true}' $SVMM/api/v1/vms/<agent_id>/<uuid>

# Volumes (a pool belongs to a connection)
B=$SVMM/api/v1/connections/<agent_id>/pools/default/volumes
curl -s -X POST -H "Authorization: Bearer $TOKEN" $B/refresh      # ask the agent to list
curl -s -H "Authorization: Bearer $TOKEN" $B                      # read the cached list and its age
curl -s -X DELETE -H "Authorization: Bearer $TOKEN" $B/old.qcow2
```

## Administration (admin)

```
# Create a cluster and move a host into it
curl -s -X POST  ... -d '{"name":"production"}' $SVMM/api/v1/clusters
curl -s -X PUT   ... -d '{"cluster_id":"<id>"}' $SVMM/api/v1/hosts/<host_uuid>/cluster    # null = unassigned

# Create a power user and give them clusters (this takes effect at once, also for their tokens)
curl -s -X POST  ... -d '{"username":"ana","password":"...","roles":["power_user"],"clusters":["<id>"]}' $SVMM/api/v1/users
curl -s -X PATCH ... -d '{"clusters":["<id1>","<id2>"]}' $SVMM/api/v1/users/ana
```

## Errors

`{"error": {"code": "...", "message": "...", "fields": {...}}}` with status 401 (no or bad token), 403 (role too low), 404, 409 (conflict, wrong VM state), 422 (invalid input; `fields` names them) or 503 (host or agent not available).

## Audit

Every request that changes something, and every refused one (401/403), is recorded with who (user and token), what, target, status, time and IP. Secrets and XML bodies are never stored. Admins read it with `GET /api/v1/audit?actor=&action=vm.&outcome=denied&limit=100`. Entries are kept 180 days. Actions done in the web UI are not audited yet.
