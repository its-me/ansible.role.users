# ansible role users

Manages users, groups, SSH authorized keys and sudo access on Debian.

## What it does

- Runs the `apt` role first, as a dependency, to install `sudo`.
- Makes sudo read `/etc/sudoers.d` with `@includedir`, replacing the older `#includedir` form.
- Adds groups, then users with their primary groups, passwords, extra groups and SSH authorized keys.
- Allows users in `users_admins` to run sudo without a password through `/etc/sudoers.d/95-<user>`.
- Removes users with their home directories, groups and sudoers files, and fails if a removed user is still named in sudoers.

Existing users keep their UID, home directory and primary group; the other settings are applied to them too.

## Requirements

- [`apt`](https://github.com/its-me/ansible.role.apt) role, found by its short name: next to this role in `roles/`, or in the same collection
- `community.general` collection
- `ansible.posix` collection

## Variables

| Variable | Default | Description |
|---|---|---|
| `users_all` | `[]` | Users for all hosts |
| `users_env` | `[]` | Users for an environment |
| `users_host` | `[]` | Users for a host |
| `users_groups_all` | `[]` | Groups for all hosts |
| `users_groups_env` | `[]` | Groups for an environment |
| `users_groups_host` | `[]` | Groups for a host |
| `users_admins` | `[]` | Users allowed to run sudo without a password |
| `users_removed` | `[]` | Users to remove, with their home directories |
| `users_groups_removed` | `[]` | Groups to remove |
| `users_packages` | `['sudo']` | Packages installed through the `apt` role |
| `users_shell` | `/bin/bash` | Default shell |
| `users_base_dir` | `/home` | Default base directory for home directories |
| `users_update_password` | `on_create` | Default `update_password`: `on_create` or `always` |
| `users_sudoers_file` | `/etc/sudoers` | Main sudoers file |
| `users_sudoers_dir` | `/etc/sudoers.d` | Sudoers drop-in directory |

Entries with the same name in the `_all`, `_env` and `_host` lists are merged, host over environment over all. The `users` and `users_groups` role parameters replace the lists, for use in dependencies of other roles.

### User

| Key | Default | Description |
|---|---|---|
| `user` | | Name, required |
| `realname` | `<user> user` | Comment (GECOS) |
| `uid` | | UID, also used as the primary group GID when `gid` is not set; only for new users |
| `gid` | | Primary group GID; only for new groups |
| `group` | `<user>` | Primary group |
| `groups` | | Extra groups, comma-separated or a list, added to the existing ones |
| `password` | locked | Plain text password, stored as a SHA-512 hash |
| `update_password` | `users_update_password` | `on_create` or `always` |
| `shell` | `users_shell` | Shell |
| `base_dir` | `users_base_dir` | Base directory of the home directory |
| `system` | `false` | System user and primary group |
| `sshkeys` | | Public keys; replaces all other keys in `authorized_keys` |

### Group

| Key | Default | Description |
|---|---|---|
| `group` | | Name, required |
| `gid` | | GID; only for new groups |
| `system` | `false` | System group |

## Usage

```yaml
users_groups_all:
  - group: devs
    gid: 3000

users_all:
  - user: alice
    realname: Alice
    uid: 2001
    groups: devs
    sshkeys:
      - ssh-ed25519 AAAA... alice@laptop

users_env:
  - user: alice
    shell: /bin/sh

users_admins:
  - alice

users_removed:
  - bob
```

Keep passwords in Ansible Vault. A user without `password` gets a locked password and logs in with SSH keys.

As a dependency of another role:

```yaml
dependencies:
  - role: users
    users:
      - user: app
        system: true
        shell: /usr/sbin/nologin
        base_dir: /srv
```

## Tags

| Tag | Tasks |
|---|---|
| `users` | All tasks |
| `packages` | Packages, via the `apt` role |
| `sudo` | Sudoers include directory |
| `add` | Groups, users, SSH keys and admin sudoers files |
| `remove` | Removing users, groups and their sudoers files |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container, checks that a second run changes nothing and verifies the users, groups, SSH keys and sudoers files:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
