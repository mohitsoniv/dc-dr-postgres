# PostgreSQL 16 DC/DR on Kubernetes — Crunchy PGO + manual standbys, via Ansible

A full disaster-recovery lab on 8 EC2 nodes: two Kubernetes clusters (DC and DR)
running the Crunchy Postgres Operator, two extra bare-metal Postgres standbys,
pgBackRest to S3 with corruption-safe two-way replication, and a verified
failover / failback / switchover lifecycle. Everything is reproducible from the
playbooks here.

---

## 1. As-built architecture (steady state: DC primary, DR standby)

```
            DC site (k8s cluster 1)                         DR site (k8s cluster 2)
   ┌───────────────────────────────────┐         ┌───────────────────────────────────┐
   │  DC k8s cluster  (PGO, 3 nodes)    │         │  DR k8s cluster  (PGO, 3 nodes)    │
   │   primary  ──Patroni──▶  replica   │         │  standby leader ──▶ replica        │
   └───────────────┬───────────────────┘         └───────────────▲───────────────────┘
        writes ───▶│ WAL + backup                                 │ replay
                   ▼                                              │
            ┌─────────────────┐   replication: /dc  (active)   ┌──┴──────────────┐
            │  s3-dc bucket   │ ─────────────────────────────▶ │  s3-dr bucket   │
            │  /pgbackrest/dc │ ◀───────────────────────────── │  /pgbackrest/dr │
            └────────┬────────┘   replication: /dr  (dormant)  └────────┬────────┘
                     │ replay                                           │ replay
                     ▼                                                  ▼
            DC-Stand-Master                                    DR-Stand-Master
            (manual PG16 + pgBackRest)                         (manual PG16 + pgBackRest)
```

- Only the DC primary writes. Everyone else replays WAL (read-only).
- Two-way S3 replication uses **disjoint prefixes** (`/pgbackrest/dc` vs
  `/pgbackrest/dr`): no object key is ever written from both sides, so the
  pgBackRest repo cannot corrupt. The `/dr` direction is dormant until DR is
  promoted; on failover the directions swap.
- Same region (us-east-1) in this lab — mechanically correct two-way DR, but for
  real DR the s3-dr bucket belongs in a second region.

### Component inventory

| Cluster | Site | Managed by | Nodes | Postgres |
|---|---|---|---|---|
| dc | DC | Crunchy PGO (kubeadm k8s) | DC-Master + DC-W1 + DC-W2 | primary + replica |
| dr | DR | Crunchy PGO (kubeadm k8s) | DR-Master + DR-W1 + DR-W2 | standby leader + replica |
| DC-Stand-Master | DC | manual Postgres 16 + pgBackRest | 1 | repo-based standby |
| DR-Stand-Master | DR | manual Postgres 16 + pgBackRest | 1 | repo-based standby |

pgBackRest is bundled inside PGO; it is installed separately only on the two
manual standby nodes (client 2.58 reads the PGO 2.53 repo fine).

---

## 2. Repository layout

```
ansible.cfg                       inventory/hosts.ini      group_vars/{all,dc,dr,vault}.yml
00-common.yml                     node prep (all 8 nodes)
01-kubeadm.yml                    containerd + kubeadm + Flannel + local-path SC  (01-k3s.yml = alt)
02-pgo-install.yml                Helm PGO + S3 secret + PostgresCluster manifests
03-manual-standby.yml             PG16 + pgBackRest standbys (restore + replay)
04-failback-dc.yml                rebuild DC as a standby of DR
05-promote-dc.yml                 promote DC back to primary
06-dr-standby.yml                 rebuild DR as a standby of DC
manifests/{dc,dr}-postgrescluster.yaml.j2     templates/{s3.conf,pgbackrest.conf}.j2
s3-replication/                   IAM + replication JSON + its own README
```

---

## 3. Prerequisites

Run from a Linux/Mac/WSL control node as a NON-root user, inside this folder.

1. `inventory/hosts.ini` — `ansible_host` = public IP, `node_ip` = PRIVATE IP
   (kubeadm needs the private IP; public there breaks node join).
2. `ansible.cfg` — `private_key_file` -> your .pem (chmod 600).
3. `group_vars/vault.yml` — AWS keys, encrypted (`ansible-vault create ...`);
   pass `-e @group_vars/vault.yml` on 02/03/04 (auto-load is unreliable here).
