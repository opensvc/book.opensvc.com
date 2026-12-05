# Keyword changes

What each release of the agent added, removed and changed in its keywords. The reference itself documents v3.0.0-rc78.

The 20 most recent releases are listed. The whole timeline is in `history.json`, beside this page.


## v3.0.0-rc78


### Added

- `cluster/array.ceph.client_id`
- `cluster/array.ceph.keyring`
- `cluster/array.ceph.mon_host`
- `cluster/pool.rados.array`
- `node/array.ceph.client_id`
- `node/array.ceph.keyring`
- `node/array.ceph.mon_host`
- `node/pool.rados.array`
- `svc/disk.rados.array`
- `usr/DEFAULT.share`
- `vol/disk.rados.array`

### Changed

- `cluster/array.schedule`
  - description rewritten
- `cluster/array.type`
  - candidates: freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio -> ceph, freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio
- `cluster/switch.brocade.key`
  - description rewritten
- `cluster/switch.brocade.password`
  - description rewritten
- `node/array.schedule`
  - description rewritten
- `node/array.type`
  - candidates: freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio -> ceph, freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio
- `node/switch.brocade.key`
  - description rewritten
- `node/switch.brocade.password`
  - description rewritten
- `node/switch.schedule`
  - description rewritten
- `sec/DEFAULT.email`
  - description rewritten
- `svc/DEFAULT.restore_from`
  - description rewritten
- `svc/app.forking.tags`
  - description rewritten
- `svc/app.simple.tags`
  - description rewritten
- `svc/container.docker.registry`
  - description rewritten
- `svc/container.docker.scsireserv`
  - description rewritten
- `svc/container.docker.tags`
  - description rewritten
- `svc/container.kvm.network`
  - description rewritten
- `svc/container.kvm.scsireserv`
  - description rewritten
- `svc/container.kvm.tags`
  - description rewritten
- `svc/container.lxc.scsireserv`
  - description rewritten
- `svc/container.lxc.tags`
  - description rewritten
- `svc/container.oci.registry`
  - description rewritten
- `svc/container.oci.scsireserv`
  - description rewritten
- `svc/container.oci.tags`
  - description rewritten
- `svc/container.podman.registry`
  - description rewritten
- `svc/container.podman.scsireserv`
  - description rewritten
- `svc/container.podman.tags`
  - description rewritten
- `svc/container.vbox.scsireserv`
  - description rewritten
- `svc/container.vbox.tags`
  - description rewritten
- `svc/disk.crypt.scsireserv`
  - description rewritten
- `svc/disk.crypt.tags`
  - description rewritten
- `svc/disk.disk.scsireserv`
  - description rewritten
- `svc/disk.disk.tags`
  - description rewritten
- `svc/disk.drbd.network`
  - description rewritten
- `svc/disk.drbd.scsireserv`
  - description rewritten
- `svc/disk.drbd.tags`
  - description rewritten
- `svc/disk.hp3par.scsireserv`
  - description rewritten
- `svc/disk.hp3par.tags`
  - description rewritten
- `svc/disk.loop.scsireserv`
  - description rewritten
- `svc/disk.loop.tags`
  - description rewritten
- `svc/disk.lv.scsireserv`
  - description rewritten
- `svc/disk.lv.tags`
  - description rewritten
- `svc/disk.lvm.scsireserv`
  - description rewritten
- `svc/disk.lvm.tags`
  - description rewritten
- `svc/disk.md.scsireserv`
  - description rewritten
- `svc/disk.md.tags`
  - description rewritten
- `svc/disk.rados.scsireserv`
  - description rewritten
- `svc/disk.rados.tags`
  - description rewritten
- `svc/disk.raw.scsireserv`
  - description rewritten
- `svc/disk.raw.tags`
  - description rewritten
- `svc/disk.sgcp_nfs_cg.tags`
  - description rewritten
- `svc/disk.vg.scsireserv`
  - description rewritten
- `svc/disk.vg.tags`
  - description rewritten
- `svc/disk.xp8.tags`
  - description rewritten
- `svc/disk.zpool.scsireserv`
  - description rewritten
- `svc/disk.zpool.tags`
  - description rewritten
- `svc/disk.zvol.scsireserv`
  - description rewritten
- `svc/disk.zvol.tags`
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.9pfs.scsireserv`
  - description rewritten
- `svc/fs.9pfs.tags`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.afs.scsireserv`
  - description rewritten
- `svc/fs.afs.tags`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bfs.scsireserv`
  - description rewritten
- `svc/fs.bfs.tags`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.bind.scsireserv`
  - description rewritten
- `svc/fs.bind.tags`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.btrfs.scsireserv`
  - description rewritten
- `svc/fs.btrfs.tags`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cephfs.scsireserv`
  - description rewritten
- `svc/fs.cephfs.tags`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.cifs.scsireserv`
  - description rewritten
- `svc/fs.cifs.tags`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.directory.tags`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext2.scsireserv`
  - description rewritten
- `svc/fs.ext2.tags`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext3.scsireserv`
  - description rewritten
- `svc/fs.ext3.tags`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.ext4.scsireserv`
  - description rewritten
- `svc/fs.ext4.tags`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.f2fs.scsireserv`
  - description rewritten
- `svc/fs.f2fs.tags`
  - description rewritten
- `svc/fs.flag.tags`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs.scsireserv`
  - description rewritten
- `svc/fs.gfs.tags`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.gfs2.scsireserv`
  - description rewritten
- `svc/fs.gfs2.tags`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.glusterfs.scsireserv`
  - description rewritten
- `svc/fs.glusterfs.tags`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.gpfs.scsireserv`
  - description rewritten
- `svc/fs.gpfs.tags`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfs.scsireserv`
  - description rewritten
- `svc/fs.hfs.tags`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hfsplus.scsireserv`
  - description rewritten
- `svc/fs.hfsplus.tags`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.hpfs.scsireserv`
  - description rewritten
- `svc/fs.hpfs.tags`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs.scsireserv`
  - description rewritten
- `svc/fs.jffs.tags`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jffs2.scsireserv`
  - description rewritten
- `svc/fs.jffs2.tags`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs.scsireserv`
  - description rewritten
- `svc/fs.jfs.tags`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.jfs2.scsireserv`
  - description rewritten
- `svc/fs.jfs2.tags`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.lofs.scsireserv`
  - description rewritten
- `svc/fs.lofs.tags`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.logfs.scsireserv`
  - description rewritten
- `svc/fs.logfs.tags`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.minix.scsireserv`
  - description rewritten
- `svc/fs.minix.tags`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.msdos.scsireserv`
  - description rewritten
- `svc/fs.msdos.tags`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.ncpfs.scsireserv`
  - description rewritten
- `svc/fs.ncpfs.tags`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs.scsireserv`
  - description rewritten
- `svc/fs.nfs.tags`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nfs4.scsireserv`
  - description rewritten
- `svc/fs.nfs4.tags`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.nilfs.scsireserv`
  - description rewritten
- `svc/fs.nilfs.tags`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.none.scsireserv`
  - description rewritten
- `svc/fs.none.tags`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ntfs.scsireserv`
  - description rewritten
- `svc/fs.ntfs.tags`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs.scsireserv`
  - description rewritten
- `svc/fs.ocfs.tags`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.ocfs2.scsireserv`
  - description rewritten
- `svc/fs.ocfs2.tags`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.qnx4.scsireserv`
  - description rewritten
- `svc/fs.qnx4.tags`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs.scsireserv`
  - description rewritten
- `svc/fs.reiserfs.tags`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.reiserfs4.scsireserv`
  - description rewritten
- `svc/fs.reiserfs4.tags`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.rpc_pipefs.scsireserv`
  - description rewritten
- `svc/fs.rpc_pipefs.tags`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.tags`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.smbfs.scsireserv`
  - description rewritten
- `svc/fs.smbfs.tags`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tmpfs.scsireserv`
  - description rewritten
- `svc/fs.tmpfs.tags`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.tux3.scsireserv`
  - description rewritten
- `svc/fs.tux3.tags`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs.scsireserv`
  - description rewritten
- `svc/fs.ufs.tags`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.ufs2.scsireserv`
  - description rewritten
- `svc/fs.ufs2.tags`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.umsdos.scsireserv`
  - description rewritten
- `svc/fs.umsdos.tags`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vfat.scsireserv`
  - description rewritten
- `svc/fs.vfat.tags`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.vxfs.scsireserv`
  - description rewritten
- `svc/fs.vxfs.tags`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xfs.scsireserv`
  - description rewritten
- `svc/fs.xfs.tags`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.xia.scsireserv`
  - description rewritten
- `svc/fs.xia.tags`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/fs.zfs.tags`
  - description rewritten
- `svc/ip.cni.network`
  - description rewritten
- `svc/ip.cni.tags`
  - description rewritten
- `svc/ip.docker.network`
  - description rewritten
- `svc/ip.docker.tags`
  - description rewritten
- `svc/ip.host.netmask`
  - description rewritten
- `svc/ip.host.network`
  - description rewritten
- `svc/ip.host.tags`
  - description rewritten
- `svc/ip.netns.network`
  - description rewritten
- `svc/ip.netns.tags`
  - description rewritten
- `svc/ip.route.tags`
  - description rewritten
- `svc/ip.rule.tags`
  - description rewritten
- `svc/ip.sgcp_dnsalias.tags`
  - description rewritten
- `svc/share.nfs.tags`
  - description rewritten
- `svc/sync.btrfs.tags`
  - description rewritten
- `svc/sync.btrfssnap.tags`
  - description rewritten
- `svc/sync.rsync.tags`
  - description rewritten
- `svc/sync.store.store`
  - description rewritten
- `svc/sync.store.tags`
  - description rewritten
- `svc/sync.symsnapvx.tags`
  - description rewritten
- `svc/sync.symsrdfs.tags`
  - description rewritten
- `svc/sync.zfs.tags`
  - description rewritten
- `svc/sync.zfssnap.tags`
  - description rewritten
- `svc/task.acme.tags`
  - description rewritten
- `svc/task.docker.registry`
  - description rewritten
- `svc/task.docker.tags`
  - description rewritten
- `svc/task.host.tags`
  - description rewritten
- `svc/task.oci.registry`
  - description rewritten
- `svc/task.oci.tags`
  - description rewritten
- `svc/task.podman.registry`
  - description rewritten
- `svc/task.podman.tags`
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `svc/volume..nodes`
  - default: {.nodes} -> unset
- `svc/volume..tags`
  - description rewritten
- `usr/DEFAULT.email`
  - description rewritten
- `vol/DEFAULT.restore_from`
  - description rewritten
- `vol/disk.crypt.scsireserv`
  - description rewritten
- `vol/disk.crypt.tags`
  - description rewritten
- `vol/disk.disk.scsireserv`
  - description rewritten
- `vol/disk.disk.tags`
  - description rewritten
- `vol/disk.drbd.network`
  - description rewritten
- `vol/disk.drbd.scsireserv`
  - description rewritten
- `vol/disk.drbd.tags`
  - description rewritten
- `vol/disk.hp3par.scsireserv`
  - description rewritten
- `vol/disk.hp3par.tags`
  - description rewritten
- `vol/disk.loop.scsireserv`
  - description rewritten
- `vol/disk.loop.tags`
  - description rewritten
- `vol/disk.lv.scsireserv`
  - description rewritten
- `vol/disk.lv.tags`
  - description rewritten
- `vol/disk.lvm.scsireserv`
  - description rewritten
- `vol/disk.lvm.tags`
  - description rewritten
- `vol/disk.md.scsireserv`
  - description rewritten
- `vol/disk.md.tags`
  - description rewritten
- `vol/disk.rados.scsireserv`
  - description rewritten
- `vol/disk.rados.tags`
  - description rewritten
- `vol/disk.raw.scsireserv`
  - description rewritten
- `vol/disk.raw.tags`
  - description rewritten
- `vol/disk.sgcp_nfs_cg.tags`
  - description rewritten
- `vol/disk.vg.scsireserv`
  - description rewritten
- `vol/disk.vg.tags`
  - description rewritten
- `vol/disk.xp8.tags`
  - description rewritten
- `vol/disk.zpool.scsireserv`
  - description rewritten
- `vol/disk.zpool.tags`
  - description rewritten
- `vol/disk.zvol.scsireserv`
  - description rewritten
- `vol/disk.zvol.tags`
  - description rewritten
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.9pfs.scsireserv`
  - description rewritten
- `vol/fs.9pfs.tags`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.afs.scsireserv`
  - description rewritten
- `vol/fs.afs.tags`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bfs.scsireserv`
  - description rewritten
- `vol/fs.bfs.tags`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.bind.scsireserv`
  - description rewritten
- `vol/fs.bind.tags`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.btrfs.scsireserv`
  - description rewritten
- `vol/fs.btrfs.tags`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cephfs.scsireserv`
  - description rewritten
- `vol/fs.cephfs.tags`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.cifs.scsireserv`
  - description rewritten
- `vol/fs.cifs.tags`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.directory.tags`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext2.scsireserv`
  - description rewritten
- `vol/fs.ext2.tags`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext3.scsireserv`
  - description rewritten
- `vol/fs.ext3.tags`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.ext4.scsireserv`
  - description rewritten
- `vol/fs.ext4.tags`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.f2fs.scsireserv`
  - description rewritten
- `vol/fs.f2fs.tags`
  - description rewritten
- `vol/fs.flag.tags`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs.scsireserv`
  - description rewritten
- `vol/fs.gfs.tags`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.gfs2.scsireserv`
  - description rewritten
- `vol/fs.gfs2.tags`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.glusterfs.scsireserv`
  - description rewritten
- `vol/fs.glusterfs.tags`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.gpfs.scsireserv`
  - description rewritten
- `vol/fs.gpfs.tags`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfs.scsireserv`
  - description rewritten
