# Driver `pool.rados`

**Minimal configlet:**

	[pool#1]
	type = rados
	rbd_pool = 

**Minimal setup command:**

	om test/ccfg/foo set \
		--kw="type=rados" \
		--kw="rbd_pool="

**Supported keywords:**

- array
- comment
- fs_type
- mkblk_opt
- mkfs_opt
- mnt_opt
- rbd_namespace
- rbd_pool
- status_schedule
- type

## Keyword `array`

	required:    false
	scopable:    false
	group:       source
	rbac:        This driver group requires the root grant.

**Example:**

	array=./array/ceph1

**Description:**

The ceph array whose cluster holds the images of the pool: `.//<name>` for
an array of the namespace of the pool, `<name>` for one of the system
namespace, whose share admits the namespace of the pool, the same written as
paths, `./array/<name>` and `system/array/<name>`. The rbd commands reach the monitors of the array as its client, with
its keyring, and not the ceph configuration of the node.

A pool of a namespace other than system names an array: the node reaches no
other cluster for it. A pool of the system namespace, or a `pool#<name>`
section, without an array uses the ceph configuration of the node.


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


## Keyword `fs_type`

	required:    false
	scopable:    false
	group:       filesystem
	default:     xfs
	rbac:        This driver group requires the root grant.

**Description:**

The filesystem to format the pool devices with.


## Keyword `mkblk_opt`

	required:    false
	scopable:    false
	group:       creation
	rbac:        This driver group requires the root grant.

**Example:**

	mkblk_opt=-b 16k

**Description:**

The zvol, lv, and other block device creation command options to use to
prepare the pool volumes devices.


## Keyword `mkfs_opt`

	required:    false
	scopable:    false
	group:       filesystem
	rbac:        This driver group requires the root grant.

**Example:**

	mkfs_opt=-O largefile

**Description:**

The mkfs command options to use to format the pool devices.


## Keyword `mnt_opt`

	required:    false
	scopable:    true
	group:       filesystem
	rbac:        This driver group requires the root grant.

**Description:**

The mount options of the fs created over the pool devices.


## Keyword `rbd_namespace`

	required:    false
	scopable:    false
	group:       source
	rbac:        This driver group requires the root grant.

**Description:**

The ceph pool namespace where to create images.

## Keyword `rbd_pool`

	required:    true
	scopable:    false
	group:       source
	rbac:        This driver group requires the root grant.

**Description:**

The ceph pool where to create images.

## Keyword `status_schedule`

	required:    false
	scopable:    false
	group:       volumes
	rbac:        This driver group requires the root grant.

**Description:**

The value to set to the `status_schedule` keyword of the `vol` objects
allocated from the pool.

See `usr/share/doc/schedule` for the schedule syntax.


## Keyword `type`

	required:    false
	scopable:    false
	group:       identity
	candidates:  directory, loop, vg, zpool, freenas, share, shm, symmetrix, truenas, virtual, hoc, drbd, pure, rados
	default:     loop
	rbac:        This driver group requires the root grant.

**Description:**

The pool type.

`loop` by default: the pool serves each volume a file holding a filesystem of its
size, which bounds what the volume holds. `directory` needs its `quota` keyword to
do so, and a namespace can not claim a pool that does not.


