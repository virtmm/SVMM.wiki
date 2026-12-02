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

The server requires Elixir 1.19 at least to run. The default Elixir version on SLES 16.1 is 1.18 so we are going to install it through `mise`:

```
$ sudo zypper addrepo https://mise.jdx.dev/rpm/mise.repo
$ sudo zypper refresh
$ sudo zypper install mise
$ echo 'eval "$(mise activate bash)"' >> ~/.bashrc
```

Now you can use mise to install asdf as your user, but first you need to install some utilities required to compile erlang

```
sudo zypper install -y gcc-c++ ncurses-devel  libopenssl-devel inotify-tools
mise install erlang
mise install elixir
```


You can actually see that the agent is connecting and sending information.
```
$ sudo bin/svmm-agent --insecure --server lab.local:50051
# Insecure until TLS is available to avoid MITM (don't do this in production)
# Include the port
```

By default the development server only listens on 127.0.0.1. You can create a simple configuration file to avoid having to pass LISTEN_IP as an env variable.

`/etc/svmm.conf' 

```
chargio@lab:~> cat /etc/svmm.conf
# SVMM configuration. Same file works as a systemd EnvironmentFile.
# No quotes and no "export": values are read literally.

# --- web UI (read by config/runtime.exs) ---
LISTEN_IP=::
PORT=4000
# Prod only (releases). Generate with: mix phx.gen.secret
#SECRET_KEY_BASE=replace-with-64+-random-chars
# Name or IP that browsers use to reach the UI
#PHX_HOST=10.1.2.3

# --- gRPC for agents (read by Svmm.Config) ---
#GRPC_ENABLED=true
#GRPC_PORT=50051

# --- storage and role (read by Svmm.Config) ---
#NODE_ROLE=primary
#EKV_DATA_DIR=/var/lib/svmm/ekv
```


You will have to disable the firewall or open the ports if you want to connect remotely.
```
$ sudo firewall-cmd --permanent --add-port=4000/tcp --add-port=50051/tcp # for web-ui and grpc
$ sudo firewall-cmd --reload
```






## How to install Erlang easily (currently not working)

### Add the Erlang-devel repo
```
sudo zypper ar -f https://download.opensuse.org/repositories/devel:/languages:/erlang/openSUSE_Factory/ erlang
sudo zypper install erlang-devel
````

### Install Elixir 1.20+
`sudo zypper install elixir`

### Check that the version is correct
```
elixir -v





# The agent (on SLES 16)
In order to use libvirt, the agent requires to use CGO.

1. Make sure that libvirt is intalled and running
2. Install the necessary headers: `sudo zypper install libvirt-devel`