- `vol/fs.hfs.tags`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hfsplus.scsireserv`
  - description rewritten
- `vol/fs.hfsplus.tags`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.hpfs.scsireserv`
  - description rewritten
- `vol/fs.hpfs.tags`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs.scsireserv`
  - description rewritten
- `vol/fs.jffs.tags`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jffs2.scsireserv`
  - description rewritten
- `vol/fs.jffs2.tags`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs.scsireserv`
  - description rewritten
- `vol/fs.jfs.tags`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.jfs2.scsireserv`
  - description rewritten
- `vol/fs.jfs2.tags`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.lofs.scsireserv`
  - description rewritten
- `vol/fs.lofs.tags`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.logfs.scsireserv`
  - description rewritten
- `vol/fs.logfs.tags`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.minix.scsireserv`
  - description rewritten
- `vol/fs.minix.tags`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.msdos.scsireserv`
  - description rewritten
- `vol/fs.msdos.tags`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.ncpfs.scsireserv`
  - description rewritten
- `vol/fs.ncpfs.tags`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs.scsireserv`
  - description rewritten
- `vol/fs.nfs.tags`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nfs4.scsireserv`
  - description rewritten
- `vol/fs.nfs4.tags`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.nilfs.scsireserv`
  - description rewritten
- `vol/fs.nilfs.tags`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.none.scsireserv`
  - description rewritten
- `vol/fs.none.tags`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ntfs.scsireserv`
  - description rewritten
- `vol/fs.ntfs.tags`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs.scsireserv`
  - description rewritten
- `vol/fs.ocfs.tags`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.ocfs2.scsireserv`
  - description rewritten
- `vol/fs.ocfs2.tags`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.qnx4.scsireserv`
  - description rewritten
- `vol/fs.qnx4.tags`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs.scsireserv`
  - description rewritten
- `vol/fs.reiserfs.tags`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.reiserfs4.scsireserv`
  - description rewritten
- `vol/fs.reiserfs4.tags`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.rpc_pipefs.scsireserv`
  - description rewritten
- `vol/fs.rpc_pipefs.tags`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.tags`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.smbfs.scsireserv`
  - description rewritten
- `vol/fs.smbfs.tags`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tmpfs.scsireserv`
  - description rewritten
- `vol/fs.tmpfs.tags`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.tux3.scsireserv`
  - description rewritten
- `vol/fs.tux3.tags`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs.scsireserv`
  - description rewritten
- `vol/fs.ufs.tags`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.ufs2.scsireserv`
  - description rewritten
- `vol/fs.ufs2.tags`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.umsdos.scsireserv`
  - description rewritten
- `vol/fs.umsdos.tags`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vfat.scsireserv`
  - description rewritten
- `vol/fs.vfat.tags`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.vxfs.scsireserv`
  - description rewritten
- `vol/fs.vxfs.tags`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xfs.scsireserv`
  - description rewritten
- `vol/fs.xfs.tags`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.xia.scsireserv`
  - description rewritten
- `vol/fs.xia.tags`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/fs.zfs.tags`
  - description rewritten
- `vol/ip.sgcp_dnsalias.tags`
  - description rewritten
- `vol/share.nfs.tags`
  - description rewritten
- `vol/sync.btrfs.tags`
  - description rewritten
- `vol/sync.btrfssnap.tags`
  - description rewritten
- `vol/sync.rsync.tags`
  - description rewritten
- `vol/sync.store.store`
  - description rewritten
- `vol/sync.store.tags`
  - description rewritten
- `vol/sync.symsnapvx.tags`
  - description rewritten
- `vol/sync.symsrdfs.tags`
  - description rewritten
- `vol/sync.zfs.tags`
  - description rewritten
- `vol/sync.zfssnap.tags`
  - description rewritten
- `vol/task.docker.registry`
  - description rewritten
- `vol/task.docker.tags`
  - description rewritten
- `vol/task.host.tags`
  - description rewritten
- `vol/task.oci.registry`
  - description rewritten
- `vol/task.oci.tags`
  - description rewritten
- `vol/task.podman.registry`
  - description rewritten
- `vol/task.podman.tags`
  - description rewritten
- `vol/volume..install`
  - description rewritten
- `vol/volume..nodes`
  - default: {.nodes} -> unset
- `vol/volume..tags`
  - description rewritten

## v3.0.0-rc76


### Added

- `cluster/cluster.dns_contact`
- `cluster/cluster.dns_expire`
- `cluster/cluster.dns_zone`
- `cluster/listener.dns_addr`
- `cluster/listener.dns_notify_port`
- `cluster/listener.dns_port`
- `cluster/listener.dns_uid`
- `node/cluster.dns_contact`
- `node/cluster.dns_expire`
- `node/cluster.dns_zone`
- `node/listener.dns_addr`
- `node/listener.dns_notify_port`
- `node/listener.dns_port`
- `node/listener.dns_uid`
- `svc/container.docker.cap_add`
- `svc/container.docker.cap_drop`
- `svc/container.oci.cap_add`
- `svc/container.oci.cap_drop`
- `svc/container.podman.cap_add`
- `svc/container.podman.cap_drop`
- `svc/task.docker.cap_add`
- `svc/task.docker.cap_drop`
- `svc/task.oci.cap_add`
- `svc/task.oci.cap_drop`
- `svc/task.podman.cap_add`
- `svc/task.podman.cap_drop`
- `vol/task.docker.cap_add`
- `vol/task.docker.cap_drop`
- `vol/task.oci.cap_add`
- `vol/task.oci.cap_drop`
- `vol/task.podman.cap_add`
- `vol/task.podman.cap_drop`

### Changed

- `cluster/cluster.dns`
  - description rewritten
- `cluster/listener.dns_sock_gid`
  - default: 953 -> unset
  - deprecated: unset -> v3.0.0-rc76
  - description rewritten
- `cluster/listener.dns_sock_uid`
  - default: 953 -> unset
  - deprecated: unset -> v3.0.0-rc76
  - description rewritten
- `cluster/listener.tls_secs`
  - description rewritten
- `node/cluster.dns`
  - description rewritten
- `node/listener.dns_sock_gid`
  - default: 953 -> unset
  - deprecated: unset -> v3.0.0-rc76
  - description rewritten
- `node/listener.dns_sock_uid`
  - default: 953 -> unset
  - deprecated: unset -> v3.0.0-rc76
  - description rewritten
- `node/listener.tls_secs`
  - description rewritten
- `sec/DEFAULT.alt_names`
  - description rewritten
- `svc/container.docker.dns_search`
  - description rewritten
- `svc/container.docker.hostname`
  - description rewritten
- `svc/container.docker.privileged`
  - description rewritten
- `svc/container.docker.run_args`
  - description rewritten
- `svc/container.kvm.hostname`
  - description rewritten
- `svc/container.kvm.network`
  - description rewritten
- `svc/container.lxc.hostname`
  - description rewritten
- `svc/container.oci.dns_search`
  - description rewritten
- `svc/container.oci.hostname`
  - description rewritten
- `svc/container.oci.privileged`
  - description rewritten
- `svc/container.oci.run_args`
  - description rewritten
- `svc/container.podman.dns_search`
  - description rewritten
- `svc/container.podman.hostname`
  - description rewritten
- `svc/container.podman.privileged`
  - description rewritten
- `svc/container.podman.run_args`
  - description rewritten
- `svc/container.vbox.hostname`
  - description rewritten
- `svc/ip.cni.dns_name_suffix`
  - description rewritten
- `svc/ip.docker.dns_name_suffix`
  - description rewritten
- `svc/ip.netns.dns_name_suffix`
  - description rewritten
- `svc/task.acme.on`
  - description rewritten
- `svc/task.docker.dns_search`
  - description rewritten
- `svc/task.docker.hostname`
  - description rewritten
- `svc/task.docker.on`
  - description rewritten
- `svc/task.docker.privileged`
  - description rewritten
- `svc/task.docker.run_args`
  - description rewritten
- `svc/task.host.on`
  - description rewritten
- `svc/task.oci.dns_search`
  - description rewritten
- `svc/task.oci.hostname`
  - description rewritten
- `svc/task.oci.on`
  - description rewritten
- `svc/task.oci.privileged`
  - description rewritten
- `svc/task.oci.run_args`
  - description rewritten
- `svc/task.podman.dns_search`
  - description rewritten
- `svc/task.podman.hostname`
  - description rewritten
- `svc/task.podman.on`
  - description rewritten
- `svc/task.podman.privileged`
  - description rewritten
- `svc/task.podman.run_args`
  - description rewritten
- `usr/DEFAULT.alt_names`
  - description rewritten
- `vol/task.docker.dns_search`
  - description rewritten
- `vol/task.docker.hostname`
  - description rewritten
- `vol/task.docker.on`
  - description rewritten
- `vol/task.docker.privileged`
  - description rewritten
- `vol/task.docker.run_args`
  - description rewritten
- `vol/task.host.on`
  - description rewritten
- `vol/task.oci.dns_search`
  - description rewritten
- `vol/task.oci.hostname`
  - description rewritten
- `vol/task.oci.on`
  - description rewritten
- `vol/task.oci.privileged`
  - description rewritten
- `vol/task.oci.run_args`
  - description rewritten
- `vol/task.podman.dns_search`
  - description rewritten
- `vol/task.podman.hostname`
  - description rewritten
- `vol/task.podman.on`
  - description rewritten
- `vol/task.podman.privileged`
  - description rewritten
- `vol/task.podman.run_args`
  - description rewritten

## v3.0.0-rc75


### Added

- `cluster/node.endpoint_rules`
- `cluster/node.source_rules`
- `node/node.endpoint_rules`
- `node/node.source_rules`
- `registry/DEFAULT.app`
- `registry/DEFAULT.comment`
- `registry/DEFAULT.drpnodes`
- `registry/DEFAULT.env`
- `registry/DEFAULT.id`
- `registry/DEFAULT.nodes`
- `registry/DEFAULT.server`
- `registry/DEFAULT.share`
- `registry/DEFAULT.username`
- `svc/container.docker.registry`
- `svc/container.oci.registry`
- `svc/container.podman.registry`
- `svc/task.docker.registry`
- `svc/task.oci.registry`
- `svc/task.podman.registry`
- `vol/task.docker.registry`
- `vol/task.oci.registry`
- `vol/task.podman.registry`

### Removed

- `cluster/node.allowed_cidrs`
- `cluster/node.allowed_urls`
- `node/node.allowed_cidrs`
- `node/node.allowed_urls`

### Changed

- `svc/DEFAULT.restore_from`
  - description rewritten
- `svc/app.forking.environment`
  - description rewritten
- `svc/app.simple.environment`
  - description rewritten
- `svc/container.docker.environment`
  - description rewritten
- `svc/container.docker.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/container.oci.environment`
  - description rewritten
- `svc/container.oci.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/container.podman.environment`
  - description rewritten
- `svc/container.podman.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/sync.store.store`
  - description rewritten
- `svc/task.docker.environment`
  - description rewritten
- `svc/task.docker.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/task.host.environment`
  - description rewritten
- `svc/task.oci.environment`
  - description rewritten
- `svc/task.oci.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/task.podman.environment`
  - description rewritten
- `svc/task.podman.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `vol/DEFAULT.restore_from`
  - description rewritten
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/sync.store.store`
  - description rewritten
- `vol/task.docker.environment`
  - description rewritten
- `vol/task.docker.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `vol/task.host.environment`
  - description rewritten
- `vol/task.oci.environment`
  - description rewritten
- `vol/task.oci.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `vol/task.podman.environment`
  - description rewritten
- `vol/task.podman.registry_creds`
  - deprecated: unset -> v3.0.0-rc73
  - replacedBy: unset -> registry
  - description rewritten
- `vol/volume..install`
  - description rewritten

## v3.0.0-rc73


### Added

