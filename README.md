# Ansible role: ffc_website

Runs the [Freifunk Chemnitz website](https://chemnitz.freifunk.net) as a Docker container,
managed by systemd and served through Traefik. Made for use in
[MASH](https://github.com/mother-of-all-self-hosting/mash-playbook)-style playbooks.

See [docs/configuring-ffc-website.md](docs/configuring-ffc-website.md) for the configuration.

## Releases

Tags look like `v<image version>-<release>` and are created automatically on every push to
`main` which changes the role.

## License

AGPL-3.0-or-later
