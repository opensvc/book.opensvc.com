# Driver `listener`

**Supported keywords:**

- acme_port
- addr
- comment
- crl
- dns_addr
- dns_notify_port
- dns_port
- dns_sock_gid
- dns_sock_uid
- dns_uid
- openid_client_id
- openid_issuer
- port
- public_metrics
- throttle_burst
- throttle_expires
- throttle_rate
- tls_secs
- ux_owner_group
- vsock_port

## Keyword `acme_port`

	required:    false
	scopable:    false
	group:       certificates
	since:       v3.0.0-rc44
	convert:     int
	rbac:        This driver group requires the root grant.

**Example:**

	acme_port=80

**Description:**

The port of the node the listener answers http-01 ACME challenges on, in
plain http, usually `80`: the port an ACME directory reads them from. No
challenge is answered when empty.

The listener answers only `/.well-known/acme-challenge/<token>`, from the
tokens a renewal of a sec of `listener.tls_secs` stores in that sec, and
every node answers them, so the names of the certificate may resolve to any
node of the cluster.


## Keyword `addr`

	required:    false
	scopable:    true
	group:       listener
	aliases:     tls_addr
	rbac:        This driver group requires the root grant.

**Example:**

	addr=1.2.3.4

**Description:**

The ip addr the daemon tls listener must listen on.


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


## Keyword `crl`

	required:    false
	scopable:    false
	group:       certificates
	default:     /var/lib/opensvc/certs/ca_crl
	rbac:        This driver group requires the root grant.

**Example:**

	crl=https://crl.opensvc.com

**Description:**

The URL serving the certificate revocation list.

The default points to the path of the cluster CA CRL in `{var}/certs/ca_crl`.


## Keyword `dns_addr`

	required:    false
	scopable:    true
	group:       dns
	default:     127.0.0.1
	rbac:        This driver group requires the root grant.

**Description:**

The address the daemon serves the cluster zones on, to the nameserver of the
node: it answers the SOA queries and the zone transfers of the cluster zone
and of the reverse zones of the cluster networks, and refuses any other
query.

The nameserver of the node, as the Unbound of the DNS template v4, transfers
the zones from there, and keeps answering from its copy while the daemon is
down. The default, the loopback, keeps the zones on the node: the transfers
are not signed. A link-local IPv6 address, or one with a zone, is refused:
the daemon could not tell the user of its clients.

The `{dnsaddr}` reference gives it to the templates, as the DNS template v4
reads it to name the primary of its zones.


## Keyword `dns_notify_port`

	required:    false
	scopable:    true
	group:       dns
	default:     53
	convert:     int
	rbac:        This driver group requires the root grant.

**Description:**

The port the nameserver of the node listens on, at the addresses of
`cluster.dns` an interface of the node holds, which the daemon notifies of
each change of a zone, for it to transfer the zone at once rather than at
its next refresh.

The `{dnsnotifyport}` reference gives it to the templates, as the DNS
template v4 reads it for the port Unbound listens on.


## Keyword `dns_port`

	required:    false
	scopable:    true
	group:       dns
	default:     953
	convert:     int
	rbac:        This driver group requires the root grant.

**Description:**

The port the daemon serves the cluster zones on, at `listener.dns_addr`.

The default leaves the port 53 to the nameserver of the node. A port below
1024, as the default, can not be taken by a user of the node while the
daemon is down, to serve the nameserver a zone of its own. The
daemon goes on running without serving the zones while the port can not be
bound, as when another program holds it, and binds it again every 10s.

The nameserver of the node trusts whoever answers on this port: while the
daemon is down, a process binding it serves the nameserver zones of its own,
until the daemon, back, gives every zone a serial past theirs. Root may, a
process root gives the NET_BIND_SERVICE capability, and a container in the
host network namespace, which needs the root grant: they are trusted with
the DNS of the node, as with the rest of it, and could as well take the port
53 of the nameserver while it restarts. Any user may bind the port when
`net.ipv4.ip_unprivileged_port_start` is at or below it: the daemon then
says so in the `primary_error` of the dns subsystem status, and in its log.

