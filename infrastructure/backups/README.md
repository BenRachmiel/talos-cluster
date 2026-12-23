# Backups

Nightly etcd and Vault snapshots, age-encrypted, uploaded to the OCI bucket
`homelab-backups` (`tofu-oci`, `backups/`) as `{etcd,vault}/{daily,weekly,monthly}.age`.
`weekly` is written on Sundays, `monthly` on the 1st.

## Restore

Decrypt with the age identity that matches the recipient in the CronJobs:

    age -d -i age-key.txt -o snapshot daily.age

- etcd: `talosctl bootstrap --recover-from=snapshot`
- Vault: `vault operator raft snapshot restore -force snapshot`, then unseal with
  the keys of the cluster that took the snapshot.

Keep the age identity, the Vault unseal keys and the talosconfig outside the homelab.
