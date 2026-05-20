# ansible-role-reverse-proxy

Renders a Caddyfile on the `proxy` LXC that terminates Let's Encrypt TLS
for selected services and reverse-proxies to them over HTTPS on the
internal VLAN. Cert issuance uses ACME DNS-01 against deSEC.

## What it does

Templates `/etc/docker/compose/proxy/Caddyfile` from aggregated
`reverse_proxy_routes` declarations in each backend host's
`host_vars`. Then notifies the `reconcile docker compose` handler from
the `docker` role to bring the proxy container in line.

## Required inventory

- A `[reverse_proxy]` group with the proxy LXC.
- A `[reverse_proxy_clients]` group containing each backend host that
  exposes a route.
- `docker_apps` on the proxy host with the `proxy` entry, whose `env`
  dict includes `ACME_EMAIL` and `DESEC_TOKEN`.

## Per-route host_vars shape

Each backend host declares one or more routes:

```yaml
reverse_proxy_routes:
  - fqdn: "service.lab.example.com"
    backend_url: "https://service.home.arpa"
    backend_host_override: "service.home.arpa"  # optional
```

- `fqdn`: the public name Caddy will issue a cert for.
- `backend_url`: HTTPS URL of the backend (we never speak plain HTTP on
  the LAN).
- `backend_host_override`: optional. Sent as the `Host:` header to the
  backend. Useful when the backend's own routing only recognises its
  `.home.arpa` name.

Caddy talks to the backend with `tls_insecure_skip_verify`: the wire is
encrypted but identity trust is derived from the trusted VLAN, not the
backend's self-signed cert.

## Why deSEC

Cloudflare's Free plan no longer accepts subdomain-only zones, and the
goal here is to leave the main domain at IONOS untouched and delegate a
single `lab.` subdomain. deSEC supports subdomain zones natively, is
free, EU non-profit, and has a maintained `caddy-dns/desec` plugin.
