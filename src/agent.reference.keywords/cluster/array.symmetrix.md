# Driver `array.symmetrix`

**Minimal configlet:**

	[array#1]
	type = symmetrix

**Minimal setup command:**

	om test/ccfg/foo set --kw="type=symmetrix"

**Supported keywords:**

- comment
- name
- password
- schedule
- symcli_connect
- symcli_path
- type
- username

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


## Keyword `name`

	required:    false
	scopable:    false
	group:       identity
	rbac:        This driver group requires the root grant.

**Example:**

	name=00012345

**Description:**

The name of the array. If not provided, fallback to the section name suffix.


## Keyword `password`

	required:    false
	scopable:    false
	group:       credentials
	rbac:        This driver group requires the root grant.

**Example:**

	password=system/sec/array1

**Description:**

The password to use to log in, expressed as a datastore reference.

Value format:
- New format: `from <namespace>/<kind>/<name> key <key name>`
- Legacy format: `<namespace>/<kind>/<name>` (uses default key "password")

Array passwords are usually stored in sec datastores like `system/sec/<array name>`.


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


## Keyword `symcli_connect`

	required:    false
	scopable:    false
	group:       endpoint
	rbac:        This driver group requires the root grant.

**Example:**

	symcli_connect=MY_SYMAPI_SERVER

**Description:**

Set the `SYMCLI_CONNECT` environment variable to this value.

If not set, the SCSI communication channels are used.

The value set must be declared in the `/var/symapi/config/netcnfg` file.


## Keyword `symcli_path`

	required:    false
	scopable:    false
	group:       tools
	default:     /usr/symcli
	rbac:        This driver group requires the root grant.

**Example:**

	symcli_path=/opt/symcli

**Description:**

Force use of a symcli programs installation, pointing the path of its head
directory.

For the case multiple symcli versions are installed and the default selector
does not select the version preferred for the array.


## Keyword `type`

	required:    true
	scopable:    false
	group:       identity
	candidates:  ceph, freenas, hds, symmetrix, hp3par, xtremio, hoc, pure, truenas
	rbac:        This driver group requires the root grant.

**Description:**

The storage array driver name.


## Keyword `username`

	required:    false
	scopable:    false
	group:       credentials
	rbac:        This driver group requires the root grant.

**Example:**

	username=root

**Description:**

The username to use to log in, if configured.


