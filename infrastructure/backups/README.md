# Backups

Nightly etcd and Vault snapshots and database dumps, age-encrypted, uploaded to the OCI
bucket `homelab-backups` (`tofu-oci`, `backups/`) as
`{etcd,vault,databases}/{daily,weekly,monthly}.age`.
`weekly` is written on Sundays, `monthly` on the 1st.

## Databases

`database-backup` dumps the AWX and LiteLLM databases to the `database-backups` volume
(CephFS), `<database>/<date>.dump`, and keeps the last seven of each. mlflow and sonarqube
are hibernated and not included.

## GitLab

`gitlab-backup-pull` copies proxy-cloud's newest tarball to the
`gitlab-backups` volume (CephFS), one file each in `daily/`, `weekly/` and
`monthly/`. Restore with `gitlab-rake gitlab:backup:restore` on the same GitLab
version as in the filename. GitLab's secrets are not in the tarball; they are
sops-encrypted in `tofu-oci`.

## Restore

Decrypt with the age identity that matches the recipient in the CronJobs:

    age -d -i age-key.txt -o snapshot daily.age

- etcd: `talosctl bootstrap --recover-from=snapshot`
- Vault: `vault operator raft snapshot restore -force snapshot`, then unseal with
  the keys of the cluster that took the snapshot.
- Databases: `snapshot` is a tar of `<database>.dump` files (on CephFS they are plain
  files). Stop the app, then `pg_restore --clean --if-exists --no-owner -h <host> -U <database>
  -d <database> <database>.dump`. LiteLLM also needs its `salt-key` from Vault, AWX its
  `secret-key`.

Keep the age identity, the Vault unseal keys and the talosconfig outside the homelab.
