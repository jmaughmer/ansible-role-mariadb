# Changelog

## Unreleased

### Upgrade notes (action needed)

- **Firewall changes are converged.** Changing `mariadb_port` or TLS settings now closes the old port and removes stale rich rules the role created, instead of leaving the previous openings in firewalld forever.
- **User rows are validated up front.** Every entry in `mariadb_users` needs a non-empty `name`, and `password` must be a string or `none` (which sets `IDENTIFIED VIA unix_socket`). Half-declared entries fail preflight rather than mid-run.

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
- Dead variable `__mariadb_selinux_default_paths` removed, README FIPS and firewall sections corrected.