- `cluster/node.image_prefetch`
- `node/node.image_prefetch`
- `svc/app.forking.net_rules`
- `svc/app.simple.net_rules`
- `svc/container.docker.image_prefetch`
- `svc/container.docker.limit_as`
- `svc/container.docker.limit_core`
- `svc/container.docker.limit_cpu`
- `svc/container.docker.limit_data`
- `svc/container.docker.limit_fsize`
- `svc/container.docker.limit_memlock`
- `svc/container.docker.limit_nofile`
- `svc/container.docker.limit_nproc`
- `svc/container.docker.limit_rss`
- `svc/container.docker.limit_stack`
- `svc/container.docker.limit_vmem`
- `svc/container.docker.net_rules`
- `svc/container.kvm.net_rules`
- `svc/container.lxc.net_rules`
- `svc/container.oci.image_prefetch`
- `svc/container.oci.limit_as`
- `svc/container.oci.limit_core`
- `svc/container.oci.limit_cpu`
- `svc/container.oci.limit_data`
- `svc/container.oci.limit_fsize`
- `svc/container.oci.limit_memlock`
- `svc/container.oci.limit_nofile`
- `svc/container.oci.limit_nproc`
- `svc/container.oci.limit_rss`
- `svc/container.oci.limit_stack`
- `svc/container.oci.limit_vmem`
- `svc/container.oci.net_rules`
- `svc/container.podman.image_prefetch`
- `svc/container.podman.limit_as`
- `svc/container.podman.limit_core`
- `svc/container.podman.limit_cpu`
- `svc/container.podman.limit_data`
- `svc/container.podman.limit_fsize`
- `svc/container.podman.limit_memlock`
- `svc/container.podman.limit_nofile`
- `svc/container.podman.limit_nproc`
- `svc/container.podman.limit_rss`
- `svc/container.podman.limit_stack`
- `svc/container.podman.limit_vmem`
- `svc/container.podman.net_rules`
- `svc/task.docker.limit_as`
- `svc/task.docker.limit_core`
- `svc/task.docker.limit_cpu`
- `svc/task.docker.limit_data`
- `svc/task.docker.limit_fsize`
- `svc/task.docker.limit_memlock`
- `svc/task.docker.limit_nofile`
- `svc/task.docker.limit_nproc`
- `svc/task.docker.limit_rss`
- `svc/task.docker.limit_stack`
- `svc/task.docker.limit_vmem`
- `svc/task.docker.net_rules`
- `svc/task.host.net_rules`
- `svc/task.oci.limit_as`
- `svc/task.oci.limit_core`
- `svc/task.oci.limit_cpu`
- `svc/task.oci.limit_data`
- `svc/task.oci.limit_fsize`
- `svc/task.oci.limit_memlock`
- `svc/task.oci.limit_nofile`
- `svc/task.oci.limit_nproc`
- `svc/task.oci.limit_rss`
- `svc/task.oci.limit_stack`
- `svc/task.oci.limit_vmem`
- `svc/task.oci.net_rules`
- `svc/task.podman.limit_as`
- `svc/task.podman.limit_core`
- `svc/task.podman.limit_cpu`
- `svc/task.podman.limit_data`
- `svc/task.podman.limit_fsize`
- `svc/task.podman.limit_memlock`
- `svc/task.podman.limit_nofile`
- `svc/task.podman.limit_nproc`
- `svc/task.podman.limit_rss`
- `svc/task.podman.limit_stack`
- `svc/task.podman.limit_vmem`
- `svc/task.podman.net_rules`
- `vol/task.docker.limit_as`
- `vol/task.docker.limit_core`
- `vol/task.docker.limit_cpu`
- `vol/task.docker.limit_data`
- `vol/task.docker.limit_fsize`
- `vol/task.docker.limit_memlock`
- `vol/task.docker.limit_nofile`
- `vol/task.docker.limit_nproc`
- `vol/task.docker.limit_rss`
- `vol/task.docker.limit_stack`
- `vol/task.docker.limit_vmem`
- `vol/task.docker.net_rules`
- `vol/task.host.net_rules`
- `vol/task.oci.limit_as`
- `vol/task.oci.limit_core`
- `vol/task.oci.limit_cpu`
- `vol/task.oci.limit_data`
- `vol/task.oci.limit_fsize`
- `vol/task.oci.limit_memlock`
- `vol/task.oci.limit_nofile`
- `vol/task.oci.limit_nproc`
- `vol/task.oci.limit_rss`
- `vol/task.oci.limit_stack`
- `vol/task.oci.limit_vmem`
- `vol/task.oci.net_rules`
- `vol/task.podman.limit_as`
- `vol/task.podman.limit_core`
- `vol/task.podman.limit_cpu`
- `vol/task.podman.limit_data`
- `vol/task.podman.limit_fsize`
- `vol/task.podman.limit_memlock`
- `vol/task.podman.limit_nofile`
- `vol/task.podman.limit_nproc`
- `vol/task.podman.limit_rss`
- `vol/task.podman.limit_stack`
- `vol/task.podman.limit_vmem`
- `vol/task.podman.net_rules`

### Changed

- `cluster/network.bridge.dns`
  - description rewritten
- `cluster/node.load_pool_interval`
  - description rewritten
- `node/network.bridge.dns`
  - description rewritten
- `node/node.load_pool_interval`
  - description rewritten
- `node/node.prkey`
  - defaultText: Autogenerated on first use.
 -> Generated when unset, at daemon startup or by the first command needing it.

  - description rewritten
- `svc/container.docker.image`
  - description rewritten
- `svc/container.docker.rm`
  - description rewritten
- `svc/container.docker.run_args`
  - description rewritten
- `svc/container.oci.image`
  - description rewritten
- `svc/container.oci.rm`
  - description rewritten
- `svc/container.oci.run_args`
  - description rewritten
- `svc/container.podman.image`
  - description rewritten
- `svc/container.podman.rm`
  - description rewritten
- `svc/container.podman.run_args`
  - description rewritten
- `svc/ip.cni.dns_name_suffix`
  - description rewritten
- `svc/ip.docker.dev`
  - description rewritten
- `svc/ip.docker.dns_name_suffix`
  - description rewritten
- `svc/ip.docker.gateway`
  - description rewritten
- `svc/ip.docker.macaddr`
  - description rewritten
- `svc/ip.docker.name`
  - description rewritten
- `svc/ip.docker.netmask`
  - description rewritten
- `svc/ip.docker.network`
  - description rewritten
- `svc/ip.netns.dev`
  - description rewritten
- `svc/ip.netns.dns_name_suffix`
  - description rewritten
- `svc/ip.netns.gateway`
  - description rewritten
- `svc/ip.netns.macaddr`
  - description rewritten
- `svc/ip.netns.name`
  - description rewritten
- `svc/ip.netns.netmask`
  - description rewritten
- `svc/ip.netns.network`
  - description rewritten
- `svc/task.docker.rm`
  - description rewritten
- `svc/task.docker.run_args`
  - description rewritten
- `svc/task.oci.rm`
  - description rewritten
- `svc/task.oci.run_args`
  - description rewritten
- `svc/task.podman.rm`
  - description rewritten
- `svc/task.podman.run_args`
  - description rewritten
- `vol/task.docker.rm`
  - description rewritten
- `vol/task.docker.run_args`
  - description rewritten
- `vol/task.oci.rm`
  - description rewritten
- `vol/task.oci.run_args`
  - description rewritten
- `vol/task.podman.rm`
  - description rewritten
- `vol/task.podman.run_args`
  - description rewritten

## v3.0.0-rc72


### Added

- `cluster/reboot.blocking_pre`
- `cluster/reboot.pre`
- `cluster/store.plakar.access_key`
- `cluster/store.plakar.ca`
- `cluster/store.plakar.disable_tls`
- `cluster/store.plakar.host_key`
- `cluster/store.plakar.passphrase`
- `cluster/store.plakar.region`
- `cluster/store.plakar.secret_key`
- `cluster/store.plakar.ssh_private_key`
- `cluster/store.plakar.token`
- `cluster/store.plakar.url`
- `node/reboot.blocking_pre`
- `node/reboot.pre`
- `node/store.plakar.access_key`
- `node/store.plakar.ca`
- `node/store.plakar.disable_tls`
- `node/store.plakar.host_key`
- `node/store.plakar.passphrase`
- `node/store.plakar.region`
- `node/store.plakar.secret_key`
- `node/store.plakar.ssh_private_key`
- `node/store.plakar.token`
- `node/store.plakar.url`
- `sec/store.plakar.access_key`
- `sec/store.plakar.ca`
- `sec/store.plakar.disable_tls`
- `sec/store.plakar.host_key`
- `sec/store.plakar.passphrase`
- `sec/store.plakar.region`
- `sec/store.plakar.secret_key`
- `sec/store.plakar.ssh_private_key`
- `sec/store.plakar.token`
- `sec/store.plakar.url`

### Changed

- `cluster/store.tar.ssh_private_key`
  - description rewritten
- `cluster/store.type`
  - candidates: tar -> plakar, tar
  - description rewritten
- `node/store.tar.ssh_private_key`
  - description rewritten
- `node/store.type`
  - candidates: tar -> plakar, tar
  - description rewritten
- `sec/store.tar.ssh_private_key`
  - description rewritten
- `sec/store.type`
  - candidates: tar -> plakar, tar
  - description rewritten

## v3.0.0-rc71


### Added

- `cluster/network.l2_bridge.ageing_time`
- `cluster/network.l2_bridge.hairpin`
- `cluster/network.l2_bridge.mac`
- `cluster/network.l2_bridge.mcast_snooping`
- `cluster/network.l2_bridge.mtu`
- `cluster/network.l2_bridge.ports`
- `cluster/network.l2_bridge.stp`
- `cluster/network.l2_bridge.vlan`
- `cluster/network.l2_bridge.vxlan_addr`
- `cluster/network.l2_bridge.vxlan_port`
- `cluster/network.l2_bridge.vxlan_vni`
- `node/network.l2_bridge.ageing_time`
- `node/network.l2_bridge.hairpin`
- `node/network.l2_bridge.mac`
- `node/network.l2_bridge.mcast_snooping`
- `node/network.l2_bridge.mtu`
- `node/network.l2_bridge.ports`
- `node/network.l2_bridge.stp`
- `node/network.l2_bridge.vlan`
- `node/network.l2_bridge.vxlan_addr`
- `node/network.l2_bridge.vxlan_port`
- `node/network.l2_bridge.vxlan_vni`
- `svc/app.forking.capability_bounding_set`
- `svc/app.forking.no_new_privileges`
- `svc/app.forking.systemd_properties`
- `svc/app.simple.capability_bounding_set`
- `svc/app.simple.no_new_privileges`
- `svc/app.simple.systemd_properties`
- `svc/sync.btrfs.delay_snap`
- `svc/sync.btrfssnap.delay_snap`
- `svc/sync.rsync.delay_snap`
- `svc/sync.zfs.delay_snap`
- `svc/sync.zfssnap.delay_snap`
- `svc/task.host.capability_bounding_set`
- `svc/task.host.no_new_privileges`
- `svc/task.host.systemd_properties`
- `vol/sync.btrfs.delay_snap`
- `vol/sync.btrfssnap.delay_snap`
- `vol/sync.rsync.delay_snap`
- `vol/sync.zfs.delay_snap`
- `vol/sync.zfssnap.delay_snap`
- `vol/task.host.capability_bounding_set`
- `vol/task.host.no_new_privileges`
- `vol/task.host.systemd_properties`

### Changed

- `cluster/network.bridge.dev`
  - types: bridge, routed_bridge -> bridge, l2_bridge, routed_bridge
- `cluster/network.routed_bridge.gateway`
  - description rewritten
- `cluster/network.type`
  - candidates: bridge, lan, routed_bridge -> bridge, l2_bridge, lan, routed_bridge
  - description rewritten
- `node/network.bridge.dev`
  - types: bridge, routed_bridge -> bridge, l2_bridge, routed_bridge
- `node/network.routed_bridge.gateway`
  - description rewritten
- `node/network.type`
  - candidates: bridge, lan, routed_bridge -> bridge, l2_bridge, lan, routed_bridge
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/sync.btrfssnap.subvol`
  - description rewritten
- `svc/sync.rsync.snap`
  - description rewritten
- `svc/sync.zfssnap.dataset`
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `usr/DEFAULT.grant`
  - description rewritten
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/sync.btrfssnap.subvol`
  - description rewritten
- `vol/sync.rsync.snap`
  - description rewritten
- `vol/sync.zfssnap.dataset`
  - description rewritten
- `vol/volume..install`
  - description rewritten

## v3.0.0-rc70

No keyword changed.

## v3.0.0-rc68


### Added

- `svc/container.docker.apparmor_profile`
- `svc/container.oci.apparmor_profile`
- `svc/container.podman.apparmor_profile`
- `svc/ip.cni.publish`
- `svc/ip.docker.publish`
- `svc/ip.netns.publish`

### Changed

- `svc/container.docker.netns`
  - description rewritten
- `svc/container.oci.netns`
  - description rewritten
- `svc/container.podman.netns`
  - description rewritten
- `svc/ip.cni.expose`
  - description rewritten
- `svc/ip.docker.expose`
  - description rewritten
- `svc/ip.host.expose`
  - description rewritten
- `svc/ip.netns.expose`
  - description rewritten

## v3.0.0-rc67

No keyword changed.

## v3.0.0-rc66

No keyword changed.

## v3.0.0-rc64


### Added

- `cluster/array.freenas.api`
- `cluster/array.freenas.password`
- `cluster/array.freenas.username`
- `cluster/array.hoc.name`
- `cluster/array.hp3par.username`
- `cluster/array.symmetrix.password`
- `cluster/pool.drbd.fs_type`
- `cluster/pool.hoc.compression`
- `cluster/pool.hoc.dedup`
- `node/array.freenas.api`
- `node/array.freenas.password`
- `node/array.freenas.username`
- `node/array.hoc.name`
- `node/array.hp3par.username`
- `node/array.symmetrix.password`
- `node/pool.drbd.fs_type`
- `node/pool.hoc.compression`
- `node/pool.hoc.dedup`

### Removed

- `cluster/array.centera.java_bin`
- `cluster/array.centera.jcass_dir`
- `cluster/array.centera.password`
- `cluster/array.centera.server`
- `cluster/array.centera.username`
- `cluster/array.dorado.api`
- `cluster/array.dorado.name`
- `cluster/array.dorado.timeout`
- `cluster/array.emcvnx.method`
- `cluster/array.emcvnx.password`
- `cluster/array.emcvnx.scope`
- `cluster/array.emcvnx.spa`
- `cluster/array.emcvnx.spb`
- `cluster/array.emcvnx.username`
- `cluster/array.eva.bin`
- `cluster/array.eva.manager`
- `cluster/array.ibmds.hmc1`
- `cluster/array.ibmds.hmc2`
- `cluster/array.ibmsvc.key`
- `cluster/array.nexenta.port`
- `cluster/pool.dorado.array`
- `cluster/pool.dorado.compression`
- `cluster/pool.dorado.dedup`
- `cluster/pool.dorado.diskgroup`
- `cluster/pool.dorado.fs_type`
- `cluster/pool.dorado.hypermetrodomain`
- `node/array.centera.java_bin`
- `node/array.centera.jcass_dir`
- `node/array.centera.password`
- `node/array.centera.server`
- `node/array.centera.username`
- `node/array.dorado.api`
- `node/array.dorado.name`
- `node/array.dorado.timeout`
- `node/array.emcvnx.method`
- `node/array.emcvnx.password`
- `node/array.emcvnx.scope`
- `node/array.emcvnx.spa`
- `node/array.emcvnx.spb`
- `node/array.emcvnx.username`
- `node/array.eva.bin`
- `node/array.eva.manager`
- `node/array.ibmds.hmc1`
- `node/array.ibmds.hmc2`
- `node/array.ibmsvc.key`
- `node/array.nexenta.port`
- `node/pool.dorado.array`
- `node/pool.dorado.compression`
- `node/pool.dorado.dedup`
- `node/pool.dorado.diskgroup`
- `node/pool.dorado.fs_type`
- `node/pool.dorado.hypermetrodomain`

