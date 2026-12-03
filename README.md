# ansible-role-mariadb

Ansible role that installs and hardens MariaDB on RHEL 8, 9 and 10 (and compatible: AlmaLinux, Rocky, Oracle Linux), using only the packages in the distribution's AppStream repository.

Features:

- MariaDB 10.11 from AppStream: the `mariadb:10.11` module stream on EL8 and EL9, the stock packages on EL10. MariaDB.org repositories are never used.
- Hardening based on the DISA MariaDB Enterprise 10.x STIG: audit logging, password complexity, account lockout, idle session timeouts, no `LOAD DATA LOCAL`, no symbolic links, a confined `secure_file_priv`, restrictive file modes, and removal of anonymous users, remote root and the test database.
- TLS with a certificate from `ssl_certificates`, the list the Apache, phpIPAM and Kea roles also read, or a self-signed CA and server certificate the role creates. TLS 1.2+ only, and plain-text TCP is refused.
- Data-at-rest encryption with the `file_key_management` plugin, covering InnoDB tables, redo log, temporary files, binary logs and Aria tables. The key file can itself be encrypted, and keys can be rotated.
- Databases and users, with TLS required for remote accounts.
- SELinux labeling for relocated directories and ports, a fapolicyd trust file for any non-RPM files, and FIPS checks.
- Molecule tests on the Proxmox test lab's VMs (EL9 and EL10, SELinux enforcing, firewalld running).