4. `group_vars/all.yml` — `dc_bucket`, `dr_bucket`, `s3_region`.
5. Security group, inbound between nodes: 22, 6443, 10250, 5432 (TCP) and
   **8472 as UDP** (Flannel VXLAN — a TCP rule silently kills pod DNS).

Gate: `ansible all -m ping` must return pong on all 8.

---

## 4. Build

```
ansible-playbook 00-common.yml
ansible-playbook 01-kubeadm.yml
ansible-playbook 02-pgo-install.yml    --ask-vault-pass -e @group_vars/vault.yml
ansible-playbook 03-manual-standby.yml --ask-vault-pass -e @group_vars/vault.yml
# first backup (PGO won't until scheduled):
kubectl -n postgres-operator annotate postgrescluster dc \
  postgres-operator.crunchydata.com/pgbackrest-backup="$(date +%F-%H%M%S)" --overwrite
```

Two-way S3 replication: see `s3-replication/README.md` (versioning -> IAM role
-> two prefix-scoped rules -> backfill existing objects). Then repoint DR's repo2
and DR-Stand to dr-bucket.

Verify end-to-end: write on DC primary, read on DR + standbys.
```
# on DC master:  CREATE TABLE dr_test(id int); INSERT INTO dr_test VALUES (42); SELECT pg_switch_wal();
# on DR standby: SELECT * FROM dr_test;   -> 42
```

---

## 5. DR lifecycle (all verified)

### a) Failover — DC dies, DR takes over
```
# fence DC (must come BEFORE promote, or split-brain):
kubectl -n postgres-operator patch postgrescluster dc --type merge -p '{"spec":{"shutdown":true}}'
# promote DR:
kubectl -n postgres-operator patch postgrescluster dr --type merge -p '{"spec":{"standby":{"enabled":false}}}'
```
Result: DR `pg_is_in_recovery() = f` (writable). DR now archives to /pgbackrest/dr;
the previously-dormant /dr -> s3-dc replication goes live.

### b) Failback (no data loss) — DC rejoins as a standby of DR
```
ansible-playbook 04-failback-dc.yml
```
DC's diverged data is dropped and DC is fresh-restored from /pgbackrest/dr, so it
picks up everything DR wrote after the failover. Verified: DC standby returned the
post-failover row, confirming zero loss.

### c) Switchover — restore original roles (planned, no data loss)
```
# fence DR, confirm DC caught up (lag 0), then:
kubectl -n postgres-operator patch postgrescluster dr --type merge -p '{"spec":{"shutdown":true}}'
ansible-playbook 05-promote-dc.yml          # DC -> primary, archives to /pgbackrest/dc
# take a fresh DC backup, confirm it replicated to dr-bucket /pgbackrest/dc, then:
ansible-playbook 06-dr-standby.yml          # DR -> standby of DC
```
Result: original roles restored (DC primary, DR standby), data intact through the
whole cycle. The no-loss guarantee comes from fencing the old primary and
confirming the new one is caught up BEFORE promoting (planned switchover, not an
unplanned failover).

Note: the manual standbys do NOT auto-follow a timeline switch — re-run
`03-manual-standby.yml` after a failover/switchover to re-sync them.

---

## 6. Gotchas hit (and fixes)

- containerd: create /etc/containerd before `containerd config default`; cgroup driver = systemd.
- vanilla k8s ships NO default StorageClass -> PVCs Pending forever. 01-kubeadm installs local-path and marks it default.
- SG 8472 as TCP -> pod DNS dead -> S3 host won't resolve. Must be UDP.
- S3 InvalidAccessKeyId: vault placeholder left in / 02 not re-applied / pods not restarted after secret change. Fix: re-apply 02, then delete the DB pods so the new secret mounts.
- DR "no backup set found": DR's repo must point at a prefix that actually holds the source backup; replication only copies NEW objects, so backfill existing ones with `aws s3 sync` once.
- Pod role flips after a restart — always check role=master before writing.

---

## 7. Status

Complete and verified: build, two-way replication, failover, no-data-loss
failback, switchover back to original roles, AWS key rotated. All clusters
healthy, DC primary, DR + both manual standbys replaying.