### Changed

- `cluster/array.freenas.timeout`
  - types: dorado, freenas, hoc, truenas -> freenas, hoc, truenas
- `cluster/array.hp3par.manager`
  - description rewritten
- `cluster/array.hp3par.method`
  - candidates: cli, proxy, ssh -> cli, ssh
  - description rewritten
- `cluster/array.type`
  - candidates: centera, dorado, emcvnx, eva, freenas, hds, hoc, hp3par, ibmds, ibmsvc, netapp, nexenta, symmetrix, truenas, vioserver, xtremio -> freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio
- `cluster/collector.timeout`
  - default: 5s -> 10s
- `cluster/hb.disk.dev`
  - description rewritten
- `cluster/hb.multicast.addr`
  - description rewritten
- `cluster/hb.multicast.intf`
  - description rewritten
- `cluster/hb.unicast.addr`
  - description rewritten
- `cluster/pool.freenas.array`
  - types: dorado, freenas, hoc, pure, symmetrix, truenas -> freenas, hoc, pure, symmetrix, truenas
- `cluster/pool.freenas.diskgroup`
  - types: dorado, freenas, hoc, pure, truenas -> freenas, hoc, pure, truenas
- `cluster/pool.type`
  - candidates: directory, dorado, drbd, freenas, hoc, loop, pure, rados, share, shm, symmetrix, truenas, vg, virtual, zpool -> directory, drbd, freenas, hoc, loop, pure, rados, share, shm, symmetrix, truenas, vg, virtual, zpool
- `node/array.freenas.timeout`
  - types: dorado, freenas, hoc, truenas -> freenas, hoc, truenas
- `node/array.hp3par.manager`
  - description rewritten
- `node/array.hp3par.method`
  - candidates: cli, proxy, ssh -> cli, ssh
  - description rewritten
- `node/array.type`
  - candidates: centera, dorado, emcvnx, eva, freenas, hds, hoc, hp3par, ibmds, ibmsvc, netapp, nexenta, symmetrix, truenas, vioserver, xtremio -> freenas, hds, hoc, hp3par, pure, symmetrix, truenas, xtremio
- `node/collector.timeout`
  - default: 5s -> 10s
- `node/hb.disk.dev`
  - description rewritten
- `node/hb.multicast.addr`
  - description rewritten
- `node/hb.multicast.intf`
  - description rewritten
- `node/hb.unicast.addr`
  - description rewritten
- `node/pool.freenas.array`
  - types: dorado, freenas, hoc, pure, symmetrix, truenas -> freenas, hoc, pure, symmetrix, truenas
- `node/pool.freenas.diskgroup`
  - types: dorado, freenas, hoc, pure, truenas -> freenas, hoc, pure, truenas
- `node/pool.type`
  - candidates: directory, dorado, drbd, freenas, hoc, loop, pure, rados, share, shm, symmetrix, truenas, vg, virtual, zpool -> directory, drbd, freenas, hoc, loop, pure, rados, share, shm, symmetrix, truenas, vg, virtual, zpool
- `svc/DEFAULT.pg_mem_limit`
  - description rewritten
- `svc/container.docker.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/container.docker.netns`
  - candidates: unset -> , host, none
- `svc/container.docker.pidns`
  - candidates: unset -> , host
- `svc/container.kvm.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/container.lxc.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/container.oci.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/container.oci.netns`
  - candidates: unset -> , host, none
- `svc/container.oci.pidns`
  - candidates: unset -> , host
- `svc/container.podman.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/container.podman.netns`
  - candidates: unset -> , host, none
- `svc/container.podman.pidns`
  - candidates: unset -> , host
- `svc/container.vbox.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.crypt.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.disk.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.drbd.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.hp3par.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.loop.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.lv.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.lvm.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.md.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.rados.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.raw.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.vg.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.zpool.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/disk.zvol.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `svc/fs.9pfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.9pfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.9pfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.9pfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.afs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.afs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.afs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.afs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bind.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bind.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bind.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.bind.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.btrfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.btrfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.btrfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.btrfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cephfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cephfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cephfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cephfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cifs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cifs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cifs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.cifs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.directory.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.directory.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.directory.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.directory.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext3.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext3.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext3.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext3.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ext4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.f2fs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.f2fs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.f2fs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.f2fs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.glusterfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.glusterfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.glusterfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.glusterfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.gpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfsplus.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfsplus.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfsplus.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hfsplus.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.hpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jffs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.jfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.lofs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.lofs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.lofs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.lofs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.logfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.logfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.logfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.logfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.minix.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.minix.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.minix.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.minix.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.msdos.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.msdos.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.msdos.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.msdos.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ncpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ncpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ncpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ncpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nfs4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nilfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nilfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nilfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.nilfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.none.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.none.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.none.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.none.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ntfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ntfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ntfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ntfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ocfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.qnx4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.qnx4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.qnx4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.qnx4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.reiserfs4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.rpc_pipefs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.rpc_pipefs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.rpc_pipefs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.rpc_pipefs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.sgcp_nfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.sgcp_nfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.sgcp_nfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.sgcp_nfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.smbfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.smbfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.smbfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.smbfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tmpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tmpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tmpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tmpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tux3.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tux3.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tux3.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.tux3.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.ufs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.umsdos.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.umsdos.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.umsdos.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.umsdos.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vfat.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vfat.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vfat.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vfat.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vxfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vxfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vxfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.vxfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xia.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xia.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xia.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.xia.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.zfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.zfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.zfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/fs.zfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/ip.docker.alias`
  - deprecated: unset -> v3.0.0-rc62
- `svc/ip.docker.mode`
  - description rewritten
- `svc/ip.host.gateway`
  - deprecated: unset -> v3.0.0-rc62
- `svc/ip.netns.alias`
  - deprecated: unset -> v3.0.0-rc62
- `svc/ip.netns.mode`
  - description rewritten
- `svc/task.docker.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/task.docker.netns`
  - candidates: unset -> , host, none
- `svc/task.docker.pidns`
  - candidates: unset -> , host
- `svc/task.oci.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/task.oci.netns`
  - candidates: unset -> , host, none
- `svc/task.oci.pidns`
  - candidates: unset -> , host
- `svc/task.podman.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `svc/task.podman.netns`
  - candidates: unset -> , host, none
- `svc/task.podman.pidns`
  - candidates: unset -> , host
- `svc/volume..configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/volume..directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/volume..secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `svc/volume..signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/DEFAULT.pg_mem_limit`
  - description rewritten
- `vol/disk.crypt.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.disk.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.drbd.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.hp3par.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.loop.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.lv.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.lvm.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.md.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.rados.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.raw.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.vg.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.zpool.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/disk.zvol.promote_rw`
  - deprecated: unset -> v3.0.0-rc62
- `vol/fs.9pfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.9pfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.9pfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.9pfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.afs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.afs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.afs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.afs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bind.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bind.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bind.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.bind.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.btrfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.btrfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.btrfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.btrfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cephfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cephfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cephfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cephfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cifs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cifs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cifs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.cifs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.directory.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.directory.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.directory.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.directory.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext3.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext3.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext3.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext3.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ext4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.f2fs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.f2fs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.f2fs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.f2fs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.glusterfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.glusterfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.glusterfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.glusterfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.gpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfsplus.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfsplus.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfsplus.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hfsplus.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.hpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jffs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.jfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.lofs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.lofs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.lofs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.lofs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.logfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.logfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.logfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.logfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.minix.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.minix.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.minix.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.minix.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.msdos.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.msdos.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.msdos.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.msdos.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ncpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ncpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ncpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ncpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nfs4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nilfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nilfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nilfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.nilfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.none.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.none.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.none.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.none.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ntfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ntfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ntfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ntfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ocfs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.qnx4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.qnx4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.qnx4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.qnx4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs4.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs4.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs4.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.reiserfs4.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.rpc_pipefs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.rpc_pipefs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.rpc_pipefs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.rpc_pipefs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.sgcp_nfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.sgcp_nfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.sgcp_nfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.sgcp_nfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.smbfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.smbfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.smbfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.smbfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tmpfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tmpfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tmpfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tmpfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tux3.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tux3.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tux3.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.tux3.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs2.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs2.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs2.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.ufs2.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.umsdos.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.umsdos.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.umsdos.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.umsdos.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vfat.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vfat.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vfat.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vfat.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vxfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vxfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vxfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.vxfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xia.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xia.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xia.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.xia.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.zfs.configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.zfs.directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.zfs.secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/fs.zfs.signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/task.docker.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `vol/task.docker.netns`
  - candidates: unset -> , host, none
- `vol/task.docker.pidns`
  - candidates: unset -> , host
- `vol/task.oci.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `vol/task.oci.netns`
  - candidates: unset -> , host, none
- `vol/task.oci.pidns`
  - candidates: unset -> , host
- `vol/task.podman.ipcns`
  - candidates: unset -> , host, none, private, shareable
- `vol/task.podman.netns`
  - candidates: unset -> , host, none
- `vol/task.podman.pidns`
  - candidates: unset -> , host
- `vol/volume..configs`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/volume..directories`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/volume..secrets`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install
- `vol/volume..signal`
  - deprecated: unset -> v3.0.0-rc62
  - replacedBy: unset -> install

## v3.0.0-rc62


### Changed

- `cluster/collector.speaker_grace_period`
  - since: v3.0.0-rc60 -> v3.0.0-rc61
- `cluster/node.load_pool_interval`
  - since: v3.0.0-rc60 -> v3.0.0-rc61
- `node/collector.speaker_grace_period`
  - since: v3.0.0-rc60 -> v3.0.0-rc61
- `node/node.load_pool_interval`
  - since: v3.0.0-rc60 -> v3.0.0-rc61

## v3.0.0-rc61


### Added

- `cluster/collector.speaker_grace_period`
- `cluster/node.load_pool_interval`
- `node/collector.speaker_grace_period`
- `node/node.load_pool_interval`
- `svc/disk.crypt.iter_time`
- `svc/disk.crypt.pbkdf`
- `svc/disk.crypt.pbkdf_memory`
- `svc/disk.crypt.pbkdf_parallel`
- `vol/disk.crypt.iter_time`
- `vol/disk.crypt.pbkdf`
- `vol/disk.crypt.pbkdf_memory`
- `vol/disk.crypt.pbkdf_parallel`

### Changed

- `svc/disk.crypt.manage_passphrase`
  - description rewritten
- `vol/disk.crypt.manage_passphrase`
  - description rewritten

## v3.0.0-rc59


### Added

- `cluster/node.max_install_size`
- `node/node.max_install_size`

### Changed

- `cluster/node.allowed_urls`
  - description rewritten
- `node/node.allowed_urls`
  - description rewritten
- `svc/DEFAULT.type`
  - inherit: leaf2head -> leaf
- `svc/app.forking.environment`
  - description rewritten
- `svc/app.simple.environment`
  - description rewritten
- `svc/container.docker.environment`
  - description rewritten
- `svc/container.lxc.create_environment`
  - description rewritten
- `svc/container.oci.environment`
  - description rewritten
- `svc/container.podman.environment`
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/task.docker.environment`
  - description rewritten
- `svc/task.host.environment`
  - description rewritten
- `svc/task.oci.environment`
  - description rewritten
