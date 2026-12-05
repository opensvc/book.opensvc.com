# Driver `array.freenas`

**Minimal configlet:**

	[array#1]
	type = freenas
	api = https://array.opensvc.com/api/v1.0
	password = from system/sec/array1 key password
	username = root

**Minimal setup command:**

	om test/ccfg/foo set \
		--kw="type=freenas" \
		--kw="api=https://array.opensvc.com/api/v1.0" \
		--kw="password=from system/sec/array1 key password" \
		--kw="username=root"

**Supported keywords:**

- api
- comment
- insecure
- password
- schedule
- timeout
- type
- username

## Keyword `api`

	required:    true
	scopable:    false
	group:       endpoint
	rbac:        This driver group requires the root grant.

**Example:**

	api=https://array.opensvc.com/api/v1.0

**Description:**

The array rest api url.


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


## Keyword `insecure`

	required:    false
	scopable:    false
	group:       endpoint
	default:     false
	convert:     bool
	rbac:        This driver group requires the root grant.

**Example:**

	insecure=true

**Description:**

Disable secure socket verification.


## Keyword `password`

	required:    true
	scopable:    false
	group:       credentials
	rbac:        This driver group requires the root grant.

**Example:**

	password=from system/sec/array1 key password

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


## Keyword `timeout`

	required:    false
	scopable:    false
	group:       timeouts
	default:     120s
	convert:     duration
	rbac:        This driver group requires the root grant.

**Example:**

	timeout=10s

**Description:**

The api request timeout.


## Keyword `type`

	required:    true
	scopable:    false
	group:       identity
	candidates:  ceph, freenas, hds, symmetrix, hp3par, xtremio, hoc, pure, truenas
	rbac:        This driver group requires the root grant.

**Description:**

The storage array driver name.


## Keyword `username`

	required:    true
	scopable:    false
	group:       credentials
	rbac:        This driver group requires the root grant.

**Example:**

	username=root

**Description:**

The username to use to log in.


