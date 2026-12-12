---
title: "Pocket ID (11notes)"
description: "A simple OIDC provider by 11notes"
---

Homepage: [https://github.com/11notes/docker-pocket-id](https://github.com/11notes/docker-pocket-id)

A simple OIDC (OpenID Connect) provider that allows users to authenticate with their passkeys to your services. This version by 11notes runs rootless and distroless for maximum security and includes a PostgreSQL backend.

## Features

- OIDC (OpenID Connect) provider
- Passkey authentication support
- Secure rootless and distroless container
- PostgreSQL backend for data persistence

## Usage

Set `pocket_id_enabled: true` in your `inventories/<your_inventory>/group_vars/nas.yml` file and set `pocket_id_encryption_key` to a random string of at least 16 characters.

Pocket ID web interface can be found at [https://pocket-id.ansible_nas_domain](https://pocket-id.ansible_nas_domain) if available externally, or at [http://ansible_nas_host_or_ip:8180](http://ansible_nas_host_or_ip:8180) otherwise.

## Upgrading to v3

The role deploys Pocket ID v3. An existing v2 install is upgraded on the first
start of the new image, which needs internet access. Back up the data directory
and the PostgreSQL database first, keep `pocket_id_encryption_key` unchanged,
and make sure `pocket_id_cache_directory` is not on a `noexec` filesystem.

## Configuration

The following variables can be configured in your inventory file:

### Basic Settings

- `pocket_id_enabled`: Enable/disable the service (default: `false`)
- `pocket_id_available_externally`: Make the service available from outside your network (default: `false`)

### Required Settings

- `pocket_id_encryption_key`: At least 16 characters, the role stops without it. Keep the key an existing install uses.

### Port Configuration

- `pocket_id_port`: External port for the service (default: `"8180"`)
- `pocket_id_container_port`: Internal container port (default: `"1411"`)

### Directories

- `pocket_id_data_directory`: Database data, uploads and keys of the app (default: `"{{ docker_home }}/pocket_id"`), back this up
- `pocket_id_cache_directory`: Files Pocket ID can download again, like the GeoLite database (default: `"{{ docker_home }}/pocket_id/cache"`), safe to delete

### Database Configuration

- `pocket_id_postgres_password`: Password for PostgreSQL (default: `"password"`)
- `pocket_id_db_connection_string`: Connection string, a `postgres://` URL by default

The image keeps its configuration in `/postgres/etc` and the database in
`/postgres/var`, which the role mounts from `{{ pocket_id_data_directory }}/postgres.var`.
`11notes/postgres:16` has no backup scheduler, so back it up with
`docker exec {{ pocket_id_postgres_container_name }} backup`, which writes to
`{{ pocket_id_data_directory }}/postgres.backup`.

### Other Settings

- `pocket_id_hostname`: Hostname for the service (default: `"pocket-id"`)
- `pocket_id_timezone`: Timezone for the service (default: `"Europe/Zurich"`)
- `pocket_id_app_url`: Full URL for the application (default: `"https://{{ pocket_id_hostname }}.{{ ansible_nas_domain }}"`)

### App Settings

Pocket ID v3 lets an environment variable win over the value saved in the admin
UI and locks that setting. The role therefore only sends the app settings
(LDAP, SMTP, sign-in, sign-up, observability) that you set in your inventory;
everything left at its empty default stays editable in the UI. Booleans are
quoted strings, like `pocket_id_ldap_enabled: "true"`.

Pocket ID v3 only sends email when `SMTP_ENABLED` is on. The role sets it
automatically when `pocket_id_smtp_host` is set, and `pocket_id_smtp_enabled`
overrides that.
