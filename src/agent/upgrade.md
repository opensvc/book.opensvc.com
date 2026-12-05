<!-- llms: How to upgrade the agent with no service downtime: a cluster with om cluster update pkg, a node with om node update pkg or the package manager, a new data format level, and what to check after. -->
# Upgrade

The agent supports upgrading with zero service down-time.

Upgrading does not require a node reboot. The upgrade of the `opensvc-server`
package restarts the daemon, and the services the node runs go on running
meanwhile.

There are three ways to upgrade, each built on the next:

* [`om cluster update pkg`](#upgrade-a-cluster) upgrades every node of a
  cluster, one at a time.
* [`om node update pkg`](#upgrade-a-node) upgrades the node it runs on.
* [The package manager](#with-the-package-manager) of the distribution, run
  by hand.

Read the [Changelog](changelog.md) of the release before upgrading to it: it
says when the release starts a
[new data format level](#upgrade-to-a-new-data-format-level), which a cluster
goes through in a reduced way.

## Upgrade a cluster

<div class="tabs">
<div class="tab" data-title="CLI">

```bash
om cluster update pkg --wait
```

</div>
<div class="tab" data-title="API">

```bash
curl -s -X POST -H "Authorization: Bearer $TOKEN" \
  "https://<node>:1215/api/cluster/action/update/pkg"
```

The api answers the orchestration it queued, where `--wait` waits for its
end. The `$TOKEN` and the listener endpoint are set up in
[Cluster API](configure.api.md).

</div>
</div>

The nodes are asked by an orchestration, as a freeze of the cluster is. Each
node runs `om node update pkg` in turn, in the order of the `cluster.nodes`
keyword:

* A node starts once every node of the cluster is live and idle. The upgrade
  restarts its daemon, and the next node waits for it to be back.
* A node upgrading is in the `upgrade` state, which its peers treat as a
  maintenance: they keep its data while its daemon restarts, so the services
  it runs are not taken over.
* The upgrade is given up when it fails on a node: the nodes after it are
  left as they are, and the failing one is in the `upgrade failed` state.
* The upgrade is refused while a node of the cluster is not live.

`om cluster abort` stops the orchestration: the node upgrading finishes, and
the next ones are not asked.

| Option | |
| --- | --- |
| `--wait` | Wait until every node is back idle. The wait goes through the restart of the daemon the command talks to. |
| `--time` | The longest wait, `1h` by default: a package manager run, a daemon restart and a rejoin per node take longer than the few minutes other orchestrations are given. |
| `--follow` | Stream the logs of the action. The stream stops at the restart of the daemon the command talks to. |

The same command exists in `ox`, to upgrade a cluster from a
[remote host](configure.client.md): `ox cluster update pkg`.

## Upgrade a node

```bash
om node update pkg
```

The command upgrades the opensvc packages installed on the node,
`opensvc-server`, `opensvc-client` and `opensvc-webapp`, and none that is not
installed.

* When a repository configured in the package manager offers them, the
  package manager, `apt-get`, `dnf`, `yum` or `zypper`, upgrades them from it.
* Else the latest version of each package is downloaded from the opensvc
  package repository, checked against the sha256 of the repository metadata,
  and installed with the package manager when newer than the one installed.

Two keywords of the node configuration tell where the download is from:

| Keyword | Default | |
| --- | --- | --- |
| [`node.repopkg`](../agent.reference.keywords/node/node.md#keyword-repopkg) | `https://packages.opensvc.com` | The repository, or a mirror laid out as it is. |
| [`node.branch`](../agent.reference.keywords/node/node.md#keyword-branch) | `prod` | The branch of the repository: `prod`, the stable one, `uat` or `dev`. |

`--dry-run` says what the command would do, and changes nothing:

```bash
om node update pkg --dry-run
```

    opensvc-server 3.0.0~rc78.0.g35d4e84d1+ubuntu24.04 installed, offered by the configured repositories
    opensvc-client 3.0.0~rc78.0.g35d4e84d1+ubuntu24.04 installed, offered by the configured repositories
    opensvc-webapp 1.0.0~rc20.0.gfb046ae-1 installed, offered by the configured repositories
    would run: systemd-run --scope --quiet --unit opensvc-updatepkg-2355988 --description opensvc packages update -- apt-get install --only-upgrade -y -q -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold opensvc-server opensvc-client opensvc-webapp

Under systemd, the package manager runs in a scope of its own, as above: the
restart of the daemon the upgrade causes does not stop it halfway.

> **Note:** run alone, this command upgrades one node and asks nothing of its
> peers. To upgrade the nodes of a cluster in turn, each waiting for the one
> before it, use [`om cluster update pkg`](#upgrade-a-cluster).

## With the package manager

The packages can be upgraded as any other, from the repositories configured
at [install](install.md).

### Debian, Ubuntu

    sudo apt update
    sudo apt install --only-upgrade opensvc-server opensvc-client

### Red Hat Enterprise Linux 7

    sudo yum makecache
    sudo yum upgrade opensvc-server opensvc-client

### Red Hat Enterprise Linux 8+

    sudo dnf makecache
    sudo dnf upgrade opensvc-server opensvc-client

### SuSE Linux Enterprise Server

    sudo zypper refresh
    sudo zypper update opensvc-server opensvc-client

## Upgrade to a new data format level

The nodes exchange their data over the heartbeats in a format that has a
level, `1` so far. A release changing that format starts a new level, which
its changelog says, and a node reads the data of the nodes of its own level
only.

During the upgrade of a cluster to such a release, the nodes upgraded and the
others hear each other, and **ignore** each other's data: each keeps the data
it last applied of the other, as it was. The nodes exchange their data again
once they all run the new level.

Most releases start no new level, and upgrade with nothing of this.

### What the cluster does meanwhile

What an ignored node runs is not known, so the cluster keeps itself safe
until the levels are the same again:

* The ha orchestration of an object is paused while a node of its scope is
  ignored: nothing is started, nor failed over, on what may be stale data.
* An orchestration of such an object is refused, but its abort. The `--local`
  actions stay possible.
* A freeze or a thaw of the cluster, a join, a leave and the rotation of the
  heartbeat secret are refused.
* An ignored node that is heard still counts for the quorum, and its data is
  kept for
  [`node.maintenance_grace_period`](../agent.reference.keywords/node/node.md#keyword-maintenance_grace_period)
  more when it restarts.

### What om cluster update pkg does

The command upgrades the nodes one at a time until one runs the new level,
then all the nodes left at once, so that they exchange their data again as
soon as can be. The time the cluster spends in two levels is then the time of
one upgrade, rather than of one per node.

* The command is refused on a node hearing a node of a lower level, which
  ignores the request. Run `om node update pkg` on that node.
* `--wait` fails naming a node left at the level before, its upgrade failed.
* `--wait` says the nodes left frozen at the end. A node of a new level
  restarting finds its peers ignored, so it does not see them back within
  `node.rejoin_grace_period`, and freezes itself. Check them, then
  `om cluster thaw`.

Upgrading node by node with `om node update pkg` or the package manager goes
through the same reduced state, for as long as the nodes run two levels: keep
that time short.

### See the levels

The cluster status says whether every node runs the same level, and each node
says the level it hears of each other, and whether it ignores it:

```bash
om cluster status -o json | jq -r '.cluster.status.is_compat,
  (.cluster.node[.daemon.nodename].daemon.heartbeat.last_messages[] |
   "\(.from) \(.data_compat) \(.is_ignored)")'
```

    true
    node1 1 false
    node2 1 false
    node3 1 false

`om mon` shows nothing of it while the levels are the same. On a mismatch,
it adds a `compat` line to the nodes, with the level of each, and `ignored`
to the state of the nodes whose data is ignored, as in
`maintenance,ignored`.

## Check

After an upgrade, every node runs the same version and is back idle:

```bash
om cluster status -o json | jq -r '.cluster.node | to_entries[] |
  "\(.key) \(.value.status.agent) \(.value.monitor.state)"'
```

    node1 v3.0.0-rc78 idle
    node2 v3.0.0-rc78 idle
    node3 v3.0.0-rc78 idle

A node left at the version before, or in the `upgrade failed` state, is one
the upgrade failed on: run `om node update pkg` on it to read why.

The cluster status also says the nodes run the same
[data format level](#see-the-levels): `is_compat` is true.

A node whose daemon restarts freezes itself when its peers are not back
within
[`node.rejoin_grace_period`](../agent.reference.keywords/node/node.md#keyword-rejoin_grace_period),
so that it does not start services its peers may be running. A node left
frozen after an upgrade shows in `om cluster status`, and the `--wait` of
`om cluster update pkg` names it. Check its services,
then thaw it:

```bash
om cluster thaw
```

> ➡️ See Also
> * [Install](install.md) for the package repositories.
> * [Changelog](changelog.md) for what a release changes, breaking or not.
> * [Daemon Lifecycle](internals.daemon.lifecycle.md) for what a daemon restart does to the node and its services.