- `svc/task.podman.environment`
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `vol/DEFAULT.type`
  - inherit: leaf2head -> leaf
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/task.docker.environment`
  - description rewritten
- `vol/task.host.environment`
  - description rewritten
- `vol/task.oci.environment`
  - description rewritten
- `vol/task.podman.environment`
  - description rewritten
- `vol/volume..install`
  - description rewritten

## v3.0.0-rc58


### Added

- `svc/task.acme.blocking_post_stop`
- `svc/task.acme.blocking_pre_stop`
- `svc/task.acme.post_stop`
- `svc/task.acme.pre_stop`
- `svc/task.acme.stop_requires`
- `svc/task.host.blocking_post_stop`
- `svc/task.host.blocking_pre_stop`
- `svc/task.host.post_stop`
- `svc/task.host.pre_stop`
- `svc/task.host.stop_requires`
- `vol/task.host.blocking_post_stop`
- `vol/task.host.blocking_pre_stop`
- `vol/task.host.post_stop`
- `vol/task.host.pre_stop`
- `vol/task.host.stop_requires`

### Removed

- `svc/container.oci.rootless_group`
- `svc/container.oci.rootless_user`
- `svc/task.oci.rootless_group`
- `svc/task.oci.rootless_user`
- `vol/task.oci.rootless_group`
- `vol/task.oci.rootless_user`

### Changed

- `cluster/collector.timeout`
  - description rewritten
- `cluster/node.branch`
  - description rewritten
- `cluster/node.collector_timeout`
  - description rewritten
- `cluster/node.dbcompliance`
  - defaultText: Same protocol, server and port as `dbopensvc`, but with a different path.
 -> unset
  - deprecated: unset -> v3.0.0-rc58
  - description rewritten
- `cluster/node.dbopensvc`
  - deprecated: unset -> v3.0.0-rc58
  - replacedBy: unset -> collector.url
  - description rewritten
- `cluster/node.repo`
  - description rewritten
- `cluster/node.repopkg`
  - description rewritten
- `node/collector.timeout`
  - description rewritten
- `node/node.branch`
  - description rewritten
- `node/node.collector_timeout`
  - description rewritten
- `node/node.dbcompliance`
  - defaultText: Same protocol, server and port as `dbopensvc`, but with a different path.
 -> unset
  - deprecated: unset -> v3.0.0-rc58
  - description rewritten
- `node/node.dbopensvc`
  - deprecated: unset -> v3.0.0-rc58
  - replacedBy: unset -> collector.url
  - description rewritten
- `node/node.oci`
  - candidates: unset -> docker, podman
  - description rewritten
- `node/node.repo`
  - description rewritten
- `node/node.repopkg`
  - description rewritten
- `svc/DEFAULT.disable`
  - description rewritten
- `svc/app.forking.disable`
  - description rewritten
- `svc/app.simple.disable`
  - description rewritten
- `svc/container.docker.disable`
  - description rewritten
- `svc/container.docker.netns`
  - description rewritten
- `svc/container.kvm.disable`
  - description rewritten
- `svc/container.lxc.disable`
  - description rewritten
- `svc/container.oci.disable`
  - description rewritten
- `svc/container.oci.netns`
  - description rewritten
- `svc/container.oci.userns`
  - description rewritten
- `svc/container.podman.disable`
  - description rewritten
- `svc/container.podman.netns`
  - description rewritten
- `svc/container.vbox.disable`
  - description rewritten
- `svc/disk.crypt.disable`
  - description rewritten
- `svc/disk.disk.disable`
  - description rewritten
- `svc/disk.drbd.disable`
  - description rewritten
- `svc/disk.hp3par.disable`
  - description rewritten
- `svc/disk.loop.disable`
  - description rewritten
- `svc/disk.lv.disable`
  - description rewritten
- `svc/disk.lvm.disable`
  - description rewritten
- `svc/disk.md.disable`
  - description rewritten
- `svc/disk.rados.disable`
  - description rewritten
- `svc/disk.raw.disable`
  - description rewritten
- `svc/disk.sgcp_nfs_cg.disable`
  - description rewritten
- `svc/disk.vg.disable`
  - description rewritten
- `svc/disk.xp8.disable`
  - description rewritten
- `svc/disk.zpool.disable`
  - description rewritten
- `svc/disk.zvol.disable`
  - description rewritten
- `svc/fs.9pfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.9pfs.disable`
  - description rewritten
- `svc/fs.9pfs.group`
  - description rewritten
- `svc/fs.9pfs.install`
  - description rewritten
- `svc/fs.9pfs.user`
  - description rewritten
- `svc/fs.afs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.afs.disable`
  - description rewritten
- `svc/fs.afs.group`
  - description rewritten
- `svc/fs.afs.install`
  - description rewritten
- `svc/fs.afs.user`
  - description rewritten
- `svc/fs.bfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.bfs.disable`
  - description rewritten
- `svc/fs.bfs.group`
  - description rewritten
- `svc/fs.bfs.install`
  - description rewritten
- `svc/fs.bfs.user`
  - description rewritten
- `svc/fs.bind.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.bind.disable`
  - description rewritten
- `svc/fs.bind.group`
  - description rewritten
- `svc/fs.bind.install`
  - description rewritten
- `svc/fs.bind.user`
  - description rewritten
- `svc/fs.btrfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.btrfs.disable`
  - description rewritten
- `svc/fs.btrfs.group`
  - description rewritten
- `svc/fs.btrfs.install`
  - description rewritten
- `svc/fs.btrfs.user`
  - description rewritten
- `svc/fs.cephfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.cephfs.disable`
  - description rewritten
- `svc/fs.cephfs.group`
  - description rewritten
- `svc/fs.cephfs.install`
  - description rewritten
- `svc/fs.cephfs.user`
  - description rewritten
- `svc/fs.cifs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.cifs.disable`
  - description rewritten
- `svc/fs.cifs.group`
  - description rewritten
- `svc/fs.cifs.install`
  - description rewritten
- `svc/fs.cifs.user`
  - description rewritten
- `svc/fs.directory.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.directory.disable`
  - description rewritten
- `svc/fs.directory.group`
  - description rewritten
- `svc/fs.directory.install`
  - description rewritten
- `svc/fs.directory.user`
  - description rewritten
- `svc/fs.ext2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ext2.disable`
  - description rewritten
- `svc/fs.ext2.group`
  - description rewritten
- `svc/fs.ext2.install`
  - description rewritten
- `svc/fs.ext2.user`
  - description rewritten
- `svc/fs.ext3.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ext3.disable`
  - description rewritten
- `svc/fs.ext3.group`
  - description rewritten
- `svc/fs.ext3.install`
  - description rewritten
- `svc/fs.ext3.user`
  - description rewritten
- `svc/fs.ext4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ext4.disable`
  - description rewritten
- `svc/fs.ext4.group`
  - description rewritten
- `svc/fs.ext4.install`
  - description rewritten
- `svc/fs.ext4.user`
  - description rewritten
- `svc/fs.f2fs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.f2fs.disable`
  - description rewritten
- `svc/fs.f2fs.group`
  - description rewritten
- `svc/fs.f2fs.install`
  - description rewritten
- `svc/fs.f2fs.user`
  - description rewritten
- `svc/fs.flag.disable`
  - description rewritten
- `svc/fs.gfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.gfs.disable`
  - description rewritten
- `svc/fs.gfs.group`
  - description rewritten
- `svc/fs.gfs.install`
  - description rewritten
- `svc/fs.gfs.user`
  - description rewritten
- `svc/fs.gfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.gfs2.disable`
  - description rewritten
- `svc/fs.gfs2.group`
  - description rewritten
- `svc/fs.gfs2.install`
  - description rewritten
- `svc/fs.gfs2.user`
  - description rewritten
- `svc/fs.glusterfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.glusterfs.disable`
  - description rewritten
- `svc/fs.glusterfs.group`
  - description rewritten
- `svc/fs.glusterfs.install`
  - description rewritten
- `svc/fs.glusterfs.user`
  - description rewritten
- `svc/fs.gpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.gpfs.disable`
  - description rewritten
- `svc/fs.gpfs.group`
  - description rewritten
- `svc/fs.gpfs.install`
  - description rewritten
- `svc/fs.gpfs.user`
  - description rewritten
- `svc/fs.hfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.hfs.disable`
  - description rewritten
- `svc/fs.hfs.group`
  - description rewritten
- `svc/fs.hfs.install`
  - description rewritten
- `svc/fs.hfs.user`
  - description rewritten
- `svc/fs.hfsplus.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.hfsplus.disable`
  - description rewritten
- `svc/fs.hfsplus.group`
  - description rewritten
- `svc/fs.hfsplus.install`
  - description rewritten
- `svc/fs.hfsplus.user`
  - description rewritten
- `svc/fs.hpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.hpfs.disable`
  - description rewritten
- `svc/fs.hpfs.group`
  - description rewritten
- `svc/fs.hpfs.install`
  - description rewritten
- `svc/fs.hpfs.user`
  - description rewritten
- `svc/fs.jffs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.jffs.disable`
  - description rewritten
- `svc/fs.jffs.group`
  - description rewritten
- `svc/fs.jffs.install`
  - description rewritten
- `svc/fs.jffs.user`
  - description rewritten
- `svc/fs.jffs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.jffs2.disable`
  - description rewritten
- `svc/fs.jffs2.group`
  - description rewritten
- `svc/fs.jffs2.install`
  - description rewritten
- `svc/fs.jffs2.user`
  - description rewritten
- `svc/fs.jfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.jfs.disable`
  - description rewritten
- `svc/fs.jfs.group`
  - description rewritten
- `svc/fs.jfs.install`
  - description rewritten
- `svc/fs.jfs.user`
  - description rewritten
- `svc/fs.jfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.jfs2.disable`
  - description rewritten
- `svc/fs.jfs2.group`
  - description rewritten
- `svc/fs.jfs2.install`
  - description rewritten
- `svc/fs.jfs2.user`
  - description rewritten
- `svc/fs.lofs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.lofs.disable`
  - description rewritten
- `svc/fs.lofs.group`
  - description rewritten
- `svc/fs.lofs.install`
  - description rewritten
- `svc/fs.lofs.user`
  - description rewritten
- `svc/fs.logfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.logfs.disable`
  - description rewritten
- `svc/fs.logfs.group`
  - description rewritten
- `svc/fs.logfs.install`
  - description rewritten
- `svc/fs.logfs.user`
  - description rewritten
- `svc/fs.minix.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.minix.disable`
  - description rewritten
- `svc/fs.minix.group`
  - description rewritten
- `svc/fs.minix.install`
  - description rewritten
- `svc/fs.minix.user`
  - description rewritten
- `svc/fs.msdos.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.msdos.disable`
  - description rewritten
- `svc/fs.msdos.group`
  - description rewritten
- `svc/fs.msdos.install`
  - description rewritten
- `svc/fs.msdos.user`
  - description rewritten
- `svc/fs.ncpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ncpfs.disable`
  - description rewritten
- `svc/fs.ncpfs.group`
  - description rewritten
- `svc/fs.ncpfs.install`
  - description rewritten
- `svc/fs.ncpfs.user`
  - description rewritten
- `svc/fs.nfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.nfs.disable`
  - description rewritten
- `svc/fs.nfs.group`
  - description rewritten
- `svc/fs.nfs.install`
  - description rewritten
- `svc/fs.nfs.user`
  - description rewritten
- `svc/fs.nfs4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.nfs4.disable`
  - description rewritten
- `svc/fs.nfs4.group`
  - description rewritten
- `svc/fs.nfs4.install`
  - description rewritten
- `svc/fs.nfs4.user`
  - description rewritten
- `svc/fs.nilfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.nilfs.disable`
  - description rewritten
- `svc/fs.nilfs.group`
  - description rewritten
- `svc/fs.nilfs.install`
  - description rewritten
- `svc/fs.nilfs.user`
  - description rewritten
- `svc/fs.none.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.none.disable`
  - description rewritten
- `svc/fs.none.group`
  - description rewritten
- `svc/fs.none.install`
  - description rewritten
- `svc/fs.none.user`
  - description rewritten
- `svc/fs.ntfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ntfs.disable`
  - description rewritten
- `svc/fs.ntfs.group`
  - description rewritten
- `svc/fs.ntfs.install`
  - description rewritten
- `svc/fs.ntfs.user`
  - description rewritten
- `svc/fs.ocfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ocfs.disable`
  - description rewritten
- `svc/fs.ocfs.group`
  - description rewritten
- `svc/fs.ocfs.install`
  - description rewritten
- `svc/fs.ocfs.user`
  - description rewritten
- `svc/fs.ocfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ocfs2.disable`
  - description rewritten
- `svc/fs.ocfs2.group`
  - description rewritten
- `svc/fs.ocfs2.install`
  - description rewritten
- `svc/fs.ocfs2.user`
  - description rewritten
- `svc/fs.qnx4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.qnx4.disable`
  - description rewritten
- `svc/fs.qnx4.group`
  - description rewritten
- `svc/fs.qnx4.install`
  - description rewritten
- `svc/fs.qnx4.user`
  - description rewritten
- `svc/fs.reiserfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.reiserfs.disable`
  - description rewritten
- `svc/fs.reiserfs.group`
  - description rewritten
- `svc/fs.reiserfs.install`
  - description rewritten
- `svc/fs.reiserfs.user`
  - description rewritten
- `svc/fs.reiserfs4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.reiserfs4.disable`
  - description rewritten
- `svc/fs.reiserfs4.group`
  - description rewritten
- `svc/fs.reiserfs4.install`
  - description rewritten
- `svc/fs.reiserfs4.user`
  - description rewritten
- `svc/fs.rpc_pipefs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.rpc_pipefs.disable`
  - description rewritten
- `svc/fs.rpc_pipefs.group`
  - description rewritten
- `svc/fs.rpc_pipefs.install`
  - description rewritten
- `svc/fs.rpc_pipefs.user`
  - description rewritten
- `svc/fs.sgcp_nfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.sgcp_nfs.disable`
  - description rewritten
- `svc/fs.sgcp_nfs.group`
  - description rewritten
- `svc/fs.sgcp_nfs.install`
  - description rewritten
- `svc/fs.sgcp_nfs.user`
  - description rewritten
- `svc/fs.smbfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.smbfs.disable`
  - description rewritten
- `svc/fs.smbfs.group`
  - description rewritten
- `svc/fs.smbfs.install`
  - description rewritten
- `svc/fs.smbfs.user`
  - description rewritten
- `svc/fs.tmpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.tmpfs.disable`
  - description rewritten
- `svc/fs.tmpfs.group`
  - description rewritten
- `svc/fs.tmpfs.install`
  - description rewritten
- `svc/fs.tmpfs.user`
  - description rewritten
- `svc/fs.tux3.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.tux3.disable`
  - description rewritten
- `svc/fs.tux3.group`
  - description rewritten
- `svc/fs.tux3.install`
  - description rewritten
- `svc/fs.tux3.user`
  - description rewritten
- `svc/fs.ufs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ufs.disable`
  - description rewritten
- `svc/fs.ufs.group`
  - description rewritten
- `svc/fs.ufs.install`
  - description rewritten
- `svc/fs.ufs.user`
  - description rewritten
- `svc/fs.ufs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.ufs2.disable`
  - description rewritten
- `svc/fs.ufs2.group`
  - description rewritten
- `svc/fs.ufs2.install`
  - description rewritten
- `svc/fs.ufs2.user`
  - description rewritten
- `svc/fs.umsdos.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.umsdos.disable`
  - description rewritten
- `svc/fs.umsdos.group`
  - description rewritten
- `svc/fs.umsdos.install`
  - description rewritten
- `svc/fs.umsdos.user`
  - description rewritten
- `svc/fs.vfat.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.vfat.disable`
  - description rewritten
- `svc/fs.vfat.group`
  - description rewritten
- `svc/fs.vfat.install`
  - description rewritten
- `svc/fs.vfat.user`
  - description rewritten
- `svc/fs.vxfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.vxfs.disable`
  - description rewritten
- `svc/fs.vxfs.group`
  - description rewritten
- `svc/fs.vxfs.install`
  - description rewritten
- `svc/fs.vxfs.user`
  - description rewritten
- `svc/fs.xfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.xfs.disable`
  - description rewritten
- `svc/fs.xfs.group`
  - description rewritten
- `svc/fs.xfs.install`
  - description rewritten
- `svc/fs.xfs.user`
  - description rewritten
- `svc/fs.xia.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.xia.disable`
  - description rewritten
- `svc/fs.xia.group`
  - description rewritten
- `svc/fs.xia.install`
  - description rewritten
- `svc/fs.xia.user`
  - description rewritten
- `svc/fs.zfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/fs.zfs.disable`
  - description rewritten
- `svc/fs.zfs.group`
  - description rewritten
- `svc/fs.zfs.install`
  - description rewritten
- `svc/fs.zfs.user`
  - description rewritten
- `svc/ip.cni.disable`
  - description rewritten
- `svc/ip.docker.disable`
  - description rewritten
- `svc/ip.host.disable`
  - description rewritten
- `svc/ip.netns.disable`
  - description rewritten
- `svc/ip.route.disable`
  - description rewritten
- `svc/ip.rule.disable`
  - description rewritten
- `svc/ip.sgcp_dnsalias.disable`
  - description rewritten
- `svc/share.nfs.disable`
  - description rewritten
- `svc/sync.btrfs.disable`
  - description rewritten
- `svc/sync.btrfssnap.disable`
  - description rewritten
- `svc/sync.rsync.disable`
  - description rewritten
- `svc/sync.store.disable`
  - description rewritten
- `svc/sync.symsnapvx.disable`
  - description rewritten
- `svc/sync.symsrdfs.disable`
  - description rewritten
- `svc/sync.zfs.disable`
  - description rewritten
- `svc/sync.zfssnap.disable`
  - description rewritten
- `svc/task.acme.disable`
  - description rewritten
- `svc/task.docker.disable`
  - description rewritten
- `svc/task.host.disable`
  - description rewritten
- `svc/task.oci.disable`
  - description rewritten
- `svc/task.oci.userns`
  - description rewritten
- `svc/task.podman.disable`
  - description rewritten
- `svc/volume..dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `svc/volume..disable`
  - description rewritten
