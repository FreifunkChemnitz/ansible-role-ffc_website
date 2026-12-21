# Configuring ffc_website

## Requirements

- Docker and systemd
- Traefik, attached to a container network (`traefik` by default)
- The variables of [systemd_docker_base](https://github.com/devture/com.devture.ansible.role.systemd_docker_base)
- A token with `read:packages` for the private image `ghcr.io/freifunkchemnitz/ffc-website`

## Minimal configuration

```yaml
ffc_website_enabled: true
ffc_website_hostname: chemnitz.freifunk.net

ffc_website_uid: 1000
ffc_website_gid: 1000

ffc_website_container_registry_username: your-user
ffc_website_container_registry_password: your-token
```

## Variables

See [defaults/main.yml](../defaults/main.yml) for all of them.

| Variable | Default | Purpose |
| --- | --- | --- |
| `ffc_website_enabled` | `false` | Installs the service; `false` uninstalls it |
| `ffc_website_identifier` | `ffc-website` | Name of the container and systemd service |
| `ffc_website_hostname` | `chemnitz.freifunk.net` | Hostname served by Traefik |
| `ffc_website_uid`, `ffc_website_gid` | empty (required) | Owner of the role's files |
| `ffc_website_base_path` | `/ffc-website` | Directory on the host |
| `ffc_website_version` | see defaults | Image tag |
| `ffc_website_container_registry_username`, `..._password` | empty | Registry login, skipped without password |
| `ffc_website_container_additional_networks_custom` | `[]` | More container networks |
| `ffc_website_container_http_host_bind_port` | empty | Publishes the container port on the host |
| `ffc_website_container_security_arguments` | non-root, no capabilities, read-only | Hardening flags of the container |
| `ffc_website_container_labels_traefik_enabled` | `true` | Traefik labels and network |
| `ffc_website_container_labels_traefik_docker_network` | `traefik` | Traefik's container network |
| `ffc_website_container_labels_traefik_entrypoints` | `[web, web-secure]` | Entrypoints of the routers |
| `ffc_website_container_labels_www_redirect_enabled` | `false` | Redirects `www.` to the hostname |
| `ffc_website_container_labels_additional_redirect_hostnames` | `[]` | Hostnames redirected to the hostname |
| `ffc_website_container_labels_additional_labels` | empty | Extra container labels |

## Tags

`setup-ffc-website` installs or uninstalls, `install-ffc-website` only installs.
