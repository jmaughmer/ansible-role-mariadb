# Changelog

## Unreleased

### Upgrade notes (action needed)

- **Firewall changes are converged.** Changing `mariadb_port` or TLS settings now closes the old port and removes stale rich rules the role created, instead of leaving the previous openings in firewalld forever.
- **User rows are validated up front.** Every entry in `mariadb_users` needs a non-empty `name`, and `password` must be a string or `none` (which sets `IDENTIFIED VIA unix_socket`). Half-declared entries fail preflight rather than mid-run.
- **Grant hosts must be IP-based while `mariadb_skip_name_resolve` is on (the default).** A `mariadb_users` entry whose `host` is a name (for example an app server FQDN) is now rejected in `assert.yml`: MariaDB drops name hosts from the privilege cache at the next reload, which made `mysql_user` fail with error 1141 ("There is no such grant defined") on every run after the first restart. Switch the entry to an IP or IP pattern, or set `mariadb_skip_name_resolve: false`, then remove any account already stranded by the old behaviour with `DROP USER`.

### Added

- `--check` completes end to end: the database tasks are gated on the local socket existing, so a fresh host in check mode previews instead of crashing, and the README gained a Check mode section.
- `--tags mariadb_encryption` imports the encryption tasks correctly, and `reencrypt.yml` flushes handlers first so the restart happens before `ALTER INSTANCE ROTATE INNODB MASTER KEY`.
- Preflight: listener port bounds, distinct socket/TCP endpoints, `mariadb_config_overrides` mapping shape, and user entry validation.
- Custom SELinux file contexts outside the data and TLS directories are relabelled: existing base paths derived from `mariadb_selinux_fcontexts` are merged into the `restorecon` set.
- Key rotation: the new key file is staged with `mktemp` under `umask 0227` and moved into place atomically, so a crash cannot leave a half-written, world-readable key.

### Fixed

- Module stream switching recognised only a plain `[e]` flag; a default-enabled stream (`[d][e]`) re-ran `dnf module enable` every converge. It is idempotent now.
- An empty `password: ''` compared as "matches" against an empty stored string in the password-drift check, and `password: none` crashed the user tasks; both compare and create paths now handle them.
- `tls_requires` entries rendered the literal string `omit` into SQL; absent keys now omit the option entirely.
- A symlinked certificate or key is followed and must resolve to a regular file before use.
- The encryption toggle macro rendered `true`/`false` as `ON`/`` ; booleans now emit `ON`/`OFF` correctly.
- The fapolicyd trust handler no longer swallows real errors via `failed_when: false`; it checks the service is running first.
- Self-signed CA `common_name` is truncated to 64 characters, keeping OpenSSL happy.
- Molecule `verify.yml` asserts key-file ownership, firewalld openings, directory modes, SELinux labels, and that the granted user can actually read its database.
- Molecule `verify.yml` asserted the MySQL-style `` `appdb`.`*` `` grant form, which MariaDB never prints (it writes `` `appdb`.* ``); the grants assertions now match the part both spellings quote alike.
- Molecule `verify.yml` ran `firewall-cmd` unconditionally, which aborts with `[Errno 2]` on hosts that have no firewalld (current EL cloud images). The port assertion now runs only when firewalld is running, mirroring the gate in `tasks/firewall.yml`.
- Molecule `verify.yml` read the SELinux label of `/etc/mysql/encryption` from `stat.context`, which ansible-core 2.20 no longer returns; the label now comes from `stat -c %C` and is asserted only when SELinux is enabled, mirroring the gate in `tasks/security.yml`.
- Dead variable `__mariadb_selinux_default_paths` removed, README FIPS and firewall sections corrected.
- `mariadb_users` entries with a host-name `host` left a grant that worked only until the first privilege reload: the account stayed in `mysql.user` but vanished from the privilege cache, and `mysql_user` then died with error 1141 on every later converge. Such hosts are now rejected in preflight (see the upgrade note).
- On EL8, when Ansible runs under a `python3.11`/`python3.12` userspace (current ansible-core refuses the 3.6 platform Python), the role installs the interpreter-versioned `python3.<minor>-PyMySQL` and `python3.<minor>-cryptography` packages instead of the 3.6 `python3-*` builds, whose modules the `community.mysql` and `community.crypto` tasks could not import.
