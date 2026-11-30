# Server

You need to define a new password the first time you use it.

Open your SVMM folder and type:
- `SVMM_ADMIN_PASSWORD`set the first admin login. 
- Run `SVMM_ADMIN_PASSWORD="my_new_password" mix phx.server` to set up the admin password on first use. You won't be able to login without it and it will complain if the password has never been set.

# Find the configuration

There are several options to set up configuration for SVMM:

1. Defaults.
2. OS environment variables.
3. The `svmm.conf` file. The file should be at `./svmm.conf` or at `/etc/svmm.conf`.

## `svmm.conf` / environment options

|Option|Default| Purpose|
|------|-------|--------|
|NODE_ROLE|`primary`|`primary` or `replica`.|
|NODE_NAME|none| Long Erlang node name. Required when more than one node is used in distributed Erlang|
|ERLANG_COOKIE | none | Shared secret for server-to-server communication.|
|DNS_CLUSTER_QUERY | none | Address of the primary. A replica uses it to find and connect to the primary. A primary uses it to check that no other primary is already running.|
|EKV_DATA_DIR | data/ekv_store (relative to the working directory) | Data folder for the EKV database.|
|CLUSTER_SIZE | 1 | Number of EKV members.|
|EKV_SHARDS | 2 | Number of EKV shards.|
|GRPC_PORT | 50051 | gRPC listener port for agents.|
|GRPC_ENABLED | true | false, 0 or no turns the gRPC listener off.|
|EKV_STALE_STARTUP | none | `trust` or `wipe`. Tells a multi-member primary what to do when it finds stale EKV data at startup. It applies to one start only.|