The `{dnsport}` reference gives it to the templates, as the DNS template v4
reads it to name the primary of its zones.


## Keyword `dns_sock_gid`

	required:    false
	scopable:    false
	group:       dns
	deprecated:  since v3.0.0-rc76
	rbac:        This driver group requires the root grant.

**Description:**

The gid of the unix socket the daemon served the pdns authoritative server of
the DNS template v3 on. The daemon serves no such socket any more: the
nameserver of the node, as the Unbound of the DNS template v4, transfers the
zones from listener.dns_addr and listener.dns_port. Ignored.


## Keyword `dns_sock_uid`

	required:    false
	scopable:    false
	group:       dns
	deprecated:  since v3.0.0-rc76
	rbac:        This driver group requires the root grant.

**Description:**

The uid of the unix socket the daemon served the pdns authoritative server of
the DNS template v3 on. The daemon serves no such socket any more: the
nameserver of the node, as the Unbound of the DNS template v4, transfers the
zones from listener.dns_addr and listener.dns_port. Ignored.


## Keyword `dns_uid`

	required:    false
	scopable:    true
	group:       dns
	default:     64953
	convert:     int
	rbac:        This driver group requires the root grant.

**Description:**

The uid the nameserver of the node runs as, the user allowed to query the
zones the daemon serves on `listener.dns_addr` and `listener.dns_port`,
beside root, which always is. The default is the uid of the `opensvc-dns`
user of the Unbound image of the DNS template v4, which runs Unbound as the
`{dnsuid}` reference says, with the group of the same id.

The daemon reads the user of a query from the socket tables of the kernel,
and refuses the queries of any other user, and of a client it does not find
there, as one on another host or in a network namespace of its own: the
names and addresses of the cluster are not listed to every user of the
node.

A uid, from 0 to 4294967294.


## Keyword `openid_client_id`

	required:    false
	scopable:    false
	group:       authentication
	default:     om3
	rbac:        This driver group requires the root grant.

**Description:**

The openid client id used by om3-webapp.


## Keyword `openid_issuer`

	required:    false
	scopable:    false
	group:       authentication
	aliases:     openid_authority
	rbac:        This driver group requires the root grant.

**Example:**

	openid_issuer=https://keycloak.opensvc.com/auth/realms/clusters

**Description:**

The base URL of the identity issuer aka provider. It is used to detect the metadata location: `openid_issuer`/.well-known/openid-configuration.

If set, the http listener will try to validate the Bearer token provided in
the requests headers.

If the token is valid,

* the user name is fetched from the `preferred_username` claim (fallback on `name`)

* the user grant list is obtained by joining the multiple `entitlements` claims.

The keyword was named `openid_authority`, and that name is still accepted.

It replaced `openid_well_known`, which is not accepted anymore.
`openid_well_known` was the metadata endpoint itself, where `openid_issuer` is
the base URL that endpoint is derived from.

## Keyword `port`

	required:    false
	scopable:    true
	group:       listener
	aliases:     tls_port
	default:     1215
	convert:     int
	rbac:        This driver group requires the root grant.

**Description:**

The port the daemon tls listener must listen on.

In pull action mode, the collector post request to notify
there are actions to unqueue. The opensvc daemon executes the
`dequeue actions` node action upon receive.

The `listener.port` value is sent to the collector on `om node push asset`.


## Keyword `public_metrics`

	required:    false
	scopable:    false
	group:       authentication
	default:     false
	convert:     bool
	rbac:        This driver group requires the root grant.

**Description:**

Serve `/metrics` with no authentication, for a prometheus scraping with no
credential. The page holds the aggregates of the node: the counts of its
objects and the state of its daemon, not the names of the objects.

By default a scrape needs the `scraper` or `root` grant. The detail pages,
`/metrics/<subsystem>`, need it whatever this keyword says, as they name the
objects. The `/api/node/name/<node>/metrics` routes are not concerned: they
always authenticate, and filter what they serve by the grants of the caller.

Takes effect at once, with no daemon restart.


