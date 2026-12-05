# Driver `container.podman`

**Minimal configlet:**

	[container#1]
	type = podman

**Minimal setup command:**

	om test/svc/foo set --kw="type=podman"

**Supported keywords:**

- apparmor_profile
- blocking_post_provision
- blocking_post_start
- blocking_post_stop
- blocking_post_unprovision
- blocking_pre_provision
- blocking_pre_start
- blocking_pre_stop
- blocking_pre_unprovision
- cap_add
- cap_drop
- command
- comment
- configs_environment
- cwd
- detach
- devices
- disable
- dns
- dns_search
- encap
- entrypoint
- environment
- guest_os
- hostname
- image
- image_prefetch
- image_pull_policy
- init
- interactive
- ipcns
- limit_as
- limit_core
- limit_cpu
- limit_data
- limit_fsize
- limit_memlock
- limit_nofile
- limit_nproc
- limit_rss
- limit_stack
- limit_vmem
- log_outputs
- monitor
- name
- net_rules
- netns
- no_preempt_abort
- optional
- osvc_root_path
- pg_blkio_weight
- pg_cpu_burst
- pg_cpu_quota
- pg_cpu_shares
- pg_cpus
- pg_mem_high
- pg_mem_limit
- pg_mem_oom_control
- pg_mem_swappiness
- pg_mems
- pg_pids_max
- pg_vmem_limit
- pidns
- post_provision
- post_start
- post_stop
- post_unprovision
- pre_provision
- pre_start
- pre_stop
- pre_unprovision
- privileged
- prkey
- provision
- provision_requires
- pull_timeout
- quiesce
- quiesce_input
- quiesce_ready
- quiesce_timeout
- read_only
- registry
- registry_creds
- restart
- restart_delay
- resume_input
- rm
- rootless_group
- rootless_user
- run_args
- scsireserv
- secrets_environment
- shared
- standby
- start_requires
- start_timeout
- stat_timeout
- stop_requires
- stop_timeout
- subset
- sysctl
- tags
- tty
- type
- unprovision
- unprovision_requires
- user
- userns
- utsns
- uxgrant
- volume_mounts

## Keyword `apparmor_profile`

	required:    false
	scopable:    true
	group:       isolation
	rbac:        Requires the root grant.

**Example:**

	apparmor_profile=unconfined

**Description:**

The apparmor profile the processes of the container run under, instead of
the default profile of the engine (docker-default for docker,
containers-default for podman): the name of a profile loaded on the node, or
unconfined.

The default profiles of docker and podman deny the processes of a container
signalling one another when the kernel stacks the profile, as Ubuntu 26.04
does with kernel.apparmor_restrict_unprivileged_unconfined=1 (moby/moby
issue 54099): a master process can not stop its workers, as haproxy on a
reload. A profile allowing those signals, or unconfined, works around it.

Scopable, for the nodes needing it only. Without apparmor on the node, the
engine ignores the profile.

Setting it requires the root grant.


## Keyword `blocking_post_provision`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute after the resource `provision` action.

Errors interrupt the action.

This trigger is only executed on leaders.


## Keyword `blocking_post_start`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute after the resource `start` action.

Errors interrupt the action.


## Keyword `blocking_post_stop`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute after the resource `stop` action.

Errors interrupt the action.


## Keyword `blocking_post_unprovision`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute after the resource `unprovision` action.

Errors interrupt the action.

This trigger is only executed on leaders.


## Keyword `blocking_pre_provision`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute before the resource `provision` action.

Errors interrupt the action.


## Keyword `blocking_pre_start`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute before the resource `start` action.

Errors interrupt the action.


## Keyword `blocking_pre_stop`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute before the resource `stop` action.

Errors interrupt the action.


## Keyword `blocking_pre_unprovision`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute before the resource `unprovision` action.

Errors interrupt the action.


## Keyword `cap_add`

	required:    false
	scopable:    true
	group:       isolation
	since:       v3.0.0-rc76
	convert:     list
	rbac:        Adding capabilities to a container requires the root grant.

**Example:**

	cap_add=NET_BIND_SERVICE

**Description:**

The Linux capabilities to add to those the engine gives the container, as
`--cap-add`: names as `NET_BIND_SERVICE`, in any case, with or without the
`CAP_` prefix, or `ALL`. A name of no capability is refused by the
validation.

With `cap_drop = ALL`, the container holds the capabilities listed here and
no other, whatever the default set of the engine: docker gives 14, podman 11,
without `NET_RAW`, `MKNOD` and `AUDIT_WRITE`.

For a `user` other than root, docker leaves an added capability in the
bounding set only: the process gets it from a file capability of its binary,
and the kernel refuses to execute a binary whose file capability is out of
the bounding set. podman gives it to the process too, as an ambient
capability.

Added to the `--cap-add` of `run_args`. A capability also dropped, by
`cap_drop` or the `run_args`, and either keyword on a `privileged` container,
which the engine gives every capability, are refused as the container
starts.


## Keyword `cap_drop`

	required:    false
	scopable:    true
	group:       isolation
	since:       v3.0.0-rc76
	convert:     list
	rbac:        Any user may add a capability to it, and taking one out of it requires the root grant.

**Example:**

	cap_drop=ALL

**Description:**

The Linux capabilities to take from those the engine gives the container, as
`--cap-drop`: names as `NET_RAW`, in any case, with or without the `CAP_`
prefix, or `ALL`, the container then holding the capabilities of `cap_add`
alone. A name of no capability is refused by the validation.

A process of the container can not gain a dropped capability, by a setuid
root program or a file capability included.

Added to the `--cap-drop` of `run_args`: a drop written there is not lifted
by this keyword. Refused as the container starts on a `privileged` one,
which the engine gives every capability.


## Keyword `command`

	required:    false
	scopable:    true
	group:       process
	aliases:     run_command
	convert:     shlex

**Example:**

	command=/opt/tomcat/bin/catalina.sh

**Description:**

The command to execute in the docker container on run.


## Keyword `comment`

	required:    false
	scopable:    false
	group:       identity

**Description:**

A free form text describing the role of the object, of the node, or of the
section it is set in.

The keyword is accepted in any section, so the DEFAULT section can document a
configuration as a whole, and a resource, pool, heartbeat, array or network
section can document itself.

The agent does not interpret the value.


## Keyword `configs_environment`

	required:    false
	scopable:    true
	group:       environment
	deprecated:  since v3.0.0-rc57, replaced by environment
	convert:     shlex

**Example:**

	configs_environment=CRT=cert1/server.crt PEM=cert1/server.pem

**Description:**

A whitespace-separated list of `<var>=<cfg name>/<key path>` or
`<cfg name>/<key matcher>`.

If the `cfg` or config key doesn't exist then `start` and `stop` actions on
the resource will fail with a non 0 exit code.

A shell expression splitter is applied, so double quotes can be around
`<cfg name>/<key path>` only or whole `<var>=<cfg name>/<key path>`.

Example with,

* `<ns>/cfg/nginx` a config having a `user` key with value `user1`.

* `<ns>/cfg/cfg1` a config having a `key1` key with value `val1`.

`configs_environment = NGINX_USER=nginx/user cfg1/*` creates the following
variables in the container command execution environment:

	NGINX_USER=user1
	key1=val1



## Keyword `cwd`

	required:    false
	scopable:    true
	group:       process

**Example:**

	cwd=/opt/foo

**Description:**

The current working directory set for the executed command.


## Keyword `detach`

	required:    false
	scopable:    true
	group:       process
	default:     true
	convert:     bool

**Description:**

Run container in background.

Set to `false` only for init containers, alongside `start_timeout` and the `nostatus` tag.


## Keyword `devices`

	required:    false
	scopable:    true
	group:       storage
	convert:     shlex
	rbac:        Host devices in container require the root grant.

**Example:**

	devices=myvol1:/dev/xvda myvol2:/dev/xvdb

**Description:**

The whitespace-separated list of `<host devpath>:<containerized devpath>`
exposing host devices as container devices.


## Keyword `disable`

	required:    false
	scopable:    true
	group:       availability
	convert:     bool

**Description:**

A disabled resource will be ignored on `start`, `stop`, `provision` and
`unprovision` actions.

A disabled resource status is `n/a`.

If set in the `DEFAULT` section of an object, the object is disabled and
ignores `start`, `stop`, `shutdown`, `provision` and `unprovision` actions.

These actions do nothing, and exit 7, a code telling the action was not
done because the instance is disabled, which the daemon takes as the end of
a stop and of an unprovision: a disabled object is purged. An `unprovision`
of a disabled instance whose resources are provisioned fails: the object
would be deleted with its storage left on the node. Enable it to
unprovision it.

`om <path> disable` sets `DEFAULT.disable=true`.

`om <path> enable` sets `DEFAULT.disable=false`.

> **Note**: The `enable` and `disable` actions preserve the individual
  resource `disable` state.


## Keyword `dns`

	required:    false
	scopable:    true
	group:       network
	convert:     list
	rbac:        Requires the root grant.

**Example:**

	dns=1.1.1.1 8.8.8.8

**Description:**

The whitespace-separated list of nameservers to add to the resolver of the
container, after the nameservers of the cluster.

om writes the `/etc/resolv.conf` of the container itself and mounts it, so the
`--dns` argument of the container engine is not used and one set in `run_args`
is dropped.

A resolver reads the first three nameservers of a file and ignores the rest, so
a cluster already naming three leaves no room here, and the ones dropped are
named in a warning at start.


## Keyword `dns_search`

	required:    false
	scopable:    true
	group:       network
	convert:     list
	rbac:        Requires the root grant.

**Example:**

	dns_search=opensvc.com

**Description:**

The whitespace-separated list of DNS domains to search for shortname lookups.

If empty or not set, the list is the domain of the object and each of the
parents of that domain: `<namespace>.<kind>.<zone>
<kind>.<zone> <zone>`. A shortname is therefore looked up in
the namespace of the object first, then in its kind, then in the cluster.

The fqdn of the object is not in that list. The hostname of a container is
published in the cluster zone as `<hostname>.<objectfqdn>`, so reaching a
container of the same object by its hostname alone takes naming that fqdn
here. Containers of an instance are expected to share a netns, which is the
layout the ip drivers are written for, and to reach each other over
127.0.0.1, which needs no name at all.

`<zone>` is `cluster.dns_zone`, else the cluster name.


## Keyword `encap`

	required:    false
	scopable:    false
	group:       encap
	convert:     bool

**Description:**

Set to `true` to ignore this resource in the nodes context and consider it in the encapnodes context. The resource is thus handled by agents deployed in the service containers.


## Keyword `entrypoint`

	required:    false
	scopable:    true
	group:       process
	convert:     shlex

**Example:**

	entrypoint=/bin/sh

**Description:**

The script or binary executed in the container.

The entrypoint args must be set in `command`.


## Keyword `environment`

	required:    false
	scopable:    true
	group:       environment
	convert:     shlex
	rbac:        A server-local source uri requires the root grant.

**Example:**

	environment=KEY=cert1/server.key PASSWORD=db/password

**Description:**

A whitespace-separated list of variables: `<var>=<value>`, or
`<var> from <path> key <key> [source <uri>]` to read the value from the key of
a sec or a cfg.

A shell expression splitter is applied, so double quotes can be around
`<value>` only or whole `<var>=<value>`.

The path of a datastore is the one of an install line: `./sec/oc3` is the sec
named oc3 in the namespace of the object, `other/cfg/oc3` a cfg of another
namespace, which has to allow it. A variable read from a sec is a secret,
given to the engine in an env file of the run alone, readable by the account
the engine runs as, and removed after it: in no command line, and not in the
environment of the engine command. An env file holds a value per line, so a
secret holding a line break, as a pem key, is refused: install the key as a
file of a volume, with the `install` keyword, and name the file.

A `*` in `<var>` stands for the key, and a key pattern names a variable per key
matching: `* from ./sec/oc3 key db_*` sets a variable named after each key
starting with db_, and `OC3_* from ./cfg/oc3 key *` one per key, prefixed with
OC3_.

`source <uri>` seeds the key when the datastore does not hold it, so a template
creates the secrets it reads:

* `source random` generates a password, once, at the provision of the object on
  its leader node, the datastore created in the namespace of the object if
  needed. The other nodes wait for it to reach them. A start, a task run or a
  provision not finding it fails, naming the key and the datastore: no node
  makes one of its own. An object whose resources have nothing to provision,
  as apps alone, is never provisioned, and its first start fails on the key
  missing: give it a `fs.flag` resource, which the provision provisions.
* an `http://` or `https://` uri is fetched, as the `node.source_rules` and
  `node.endpoint_rules` allow, at each provision and start of a node not finding the key.
* any other uri is the path of a regular file of the node, read as the url is,
  which requires the root grant. `/dev/urandom` is such a path, and refused as
  no regular file: `source random` is the generator.

A key the datastore holds is never written again, whatever the source, and an
unprovision leaves it. A key two keywords of the object seed from two sources,
and a key of a datastore of another namespace, are refused by the validation of
the configuration.

A reference ends after its key, or after its source: a bare `source` variable
right after a reference is read as its source, so write it `source=` or before
the reference.

Example:

	environment = SLIP=slob
	    OC3_DB_PASSWORD from ./sec/oc3 key db_password source random
	    OC3_FOO from ./cfg/oc3 key bar

A datastore or a key not existing is logged, and the variable not set, but a
key generated, `source random`, which is an error.


## Keyword `guest_os`

	required:    false
	scopable:    true
	group:       guest
	aliases:     guestos
	candidates:  unix, windows
	default:     unix

**Example:**

	guest_os=unix

**Description:**

The name of the operating system in the virtual machine.


## Keyword `hostname`

	required:    false
	scopable:    true
	group:       identity

**Example:**

	hostname=nginx1

**Description:**

Set the container hostname. If not set, a unique id is used.

Labels of letters, digits, hyphens and underscores, separated by dots, of 63
characters at most each: the cluster nameservers publish the hostname in the
name of the address of the container, and a name of another form would let it
carry another record.


## Keyword `image`

	required:    false
	scopable:    true
	group:       image
	aliases:     run_image
	default:     ghcr.io/opensvc/pause
	rbac:        An image starting with a '-' requires the root grant.

**Description:**

The image the container is run from, pulled by a start when the store of
the engine does not hold it.

The nodes not running the container get it too, ahead of a failover: see
`image_prefetch`.


## Keyword `image_prefetch`

	required:    false
	scopable:    true
	group:       image
	since:       v3.0.0-rc73
	convert:     tristate

**Description:**

Get the image on the nodes of the object not running the container, so a
failover finds it in the store of the engine, and neither waits for the
registry nor fails with it.

If not set, the `node.image_prefetch` keyword of the node decides, `true`
by default.

The image prefetched by a node is the `image` keyword as this node
evaluates it, the one its start would run. It is fetched when the store of
the engine does not hold it, and never fetched again once there.

The image is copied from another node of the object holding it, and pulled
from its registry when none does. The nodes asked are the ones of the
`nodes` keyword, the ones where the container is up first, of the
architecture of the node. A cluster with no registry is so served: load
the image on a node, start the object there, and the other nodes copy it.
The `registry_creds` are not used for a copy.

A node holding the image in the store of another engine is asked too,
docker and podman reading the archive of each other, when the image names
its registry. A podman image naming none, as `nginx`, is copied from the
podman of the other nodes only: docker reads that name as an image of the
Docker Hub, where podman resolves it with its `registries.conf`.

A copy is the image as the other node holds it: a moving tag as `latest`
is not refreshed from the registry, neither by a copy nor once the image
is there, and the nodes may hold different builds of it. Pin a tag that
does not move, or a digest, for the nodes to run the same build.

The prefetch is a best effort, done by the daemon when the configuration
of the object changes. A prefetch that failed is tried again later, less
and less often, and the resource status warns of the missing image
meanwhile. An image removed from the store, as by an `image prune`, is
fetched again, except from the store of a `rootless_user`, which the
daemon does not watch: that one is fetched again on the next change of
the configuration.

A start is not changed by the prefetch: it pulls a missing image, and
`image_pull_policy = always` still pulls at every start.


## Keyword `image_pull_policy`

	required:    false
	scopable:    true
	group:       image
	candidates:  once, always

**Example:**

	image_pull_policy=once

**Description:**

The docker image pull policy.

* `always`

  Pull upon each container start.

* `once`

  Pull if not already pulled (default).


## Keyword `init`

	required:    false
	scopable:    true
	group:       process
	default:     true
	convert:     bool

**Description:**

Run an init inside the container that forwards signals and reaps processes.


## Keyword `interactive`

	required:    false
	scopable:    true
	group:       process
	convert:     bool

**Description:**

Keep stdin open even if not attached.

To use if the container entrypoint is a shell.


## Keyword `ipcns`

	required:    false
	scopable:    true
	group:       isolation
	candidates:  , none, host, private, shareable
	references:  container rid
	rbac:        A namespace other than none or a container#<n> of the object requires the root grant.

**Example:**

	ipcns=container#0

**Description:**

* empty

  The docker daemon's default value is used.

*  `none`

  Do not mount /dev/shm.

* `private`

  Create a ipcns other containers can not share.


* `shareable`

   Create a ipcns other containers can share.

* `container#<i>`

   Share the `container#<i>` ipcns.


## Keyword `limit_as`

	required:    false
	scopable:    true
	group:       limits
	convert:     size

**Description:**

The limit on the virtual memory, the address space, a process of the container can use (unit byte).
Same as `limit_vmem`: when both are set, the larger value is used.

The engine sets the soft and the hard limit to this value, as `--ulimit
as=<value>:<value>`, which overrides its default ulimit and the `--ulimit as`
of `run_args`. Unset, the container runs with the default of the engine.


## Keyword `limit_core`

	required:    false
	scopable:    true
	group:       limits
	convert:     size
	rbac:        The core dump and locked memory limits of a container require the root grant.

**Description:**

The limit on the size of the core dump a process of the container can produce (unit byte).

The engine sets the soft and the hard limit to this value, as `--ulimit
core=<value>:<value>`, which overrides its default ulimit and the `--ulimit core`
of `run_args`. Unset, the container runs with the default of the engine.

Setting this keyword requires the root grant, where the other `limit_*`
keywords of a container are open to the administrator of the namespace.


## Keyword `limit_cpu`

	required:    false
	scopable:    true
	group:       limits
	convert:     duration

**Example:**

	limit_cpu=30s

**Description:**

The limit on the cpu time of a process of the container (duration, rounded down to the second).

The engine sets the soft and the hard limit to this value, as `--ulimit
cpu=<value>:<value>`, which overrides its default ulimit and the `--ulimit cpu`
of `run_args`. Unset, the container runs with the default of the engine.


## Keyword `limit_data`

	required:    false
	scopable:    true
	group:       limits
	convert:     size

**Description:**

The limit on the size of the data segment of a process of the container (unit byte).

The engine sets the soft and the hard limit to this value, as `--ulimit
data=<value>:<value>`, which overrides its default ulimit and the `--ulimit data`
of `run_args`. Unset, the container runs with the default of the engine.


## Keyword `limit_fsize`

	required:    false
	scopable:    true
	group:       limits
	convert:     size

**Description:**

The limit on the size of the files a process of the container can create (unit byte).

The engine sets the soft and the hard limit to this value, as `--ulimit
fsize=<value>:<value>`, which overrides its default ulimit and the `--ulimit fsize`
of `run_args`. Unset, the container runs with the default of the engine.


## Keyword `limit_memlock`

	required:    false
	scopable:    true
	group:       limits
	convert:     size
	rbac:        The core dump and locked memory limits of a container require the root grant.

**Description:**

The limit on how much memory a process of the container can lock with mlock(2) (unit byte).

The engine sets the soft and the hard limit to this value, as `--ulimit
memlock=<value>:<value>`, which overrides its default ulimit and the `--ulimit memlock`
of `run_args`. Unset, the container runs with the default of the engine.

Setting this keyword requires the root grant, where the other `limit_*`
keywords of a container are open to the administrator of the namespace.


## Keyword `limit_nofile`

	required:    false
	scopable:    true
	group:       limits
	convert:     size

**Description:**

The limit on the number of files a process of the container can have open at once.

The engine sets the soft and the hard limit to this value, as `--ulimit
nofile=<value>:<value>`, which overrides its default ulimit and the `--ulimit nofile`
of `run_args`. Unset, the container runs with the default of the engine.


## Keyword `limit_nproc`

	required:    false
	scopable:    true
	group:       limits
	convert:     size

**Description:**

The limit on the number of processes the user of a process of the container can have at one time.
The kernel counts the processes of the user on the whole node, not in the container.

The engine sets the soft and the hard limit to this value, as `--ulimit
nproc=<value>:<value>`, which overrides its default ulimit and the `--ulimit nproc`
of `run_args`. Unset, the container runs with the default of the engine.


## Keyword `limit_rss`

	required:    false
	scopable:    true
	group:       limits
	convert:     size

**Description:**

The limit on the physical memory a process of the container can use (unit byte).
The Linux kernel does not enforce it: cap the memory of the container with `pg_mem_limit`.

The engine sets the soft and the hard limit to this value, as `--ulimit
rss=<value>:<value>`, which overrides its default ulimit and the `--ulimit rss`
of `run_args`. Unset, the container runs with the default of the engine.


## Keyword `limit_stack`

	required:    false
	scopable:    true
	group:       limits
	convert:     size

**Description:**

The limit on the size of the stack of a process of the container (unit byte).

The engine sets the soft and the hard limit to this value, as `--ulimit
stack=<value>:<value>`, which overrides its default ulimit and the `--ulimit stack`
of `run_args`. Unset, the container runs with the default of the engine.


## Keyword `limit_vmem`

	required:    false
	scopable:    true
	group:       limits
	convert:     size

**Description:**

The limit on the virtual memory, the address space, a process of the container can use (unit byte).
Same as `limit_as`: when both are set, the larger value is used.

The engine sets the soft and the hard limit to this value, as `--ulimit
as=<value>:<value>`, which overrides its default ulimit and the `--ulimit as`
of `run_args`. Unset, the container runs with the default of the engine.


## Keyword `log_outputs`

	required:    false
	scopable:    true
	group:       process
	default:     false
	convert:     bool

**Description:**

Log the container run commands stdout and stderr

Set to `true` to enable logging of container run commands.


## Keyword `monitor`

	required:    false
	scopable:    true
	group:       monitoring
	convert:     bool

**Description:**

A resource with `monitor=true` will trigger the `monitor_action`
(crash or reboot the node, freezestop or switch the service) if:

* The resource is `down`.

* The instance has `local_expect=started` in its daemon monitor data, which
  means the daemon considers this instance is and should remain started.

* All restart tentatives failed.


## Keyword `name`

	required:    false
	scopable:    true
	group:       identity
	stop first:  a change is refused while the resource is up
	rbac:        A container name of the user's choosing requires the root grant: the default name is the object's own.

**Default:**

Autogenerated using a `<namespace>..<object name>.container.<resource index>`
template.

**Example:**

	name=osvcprd..rundeck.container.db

**Description:**

The name to assign to the container on `docker run`.

If not set, a `<namespace>..<name>.container.<rid idx>` name is automatically
assigned.


## Keyword `net_rules`

	required:    false
	scopable:    true
	group:       isolation
	rbac:        A rule naming an object of another namespace than the one of the object, or another namespace, requires the guest, operator or admin grant on that namespace, or the root grant, a rule reading its addresses from a datastore of another namespace than the one of the object requires the datastore to share its keys with the namespace of the object, by its share keyword, and a rule reading its addresses from a datastore named by a reference that does not evaluate requires the root grant.

**Example:**

	net_rules=allow namespace . allow dns deny cluster deny network lan allow any

**Description:**

The rules saying what the resource may exchange network packets with, and
what it may not, in both directions. One rule per line: `allow` or `deny`,
a noun, then what qualifies the noun:

    net_rules =
        allow node n2
        deny network backend node n3
        allow network backend
        allow object ./svc/db
        allow object ./svc/{name}-db rid ip#1
        allow namespace .
        deny address 192.168.10.5
        allow address 192.168.10.0/24
        allow address fd00:10::5
        allow address from ./cfg/acl key allowed
        allow object ./svc/db port 5432 proto tcp

The rules are an ordered list, and the first one matching a packet decides
of it, from the top: a packet from or to an address an `allow` rule names
passes, one from or to an address a `deny` rule names is dropped, and the
rules after the one that matched are not read. So an exception is written
before the rule it is carved out of: `deny network backend node n3` before
`allow network backend` allows the network but the part of the node n3, and
written after it would decide of nothing.

Every list ends with three rules nobody writes, in this order:

    allow localhost
    allow dns
    deny any

What no rule matches is denied: a list says what is let through, and a list
with no `allow` rule lets through the loopback addresses and the nameservers
alone, which the validation warns of. A last `allow any` turns it around:
the list then says what is denied, and the rest passes.

`localhost` and `dns` are allowed without a rule saying so: a filter written
for the peers of an application is not meant to cut it from its own node,
nor from the names it resolves. They come last, just before the `deny any`,
so a written rule matching them wins: `deny localhost` or `deny dns` takes
them away, and so does a `deny` of what holds them, as `deny cluster` where
the nameservers are the ones of `cluster.dns`, addresses of the cluster
nodes, unless `allow dns` is written before it. The node itself is reached
over the loopback addresses only: its other addresses, as the one its om
listener is on, need a `node` or `cluster` rule. The om socket, a file, is
not filtered. `deny any` alone cuts the resource from the network, its own
node included.

No rule, the keyword unset or empty, is no filter at all.

A service with an address on the `lan` network, reaching the objects of its
namespace, the nameservers and the world, and nothing else of the cluster,
its nodes and its networks:

    net_rules =
        allow namespace .
        allow dns
        deny cluster
        deny network lan
        allow any

The nouns:

* `localhost`: the loopback addresses, `127.0.0.0/8` and `::1`.
* `dns`: the nameservers what the resource runs resolves through, see
  below.
* `any`: every address.
* `address <address or range>`: an ipv4 or ipv6 address, or a range.
* `address from <datastore> key <key>`: the addresses and ranges a key of a
  cfg or a sec holds, one per line, as `./cfg/acl` or `./sec/acl`, of the
  namespace of this object or of a datastore another namespace shares with
  it, see below.
* `network <name>`: the range of a cluster network. Followed by `node
  <nodename>`, the part of it that node hands out.
* `node <nodename>`: a cluster node, the address of its listener and the
  ones its name resolves to.
* `cluster`: every cluster node.
* `object <path>`: the addresses the resources of an object publish in
  their status, as its ip resources, the instances of all the nodes
  together. `./svc/db` is the object of the namespace of this one,
  `prod/svc/db` one of another namespace, and `{name}` and `{namespace}`
  are expanded. Followed by `rid <resource id>`, the addresses of that
  resource alone.
* `namespace <name>`: the addresses of every object of a namespace, `.`
  being the one of this object.

Any rule may end with `port <port> proto tcp|udp`, or `port <first>-<last>
proto tcp|udp`, on a kvm container, see below: it then names that port of
what it names, and no other.

A value written on one line holds several rules, as a command sets it: a
verb starts a rule where the one before it is complete, so `allow network
backend allow node n2` is two rules, and `allow network backend node n2`
one, the part of the network the node hands out. A rule has one verb and
one noun: `allow node n1 node n2` is refused, the verb being written again
for each.

    om <path> config update --set 'container#1.net_rules=allow namespace . deny cluster allow any'

A rule added with `net_rules+=` is added after the others, so after a last
`allow any`, where it decides of nothing: the validation warns of it. The
order being what the rules mean, a list is changed by writing its value
again, whole, or by editing the configuration.

The validation warns of a rule that can never match, a rule before it
matching all it names whatever the cluster holds: any rule after an `allow
any` or a `deny any`, a `node` after `cluster`, an `object` after its
`namespace`, a network narrowed to a node after the network, an address
after a range holding it, a rule written twice. It judges the rules as
written, and resolves nothing: two rules resolving to the same addresses on
this cluster are not warned of. These are warnings: the configuration is
committed, and the filter is the one of the rules as written.

`dns`, written or allowed without a rule, is the nameservers of the
resolver of what is filtered, and no other:

* An app, and a task running a command on the node: the nameservers the
  `/etc/resolv.conf` of the node names. Where it names a local stub, as the
  `127.0.0.53` of systemd-resolved, the command talks to the stub alone,
  and the servers the stub forwards to, the ones of `cluster.dns` among
  them, are not opened.
* A docker or podman container, and a task running one: the nameservers om
  writes in the `/etc/resolv.conf` of the container, which are the ones of
  the `dns` keyword of the networks its addresses are on, else the ones of
  `cluster.dns`, then the ones its `dns` keyword adds, the first three, as
  many as a resolver reads. A container om writes no resolver for, no
  nameserver being named, keeps the one of its engine: the nameservers the
  `/etc/resolv.conf` of the node names are allowed.
* A lxc container: the nameservers the `/etc/resolv.conf` of the node
  names, om writing no resolver for it. A container resolving through
  others, as the ones its own `/etc/resolv.conf` names, needs a rule naming
  them.
* A kvm container: the nameservers of the `dns` keyword of the networks its
  `network` keyword names, which om tells the guest. A guest told none
  resolves through what it is configured with, which om does not know: no
  nameserver is allowed without a rule naming it.

The nameservers of a docker, podman or kvm container are the ones it was
told at its start, which it keeps while it runs: the `dns` keyword of its
networks changed since, its status warns, the filter allows the ones of the
start until the resource restarts, and a rule `allow address <nameserver>`
allows a new one meanwhile, applied with no restart.

A nameserver allowed is reached on every port. The nameservers of
`cluster.dns` are addresses of the cluster nodes, so a container resolving
through them reaches whatever these nodes serve. Naming
in the `dns` keyword of a network an address dedicated to the dns on that
network opens that address alone to the containers of the network. An
address that is also one of a node, where services are bound to every
address, still reaches them.

A rule naming a network, a node, an object, a resource or a namespace the
cluster does not have, or an object not started yet, resolves to nothing,
and matches nothing until what it names exists: an `allow` rule lets
nothing more through, and a `deny` rule denies nothing, leaving the packets
to the rules after it. The validation of the
configuration warns of what does not exist, naming the object as resolved,
`./svc/db` being `test/svc/db` in the `test` namespace. It says nothing of
the objects of another namespace: the logs of the start do.

The rules are resolved when the resource starts: the networks and the nodes
from the configuration of the node, the objects from the daemon. With the
daemon down, the resource starts all the same, its `object` and `namespace`
rules resolving to nothing, with a warning, until the daemon is back.

The daemon then keeps the filter of the running resource current. When an
object named starts, stops, moves or changes address, when an object joins
or leaves a namespace named, when a node joins or a network changes, it
resolves the rules again and sets the filter, which applies at once to what
the resource runs, without a restart. An address every instance of an
object publishes, as a failover address, is the same wherever the object
runs: its failover changes nothing. A daemon starting sets the filters
again.

The filter fails closed, on the side letting less through when the daemon
does not know:

* An address of an `allow` rule is taken away when the status of its
  object no longer publishes it, or the object is deleted. An address drawn from a network
  is released when its resource stops, where an address the configuration
  names is published started or not. It is kept while that status is not
  known, the daemon of a node of the object being down or restarting, which
  stops nothing of what the object runs.
  The delete of the object takes it away at once, a node of the object
  being down or not: a node back without the object says nothing of it.
* An address of a `deny` rule stays denied when its object stops
  publishing it, as what answers there may still be the object, until the
  object is deleted.
* Either is forgotten as soon as another object publishes the address.

An address kept is kept by the rule that resolved to it, at the place of
that rule in the list and on its ports: an object named by an `allow` rule
and by a `deny` rule has its addresses followed by each, and one a `deny`
rule keeps is still denied before the rules written after it.

A change of the rules themselves, of `net_rules`, their order included, is
applied by the daemon to the resource as it runs, on the node running it, within
seconds and without a restart: the one change of the configuration it
applies with no action asked, a filter being a security setting. Rules
tightened, loosened or removed are set as the configuration is written, and
a daemon starting applies the ones changed while it was down. Rules the
validation refuses change nothing: the filter in force is kept, and the
status of the resource warns until they are fixed.

Rules given to a resource running with none are set under it when what it
runs is in a systemd unit of its slice: a container, and an app started
with `systemd_properties`. The start command of an app started with neither
rules nor `systemd_properties` runs in no unit, where nothing is filtered:
the rules apply at its next start, and its status warns until then. So do
the rules given to a container its start would have been refused with, as
one whose engine places it with the cgroupfs driver, and to a lxc container
started by an agent that made no scope of it, before its upgrade. A run of a task in
progress is given the rules as a running app or container is.

The status of the resource shows the filter in force: what each rule
resolves to, in the order of the rules, the implicit ones included, up to
the rule matching every address, which ends the list. The addresses of the
rules naming another namespace are counted there, not listed.

The key of an `address from <datastore> key <key>` rule holds one address
or range per line, ipv4 or ipv6. An empty line, and a line starting with
`#`, is skipped. A line that is neither is left out, the others applying,
and warned of by the validation and by the start, by its number, and by its
text for a cfg. The datastore is one of the namespace of the object, `./`
or the namespace spelled out, or one of another namespace sharing its keys
with it, as `infra/cfg/acl` with `share = <namespace>` or `share = *`, the
keys a resource installs being read the same way: the `share` keyword is
the consent of who administers the datastore, and no grant on its namespace
is asked of who writes the rule. A rule naming a datastore of another
namespace that does not share its keys is an error of the validation, for
root too, and resolves to nothing, in an `allow` rule and in a `deny` rule
alike.
A datastore or a key that does not exist resolves to nothing too, with a
warning, until it does.

The key is read when the resource starts, on its node, and the daemon keeps
the filter current: a key added, changed or removed, as by `om <datastore>
key change`, changes the configuration of the datastore, and the daemon of
the node resolves the rules reading it again when it has it, and sets the
filter under the running resource, with no restart. A line removed is an
address taken away at once. The `share` keyword is read with the key, each
time: a datastore that stops sharing its keys with the namespace of the
object has its addresses taken out of the running filters, the daemon
warning of it, as if its key was removed.

The key of a sec is read by om, as root on the node, as the keys a resource
installs are. Its addresses are in the filter, and not in the status of the
resource, which counts them as it counts the ones of the rules naming
another namespace: who reads the status of a resource does not read the
keys of a sec. The addresses of a cfg are shown, its keys being read by who
reads its namespace, and the ones of a cfg of another namespace too, its
`share` keyword having given them to the namespace of the object. The logs
of the daemon, root's, show the whole filter.

The filter of an app, a task and a docker, podman or lxc container knows
no port: a rule with a `port` qualifier is refused there, by the validation
and at the start, and only a kvm container takes it.

A port is the one of what the rule names, not one of the guest: `allow
object ./svc/db port 5432 proto tcp` lets the guest talk to the port 5432 of
the addresses of the object, from any port of its own, and `deny any port
25 proto tcp`, written first, keeps it from every smtp server, the ones the
rules after it open whole included. The filter follows no
connection: a packet sent to the address passes by its destination port,
and one received from it by its source port. A guest serving a port to
clients is opened to them by a rule with no port. The other protocols of an
address opened on a port only, as the icmp of a ping, do not pass. The
first rule matching decides there too: a rule on a port matches the packets
of that port alone, and leaves the others to the rules after it.

The filter of an app, a task and a docker, podman or lxc container is the
`IPAddressAllow` and `IPAddressDeny` of the systemd slice of the process
group of the resource, enforced by the kernel on its cgroup, whatever
network namespace its processes are in. systemd knows no order, an allowed
range winning over a denied one: it is given the two lists letting through
exactly what the ordered rules do, each `allow` rule less what the `deny`
rules before it name, so `systemctl show` tells ranges carved around the
exceptions, where the status of the resource tells the rules in their
order. A list may be thousands of ranges, as a wide range allowed after
tens of ipv6 addresses denied one by one inside it, each carving it in up
to 128 ranges: a last `allow any` carves nothing, the addresses denied
before it being the denied list as they are. A filter systemd does not
take, as when it can not be reached, is an error: the start fails, and a
running resource keeps the filter in force, the daemon logging the error.
It needs systemd, the
unified cgroup hierarchy and a kernel attaching BPF programs to the cgroups:
the resource refuses to start where one is missing, rather than run
unfiltered, and so does a rootless container, whose group is delegated to
the systemd instance of a user. The `IPAddressAllow` and `IPAddressDeny` of
`systemd_properties` are still taken, and a packet passes when both let it.

What is filtered:

* An app, and a task running a command on the node: the start command, or
  the run command, run in a transient systemd service unit of the slice, as
  with `systemd_properties`. The check, info, stop, quiesce and resume
  commands run outside the unit, and are not filtered.
* A docker or podman container, and a task running one: the container, which
  the engine places in a scope of the slice with its systemd cgroup driver.
  With the cgroupfs driver the container is in no unit, and the resource
  refuses to start. A `--restart` option in `run_args` is refused too: om
  passes none and restarts the containers itself, the filter set first,
  where the engine would restart one unfiltered, at boot or when it exits.
  So is a `--cgroup-parent` or a `--cgroups` option in `run_args`, read
  after the placement of om: the engine would place the container out of
  the slice, unfiltered, which nothing verifies of a container run in the
  foreground, as the one of a task.
* A lxc container: the container and its monitor, which om starts in a
  transient systemd scope of the slice, `<slice>-lxc.scope`, lxc making its
  groups under the one of the scope. Every lxc container is started so, with
  rules or not, on a node running systemd on the unified cgroup hierarchy,
  so rules given later apply at once. The commands `lxc-attach` runs in the
  container join its group, and are filtered. A lxc taking no
  `lxc.cgroup.dir`, 2.1 or older, places the container out of the scope:
  with rules, the resource refuses to start.
* A kvm container: what the guest sends and what is sent to it, through
  the interfaces om makes for the networks of its `network` keyword. The
  filter is a nftables table of the `netdev` family by interface, named
  `osvc_netwarden_<interface>`: a pair of sets by rule, holding the
  addresses it resolves to, and two chains reading them in the order of the
  rules, a line by rule. It is loaded before the interface is plugged, and
  after the rules of `network_filter`, which keep the guest to its own
  addresses. Under the running guest, the addresses moving replace the
  elements of the sets, and a change of the list of rules replaces the
  table, each in one transaction. It needs `nft` and
  a kernel filtering what an interface sends to a guest, Linux 5.16 or
  later: the guest refuses to start where one is missing, and so does a
  guest with rules and no `network`, whose interfaces libvirt makes, as the
  ones of `bridge` or of a `virtinst` command. With rules, a guest
  exchanges arp, ipv4 and ipv6 frames only. What an interface needs to hold
  its address passes whatever the rules: arp, the ipv6 neighbour discovery,
  the dhcp exchange of the guest, and the icmp errors sent to it.

What is not:

* A command run by `om <path> exec` or entering a container, which is the
  operator's.
* A published port of a docker container served by its userland proxy: the
  packets reach the container from the gateway of its bridge, not from the
  client, so the filter sees the gateway. Allowing the gateway allows every
  client of the port.
* A vbox container, whose traffic the cgroup of its processes does not
  carry, and a kvm container with no `network`.
* What no socket of the processes filtered sends or receives. The filter of
  a cgroup judges the packets of the sockets of its processes, in whatever
  network namespace: what the kernel answers by itself in the network
  namespace of a container, as the reply to a ping, passes, and so does
  what that namespace forwards.
* A container whose root may configure its network. The filter keeps an
  application to its peers: it is no confinement of the root of a lxc
  container, or of a docker or podman container given `NET_ADMIN` or run
  privileged, who administers the network namespace the packets leave
  through, and is not to be relied on against it. A container to hold
  against its own root is run without that capability, in a user namespace,
  or as a kvm guest, whose filter is on the interfaces of the node.


## Keyword `netns`

	required:    false
	scopable:    true
	group:       network
	aliases:     net
	candidates:  , none, host
	references:  container rid
	rbac:        A namespace other than none or a container#<n> of the object requires the root grant.

**Example:**

	netns=container#0

**Description:**

* empty or `none`

  The container has a private netns other `container`, `ip.netns` or
  `ip.cni` resources can share. An engine network set in `run_args`, as
  `--net <network>` or `--network <network>`, replaces it. The ports `run_args` publishes, as
  `-p 2222:22`, are published on an engine network only: the engines
  discard them in a private netns. The `expose` keyword makes SRV records,
  and publishes nothing. To forward a port of the node to the address an
  `ip.netns` or `ip.cni` resource plumbs in the netns, whatever the engine,
  set the `publish` keyword of that resource, as `publish = 25489:80/tcp`.

  The ip of an om network, by an `ip.netns` resource, is not supported in a
  container joined to an engine network: the netns would keep the default
  route of the engine, which the replies to the cluster nodes would take.

* `<rid>`

  The id of the resource that has the network namespace this container joins.

  For example, a container with `netns=container#0` will share the
  `container#0` netns.

* `host`

  Share the host network namespace.


## Keyword `no_preempt_abort`

	required:    false
	scopable:    true
	group:       reservation
	convert:     bool

**Description:**

If `true`, the agent will preempt the scsi3 persistent reservation with a `preempt`
command instead of a `preempt and and abort`.

Some scsi target implementations do not support `preempt and and abort` (esx).


## Keyword `optional`

	required:    false
	scopable:    true
	group:       availability
	convert:     bool

**Description:**

Action errors on optional resources are logged but do not interrupt the action sequence.

The status of optional resources is not included in the instance availability status but is considered in the overall status.

The status of task and sync resources is always included in the overall status, regardless of whether they are marked as optional.

Resources tagged as `noaction` are considered optional by default.

Dump filesystems are a typical use case for optional=true.


## Keyword `osvc_root_path`

	required:    false
	scopable:    true
	group:       guest

**Example:**

	osvc_root_path=/opt/opensvc

**Description:**

If the OpenSVC agent is installed via package in the container, this keyword
must not be set.

Else the value can be set to the fullpath hosting the agent installed from
sources.


## Keyword `pg_blkio_weight`

	required:    false
	scopable:    true
	group:       pg

**Example:**

	pg_blkio_weight=50

**Description:**

Block IO relative weight. Value: between `10` and `1000`.

The kernel default is `100`.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.


## Keyword `pg_cpu_burst`

	required:    false
	scopable:    true
	group:       pg

**Example:**

	pg_cpu_burst=20%

**Description:**

The cpu time the group banks under its quota, and spends above it.

It is the time the processes of the group may bank while under their
`pg_cpu_quota`, and spend above it in a short spike, in the notation of
`pg_cpu_quota`: `20%` lets the group run a fifth of a cpu above its quota
during a period, out of what it left unused before.

It serves a latency-sensitive service capped tightly: a request arriving
after an idle spell is served at the speed of the burst, rather than
throttled for the rest of the period. Over a longer time the group still
uses no more than its quota.

It needs `pg_cpu_quota`, and cannot exceed it: the kernel refuses a burst
larger than the quota. Only the unified cgroup hierarchy has it.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.


## Keyword `pg_cpu_quota`

	required:    false
	scopable:    true
	group:       pg

**Example:**

	pg_cpu_quota=50%@all

**Description:**

The percentage of cpu time the processes of the group may use.

Accepted expressions:

* `50%`
  Half of one cpu.

* `50%@all`
  Half of every cpu the node has.

* `10%@2`
  A tenth of two cpus.

Unlike `pg_cpu_shares`, which only arbitrates when the node is cpu-bound, a
quota caps the group whether or not the node is busy.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.


## Keyword `pg_cpu_shares`

	required:    false
	scopable:    true
	group:       pg
	convert:     size

**Example:**

	pg_cpu_shares=512

**Description:**

The share of cpu the group gets when the node is cpu-bound.

The share is relative to the other groups.

The actual percentile depends on the shares allowed to the other services.
Unset, the kernel default is used, which usually is 1024 shares.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.


## Keyword `pg_cpus`

	required:    false
	scopable:    true
	group:       pg
	depends:     create_pg=true

**Example:**

	pg_cpus=0-2

**Description:**

The cpus the processes of the group may run on.

Cpus are specified as list or range : `0,1,2` or `0-2`.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.


## Keyword `pg_mem_high`

	required:    false
	scopable:    true
	group:       pg
	convert:     size

**Example:**

	pg_mem_high=384m

**Description:**

The memory past which the kernel throttles the group, in bytes.

Past it, the kernel slows the processes of the group down, reclaiming their
memory and throttling their allocations.

Unlike `pg_mem_limit`, reaching it does not wake the Out-Of-Memory killer: a
group above it keeps running, slower, while the kernel reclaims. Set below
`pg_mem_limit`, it gives a process growing too much the time to be noticed,
or to shrink, before it is killed.

It is a soft limit, so it is not what a memory claim counts: the claim counts
`pg_mem_limit`. Only the unified cgroup hierarchy has it.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.


## Keyword `pg_mem_limit`

	required:    false
	scopable:    true
	group:       pg
	convert:     size

**Example:**

	pg_mem_limit=512m

**Description:**

The memory the processes of the group may use, in bytes.

The Out-Of-Memory killer is triggered in case of tresspassing.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.

On a node holding the v1 cgroup hierarchy, `default` lifts the memory+swap
limit too: a group with no memory limit cannot keep one below it.


## Keyword `pg_mem_oom_control`

	required:    false
	scopable:    true
	group:       pg

**Example:**

	pg_mem_oom_control=1

**Description:**

Whether the Out of Memory killer runs for the group: 0 enables it.

It is a flag (0 or 1) enabling or disabling the Out of Memory killer for the
processes of the group.

* If enabled (0), tasks that attempt to consume more memory than they are
  allowed are immediately killed by the OOM killer.
* If disabled (1), tasks are allowed to continue to try allocating memory,
  stressing the system.

The OOM killer is enabled by default in every cgroup using the memory
controller.

This keyword caps nothing on a node holding the unified cgroup hierarchy,
which has no `memory.oom_control`: that file is of the v1 hierarchy. Setting
it there is warned about, and ignored.


## Keyword `pg_mem_swappiness`

	required:    false
	scopable:    true
	group:       pg

**Example:**

	pg_mem_swappiness=40

**Description:**

Set a swappiness percentile value for the process group.

This keyword caps nothing on a node holding the unified cgroup hierarchy,
which has no `memory.swappiness`: that file is of the v1 hierarchy. Setting
it there is warned about, and ignored.


## Keyword `pg_mems`

	required:    false
	scopable:    true
	group:       pg

**Example:**

	pg_mems=0-2

**Description:**

The memory nodes the processes of the group may allocate from.

Memory nodes are specified as list or range : `0,1,2` or `0-2`.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.


## Keyword `pg_pids_max`

	required:    false
	scopable:    true
	group:       pg

**Example:**

	pg_pids_max=512

**Description:**

The most processes and threads the group may run at once.

A fork beyond it fails in the process that asked for it, and nothing else
of the node is touched: it is what keeps a runaway fork loop from exhausting
the process table of the node.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.


## Keyword `pg_vmem_limit`

	required:    false
	scopable:    true
	group:       pg
	convert:     size

**Example:**

	pg_vmem_limit=1g

**Description:**

The memory plus swap the processes of the group may use, in bytes.

The Out-Of-Memory killer is triggered in case of tresspassing.
The specified value must be greater than `pg_mem_limit`.

Setting this keyword to `default` puts the capping back where a node that
never capped anything leaves it. Removing the keyword does not: what was
written stays written, whether om wrote it or something else did.


## Keyword `pidns`

	required:    false
	scopable:    true
	group:       isolation
	candidates:  , host
	references:  container rid
	rbac:        A namespace other than none or a container#<n> of the object requires the root grant.

**Example:**

	pidns=container#0

**Description:**

* empty

  The container has a private pidns other containers can share.
  Usually a pidns sharer will run a `pause` image to reap zombies.

* `container#<i>`

  Share  `container#<i>` pidns.

* `host`

  Share the host's pidns.


## Keyword `post_provision`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute after the resource `provision` action.

Errors do not interrupt the action.

This trigger is only executed on leaders.


## Keyword `post_start`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute after the resource `start` action.

Errors do not interrupt the action.


## Keyword `post_stop`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute after the resource `stop` action.

Errors do not interrupt the action.


## Keyword `post_unprovision`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute after the resource `unprovision` action.

Errors do not interrupt the action.

This trigger is only executed on leaders.


## Keyword `pre_provision`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute before the resource `provision` action.

Errors do not interrupt the action.


## Keyword `pre_start`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute before the resource `start` action.

Errors do not interrupt the action.


## Keyword `pre_stop`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute before the resource `stop` action.

Errors do not interrupt the action.


## Keyword `pre_unprovision`

	required:    false
	scopable:    true
	group:       triggers
	rbac:        Triggers require the root grant.

**Description:**

A command or script to execute before the resource `unprovision` action.

Errors do not interrupt the action.


## Keyword `privileged`

	required:    false
	scopable:    true
	group:       isolation
	convert:     bool
	rbac:        A privileged container requires the root grant.

**Description:**

Give extended privileges to the container.

The engine gives a privileged container every capability, whatever the
`--cap-add` and `--cap-drop` options: `cap_add` and `cap_drop` are refused
with it.


## Keyword `prkey`

	required:    false
	scopable:    true
	group:       reservation
	default:     {node.node.prkey}

**Description:**

A specific scsi3 persistent reservation key for the resource.

It overrides the object-level `prkey` and the node-level `prkey`.


## Keyword `provision`

	required:    false
	scopable:    false
	group:       provisioning
	default:     true
	convert:     bool

**Description:**

Set to `false` to ignore the `provision` and `unprovision` actions on the
resource.

> **Warning**: `provision` and `unprovision` use data-destructive operations
  like formatting.

It is recommended to set `provision=false` on long-lived critical objects,
to force administrators to remove this setting when they really want to
destroy data.


## Keyword `provision_requires`

	required:    false
	scopable:    false
	group:       requirements
	references:  requires

**Example:**

	provision_requires=ip#0 fs#0(down,stdby down)

**Description:**

A whitespace-separated list of conditions to meet to accept a 'provision'
action.

A condition is expressed as `<rid>(<state>,...)`.

If states are omitted, `up,stdby up` is used as the default expected states.


## Keyword `pull_timeout`

	required:    false
	scopable:    true
	group:       image
	default:     2m
	convert:     duration

**Example:**

	pull_timeout=2m

**Description:**

Wait for `<duration>` before declaring the container action a failure.


## Keyword `quiesce`

	required:    false
	scopable:    true
	group:       quiesce

**Example:**

	quiesce=pause

**Description:**

How the writes of the container are suspended during a run of a sync resource
of the object, for the data it saves to be consistent: the processes of the
container frozen with `pause`, using the engine's pause and unpause, or a
command run in the container with `sh -c`. Nothing by default.

A command ends before the run, as a flush, unless `quiesce_ready` is set: it is
then a session held open during the run, as a database client holding a lock,
and ended at the resume. A command that fails, or a session not ready within
`quiesce_timeout`, aborts the run, and what was quiesced is resumed.

It runs in the container, so a namespace admin sets it.


## Keyword `quiesce_input`

	required:    false
	scopable:    true
	group:       quiesce

**Example:**

	quiesce_input=FLUSH TABLES WITH READ LOCK; SELECT 'quiesced';

**Description:**

What the quiesce command reads on its stdin when it starts, as the statements
a database client runs. Variables expand in the container, so a password read
from its environment never shows in the configuration or a process list.


## Keyword `quiesce_ready`

	required:    false
	scopable:    true
	group:       quiesce

**Example:**

	quiesce_ready=quiesced

**Description:**

A text the quiesce command prints on its stdout once the writes are
suspended: the quiesce is then a session held open until the resume, as a
database lock lasts only while the client holding it is connected. The run
starts once a line holds it, within `quiesce_timeout`.

If om ends before the resume, the session's stdin closes, the command exits,
and a lock it held drops by itself.


## Keyword `quiesce_timeout`

	required:    false
	scopable:    true
	group:       quiesce
	default:     30s
	convert:     duration

**Example:**

	quiesce_timeout=1m

**Description:**

How long a quiesce command may take to end, or a session to say it is ready
and to end at the resume.


## Keyword `read_only`

	required:    false
	scopable:    true
	group:       storage
	convert:     tristate

**Description:**

Mount the container's root filesystem as read only.


## Keyword `registry`

	required:    false
	scopable:    true
	group:       image

**Example:**

	registry=./registry/corp

**Description:**

The registry object the pulls of the image log in to, the kind implied:
`.//<name>` for one of the namespace of the object, and `<namespace>//<name>`
for one of another namespace, whose `share` names the namespace of the
object, or `*`, as the ones the cluster administrator offers from the system
namespace. Its path names it too, `./registry/<name>` or
`<namespace>/registry/<name>`:

    registry = .//corp
    registry = system//mirror
    registry = system/registry/mirror

The engine logs in to the `server` of the registry with its `username` and
its `password` key, written for the pull alone, in a file only the engine
command reads, and removed after it. The server of a registry of a namespace
is held to the `node.endpoint_rules` for `registry`; the ones of the system
namespace are root's, and are not.

The store of the engine is the node's, shared by the objects of the engine,
so the node records which registry a pull of an image was accepted with. An
image pulled through a registry is used as it is by the resources naming
that registry, and pulled again by any other, with its own credentials,
before it starts: the registry decides. An image pulled with the
credentials of the node, or loaded by hand, is used by every resource.

`registry` replaces `registry_creds`: set one of them.


## Keyword `registry_creds`

	required:    false
	scopable:    true
	group:       image
	deprecated:  since v3.0.0-rc73, replaced by registry

**Example:**

	registry_creds=creds-registry-opensvc-com

**Description:**

The name of a sec of the namespace of the object whose `config.json` key
holds the credentials the engine logs in to the registry with when it pulls
the image: a docker `config.json`, as `docker login` writes it, which podman
reads too.

    om ns1/sec/registry key add --name config.json --from ~/.docker/config.json

The key is written for the pull alone, in a file only the engine command
reads, and removed after it. Without `registry_creds`, the engine logs in
with the credentials of the node, as `docker login` or `podman login` stored
them.

The store of the engine is the node's, shared by the objects of the engine,
so the node records which credentials a pull of an image was accepted with.
An image pulled with the credentials of a sec is used as it is by the
resources naming that sec, and pulled again by any other, with its own,
before it starts: the registry decides. An image pulled with the credentials
of the node, or loaded by hand, is used by every resource. A node copies an
image to another for a prefetch only when the image is granted there to the
credentials of the resource, or to every resource, and the grant comes with
the copy.


## Keyword `restart`

	required:    false
	scopable:    true
	group:       monitoring
	default:     0
	convert:     int

**Description:**

The daemon will try to restart a resource if:

* The resource is `down`, `stdby down` or `warn`.

* The instance has `local_expect=started` in its daemon monitor data, which
  means the daemon considers this instance is and should remain started.

* The node is not frozen

* The instance is not frozen

In this case, the daemon try `restart=<n>` times before falling back to the
monitor action.

The `restart_delay` keyword sets the interval after a failed restart before
the next tentative.

Resources with `standby=true` have `restart` forced to a minimum of 2, to
increase chances of a restart success.


## Keyword `restart_delay`

	required:    false
	scopable:    true
	group:       monitoring
	default:     500ms
	convert:     duration

**Description:**

The minimum delay between two restart tentatives on the resource.


## Keyword `resume_input`

	required:    false
	scopable:    true
	group:       quiesce

**Example:**

	resume_input=UNLOCK TABLES;

**Description:**

What the quiesce session reads on its stdin at the resume, before its stdin is
closed and it is waited for, as the statement releasing a lock.


## Keyword `rm`

	required:    false
	scopable:    true
	group:       process
	convert:     bool

**Example:**

	rm=false

**Description:**

If rm=true, the container instance is removed when the resource is stopped.
If detach=false, the driver automatically behaves as if rm=true.

The anonymous volumes of the container, those the engine creates for a
`VOLUME` of the image no `volume_mounts` entry covers, are removed with it.
The named volumes and the bind mounts are kept.


## Keyword `rootless_group`

	required:    false
	scopable:    true
	group:       isolation
	since:       v3.0.0-rc42

**Example:**

	rootless_group=opensvc

**Description:**

The group podman runs a rootless container as, in place of the primary group
of rootless_user.

It has no effect without rootless_user.


## Keyword `rootless_user`

	required:    false
	scopable:    true
	group:       isolation
	since:       v3.0.0-rc42
	stop first:  a change is refused while the resource is up

**Example:**

	rootless_user=opensvc

**Description:**

The unprivileged user podman runs the container as, making it a rootless
container. Every podman command of the container runs as that user, so the
container, its image and its store are the user's, and its processes are
mapped to the subordinate ids of the user.

The node must be set up for it, and the container refuses to start until it
is, naming what is missing:

* the systemd instance of the user must run without a login session, which
  `loginctl enable-linger <user>` makes it do,

* the user must have subordinate ids in `/etc/subuid` and `/etc/subgid`.

The pg_* keywords cap the container in the subtree of the cgroup hierarchy
systemd delegates to the user, where podman places it. A capping whose
controller that subtree is not delegated, like pg_cpus and pg_blkio_weight
under a default `user@.service`, is reported as not applied.

The resolver of the container is written under the runtime directory of the
user, which podman can read, rather than in the var dir of the resource.

A rootless container cannot be privileged, and its volume mounts must be
readable by the user or its subordinate ids: see the userns keyword for
mapping the user into the container.

The ids of the container run as other ids of the host: its root as the user,
and its ids from 1 as the subordinate ids of the user. A file the container
reads as one of its ids is owned, on the host, by the id the reference
`{<rid>.uid.<id>}` or `{<rid>.gid.<id>}` answers, `{<rid>.uid}` being its root.
They answer the same ids for a rootful container, which runs its ids as
themselves, so an install naming its owners by reference holds either way:

    install = /etc/nginx/conf.d/ from ./cfg/web user {container#1.uid.101} group {container#1.gid.101}

A container given a userns mapping answers no id: podman makes that mapping
when the container starts.

Empty, the default, runs the container as root.


## Keyword `run_args`

	required:    false
	scopable:    true
	group:       process
	convert:     shlex
	rbac:        Requires the root grant.

**Example:**

	run_args=-v /opt/docker.opensvc.com/vol1:/vol1:rw -p 37.59.71.25:8080:8080

**Description:**

Extra arguments to pass to the docker run command, like volume and port
mappings.

A `--restart` option is refused with `net_rules`: the engine
would restart the container by itself, with no network filter. om passes no
restart policy, and restarts the containers.

A `--cgroup-parent` or a `--cgroups` option is refused with it too: the
engine would place the container out of the slice om sets the network filter
on. om places the container in the slice of its process group.

The `--cap-add` and `--cap-drop` options are kept with the `cap_add` and
`cap_drop` keywords, which add to them.


## Keyword `scsireserv`

	required:    false
	scopable:    false
	group:       reservation
	convert:     bool

**Description:**

If `true`, try to acquire a type-5 (write exclusive, registrant only) scsi3
persistent reservation on every path to every disk used by this resource.

The disks are the scsi and multipath disks among the devices of the
resource. A device made on disks, as a logical volume, a md, a loop device
or a partition, is not reserved, nor is a filesystem of no device or a
network one: the resource making such a device reserves its disks, as the
`disk.vg` of a logical volume. A resource with none of its devices a disk
reserves nothing, and starts.

Existing reservations are preempted to not block service failover.

If the `start` was not legitimate the data are still protected from being
written concurrently from all nodes.


## Keyword `secrets_environment`

	required:    false
	scopable:    true
	group:       environment
	deprecated:  since v3.0.0-rc57, replaced by environment
	convert:     shlex

**Example:**

	secrets_environment=CRT=cert1/server.pem sec1/*

**Description:**

A whitespace-separated list of `<var>=<sec name>/<key path>` or
`<sec name>/<key matcher>`.

If the `sec` or secret key doesn't exist then `start` and `stop` actions on
the resource will fail with a non 0 exit code.

A shell expression splitter is applied, so double quotes can be around
`<sec name>/<key path>` only or whole `<var>=<sec name>/<key path>`.

Example with,

* `<ns>/sec/cert1` a secret having a `server.pem` key with value `mycrt`.

* `<ns>/sec/sec1` a secret having a `key1` key with value `val1`.

`secrets_environment = CRT=cert1/server.pem sec1/*` creates the following
variables in the container command execution environment:

	CRT=mycrt
	key1=val1



## Keyword `shared`

	required:    false
	scopable:    true
	group:       provisioning
	convert:     bool

**Description:**

If `true`, the resource will be considered shared during provision and
unprovision actions.

A shared resource driver can implement a different behaviour depending
on weither it is run from the leader instance, or not:

* When `--leader` is set, the driver creates and configures the system
  objects. For example the disk.disk driver allocates a SAN disk and
  discover its block devices.

* When `--leader` is not set, the driver does not redo the actions
  already done by the leader, but may do some. For example, the
  disk.disk driver skips the SAN disk allocation, but discovers the
  block devices.

The daemon takes care of setting the `--leader` flags on the commands
it submits during deploy, purge, provision and unprovision
orchestrations.

> **Warning**: If admins want to submit `--local` provision or unprovision
  commands themselves, they have to set the `--leader` flag correctly.

Flex objects usually don't use shared resources. But if they do, only
the flex primary gets `--leader` commands.

> **Warning**: All resources depending on a shared resource must also be
  flagged as shared.


## Keyword `standby`

	required:    false
	scopable:    true
	group:       availability
	convert:     bool

**Description:**

If `true`, always start the resource, even on non-started instances.

The daemon is responsible for starting standby resources.

A resource can be set standby on a subset of nodes using keyword scoping.

A typical use-case is a synchronized filesystem on non-shared disks. The
remote filesystem must be mounted to not overflow the underlying filesystem.

> **Warning**: In most situation, don't set shared resources standby, a
  non-clustered fs on shared disks for example.


## Keyword `start_requires`

	required:    false
	scopable:    false
	group:       requirements
	references:  requires

**Example:**

	start_requires=ip#0 fs#0(down,stdby down)

**Description:**

A whitespace-separated list of conditions to meet to accept a 'start'
action.

A condition is expressed as `<rid>(<state>,...)`.

If states are omitted, `up,stdby up` is used as the default expected states.


## Keyword `start_timeout`

	required:    false
	scopable:    true
	group:       timeouts
	default:     5s
	convert:     duration

**Example:**

	start_timeout=1m5s

**Description:**

Wait for `<duration>` before declaring the container action a failure.


## Keyword `stat_timeout`

	required:    false
	scopable:    true
	group:       timeouts
	convert:     duration

**Description:**

The fs resources status evaluation includes a stat syscall test.
This keyword defines the maximum wait time for those stat calls to respond.

When expired, the resource status is degraded is to warn, which can trigger
a monitor action (reboot or crash the node) if the resource is monitored.


## Keyword `stop_requires`

	required:    false
	scopable:    false
	group:       requirements
	references:  requires

**Example:**

	stop_requires=ip#0 fs#0(down,stdby down)

**Description:**

A whitespace-separated list of conditions to meet to accept a 'stop'
action.

A condition is expressed as `<rid>(<state>,...)`.

If states are omitted, `up,stdby up` is used as the default expected states.


## Keyword `stop_timeout`

	required:    false
	scopable:    true
	group:       timeouts
	default:     10s
	convert:     duration

**Example:**

	stop_timeout=2m

**Description:**

Wait for `<duration>` before declaring the container action a failure.


## Keyword `subset`

	required:    false
	scopable:    true
	group:       selection

**Description:**

The name of the subset this resource is assigned to.

Resources of a same driver group and a same subset are ordered and acted upon
together, and are configured as a whole in a `[subset#<group>:<name>]` section,
or in a less precise `[subset#<name>]` one.

That section accepts `parallel`, to act on the members concurrently rather than
one after the other, and the `pg_*` keywords, to place the members in their own
process group.


## Keyword `sysctl`

	required:    false
	scopable:    true
	group:       isolation
	convert:     shlex

**Example:**

	sysctl=kernel.shm_rmid_forced=1 net.ipv4.tcp_syncookies=1

**Description:**

Set namespaced kernel tunables exposed via sysctl.


## Keyword `tags`

	required:    false
	scopable:    true
	group:       selection
	convert:     set

**Description:**

A whitespace-separated list of tags.

Tags can be used for resource selection by tag.

Some tags can influence the driver behaviour:

* `noaction`

  Skip any state changing action on the resource and imply `optional=true`.
  The resource holds nothing, as the address of an ip or the mount point of
  a filesystem, so another object can name it. Adding the tag to a resource
  up on a node is refused while it holds a value there no other object
  holds: stop it before, the object no longer stopping it once tagged.

* `nostatus`

  Force the status `n/a`.


## Keyword `tty`

	required:    false
	scopable:    true
	group:       process
	convert:     bool

**Description:**

Allocate a pseudo-tty.


## Keyword `type`

	required:    false
	scopable:    false
	group:       identity
	rbac:        Requires the root grant, except for the values oci, docker, podman, kvm.

**Description:**

The resource driver name.


## Keyword `unprovision`

	required:    false
	scopable:    false
	group:       provisioning
	default:     true
	convert:     bool

**Description:**

Set to `false` to ignore the `unprovision` action on the resource.

> **Warning**: `unprovision` use data-destructive operations like
  formatting.

It is recommended to set `provision=false` on long-lived critical objects,
to force administrators to remove this setting when they really want to
destroy data.


## Keyword `unprovision_requires`

	required:    false
	scopable:    false
	group:       requirements
	references:  requires

**Example:**

	unprovision_requires=ip#0 fs#0(down,stdby down)

**Description:**

A whitespace-separated list of conditions to meet to accept a 'unprovision'
action.

A condition is expressed as `<rid>(<state>,...)`.

If states are omitted, `up,stdby up` is used as the default expected states.


## Keyword `user`

	required:    false
	scopable:    true
	group:       process

**Example:**

	user=guest

**Description:**

The user that will run the command inside the container.

Also support the `<user>:<group>` syntax.


## Keyword `userns`

	required:    false
	scopable:    true
	group:       isolation
	references:  container rid
	rbac:        A namespace other than none or a container#<n> of the object requires the root grant.

**Example:**

	userns=container#0

**Description:**

Defines the podman container run --userns value.

the 'container#...' values are converted to container:id


## Keyword `utsns`

	required:    false
	scopable:    true
	group:       isolation
	candidates:  , host
	rbac:        A namespace other than none or a container#<n> of the object requires the root grant.

**Example:**

	utsns=host

**Description:**

* empty

  The container has a private utsns.

* `host`

  The container shares the host's hostname.


## Keyword `uxgrant`

	required:    false
	scopable:    true
	group:       isolation
	convert:     listlowercase
	rbac:        Requires the root grant.

**Example:**

	uxgrant=operator:ns1

**Description:**

The grants of the processes of the container connected to the user socket
of the node, `/run/opensvc-ux/http.sock`, bind mounted into the container:
the same grants as the `grant` keyword of a `usr` object.

The daemon tells a process of the container by its cgroup, which the
container runtime places under the process group of the resource, and a
process of the container can not leave: neither its uid nor a token is
looked at. A sidecar can so act on the cluster with the grants given here,
with no credential to hand it.

Setting it requires the root grant.


## Keyword `volume_mounts`

	required:    false
	scopable:    true
	group:       storage
	convert:     shlex
	rbac:        Host path mounts in container require the root grant.

**Example:**

	volume_mounts=myvol1:/vol1 myvol2:/vol2:rw /localdir:/data:ro

**Description:**

The whitespace-separated list of `<source>:<containerized mount path>:<mount options>`.

The source is one of:

* `/srv/data`, a directory of the node.
* `volume#1:/etc/nginx`, a directory or a file in the resource `volume#1` of
  the service, a volume or a filesystem, under its mount point.
* `web-cfg/etc/nginx`, a directory or a file in the vol `web-cfg` of the
  namespace, under its mount point.
* `tmpfs`, a memory filesystem of the container's own, which the engine
  mounts at the start and discards at the stop: `tmpfs:/var/lib/app` or
  `tmpfs:/var/lib/app:size=16m,mode=0750`. The `<mount options>` are the ones
  of a tmpfs. The memory it holds counts in the one of the container, which
  its memory limit bounds.

When the source is a directory of the node, the default `<mount option>` is `rw`.

When the source is in a volume, the default `<mount option>` is taken from the
volume access.

A source in a volume is handed to the engine as a bind mount of its own,
private by default: a mount made in the volume after the container started
does not reach it. The `<mount options>` of the entry ask for the mounts to
cross, within the volume:

* `rshared` lets a mount made in the container reach the volume, and the
  other containers using it, as a sidecar mounting a FUSE filesystem, an S3
  bucket for example, does. Making a mount needs a `privileged` container.
* `rslave` lets the mounts made in the volume reach the container, and none
  go back, as a container using what a sidecar mounts there needs when it
  starts before the mount is made.

The engine refuses either on a volume whose own mount is private.

Only the container making the mount asks `rshared`: when a container stops,
its staging mount goes, and with a shared one the mounts made on it go from
the volume and from every container using it. Those of a sidecar die with
it anyway. A container using them asks `rslave`, and leaves them to the
others when it stops.