- `svc/volume..group`
  - description rewritten
- `svc/volume..install`
  - description rewritten
- `svc/volume..user`
  - description rewritten
- `usr/DEFAULT.grant`
  - description rewritten
- `vol/DEFAULT.disable`
  - description rewritten
- `vol/disk.crypt.disable`
  - description rewritten
- `vol/disk.disk.disable`
  - description rewritten
- `vol/disk.drbd.disable`
  - description rewritten
- `vol/disk.hp3par.disable`
  - description rewritten
- `vol/disk.loop.disable`
  - description rewritten
- `vol/disk.lv.disable`
  - description rewritten
- `vol/disk.lvm.disable`
  - description rewritten
- `vol/disk.md.disable`
  - description rewritten
- `vol/disk.rados.disable`
  - description rewritten
- `vol/disk.raw.disable`
  - description rewritten
- `vol/disk.sgcp_nfs_cg.disable`
  - description rewritten
- `vol/disk.vg.disable`
  - description rewritten
- `vol/disk.xp8.disable`
  - description rewritten
- `vol/disk.zpool.disable`
  - description rewritten
- `vol/disk.zvol.disable`
  - description rewritten
- `vol/fs.9pfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.9pfs.disable`
  - description rewritten
- `vol/fs.9pfs.group`
  - description rewritten
- `vol/fs.9pfs.install`
  - description rewritten
- `vol/fs.9pfs.user`
  - description rewritten
- `vol/fs.afs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.afs.disable`
  - description rewritten
- `vol/fs.afs.group`
  - description rewritten
- `vol/fs.afs.install`
  - description rewritten
- `vol/fs.afs.user`
  - description rewritten
- `vol/fs.bfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.bfs.disable`
  - description rewritten
- `vol/fs.bfs.group`
  - description rewritten
- `vol/fs.bfs.install`
  - description rewritten
- `vol/fs.bfs.user`
  - description rewritten
- `vol/fs.bind.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.bind.disable`
  - description rewritten
- `vol/fs.bind.group`
  - description rewritten
- `vol/fs.bind.install`
  - description rewritten
- `vol/fs.bind.user`
  - description rewritten
- `vol/fs.btrfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.btrfs.disable`
  - description rewritten
- `vol/fs.btrfs.group`
  - description rewritten
- `vol/fs.btrfs.install`
  - description rewritten
- `vol/fs.btrfs.user`
  - description rewritten
- `vol/fs.cephfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.cephfs.disable`
  - description rewritten
- `vol/fs.cephfs.group`
  - description rewritten
- `vol/fs.cephfs.install`
  - description rewritten
- `vol/fs.cephfs.user`
  - description rewritten
- `vol/fs.cifs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.cifs.disable`
  - description rewritten
- `vol/fs.cifs.group`
  - description rewritten
- `vol/fs.cifs.install`
  - description rewritten
- `vol/fs.cifs.user`
  - description rewritten
- `vol/fs.directory.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.directory.disable`
  - description rewritten
- `vol/fs.directory.group`
  - description rewritten
- `vol/fs.directory.install`
  - description rewritten
- `vol/fs.directory.user`
  - description rewritten
- `vol/fs.ext2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ext2.disable`
  - description rewritten
- `vol/fs.ext2.group`
  - description rewritten
- `vol/fs.ext2.install`
  - description rewritten
- `vol/fs.ext2.user`
  - description rewritten
- `vol/fs.ext3.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ext3.disable`
  - description rewritten
- `vol/fs.ext3.group`
  - description rewritten
- `vol/fs.ext3.install`
  - description rewritten
- `vol/fs.ext3.user`
  - description rewritten
- `vol/fs.ext4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ext4.disable`
  - description rewritten
- `vol/fs.ext4.group`
  - description rewritten
- `vol/fs.ext4.install`
  - description rewritten
- `vol/fs.ext4.user`
  - description rewritten
- `vol/fs.f2fs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.f2fs.disable`
  - description rewritten
- `vol/fs.f2fs.group`
  - description rewritten
- `vol/fs.f2fs.install`
  - description rewritten
- `vol/fs.f2fs.user`
  - description rewritten
- `vol/fs.flag.disable`
  - description rewritten
- `vol/fs.gfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.gfs.disable`
  - description rewritten
- `vol/fs.gfs.group`
  - description rewritten
- `vol/fs.gfs.install`
  - description rewritten
- `vol/fs.gfs.user`
  - description rewritten
- `vol/fs.gfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.gfs2.disable`
  - description rewritten
- `vol/fs.gfs2.group`
  - description rewritten
- `vol/fs.gfs2.install`
  - description rewritten
- `vol/fs.gfs2.user`
  - description rewritten
- `vol/fs.glusterfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.glusterfs.disable`
  - description rewritten
- `vol/fs.glusterfs.group`
  - description rewritten
- `vol/fs.glusterfs.install`
  - description rewritten
- `vol/fs.glusterfs.user`
  - description rewritten
- `vol/fs.gpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.gpfs.disable`
  - description rewritten
- `vol/fs.gpfs.group`
  - description rewritten
- `vol/fs.gpfs.install`
  - description rewritten
- `vol/fs.gpfs.user`
  - description rewritten
- `vol/fs.hfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.hfs.disable`
  - description rewritten
- `vol/fs.hfs.group`
  - description rewritten
- `vol/fs.hfs.install`
  - description rewritten
- `vol/fs.hfs.user`
  - description rewritten
- `vol/fs.hfsplus.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.hfsplus.disable`
  - description rewritten
- `vol/fs.hfsplus.group`
  - description rewritten
- `vol/fs.hfsplus.install`
  - description rewritten
- `vol/fs.hfsplus.user`
  - description rewritten
- `vol/fs.hpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.hpfs.disable`
  - description rewritten
- `vol/fs.hpfs.group`
  - description rewritten
- `vol/fs.hpfs.install`
  - description rewritten
- `vol/fs.hpfs.user`
  - description rewritten
- `vol/fs.jffs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.jffs.disable`
  - description rewritten
- `vol/fs.jffs.group`
  - description rewritten
- `vol/fs.jffs.install`
  - description rewritten
- `vol/fs.jffs.user`
  - description rewritten
- `vol/fs.jffs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.jffs2.disable`
  - description rewritten
- `vol/fs.jffs2.group`
  - description rewritten
- `vol/fs.jffs2.install`
  - description rewritten
- `vol/fs.jffs2.user`
  - description rewritten
- `vol/fs.jfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.jfs.disable`
  - description rewritten
- `vol/fs.jfs.group`
  - description rewritten
- `vol/fs.jfs.install`
  - description rewritten
- `vol/fs.jfs.user`
  - description rewritten
- `vol/fs.jfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.jfs2.disable`
  - description rewritten
- `vol/fs.jfs2.group`
  - description rewritten
- `vol/fs.jfs2.install`
  - description rewritten
- `vol/fs.jfs2.user`
  - description rewritten
- `vol/fs.lofs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.lofs.disable`
  - description rewritten
- `vol/fs.lofs.group`
  - description rewritten
- `vol/fs.lofs.install`
  - description rewritten
- `vol/fs.lofs.user`
  - description rewritten
- `vol/fs.logfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.logfs.disable`
  - description rewritten
- `vol/fs.logfs.group`
  - description rewritten
- `vol/fs.logfs.install`
  - description rewritten
- `vol/fs.logfs.user`
  - description rewritten
- `vol/fs.minix.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.minix.disable`
  - description rewritten
- `vol/fs.minix.group`
  - description rewritten
- `vol/fs.minix.install`
  - description rewritten
- `vol/fs.minix.user`
  - description rewritten
- `vol/fs.msdos.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.msdos.disable`
  - description rewritten
- `vol/fs.msdos.group`
  - description rewritten
- `vol/fs.msdos.install`
  - description rewritten
- `vol/fs.msdos.user`
  - description rewritten
- `vol/fs.ncpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ncpfs.disable`
  - description rewritten
- `vol/fs.ncpfs.group`
  - description rewritten
- `vol/fs.ncpfs.install`
  - description rewritten
- `vol/fs.ncpfs.user`
  - description rewritten
- `vol/fs.nfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.nfs.disable`
  - description rewritten
- `vol/fs.nfs.group`
  - description rewritten
- `vol/fs.nfs.install`
  - description rewritten
- `vol/fs.nfs.user`
  - description rewritten
- `vol/fs.nfs4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.nfs4.disable`
  - description rewritten
- `vol/fs.nfs4.group`
  - description rewritten
- `vol/fs.nfs4.install`
  - description rewritten
- `vol/fs.nfs4.user`
  - description rewritten
- `vol/fs.nilfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.nilfs.disable`
  - description rewritten
- `vol/fs.nilfs.group`
  - description rewritten
- `vol/fs.nilfs.install`
  - description rewritten
- `vol/fs.nilfs.user`
  - description rewritten
- `vol/fs.none.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.none.disable`
  - description rewritten
- `vol/fs.none.group`
  - description rewritten
- `vol/fs.none.install`
  - description rewritten
- `vol/fs.none.user`
  - description rewritten
- `vol/fs.ntfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ntfs.disable`
  - description rewritten
- `vol/fs.ntfs.group`
  - description rewritten
- `vol/fs.ntfs.install`
  - description rewritten
- `vol/fs.ntfs.user`
  - description rewritten
- `vol/fs.ocfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ocfs.disable`
  - description rewritten
- `vol/fs.ocfs.group`
  - description rewritten
- `vol/fs.ocfs.install`
  - description rewritten
- `vol/fs.ocfs.user`
  - description rewritten
- `vol/fs.ocfs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ocfs2.disable`
  - description rewritten
- `vol/fs.ocfs2.group`
  - description rewritten
- `vol/fs.ocfs2.install`
  - description rewritten
- `vol/fs.ocfs2.user`
  - description rewritten
- `vol/fs.qnx4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.qnx4.disable`
  - description rewritten
- `vol/fs.qnx4.group`
  - description rewritten
- `vol/fs.qnx4.install`
  - description rewritten
- `vol/fs.qnx4.user`
  - description rewritten
- `vol/fs.reiserfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.reiserfs.disable`
  - description rewritten
- `vol/fs.reiserfs.group`
  - description rewritten
- `vol/fs.reiserfs.install`
  - description rewritten
- `vol/fs.reiserfs.user`
  - description rewritten
- `vol/fs.reiserfs4.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.reiserfs4.disable`
  - description rewritten
- `vol/fs.reiserfs4.group`
  - description rewritten
- `vol/fs.reiserfs4.install`
  - description rewritten
- `vol/fs.reiserfs4.user`
  - description rewritten
- `vol/fs.rpc_pipefs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.rpc_pipefs.disable`
  - description rewritten
- `vol/fs.rpc_pipefs.group`
  - description rewritten
- `vol/fs.rpc_pipefs.install`
  - description rewritten
- `vol/fs.rpc_pipefs.user`
  - description rewritten
- `vol/fs.sgcp_nfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.sgcp_nfs.disable`
  - description rewritten
- `vol/fs.sgcp_nfs.group`
  - description rewritten
- `vol/fs.sgcp_nfs.install`
  - description rewritten
- `vol/fs.sgcp_nfs.user`
  - description rewritten
- `vol/fs.smbfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.smbfs.disable`
  - description rewritten
- `vol/fs.smbfs.group`
  - description rewritten
- `vol/fs.smbfs.install`
  - description rewritten
- `vol/fs.smbfs.user`
  - description rewritten
