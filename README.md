# Prowlarr

Prowlarr is exposed through the `prowlarr` NodePort Service on port `30696`.
HAProxy sends requests with the hostname `prowlarr.styxut.net`.

## Allowed hostname

Prowlarr's runtime host allowlist is stored in `/config/config.xml` on the
persistent configuration PVC, in its `<AllowedHosts>` setting. It must include
`prowlarr.styxut.net` (currently `192.168.0.13;prowlarr.styxut.net`) for HAProxy
requests to succeed. The config file is intentionally not committed because it
contains the Prowlarr API key. Preserve the existing allowlist entries when
changing it.

## Configuration storage and recovery

`/config` uses the `synology-prowlarr` PVC, an ext4 filesystem on a dedicated
10 GiB Synology iSCSI LUN, mounted at subPath `prowlarr/config`. Like Sonarr,
the Deployment uses `Recreate` and worker-02 requires both `iSCSI=true` and
`egress.network/internet=true`. The existing image digest, UID/GID, resource
limits, and localhost Host headers on probes are preserved.

The LUN was provisioned by CSI on 2026-10-20 UTC and is now explicitly bound:

- PV: `pvc-03b3edba-b657-4031-9090-ca33d3e6e9bd`
- DSM LUN UUID: `9f0a810f-9899-4cfc-b6ce-7c2eaf3b4552`
- LUN name: `k8s-csi-pvc-03b3edba-b657-4031-9090-ca33d3e6e9bd`
- Reclaim policy: `Retain`

DSM reports this LUN on `/volume1` with numeric LUN ID `9`; its target ID is
`12`, but the target's mapped SCSI LUN number is `1`. These numeric IDs are
distinct from the DSM UUID used by CSI. The DSM description is currently empty.
The target IQN is
`iqn.2000-01.com.synology:Synology.pvc-03b3edba-b657-4031-9090-ca33d3e6e9bd`,
portal `192.168.0.2:3260`. Its verified active initiator is worker-02
(`192.168.50.222`), IQN `iqn.1993-08.org.debian:01:671eb5e9b25`.

The consolidated application/PVC/PV/LUN/target mapping is maintained at
`arch.home:/var/Projects/network-infrastructure/storage-lun-map.md`.

Apply `prowlarr-iscsi-pv.yaml`, then `prowlarr-pvc.yaml`, then
`prowlarr-deployment.yaml`. The PV manifest records the existing LUN identity;
it does not create or format a replacement NAS LUN. Never delete/recreate an
existing LUN or force-detach it to troubleshoot attachment.

The previous NFS-backed SQLite databases caused application-wide stalls during
concurrent searches. A blocked thread was observed in `nfs_iocounter_wait`,
with `/ping` timing out and liveness repeatedly restarting the container.
Moving the databases off NFS resolved the reproduced concurrent-search stall.
The initial local-storage mitigation was subsequently migrated to iSCSI with
Prowlarr stopped. All 792 copied files matched, both databases passed SQLite
integrity checks, and all 37 indexers were retained.
Do not move live SQLite databases back onto NFS or mask this with weaker probes.

`/config/Backups` remains mounted from `synology-k8s-pv02`, subPath
`prowlarr/config/Backups`, so native scheduled/manual backups remain on the NAS.
A manual backup and the HTTPS `/ping` endpoint passed after migration.
The original NFS configuration directory is retained untouched, except for the
shared backup directory. It is a migration checkpoint, not current live data.

### Migration checkpoints and rollback

The stopped local-volume copy remains in PVC `prowlarr-config-local` on worker-02.
Do not delete this rollback claim until explicitly approved. The original NFS
configuration is also retained but predates both migrations.

A fresh, gzip-verified offline configuration archive is on Synology at
`/volume2/k8s-pv02/prowlarr/migration-backups/pre-iscsi-20261020T0258Z.tar.gz`
(root-owned, mode 0600). Scheduled/manual native backups remain in the shared
NAS backup directory; the offline archive excludes that separately mounted path.

For emergency rollback, stop Prowlarr and preserve current iSCSI data first.
Change the config claim to `prowlarr-config-local` and remove only the config
mount's `subPath` (the local copy is at the PVC root). Keep the backup mount
and worker-02 placement, then start one replica. This restores migration-time
data unless newer data is copied/restored first. Do not return SQLite to NFS.

### CSI provisioning prerequisite

The original `Couldn't find any host available to create Volume` error came
from a controller whose startup DSM authentication had failed. The current
Kubernetes Secret authenticated successfully; restarting the CSI controller
reloaded it without changing credentials. The controller must run on an
approved internet-egress node because its existing sidecars use upstream images
with `imagePullPolicy: Always`. It is now selected with
`egress.network/internet=true`; running application pods were not restarted.