phpMyAdmin and Apache live in their own roles: [ansible-role-phpmyadmin](https://github.com/jmaughmer/ansible-role-phpmyadmin) and [ansible-role-apache](https://github.com/jmaughmer/ansible-role-apache).

## Requirements

- Ansible core 2.15 or newer. RHEL 8 targets need ansible-core 2.16 or older on the controller, running under the platform Python 3.6: 2.17+ dropped 3.6, and EL8 ships the dnf and SELinux Python bindings only for 3.6 — the `python3.11`/`python3.12` AppStream userspace has no `libselinux`, `libsemanage` or `policycoreutils` modules. On a 2.17+ controller an EL8 guest converges the install, TLS and SQL phases (the role installs the `python3.<minor>-PyMySQL`/`python3.<minor>-cryptography` builds matching the interpreter), but the `seboolean`/`seport`/`sefcontext` tasks fail to import their library.
- Collections from `requirements.yml`: `ansible.posix`, `community.general`, `community.mysql` and `community.crypto`.
- Managed hosts need the BaseOS and AppStream repositories (or a Satellite/Katello mirror of them).

```bash
ansible-galaxy collection install -r requirements.yml
```

## Quick start

```yaml
- hosts: db_servers
  become: true
  roles:
    - role: ansible-role-mariadb
      vars:
        mariadb_bind_address: 0.0.0.0
        mariadb_firewalld_sources: [10.0.0.0/24]
        mariadb_encryption_enabled: true
        mariadb_databases:
          - name: kea
        mariadb_users:
          - name: kea
            host: "10.0.0.%"
            password: "{{ vault_kea_db_password }}"
            priv: "kea.*:ALL"
```

`root@localhost` logs in with `unix_socket` only, so it has no password and only the OS root user can use it. The role connects that way for every SQL task. Use `sudo mariadb` for administration.

Grant hosts must be IP addresses or IP patterns (`"10.0.0.5"`, `"10.0.0.%"`, `"::1"`), `%`, or `localhost`. `mariadb_skip_name_resolve` is on by default, and MariaDB then ignores any other grant host: an entry like `host: app01.example.com` is created and appears to work until the next privilege reload or restart, which drops it from the privilege cache; `mysql.user` still lists the account, but `mysql_user` afterwards fails with error 1141 ("There is no such grant defined"). The role rejects such entries up front. To use host names, set `mariadb_skip_name_resolve: false` (needs working reverse DNS and deviates from the STIG) and remove any stranded account once with `DROP USER`.

## Package source

| Release | Source | Default version |
|---|---|---|
| EL8 | AppStream module `mariadb:10.11` | 10.11 |
| EL9 | AppStream module `mariadb:10.11` | 10.11 |
| EL10 | AppStream (non-modular) | 10.11 |

Set `mariadb_module_stream` to pick another stream on EL8/EL9 (10.5 is the minimum the role supports). The role refuses to switch the stream of a host that already has one enabled: that is a major upgrade, so dump the databases, run `dnf module switch-to mariadb:<stream>`, then `mariadb-upgrade`.

## STIG hardening

`mariadb_stig_enabled: true` (the default) turns on the settings below. Each has its own variable, so you can relax one without turning the others off.

| Setting | Variable | Default |
|---|---|---|
| `server_audit` plugin, `FORCE_PLUS_PERMANENT`, logs CONNECT, DDL and DCL | `mariadb_audit_*` | `/var/log/mariadb/server_audit.log`, 30 x 100 MB |
| `simple_password_check` | `mariadb_password_minimal_*` | 15 chars, 1 digit, 1 upper and 1 lower case, 1 special |
| Lock account after failed logins | `mariadb_max_password_errors` | 3 (`FLUSH PRIVILEGES` unlocks) |
| Password lifetime | `mariadb_default_password_lifetime` | 0 (the STIG asks for 60 on interactive accounts) |
| Idle session timeout | `mariadb_wait_timeout` | 600 s |
| `local_infile` | `mariadb_local_infile` | off |
| `symbolic-links` | `mariadb_symbolic_links` | off |
| `secure_file_priv` | `mariadb_secure_file_priv` | `/var/lib/mysql-files` |
| TLS 1.2+, `require_secure_transport` | `mariadb_tls_*` | on |
| Data directory / log directory modes | `mariadb_datadir_mode`, `mariadb_log_dir_mode` | `0750` (phpMyAdmin needs `0751` to reach the socket) |
| Remove anonymous users, remote root, `test` | `mariadb_remove_*` | on |

Passwords you set through `mariadb_users` have to meet the complexity rules, or MariaDB rejects them.

The STIG also has organisational items no role can settle for you (backups, who reviews the audit log, account reviews). Send the audit log to your SIEM with `mariadb_audit_output_type: syslog`, or collect the file.

## TLS

```yaml
# Self-signed (default): a private CA plus a server certificate, RSA 3072 / SHA-256.
mariadb_tls_source: selfsigned
mariadb_tls_selfsigned_subject_alt_names:
  - DNS:db01.corp.example.com
  - IP:10.0.0.20

# Supplied: the same ssl_certificates list the Apache, phpIPAM and Kea roles read.
mariadb_tls_source: provided
ssl_certificates:
  - name: db01.corp.example.com
    certificate:
      content: |
        -----BEGIN CERTIFICATE-----
        ...
        -----END CERTIFICATE-----
    key:
      content: !vault |
        $ANSIBLE_VAULT;1.1;AES256
        ...
mariadb_tls_ca_content: "{{ lookup('file', 'files/corp-ca.pem') }}"   # or mariadb_tls_ca_src
```

The role uses `mariadb_tls_certificate` if you set it, then the entry named after the host's FQDN, then the first entry. It writes only that entry, as `/etc/pki/mariadb/<name>.crt` (0644) and `<name>.key` (`root:mysql` 0640), with `server.crt` and `server.key` linking to them. Put any intermediate certificates in `certificate.content`, after the server certificate. `ssl_certificates` has no CA field, so the CA stays in `mariadb_tls_ca_content` or `mariadb_tls_ca_src`.

Encrypt each key with Ansible Vault (`ansible-vault encrypt_string --stdin-name content < server.key`). Before writing anything, the role checks that the certificate and key are valid PEM, the key has no passphrase, the key belongs to the certificate, and the certificate hasn't expired. If a check fails, the run stops with the existing files and the running server untouched. Keys stay out of the output, including with `-vvv` and `--diff`.

`ssl_certificates` replaces `mariadb_tls_cert_content`, `mariadb_tls_key_content`, `mariadb_tls_cert_src` and `mariadb_tls_key_src`. A run with `mariadb_tls_source: provided` and no entries fails and says so. Switching back to `selfsigned` replaces the links and leaves the supplied files in place; delete them yourself if you no longer want them on the host.

Files go to `/etc/pki/mariadb` (`server.crt`, `server.key`, `ca.crt`). The self-signed server certificate is re-issued when it is within `mariadb_tls_selfsigned_renew_days` (30) of expiry. Clients verify the server with `ca.crt`:

```bash
mariadb -h db01 -u kea -p --ssl --ssl-ca=/etc/pki/mariadb/ca.crt --ssl-verify-server-cert
```

With `require_secure_transport` on, every TCP connection must use TLS; local socket connections are not affected. Accounts in `mariadb_users` whose host is not `localhost` get `REQUIRE SSL` unless the entry sets `tls_requires` (use `X509` to demand client certificates).

## Data-at-rest encryption

```yaml
mariadb_encryption_enabled: true
```

That loads `file_key_management`, encrypts InnoDB tables and redo log, temporary files and tables, binary logs and Aria tables, and generates a 256-bit key on the host. The key file is encrypted with a separate file key (`mariadb_encryption_keyfile_encrypted: true`), so `/etc/mysql/encryption` holds `keyfile.enc` and `keyfile.key`, both `root:mysql 0440`. This keeps keys out of backups of the data directory; anyone with root on the host can still read them, which is the limit of file-based key management.

To supply keys yourself, typically from Ansible Vault:

```yaml
mariadb_encryption_keys:
  - { id: 1, key: "{{ vault_mariadb_key_1 }}" }   # openssl rand -hex 32
  - { id: 2, key: "{{ vault_mariadb_key_2 }}" }
```

### Rotating keys

`file_key_management` has no key versions, so rotation means adding a key with a new id and moving tables to it.

- Generated keys: run once with `-e mariadb_encryption_rotate=true`. The role adds the next key id, makes it the default for new tables and restarts MariaDB.
- Supplied keys: add a new entry to `mariadb_encryption_keys`. The highest id becomes active, or set `mariadb_encryption_key_id`.

After the restart the role finds InnoDB tables whose tablespace still uses an older key (from `information_schema.INNODB_TABLESPACES_ENCRYPTION`) and runs `ALTER TABLE ... ENCRYPTED=YES ENCRYPTION_KEY_ID=<new>` on each. That rebuilds the table, so plan rotations for a quiet period on large databases, or set `mariadb_encryption_reencrypt: false` and do it yourself. Schemas in `mariadb_encryption_reencrypt_exclude_schemas` (`mysql` and the virtual schemas) are skipped.

A rotation can be scoped with `--tags mariadb_encryption` (for example `-e mariadb_encryption_rotate=true --tags mariadb_encryption`): the tag covers the key file, the configuration, the restart and the table re-encryption, so the server reloads the new key before tables are rebuilt. Or just run the full role.

Keep old keys. Key 1 always protects the system tablespace, redo log and binary logs (MariaDB uses key 2, when it exists, for temporary files), and older backups still need the key they were written with. The role warns if supplied keys drop an id the current key file has.

## SELinux

With SELinux enforcing, the role labels a non-default port as `mysqld_port_t`, relocated data and `secure_file_priv` directories as `mysqld_db_t`, a relocated log directory as `mysqld_log_t`, a relocated `mariadb_tls_dir` as `cert_t`, and the key directory as `mysqld_etc_t`, then runs `restorecon`. `restorecon` also covers the existing base paths (the part before `(/.*)?`) of every entry in `mariadb_selinux_fcontexts`. Extra rules go in `mariadb_selinux_fcontexts`, and booleans in `mariadb_selinux_booleans`.

## fapolicyd

MariaDB, its plugins and everything else the role installs come from RPMs, which fapolicyd trusts. If you add files outside RPMs (a custom plugin, a backup script), list them in `mariadb_fapolicyd_trusted_files`. The role writes their path, size and SHA-256 to `/etc/fapolicyd/trust.d/mariadb` and refreshes fapolicyd.

## FIPS

The role is designed for hosts in FIPS mode: TLS follows the system crypto policy (leave `mariadb_tls_cipher` empty), self-signed certificates use RSA 3072 and SHA-256, and encryption uses AES with 256-bit keys. Note: if using `mariadb_encryption_keyfile_encrypted: true`, validate on your target EL release in FIPS mode because MariaDB's `file_key_management` plugin relies on OpenSSL `EVP_BytesToKey` with SHA-1 (`-md sha1`).

- `mariadb_fips_required: true` fails the run when the host is not in FIPS mode. The role does not turn FIPS on, since that needs `fips-mode-setup --enable` (EL8/EL9) or a FIPS install (EL10), and a reboot.
- `mariadb_crypto_policy` sets the system crypto policy (`FIPS`, `FIPS:OSPP`...).
- On FIPS hosts the role insists on 64 hex character (256-bit) encryption keys.
- Don't use the `ed25519` authentication plugin on FIPS hosts; it does not use the validated OpenSSL module.

## Firewall

When firewalld is running, the role keeps `mariadb_port` in `mariadb_firewalld_zone` in step with `mariadb_bind_address`: it opens the port when the server listens beyond loopback (with rich rules for `mariadb_firewalld_sources` when those are set) and closes it again when `mariadb_bind_address` goes back to loopback or trusted sources take over. Removing an entry from `mariadb_firewalld_sources` does not automatically delete pre-existing custom rich rules for the port; reconcile those yourself with `firewall-cmd --remove-rich-rule`.

## Check mode

In `--check` the role skips the SQL phases (securing the installation, databases and users, table re-encryption) when the MariaDB socket is not present, so a dry run against a fresh host reports the SQL work as skipped instead of crashing against a server that was never started; those changes land on the first real run. Command-based tasks — the encrypted key file, the system crypto policy, user and password updates, re-encryption — are skipped silently by check mode even when they would change something, so `--check --diff` can under-report drift on a configured host. `mariadb_tls_source: selfsigned` also needs `python3-cryptography` installed first, so TLS tasks in a dry run assume the install tag (or the full role) has already converged once.

## Variables

See [`defaults/main.yml`](defaults/main.yml) for every variable with comments. The main ones:

| Variable | Default | Purpose |
|---|---|---|
| `mariadb_module_stream` | `""` (10.11) | AppStream module stream on EL8/EL9 |
| `mariadb_bind_address` / `mariadb_port` | `127.0.0.1` / `3306` | Listener |
| `mariadb_datadir` | `/var/lib/mysql` | Data directory |
| `mariadb_databases` / `mariadb_users` | `[]` | Databases and accounts |
| `mariadb_mysqld_options` | `{}` | Extra `[mysqld]` settings |
| `mariadb_stig_enabled` | `true` | STIG settings |
| `mariadb_tls_enabled` / `mariadb_tls_source` | `true` / `selfsigned` | TLS |
| `ssl_certificates` / `mariadb_tls_certificate` | `[]` / `""` | Supplied certificates, and the entry to use |
| `mariadb_encryption_enabled` | `false` | Data-at-rest encryption |
| `mariadb_encryption_rotate` | `false` | One-shot key rotation |
| `mariadb_fips_required` | `false` | Fail unless FIPS is on |
| `mariadb_no_log` | `true` | Hide passwords and keys from output; `false` to debug |

Tags: `mariadb`, `mariadb_assert`, `mariadb_install`, `mariadb_tls`, `mariadb_encryption`, `mariadb_config`, `mariadb_security`, `mariadb_selinux`, `mariadb_fapolicyd`, `mariadb_fips`, `mariadb_firewall`, `mariadb_service`, `mariadb_secure`, `mariadb_databases`.

## Testing

Tests run on the Proxmox test lab. `molecule test` converges two real KVM VMs cloned from the
lab's fleet onto its isolated labnet network — EL9 and EL10 side by side, SELinux enforcing and
firewalld running, so the role's SELinux and firewalld paths run for real — then checks
idempotence and verifies the service, the databases, users, encryption and the fapolicyd trust
file. The sequence is destroy → syntax → create → prepare → converge → idempotence → verify →
destroy.

Tests run on the lab's molecule control machine: `molecule`, `molecule-proxmox` and the role's
collections are preinstalled there, and the driver's connection secrets and SSH key live only in
its own config files. Nothing lab-specific is in this repo beyond the fleet template names and
the default VMID band (9230–9231); hosts, tokens and subnets never leave the control machine.
The Test Lab project's `molecule-labnet/` directory documents the lab itself.
`LAB_TEMPLATE_EL9`/`LAB_TEMPLATE_EL10` pick each box's template (`template-alma8`,
`template-alma9` or `template-alma10`):