- `vol/fs.tmpfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.tmpfs.disable`
  - description rewritten
- `vol/fs.tmpfs.group`
  - description rewritten
- `vol/fs.tmpfs.install`
  - description rewritten
- `vol/fs.tmpfs.user`
  - description rewritten
- `vol/fs.tux3.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.tux3.disable`
  - description rewritten
- `vol/fs.tux3.group`
  - description rewritten
- `vol/fs.tux3.install`
  - description rewritten
- `vol/fs.tux3.user`
  - description rewritten
- `vol/fs.ufs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ufs.disable`
  - description rewritten
- `vol/fs.ufs.group`
  - description rewritten
- `vol/fs.ufs.install`
  - description rewritten
- `vol/fs.ufs.user`
  - description rewritten
- `vol/fs.ufs2.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.ufs2.disable`
  - description rewritten
- `vol/fs.ufs2.group`
  - description rewritten
- `vol/fs.ufs2.install`
  - description rewritten
- `vol/fs.ufs2.user`
  - description rewritten
- `vol/fs.umsdos.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.umsdos.disable`
  - description rewritten
- `vol/fs.umsdos.group`
  - description rewritten
- `vol/fs.umsdos.install`
  - description rewritten
- `vol/fs.umsdos.user`
  - description rewritten
- `vol/fs.vfat.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.vfat.disable`
  - description rewritten
- `vol/fs.vfat.group`
  - description rewritten
- `vol/fs.vfat.install`
  - description rewritten
- `vol/fs.vfat.user`
  - description rewritten
- `vol/fs.vxfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.vxfs.disable`
  - description rewritten
- `vol/fs.vxfs.group`
  - description rewritten
- `vol/fs.vxfs.install`
  - description rewritten
- `vol/fs.vxfs.user`
  - description rewritten
- `vol/fs.xfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.xfs.disable`
  - description rewritten
- `vol/fs.xfs.group`
  - description rewritten
- `vol/fs.xfs.install`
  - description rewritten
- `vol/fs.xfs.user`
  - description rewritten
- `vol/fs.xia.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.xia.disable`
  - description rewritten
- `vol/fs.xia.group`
  - description rewritten
- `vol/fs.xia.install`
  - description rewritten
- `vol/fs.xia.user`
  - description rewritten
- `vol/fs.zfs.dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/fs.zfs.disable`
  - description rewritten
- `vol/fs.zfs.group`
  - description rewritten
- `vol/fs.zfs.install`
  - description rewritten
- `vol/fs.zfs.user`
  - description rewritten
- `vol/ip.sgcp_dnsalias.disable`
  - description rewritten
- `vol/share.nfs.disable`
  - description rewritten
- `vol/sync.btrfs.disable`
  - description rewritten
- `vol/sync.btrfssnap.disable`
  - description rewritten
- `vol/sync.rsync.disable`
  - description rewritten
- `vol/sync.store.disable`
  - description rewritten
- `vol/sync.symsnapvx.disable`
  - description rewritten
- `vol/sync.symsrdfs.disable`
  - description rewritten
- `vol/sync.zfs.disable`
  - description rewritten
- `vol/sync.zfssnap.disable`
  - description rewritten
- `vol/task.docker.disable`
  - description rewritten
- `vol/task.host.disable`
  - description rewritten
- `vol/task.oci.disable`
  - description rewritten
- `vol/task.oci.userns`
  - description rewritten
- `vol/task.podman.disable`
  - description rewritten
- `vol/volume..dirperm`
  - defaultText: The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the permission of the head directory of the receiver is unchecked
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644
 -> The value of `perm` with the execute bit added to each class (user,
group, other) that has the read bit set. For example, `perm = 0640`
implies `dirperm = 0750`: user gets `x` because user has `r`, group
gets `x` because group has `r`, other gets neither because other has
no `r`.

If `perm` is also not set,
* the mode of the volume root is left as it is, its owner given by `user` and `group` when set
* the permission of other directories defaults to 0755
* the permission of files from sec objects defaults to 0600
* the permission of other files defaults to 0644

  - description rewritten
- `vol/volume..disable`
  - description rewritten
- `vol/volume..group`
  - description rewritten
- `vol/volume..install`
  - description rewritten
- `vol/volume..user`
  - description rewritten

## v3.0.0-rc57


### Added

- `cluster/listener.public_metrics`
- `cluster/listener.vsock_port`
- `cluster/node.allowed_cidrs`
- `cluster/node.allowed_urls`
- `cluster/pool.loop.fs_type`
- `node/listener.public_metrics`
- `node/listener.vsock_port`
- `node/node.allowed_cidrs`
- `node/node.allowed_urls`
- `node/pool.loop.fs_type`
- `svc/container.kvm.bridge`
- `svc/container.kvm.cdrom`
- `svc/container.kvm.cloud_init`
- `svc/container.kvm.disk`
- `svc/container.kvm.image`
- `svc/container.kvm.memory`
- `svc/container.kvm.network`
- `svc/container.kvm.network_filter`
- `svc/container.kvm.osinfo`
- `svc/container.kvm.vcpus`
- `svc/container.kvm.virtinst_args`
- `svc/container.kvm.vsock_port`

### Changed

- `cluster/network.lan.dev`
  - description rewritten
- `cluster/pool.dorado.fs_type`
  - types: dorado, drbd, freenas, hoc, loop, pure, rados, symmetrix, truenas, vg -> dorado, drbd, freenas, hoc, pure, rados, symmetrix, truenas, vg
- `cluster/pool.type`
  - default: directory -> loop
  - description rewritten
- `node/network.lan.dev`
  - description rewritten
- `node/pool.dorado.fs_type`
  - types: dorado, drbd, freenas, hoc, loop, pure, rados, symmetrix, truenas, vg -> dorado, drbd, freenas, hoc, pure, rados, symmetrix, truenas, vg
- `node/pool.type`
  - default: directory -> loop
  - description rewritten
- `svc/app.forking.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/app.forking.environment`
  - description rewritten
- `svc/app.forking.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/app.simple.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/app.simple.environment`
  - description rewritten
- `svc/app.simple.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.docker.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.docker.environment`
  - description rewritten
- `svc/container.docker.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.kvm.name`
  - required: true -> unset
- `svc/container.kvm.virtinst`
  - description rewritten
- `svc/container.lxc.create_configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> create_environment
- `svc/container.lxc.create_environment`
  - description rewritten
- `svc/container.lxc.create_secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> create_environment
- `svc/container.oci.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.oci.environment`
  - description rewritten
- `svc/container.oci.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.podman.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/container.podman.environment`
  - description rewritten
- `svc/container.podman.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.docker.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.docker.environment`
  - description rewritten
- `svc/task.docker.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.host.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.host.environment`
  - description rewritten
- `svc/task.host.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.oci.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.oci.environment`
  - description rewritten
- `svc/task.oci.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.podman.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `svc/task.podman.environment`
  - description rewritten
- `svc/task.podman.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `usr/DEFAULT.grant`
  - description rewritten
- `vol/task.docker.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.docker.environment`
  - description rewritten
- `vol/task.docker.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.host.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.host.environment`
  - description rewritten
- `vol/task.host.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.oci.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.oci.environment`
  - description rewritten
