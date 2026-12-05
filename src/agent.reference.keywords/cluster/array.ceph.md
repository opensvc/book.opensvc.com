# Driver `array.ceph`

**Minimal configlet:**

	[array#1]
	type = ceph
	client_id = tenant1
	keyring = from . key keyring
	mon_host = mon1.ceph.example mon2.ceph.example:6789

**Minimal setup command:**

	om test/ccfg/foo set \
		--kw="type=ceph" \
		--kw="client_id=tenant1" \
		--kw="keyring=from . key keyring" \
		--kw="mon_host=mon1.ceph.example mon2.ceph.example:6789"

**Supported keywords:**

- client_id
- comment
- keyring
- mon_host
- schedule
- type

## Keyword `client_id`

	required:    true
	scopable:    false
	group:       credentials
	rbac:        This driver group requires the root grant.

**Example:**

	client_id=tenant1

**Description:**

The ceph client the nodes reach the cluster as, without the `client.` prefix,
as the `--id` of the rbd and ceph commands.


## Keyword `comment`

	required:    false
	scopable:    false
	group:       identity
	rbac:        This driver group requires the root grant.

**Description:**

A free form text describing the role of the object, of the node, or of the
section it is set in.

The keyword is accepted in any section, so the DEFAULT section can document a
configuration as a whole, and a resource, pool, heartbeat, array or network
section can document itself.

The agent does not interpret the value.


## Keyword `keyring`

	required:    true
	scopable:    false
	group:       credentials
	rbac:        This driver group requires the root grant.

**Example:**

	keyring=from . key keyring

**Description:**

The keyring of the client, a key of the array object, `from . key keyring`,
or of a sec whose share admits the namespace of the array. The nodes install
it in a file read by root alone, handed to the rbd and ceph commands.


## Keyword `mon_host`

	required:    true
	scopable:    false
	group:       endpoint
	convert:     list
	rbac:        This driver group requires the root grant.

**Example:**

	mon_host=mon1.ceph.example mon2.ceph.example:6789

**Description:**

The monitors of the ceph cluster, as `<host>` or `<host>:<port>`, the port 3300
or 6789 when none is said. om resolves each name and hands the addresses to
the rbd and ceph commands. The monitors of an array of a namespace other
than system are held to the endpoint rules `for ceph` of the namespace and
of the node, as an endpoint the namespace chose.

The client then reaches the osds at the addresses the monitors give, which
om does not see.


## Keyword `schedule`

	required:    false
	scopable:    false
	group:       scheduling
	rbac:        This driver group requires the root grant.

**Description:**

The schedule of the push of the array configuration to the collector, the
`pusharray` job.

For an `array#<name>` section, the job is the node's: each node runs it.

For an array object, the job is the object's, and one node runs it: the
first node of its `nodes`, in the order they are written, that is up and
reaches the collector, and the next one when that node is gone. The `nodes`
keyword says which nodes reach the array, and which one pushes it.

An array whose driver reports nothing to the collector, as ceph or freenas,
has no `pusharray` job.

`om node schedule list`, or `om system/array/<name> schedule list` for an
array object, shows the job.

See `usr/share/doc/schedule` for the schedule syntax.


## Keyword `type`

	required:    true
	scopable:    false
	group:       identity
	candidates:  ceph, freenas, hds, symmetrix, hp3par, xtremio, hoc, pure, truenas
	rbac:        This driver group requires the root grant.

**Description:**

The storage array driver name.


