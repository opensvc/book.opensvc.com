# Driver `switch.brocade`

**Minimal configlet:**

	[switch#1]
	type = brocade
	username = admin

**Minimal setup command:**

	om node set \
		--kw="type=brocade" \
		--kw="username=admin"

**Supported keywords:**

- comment
- key
- method
- name
- password
- schedule
- type
- username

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


## Keyword `key`

	required:    false
	scopable:    false
	group:       credentials

**Example:**

	key=from . key ssh_private_key

**Description:**

The private key to log in the switch with: `from . key <name>`, a key of the
switch object holding it, `from <sec> key <name>`, a key of a sec of the
`system` namespace, or else the path of a file of the node.

A key held in the switch object logs in from any of its nodes, where a file
has to be on each of them.

Either `password` or `key` must be specified.


## Keyword `method`

	required:    false
	scopable:    false
	group:       endpoint
	candidates:  telnet, ssh
	default:     ssh

**Example:**

	method=ssh

**Description:**

The method to use to connect to the switch.

* `ssh`
  Log in with the private key `key` points to, or with the password of the
  `password` secret.

* `telnet`
  Refused: telnet sends the password in clear, and the switches have it
  disabled by default. The value is accepted in the configuration of a node
  upgraded from v2, and the inventory of the switch fails with a message
  asking for `ssh`.

The key of the switch is trusted on the first connection, and recorded in
the known hosts of the root user: a later connection presenting another key
is refused.


## Keyword `name`

	required:    false
	scopable:    false
	group:       endpoint

**Example:**

	name=sansw1.my.corp

**Description:**

The name to connect to the switch with (dns name or ip address), and
optionally the ssh port, as `sansw1.my.corp:2222`.

If not set, fallback to the section name suffix.


## Keyword `password`

	required:    false
	scopable:    false
	group:       credentials

**Example:**

	password=mysec/password

**Description:**

The password to use to log in, read from a secret.

The value is `from <path> key <name>`, or a `sec` name alone, in the `system`
namespace, whose `password` key is read. In a switch object, `from . key
<name>` names a key of the object itself.

Either `password` or `key` must be specified.


## Keyword `schedule`

	required:    false
	scopable:    false
	group:       scheduling

**Description:**

The schedule of the push of the switch configuration to the collector, the
`pushswitch` job.

For a `switch#<name>` section, the job is the node's: each node reading the
section runs it.

For a switch object, the job is the object's, and one node runs it: the
first node of its `nodes`, in the order they are written, that is up and
reaches the collector, and the next one when that node is gone. The `nodes`
keyword says which nodes reach the switch, and which one pushes it.

`om node schedule list`, or `om system/switch/<name> schedule list` for a
switch object, shows the job.

See `usr/share/doc/schedule` for the schedule syntax.


## Keyword `type`

	required:    true
	scopable:    false
	group:       identity
	candidates:  brocade

**Description:**

The SAN switch driver name.

A node with a `switch#<name>` section inventories the switch on the section
`schedule`, or with `om node push switch`, and reports its configuration to
the collector.


## Keyword `username`

	required:    true
	scopable:    false
	group:       credentials

**Example:**

	username=admin

**Description:**

The username to use to log in the switch.