- `vol/task.oci.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.podman.configs_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment
- `vol/task.podman.environment`
  - description rewritten
- `vol/task.podman.secrets_environment`
  - deprecated: unset -> v3.0.0-rc57
  - replacedBy: unset -> environment

## v3.0.0-rc56


### Added

- `cluster/ai.agent_url`
- `cluster/listener.throttle_burst`
- `cluster/listener.throttle_expires`
- `cluster/listener.throttle_rate`
- `cluster/listener.ux_owner_group`
- `cluster/pool.vg.thin_pool`
- `cluster/store.keep`
- `cluster/store.schedule`
- `cluster/store.tar.host_key`
- `cluster/store.tar.shared`
- `cluster/store.tar.ssh_private_key`
- `cluster/store.tar.url`
- `cluster/store.type`
- `cluster/uxgroup.grant`
- `node/ai.agent_url`
- `node/listener.throttle_burst`
- `node/listener.throttle_expires`
- `node/listener.throttle_rate`
- `node/listener.ux_owner_group`
- `node/pool.vg.thin_pool`
- `node/store.keep`
- `node/store.schedule`
- `node/store.tar.host_key`
- `node/store.tar.shared`
- `node/store.tar.ssh_private_key`
- `node/store.tar.url`
- `node/store.type`
- `node/uxgroup.grant`
- `sec/store.keep`
- `sec/store.tar.host_key`
- `sec/store.tar.ssh_private_key`
- `sec/store.tar.url`
- `sec/store.type`
- `svc/DEFAULT.restore_from`
- `svc/app.forking.quiesce`
- `svc/app.forking.resume`
- `svc/app.simple.kill`
- `svc/app.simple.quiesce`
- `svc/app.simple.resume`
- `svc/container.docker.quiesce`
- `svc/container.docker.quiesce_input`
- `svc/container.docker.quiesce_ready`
- `svc/container.docker.quiesce_timeout`
- `svc/container.docker.resume_input`
- `svc/container.docker.uxgrant`
- `svc/container.oci.quiesce`
- `svc/container.oci.quiesce_input`
- `svc/container.oci.quiesce_ready`
- `svc/container.oci.quiesce_timeout`
- `svc/container.oci.resume_input`
- `svc/container.oci.uxgrant`
- `svc/container.podman.quiesce`
- `svc/container.podman.quiesce_input`
- `svc/container.podman.quiesce_ready`
- `svc/container.podman.quiesce_timeout`
- `svc/container.podman.resume_input`
- `svc/container.podman.uxgrant`
- `svc/disk.lv.thin_pool`
- `svc/sync.store.blocking_post_provision`
- `svc/sync.store.blocking_post_unprovision`
- `svc/sync.store.blocking_pre_provision`
- `svc/sync.store.blocking_pre_unprovision`
- `svc/sync.store.disable`
- `svc/sync.store.encap`
- `svc/sync.store.exclude`
- `svc/sync.store.include_refs`
- `svc/sync.store.keep`
- `svc/sync.store.log`
- `svc/sync.store.max_delay`
- `svc/sync.store.monitor`
- `svc/sync.store.optional`
- `svc/sync.store.post_provision`
- `svc/sync.store.post_unprovision`
- `svc/sync.store.pre_provision`
- `svc/sync.store.pre_unprovision`
- `svc/sync.store.provision`
- `svc/sync.store.provision_requires`
- `svc/sync.store.rids`
- `svc/sync.store.schedule`
- `svc/sync.store.shared`
- `svc/sync.store.snapshot`
- `svc/sync.store.standby`
- `svc/sync.store.store`
- `svc/sync.store.subset`
- `svc/sync.store.tags`
- `svc/sync.store.unprovision`
- `svc/sync.store.unprovision_requires`
- `svc/sync.store.update_requires`
- `svc/volume..exclusive`
- `svc/volume..snap`
- `usr/DEFAULT.uxuser`
- `vol/DEFAULT.restore_from`
- `vol/disk.lv.thin_pool`
- `vol/sync.store.blocking_post_provision`
- `vol/sync.store.blocking_post_unprovision`
- `vol/sync.store.blocking_pre_provision`
- `vol/sync.store.blocking_pre_unprovision`
- `vol/sync.store.disable`
- `vol/sync.store.encap`
- `vol/sync.store.exclude`
- `vol/sync.store.include_refs`
- `vol/sync.store.keep`
- `vol/sync.store.log`
- `vol/sync.store.max_delay`
- `vol/sync.store.monitor`
- `vol/sync.store.optional`
- `vol/sync.store.post_provision`
- `vol/sync.store.post_unprovision`
- `vol/sync.store.pre_provision`
- `vol/sync.store.pre_unprovision`
- `vol/sync.store.provision`
- `vol/sync.store.provision_requires`
- `vol/sync.store.rids`
- `vol/sync.store.schedule`
- `vol/sync.store.shared`
- `vol/sync.store.snapshot`
- `vol/sync.store.standby`
- `vol/sync.store.store`
- `vol/sync.store.subset`
- `vol/sync.store.tags`
- `vol/sync.store.unprovision`
- `vol/sync.store.unprovision_requires`
- `vol/sync.store.update_requires`
- `vol/volume..exclusive`
- `vol/volume..snap`

### Removed

- `cluster/listener.rate_limiter_burst`
- `cluster/listener.rate_limiter_expires`
- `cluster/listener.rate_limiter_rate`
- `node/backup.schedule`
- `node/listener.rate_limiter_burst`
- `node/listener.rate_limiter_expires`
- `node/listener.rate_limiter_rate`

### Changed

- `cluster/node.max_parallel`
  - description rewritten
- `node/node.max_parallel`
  - description rewritten
- `svc/app.simple.check`
  - description rewritten
- `svc/app.simple.stop`
  - description rewritten
- `svc/disk.drbd.disk`
  - description rewritten
- `svc/disk.zpool.vdev`
  - description rewritten
- `svc/fs.9pfs.mnt`
  - description rewritten
- `svc/fs.9pfs.zone`
  - description rewritten
- `svc/fs.afs.mnt`
  - description rewritten
- `svc/fs.afs.zone`
  - description rewritten
- `svc/fs.bfs.mnt`
  - description rewritten
- `svc/fs.bfs.zone`
  - description rewritten
- `svc/fs.bind.mnt`
  - description rewritten
- `svc/fs.bind.zone`
  - description rewritten
- `svc/fs.btrfs.mnt`
  - description rewritten
- `svc/fs.btrfs.zone`
  - description rewritten
- `svc/fs.cephfs.mnt`
  - description rewritten
- `svc/fs.cephfs.zone`
  - description rewritten
- `svc/fs.cifs.mnt`
  - description rewritten
- `svc/fs.cifs.zone`
  - description rewritten
- `svc/fs.ext2.mnt`
  - description rewritten
- `svc/fs.ext2.zone`
  - description rewritten
- `svc/fs.ext3.mnt`
  - description rewritten
- `svc/fs.ext3.zone`
  - description rewritten
- `svc/fs.ext4.mnt`
  - description rewritten
- `svc/fs.ext4.zone`
  - description rewritten
- `svc/fs.f2fs.mnt`
  - description rewritten
- `svc/fs.f2fs.zone`
  - description rewritten
- `svc/fs.gfs.mnt`
  - description rewritten
- `svc/fs.gfs.zone`
  - description rewritten
- `svc/fs.gfs2.mnt`
  - description rewritten
- `svc/fs.gfs2.zone`
  - description rewritten
- `svc/fs.glusterfs.mnt`
  - description rewritten
- `svc/fs.glusterfs.zone`
  - description rewritten
- `svc/fs.gpfs.mnt`
  - description rewritten
- `svc/fs.gpfs.zone`
  - description rewritten
- `svc/fs.hfs.mnt`
  - description rewritten
- `svc/fs.hfs.zone`
  - description rewritten
- `svc/fs.hfsplus.mnt`
  - description rewritten
- `svc/fs.hfsplus.zone`
  - description rewritten
- `svc/fs.hpfs.mnt`
  - description rewritten
- `svc/fs.hpfs.zone`
  - description rewritten
- `svc/fs.jffs.mnt`
  - description rewritten
- `svc/fs.jffs.zone`
  - description rewritten
- `svc/fs.jffs2.mnt`
  - description rewritten
- `svc/fs.jffs2.zone`
  - description rewritten
- `svc/fs.jfs.mnt`
  - description rewritten
- `svc/fs.jfs.zone`
  - description rewritten
- `svc/fs.jfs2.mnt`
  - description rewritten
- `svc/fs.jfs2.zone`
  - description rewritten
- `svc/fs.lofs.mnt`
  - description rewritten
- `svc/fs.lofs.zone`
  - description rewritten
- `svc/fs.logfs.mnt`
  - description rewritten
- `svc/fs.logfs.zone`
  - description rewritten
- `svc/fs.minix.mnt`
  - description rewritten
- `svc/fs.minix.zone`
  - description rewritten
- `svc/fs.msdos.mnt`
  - description rewritten
- `svc/fs.msdos.zone`
  - description rewritten
- `svc/fs.ncpfs.mnt`
  - description rewritten
- `svc/fs.ncpfs.zone`
  - description rewritten
- `svc/fs.nfs.mnt`
  - description rewritten
- `svc/fs.nfs.zone`
  - description rewritten
- `svc/fs.nfs4.mnt`
  - description rewritten
- `svc/fs.nfs4.zone`
  - description rewritten
- `svc/fs.nilfs.mnt`
  - description rewritten
- `svc/fs.nilfs.zone`
  - description rewritten
- `svc/fs.none.mnt`
  - description rewritten
- `svc/fs.none.zone`
  - description rewritten
- `svc/fs.ntfs.mnt`
  - description rewritten
- `svc/fs.ntfs.zone`
  - description rewritten
- `svc/fs.ocfs.mnt`
  - description rewritten
- `svc/fs.ocfs.zone`
  - description rewritten
- `svc/fs.ocfs2.mnt`
  - description rewritten
- `svc/fs.ocfs2.zone`
  - description rewritten
- `svc/fs.qnx4.mnt`
  - description rewritten
- `svc/fs.qnx4.zone`
  - description rewritten
- `svc/fs.reiserfs.mnt`
  - description rewritten
- `svc/fs.reiserfs.zone`
  - description rewritten
- `svc/fs.reiserfs4.mnt`
  - description rewritten
- `svc/fs.reiserfs4.zone`
  - description rewritten
- `svc/fs.rpc_pipefs.mnt`
  - description rewritten
- `svc/fs.rpc_pipefs.zone`
  - description rewritten
- `svc/fs.sgcp_nfs.mnt`
  - description rewritten
- `svc/fs.sgcp_nfs.zone`
  - description rewritten
- `svc/fs.smbfs.mnt`
  - description rewritten
- `svc/fs.smbfs.zone`
  - description rewritten
- `svc/fs.tmpfs.mnt`
  - description rewritten
- `svc/fs.tmpfs.zone`
  - description rewritten
- `svc/fs.tux3.mnt`
  - description rewritten
- `svc/fs.tux3.zone`
  - description rewritten
- `svc/fs.ufs.mnt`
  - description rewritten
- `svc/fs.ufs.zone`
  - description rewritten
- `svc/fs.ufs2.mnt`
  - description rewritten
- `svc/fs.ufs2.zone`
  - description rewritten
- `svc/fs.umsdos.mnt`
  - description rewritten
- `svc/fs.umsdos.zone`
  - description rewritten
- `svc/fs.vfat.mnt`
  - description rewritten
- `svc/fs.vfat.zone`
  - description rewritten
- `svc/fs.vxfs.mnt`
  - description rewritten
- `svc/fs.vxfs.zone`
  - description rewritten
- `svc/fs.xfs.mnt`
  - description rewritten
- `svc/fs.xfs.zone`
  - description rewritten
- `svc/fs.xia.mnt`
  - description rewritten
- `svc/fs.xia.zone`
  - description rewritten
- `svc/fs.zfs.mnt`
  - description rewritten
- `svc/fs.zfs.zone`
  - description rewritten
- `vol/disk.drbd.disk`
  - description rewritten
- `vol/disk.zpool.vdev`
  - description rewritten
- `vol/fs.9pfs.mnt`
  - description rewritten
- `vol/fs.9pfs.zone`
  - description rewritten
- `vol/fs.afs.mnt`
  - description rewritten
- `vol/fs.afs.zone`
  - description rewritten
- `vol/fs.bfs.mnt`
  - description rewritten
- `vol/fs.bfs.zone`
  - description rewritten
- `vol/fs.bind.mnt`
  - description rewritten
- `vol/fs.bind.zone`
  - description rewritten
- `vol/fs.btrfs.mnt`
  - description rewritten
- `vol/fs.btrfs.zone`
  - description rewritten
- `vol/fs.cephfs.mnt`
  - description rewritten
- `vol/fs.cephfs.zone`
  - description rewritten
- `vol/fs.cifs.mnt`
  - description rewritten
- `vol/fs.cifs.zone`
  - description rewritten
- `vol/fs.ext2.mnt`
  - description rewritten
- `vol/fs.ext2.zone`
  - description rewritten
- `vol/fs.ext3.mnt`
  - description rewritten
- `vol/fs.ext3.zone`
  - description rewritten
- `vol/fs.ext4.mnt`
  - description rewritten
- `vol/fs.ext4.zone`
  - description rewritten
- `vol/fs.f2fs.mnt`
  - description rewritten
- `vol/fs.f2fs.zone`
  - description rewritten
- `vol/fs.gfs.mnt`
  - description rewritten
- `vol/fs.gfs.zone`
  - description rewritten
- `vol/fs.gfs2.mnt`
  - description rewritten
- `vol/fs.gfs2.zone`
  - description rewritten
- `vol/fs.glusterfs.mnt`
  - description rewritten
- `vol/fs.glusterfs.zone`
  - description rewritten
- `vol/fs.gpfs.mnt`
  - description rewritten
- `vol/fs.gpfs.zone`
  - description rewritten
- `vol/fs.hfs.mnt`
  - description rewritten
- `vol/fs.hfs.zone`
  - description rewritten
- `vol/fs.hfsplus.mnt`
  - description rewritten
- `vol/fs.hfsplus.zone`
  - description rewritten
- `vol/fs.hpfs.mnt`
  - description rewritten
- `vol/fs.hpfs.zone`
  - description rewritten
- `vol/fs.jffs.mnt`
  - description rewritten
- `vol/fs.jffs.zone`
  - description rewritten
- `vol/fs.jffs2.mnt`
  - description rewritten
- `vol/fs.jffs2.zone`
  - description rewritten
- `vol/fs.jfs.mnt`
  - description rewritten
- `vol/fs.jfs.zone`
  - description rewritten
- `vol/fs.jfs2.mnt`
  - description rewritten
- `vol/fs.jfs2.zone`
  - description rewritten
- `vol/fs.lofs.mnt`
  - description rewritten
- `vol/fs.lofs.zone`
  - description rewritten
- `vol/fs.logfs.mnt`
  - description rewritten
- `vol/fs.logfs.zone`
  - description rewritten
- `vol/fs.minix.mnt`
  - description rewritten
- `vol/fs.minix.zone`
  - description rewritten
- `vol/fs.msdos.mnt`
  - description rewritten
- `vol/fs.msdos.zone`
  - description rewritten
- `vol/fs.ncpfs.mnt`
  - description rewritten
- `vol/fs.ncpfs.zone`
  - description rewritten
- `vol/fs.nfs.mnt`
  - description rewritten
- `vol/fs.nfs.zone`
  - description rewritten
- `vol/fs.nfs4.mnt`
  - description rewritten
- `vol/fs.nfs4.zone`
  - description rewritten
- `vol/fs.nilfs.mnt`
  - description rewritten
- `vol/fs.nilfs.zone`
  - description rewritten
- `vol/fs.none.mnt`
  - description rewritten
- `vol/fs.none.zone`
  - description rewritten
- `vol/fs.ntfs.mnt`
  - description rewritten
- `vol/fs.ntfs.zone`
  - description rewritten
- `vol/fs.ocfs.mnt`
  - description rewritten
- `vol/fs.ocfs.zone`
  - description rewritten
- `vol/fs.ocfs2.mnt`
  - description rewritten
- `vol/fs.ocfs2.zone`
  - description rewritten
- `vol/fs.qnx4.mnt`
  - description rewritten
- `vol/fs.qnx4.zone`
  - description rewritten
- `vol/fs.reiserfs.mnt`
  - description rewritten
- `vol/fs.reiserfs.zone`
  - description rewritten
- `vol/fs.reiserfs4.mnt`
  - description rewritten
- `vol/fs.reiserfs4.zone`
  - description rewritten
- `vol/fs.rpc_pipefs.mnt`
  - description rewritten
- `vol/fs.rpc_pipefs.zone`
  - description rewritten
- `vol/fs.sgcp_nfs.mnt`
  - description rewritten
- `vol/fs.sgcp_nfs.zone`
  - description rewritten
- `vol/fs.smbfs.mnt`
  - description rewritten
- `vol/fs.smbfs.zone`
  - description rewritten
- `vol/fs.tmpfs.mnt`
  - description rewritten
- `vol/fs.tmpfs.zone`
  - description rewritten
- `vol/fs.tux3.mnt`
  - description rewritten
- `vol/fs.tux3.zone`
  - description rewritten
- `vol/fs.ufs.mnt`
  - description rewritten
- `vol/fs.ufs.zone`
  - description rewritten
- `vol/fs.ufs2.mnt`
  - description rewritten
- `vol/fs.ufs2.zone`
  - description rewritten
- `vol/fs.umsdos.mnt`
  - description rewritten
- `vol/fs.umsdos.zone`
  - description rewritten
- `vol/fs.vfat.mnt`
  - description rewritten
- `vol/fs.vfat.zone`
  - description rewritten
- `vol/fs.vxfs.mnt`
  - description rewritten
- `vol/fs.vxfs.zone`
  - description rewritten
- `vol/fs.xfs.mnt`
  - description rewritten
- `vol/fs.xfs.zone`
  - description rewritten
- `vol/fs.xia.mnt`
  - description rewritten
- `vol/fs.xia.zone`
  - description rewritten
- `vol/fs.zfs.mnt`
  - description rewritten
- `vol/fs.zfs.zone`
  - description rewritten

## v3.0.0-rc53


### Added

- `svc/sync.btrfs.log`
- `svc/sync.btrfssnap.log`
- `svc/sync.rsync.log`
- `svc/sync.symsnapvx.log`
- `svc/sync.symsrdfs.log`
- `svc/sync.zfs.log`
- `svc/sync.zfssnap.log`
- `vol/sync.btrfs.log`
- `vol/sync.btrfssnap.log`
- `vol/sync.rsync.log`
- `vol/sync.symsnapvx.log`
- `vol/sync.symsrdfs.log`
- `vol/sync.zfs.log`
- `vol/sync.zfssnap.log`

### Changed

- `svc/task.acme.log`
  - default: true -> false
  - description rewritten
- `svc/task.docker.log`
  - default: true -> false
  - description rewritten
- `svc/task.host.log`
  - default: true -> false
  - description rewritten
- `svc/task.oci.log`
  - default: true -> false
  - description rewritten
- `svc/task.podman.log`
  - default: true -> false
  - description rewritten
- `vol/task.docker.log`
  - default: true -> false
  - description rewritten
- `vol/task.host.log`
  - default: true -> false
  - description rewritten
- `vol/task.oci.log`
  - default: true -> false
  - description rewritten
- `vol/task.podman.log`
  - default: true -> false
  - description rewritten

## v3.0.0-rc52


### Changed

- `svc/DEFAULT.hard_affinity`
  - description rewritten
- `svc/DEFAULT.hard_anti_affinity`
  - description rewritten
- `svc/DEFAULT.soft_affinity`
  - description rewritten
- `svc/DEFAULT.soft_anti_affinity`
  - description rewritten
- `svc/app.simple.stop`
  - description rewritten
- `vol/DEFAULT.hard_affinity`
  - description rewritten
- `vol/DEFAULT.hard_anti_affinity`
  - description rewritten
- `vol/DEFAULT.soft_affinity`
  - description rewritten
- `vol/DEFAULT.soft_anti_affinity`
  - description rewritten

## v3.0.0-rc50


### Changed

- `svc/disk.disk.disk_id`
  - recorded: unset -> true
- `vol/disk.disk.disk_id`
  - recorded: unset -> true