## Keyword `throttle_burst`

	required:    false
	scopable:    true
	group:       throttling
	aliases:     rate_limiter_burst
	default:     100
	convert:     int
	rbac:        This driver group requires the root grant.

**Description:**

The maximum number of inet listener requests to pass at the same moment.
It additionally allows a number of requests to pass when rate limit is reached.


## Keyword `throttle_expires`

	required:    false
	scopable:    true
	group:       throttling
	aliases:     rate_limiter_expires
	default:     60s
	convert:     duration
	rbac:        This driver group requires the root grant.

**Description:**

The duration after that a inet listener rate limiter is cleaned up.


## Keyword `throttle_rate`

	required:    false
	scopable:    true
	group:       throttling
	aliases:     rate_limiter_rate
	default:     20
	convert:     int
	rbac:        This driver group requires the root grant.

**Description:**

The rate of inet listener requests allowed to pass per seconds.


## Keyword `tls_secs`

	required:    false
	scopable:    false
	group:       certificates
	since:       v3.0.0-rc44
	convert:     list
	rbac:        This driver group requires the root grant.

**Example:**

	tls_secs=system/sec/public

**Description:**

The secs whose certificates the listener presents, besides the certificate
of `system/sec/cert`, to the clients asking one of their names: a name of the
cluster published on the internet, as the name of its virtual address, can
have a certificate browsers trust, from an ACME directory, while the nodes
keep reaching each other by their names, which only the cluster ca certifies.

A sec is named by its path, as `system/sec/public`, or by its name in the
`system` namespace. A client asking a name no listed certificate has gets the
certificate of `system/sec/cert`.

A certificate renewed is presented from the next connection, on every node.
The daemon speaker renews the ones the secs generate, self-signed or signed
by a ca of their own namespace, as it does `system/sec/cert`, when they
expire within 30 days or their names are not their `alt_names`, as the
listener certificate of a v2 cluster, which `om cluster config migrate`
lists here. The ones a ca of another namespace signs are renewed by
`om <sec> certificate renew`, which asks for an admin of the namespace of
the ca, and so are the acme ones: it obtains the certificate of a listed
sec through the listener, which serves the http-01 challenge on
`listener.acme_port`.


## Keyword `ux_owner_group`

	required:    false
	scopable:    false
	group:       authentication
	default:     opensvc
	rbac:        This driver group requires the root grant.

**Example:**

	ux_owner_group=osvc-users

**Description:**

The group owning the user socket, `/run/opensvc-ux/http.sock`, which its
members connect to the api through as themselves, with no token: the
daemon reads who they are from the connection, and grants them what the
`[uxgroup#<group>]` sections and the `uxuser` keyword of the `usr` objects
say.

The socket is mode 0660 and its directory 0750, both owned by root and
this group. A group the node does not know serves no socket, and the
daemon logs why. Set it empty to serve none: a socket served is closed at
once, with the connections open through it, as it is when set to a group
the node does not know. Changed to another group, the socket is given to it
and the connections open through it are closed, so the members of the former
group lose the api at once. A group set on a node serving no socket is
served from the next daemon start.

The root user of the node is not root through this socket: it uses the
root socket.


## Keyword `vsock_port`

	required:    false
	scopable:    false
	group:       listener
	since:       v3.0.0-rc56
	convert:     int
	rbac:        This driver group requires the root grant.

**Example:**

	vsock_port=1215

**Description:**

The vsock port the daemon of a guest serves the api on, for the daemon of its
hypervisor to reach it with no network, none when zero.

Set it on a guest only: the guest needs a vsock device, and answers the
hypervisor alone. A connection from a reserved source port holding a token of
the key the firmware of the guest names is granted `root`, as the hypervisor is
root on its guests anyway: the `vsock_port` keyword of the `container.kvm`
resource has the key written there, for the guest to read it from its next
start on. Any other connection of the hypervisor has to authenticate, and the
other guests are dropped.

The next port serves the console endpoint the same way, for `container enter`
from the hypervisor, to a privileged process of the hypervisor alone.

Takes effect at the next daemon start.