```bash
molecule test                                   # EL9 + EL10
LAB_TEMPLATE_EL9=template-alma8 molecule test   # EL8; stops at the first SELinux task on a 2.17+ controller
```

The VMIDs come from `LAB_VMID_0/1` and default to the pinned 9230–9231 band, so a plain
`molecule test` means one lab run of this repo at a time. For several runs of this repo at once,
use the lab's `mlab` wrapper, which claims a free VMID band (and an isolated ephemeral
directory) per run:

```bash
/root/labnet/mlab test -s default               # parallel-safe run on the control machine
```

Lint with `yamllint .` and `ansible-lint` (configured by [`.yamllint`](.yamllint) and
[`.ansible-lint`](.ansible-lint)). There is no CI; run the lint and Molecule from the control
machine.

Not covered by the scenario: key rotation — converge with generated keys, rotate in a side
effect, and check the table moves to the new key; the supplied-certificate paths with vaulted
test keys; and running an EL8 guest on ansible-core 2.16 or older under the platform Python 3.6,
the configuration EL8 actually supports (see Requirements). The `LAB_TEMPLATE_EL9=template-alma8`
variant on the lab's current controller proves out the install, TLS and SQL phases and stops at
the first SELinux task. FIPS mode remains uncovered.

## License

MIT
