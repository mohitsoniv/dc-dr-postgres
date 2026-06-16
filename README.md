# DC/DR PostgreSQL 16 on Kubernetes (kubeadm + Crunchy PGO) + manual standbys

As-built runbook. This reflects what was actually deployed and the real
issues hit along the way - not just the original plan.

## Architecture (as-built)

| Cluster | Site | Managed by | Nodes | Postgres |
|---|---|---|---|---|
| dc      | DC | Crunchy PGO (kubeadm k8s) | DC-Master + DC-W1 + DC-W2 | primary + replica (writer) |
| dr      | DR | Crunchy PGO (kubeadm k8s) | DR-Master + DR-W1 + DR-W2 | standby leader + replica |
| DC-Stand-Master | DC | manual Postgres 16 + pgBackRest | 1 | repo-based standby |
| DR-Stand-Master | DR | manual Postgres 16 + pgBackRest | 1 | repo-based standby |

Flow: DC primary -> WAL+backup -> S3 dc-bucket /pgbackrest/dc.
The DR k8s standby and both manual standbys restore + replay from that repo.

NOTE (lab shortcut): until the s3-replication step is run, the DR side reads
straight from dc-bucket. After s3-replication, DR reads from dr-bucket and the
buckets stay in sync (disjoint-prefix two-way replication). See s3-replication/.

Chosen distro: kubeadm (vanilla k8s). 01-k3s.yml is kept only as an alternative.
pgBackRest is bundled inside PGO; it is installed separately ONLY on the two
manual standby nodes.

## Prerequisites

Run everything from a Linux/Mac/WSL control node as a NON-root user, from
inside this project folder (so ansible.cfg + inventory resolve).

1. inventory/hosts.ini - ansible_host = public IP, node_ip = PRIVATE IP
   (private IP is required by kubeadm; public IP there breaks node join).
2. ansible.cfg - private_key_file = /home/<you>/.ssh/<key>.pem (chmod 600).
3. group_vars/vault.yml - AWS keys, encrypted:
     ansible-vault create group_vars/vault.yml
       vault_aws_access_key: AKIA...
       vault_aws_secret_key: ...
   (auto-load is unreliable here; pass -e @group_vars/vault.yml on 02 and 03.)
4. group_vars/all.yml - dc_bucket, dr_bucket, s3_region.
5. Security group (DC/DR -10) - inbound, between nodes:
     22/tcp, 6443/tcp, 10250/tcp, 5432/tcp, and 8472 as **UDP** (Flannel VXLAN).
     The 8472 rule MUST be UDP - a TCP rule silently breaks pod DNS.

Connectivity gate (must pass first):
    ansible all -m ping

## Run order

    ansible-playbook 00-common.yml
    ansible-playbook 01-kubeadm.yml
    ansible-playbook 02-pgo-install.yml    --ask-vault-pass -e @group_vars/vault.yml
    ansible-playbook 03-manual-standby.yml --ask-vault-pass -e @group_vars/vault.yml

After 02, trigger the first DC backup (PGO won't until scheduled):
    # find the master pod (role=master), then:
    kubectl -n postgres-operator annotate postgrescluster dc \
      postgres-operator.crunchydata.com/pgbackrest-backup="$(date +%F-%H%M%S)" --overwrite

## Verify

    # nodes Ready (both clusters), default StorageClass present:
    kubectl get nodes
    kubectl get storageclass            # local-path must be (default)
    # DC primary writable (f), DR standby read-only (t):
    kubectl -n postgres-operator exec <dc-master-pod> -c database -- psql -tAc 'SELECT pg_is_in_recovery();'
    kubectl -n postgres-operator exec <dr-leader-pod> -c database -- psql -tAc 'SELECT pg_is_in_recovery();'
    # end-to-end: write on DC primary, read on DR + manual standbys:
    #   CREATE TABLE dr_test(id int); INSERT INTO dr_test VALUES (42);  (on DC master)
    #   SELECT pg_switch_wal();                                          (on DC master)
    #   SELECT * FROM dr_test;                                           (on standbys -> 42)

## Gotchas hit during this build (and the fix)

- containerd: /etc/containerd must exist before `containerd config default`
  (01-kubeadm.yml creates it). cgroup driver must be systemd.
- vanilla k8s has NO default StorageClass -> PVCs stay Pending forever.
  01-kubeadm.yml installs local-path and marks it default.
- SG 8472 as TCP -> pod DNS dead -> S3 hostname won't resolve
  ("Name or service not known"). Must be UDP.
- S3 InvalidAccessKeyId: vault placeholder left in, or 02 not re-applied, or
  pods not restarted after secret change. After changing keys:
    02 re-apply -> kubectl delete pod -l ...crunchydata.com/cluster=dc (and dr)
- DR standby "no backup set found": DR repo2 must point at a bucket/prefix that
  actually contains the DC backup. (Lab shortcut: repo2 -> dc-bucket.)
- pod role flips after a restart - always check role=master before writing.
- manual standby pgBackRest version must read the PGO repo (2.58 client reads
  the 2.53 repo fine here).

## Pending

1. s3-replication/  - two-way (disjoint-prefix) replication + repoint DR to dr-bucket.
2. Failover drill   - fence DC, promote DR (standby.enabled=false), repoint writes.
3. SECURITY         - rotate any AWS key that was ever exposed; keys live only in the vault.

## Files
- 00-common.yml / 01-kubeadm.yml (or 01-k3s.yml) / 02-pgo-install.yml / 03-manual-standby.yml
- inventory/hosts.ini, ansible.cfg, group_vars/{all,dc,dr,vault}.yml
- manifests/{dc,dr}-postgrescluster.yaml.j2, templates/{s3.conf,pgbackrest.conf}.j2
- s3-replication/  - IAM + replication JSON and its own README