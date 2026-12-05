# User guide

## Concepts

* **Cluster**: a group of hosts you choose. VMs belong to the cluster of their host.
* **Host**: one physical machine. It starts *Unassigned* when its agent first connects; an admin assigns it to a cluster.
* **Connection**: one agent talking to one libvirt (`qemu:///system` or a user's `qemu:///session`). A host can have both. Consoles and some features need the system connection.
* **VM**: a libvirt domain. SVMM keeps its definition (XML); power state and usage come live from the agent.

If a host goes offline its VMs show *unknown (host offline)* and actions are disabled until it returns.

## Roles

| Role | Can |
|---|---|
| **viewer** | See VMs and open their console. Nothing else |
| **power user** | Everything on the clusters an admin selected: hosts, storage, create and delete VMs, edit XML, power actions, CD-ROM, volumes |
| **admin** | Every cluster; also users (including which clusters each gets), clusters, assigning hosts to clusters, other people's tokens, the audit trail |

Viewers and power users see only their clusters: everything else behaves as if it did not exist. Hosts that are in no cluster are visible to admins only.

> **Current state.** The roles are enforced in the **REST API** today. The web UI does not enforce them yet (any logged-in user can do everything there) and has no page for managing users: admins manage users and cluster access through the API for now ([REST API](REST-API)). An admin page is planned.

## Navigation

* **Overview**: counts of hosts, VMs and their states.
* **Clusters, Hosts, VMs**: lists. A host page is Cockpit-style: connections, storage pools, networks, VMs.
* **Infrastructure**: state of the SVMM server itself.
* **API tokens**: your tokens for the REST API.

## Hosts and storage

Open a host to see its connections, virtual networks and storage pools. Expand a pool and press **Volumes** to list its volumes: the list is fetched when you ask (and shown with its age, with a refresh button), because pools can be large. At most 500 volumes are listed. **Delete** removes a volume, unless a VM uses it. Creating volumes is not available yet.

## Creating a VM

**VMs → Create VM** has two tabs that describe the same thing:

* **Options**: name, memory, CPUs, firmware (BIOS/UEFI), a disk (new qcow2/raw, an existing image, or none), a boot source (ISO on the host, PXE or none), network, VNC and serial console, and the host (or *Automatic*: the scheduler picks the host with room).
* **XML**: the libvirt domain XML. Editing either tab updates the other. Once you hand-edit the XML the form becomes read-only (an *unlock* dialog explains that changing the form regenerates the XML from the options and drops your manual edits).

VNC must listen on `127.0.0.1` (the template does this): the console only relays loopback or unix-socket displays, and SVMM refuses a definition that exposes VNC to the network.

## Working with a VM

Open a VM from the list. From its page you can:

* **Power**: start, shut down, force off, reboot, pause, resume. Only what the current state allows is offered.
* **Console**: VNC inline or in its own window (system connections only), and a serial console. The VNC toolbar has Ctrl+Alt+Del, a *Send key* list (Alt+Tab, Alt+F4, Ctrl+Esc, Super, Print Screen, Ctrl+Alt+F1/F2/F3/F7, Ctrl+Alt+Backspace), **Full screen**, **Size** (fit the window, real size with scrollbars, or ask the guest to resize to the window, which needs guest support) and **Quality** (low/medium/high). Size and quality are remembered in your browser.
* **CD-ROM**: insert an image (a path on the host, or one suggested from a pool you have listed) or eject. It applies to the running VM and to the saved definition.
* **Edit XML**: change the saved definition. Name and UUID must stay. Libvirt applies most changes the next time the VM starts.
* **Delete**: asks which disks to remove. Disks only this VM uses are pre-checked; CD-ROMs/ISOs, read-only and shareable images are not; a disk another VM uses cannot be selected.

Actions are sent to the host's agent and may take a few seconds: the **Recent actions** list on the VM page shows what was sent and the result. Delivery is at-most-once; after an agent reconnects the state is re-read from libvirt.

## Limits to know about

* There is no automatic enrolment of agents yet: certificates are made by hand ([Installation guide](Installation-guide), section 3) and have no renewal or revocation.
* Much of the libvirt code has been exercised against a fake agent and unit tests; report anything odd you meet on real hosts.
